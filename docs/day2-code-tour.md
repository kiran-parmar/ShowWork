# Day 2 code tour: follow one question through the system

Read the files in this order. It's the order a question travels: from the text box, to the server, to Claude, to DuckDB, and back to the screen.

```
 BROWSER                                   SERVER (Node)
 ───────                                   ─────────────
 RunPanel.tsx  "Ask" clicked
   │ start(question)
 useRun.ts ── POST /api/runs ───────────▶ index.ts  validates, then startRun()
   │                                         │
   │                                      run.ts  agentLoop (in the background)
   │                                         │   ├─▶ Claude API  (claude.ts)
   │                                         │   └─▶ tools.ts ─▶ sqlGuard.ts ─▶ db.ts (DuckDB)
   │                                         │
   │                                         │  every step: emit(event) ─▶ run.events[]
   │                                         ▼
   └─ EventSource GET /api/runs/:id/events ◀─ index.ts  writes each event to the open response
        │ onmessage: setEvents([...])
        ▼
 buildTimeline.ts  events ─▶ view (pure function)
        ▼
 RunPanel.tsx ─▶ StepCard.tsx ─▶ ResultTable.tsx  (lib/format.ts for numbers)

 events.ts is the contract: the shape of every event, shared by both sides.
```

The single most important idea: **the server never tells the UI what to show. It only records what happened, as a list of events. The UI turns that list into a screen.**

---

## 0. `server/src/agent/events.ts`: the contract

**Job:** defines the shape of every event, and nothing else. It has no imports, so the web app can import its types directly. One definition is shared by both sides, so if the server changes an event, the web code fails to typecheck instead of failing at runtime.

**Read for:**
- `EventBody` is a **discriminated union**: every member has a `type` field with a different literal value. When code checks `event.type === "tool.started"`, TypeScript then knows exactly which other fields exist.
- `RunEvent = EventBody & { seq, at }`. The run code writes only the body. `emit()` stamps `seq` (position in the list: 0, 1, 2…) and `at` (server time).
- `ToolDisplay` is a second union, for what a step card shows: a table list, a schema, rows, or an error.
- Events come in pairs: `model.started`/`model.completed` and `tool.started`/`tool.completed`. A "started" without its "completed" is how the UI knows something is in progress.

**Check yourself:** why is `display` on `tool.completed` and not on `tool.started`?

---

## 1. `web/src/components/RunPanel.tsx`: where it starts

**Job:** the Ask tab. It shows the question box and examples, then renders whatever the timeline view contains.

**Read for:**
- `useRun()` supplies the data and the `start` function. RunPanel owns no run state itself, only the text in the box.
- `busy` is derived from `status`; it disables the box and the buttons.
- `view = useMemo(() => buildTimeline(events), [events])`: the whole timeline is recomputed from events.
- `view.items.map(...)` with a `switch (item.kind)` picks a component per item type.
- `stepNumber` is a plain variable counted up during render, not state. That's fine because it's recalculated identically on every render.
- Answer, error and spinner each show only when the view has that field (`view.answer`, `view.error`, `view.activity`).

**Check yourself:** which two different values control "is something still happening"? (One controls the button, the other controls the spinner.)

---

## 2. `web/src/agent/useRun.ts`: talking to the server

**Job:** start a run, open a live stream, and collect events into state.

**Read for:**
- Three pieces of state: `events`, `status`, `startError`. Plus `sourceRef`, a `useRef` that holds the open `EventSource`. It's a ref, not state, because changing it shouldn't re-render anything.
- `start()` happens in two phases:
  1. `fetch POST /api/runs` returns `runId`. Errors here go to `startError`.
  2. `new EventSource(...)` opens a long-lived GET that keeps receiving messages.
- `onmessage`: parse JSON, append with a **functional update**, skip a duplicate `seq`, and close the stream on `run.completed`/`run.failed`.
- `useEffect(() => close, [])`: the function returned from an effect is its cleanup, so this closes the stream when RunPanel unmounts.

**Check yourself:** list every line that changes `status`. Under what conditions does each one run?

---

## 3. `server/src/index.ts` (the two run routes): the front door

**Job:** HTTP. It validates input and connects the browser to the run store.

**`POST /api/runs`:** checks, in order: question present, under 2000 characters, API key set, no other run active. Then it returns `{ runId }` immediately. The agent runs *after* the response is sent.

**`GET /api/runs/:id/events`**, the Server-Sent Events stream:
- 404 if the id is unknown.
- `reply.hijack()` tells Fastify: "I'll write this response myself, don't end it." Normally a route returns once and the response closes. This one stays open.
- Each event is written as text: `id: 5\ndata: {...json...}\n\n`. The blank line ends one message. That text format is the whole SSE protocol.
- `last-event-id`: when the browser reconnects, it sends the last `id:` it received, and `subscribe` replays only newer events.
- The keep-alive interval writes a line starting with `:` every 15 seconds.
- On `close`, the server stops the interval and unsubscribes, so it doesn't write to a dead socket.

**Check yourself:** look up what the SSE spec says a line starting with `:` is. Where does that line end up in the browser?

---

## 4. `server/src/agent/run.ts`: the agent

Two halves.

### 4a. The run store (top half)

**Job:** remember each run's events, and push new ones to whoever is listening.

- `runs` is a `Map` in **module memory**: a plain variable inside the Node process.
- `RunRecord` holds `events` (the full history), `listeners` (open streams) and `done`.
- `emit()` stamps `seq` and `at`, appends the event, marks the run done on a final event, and calls every listener. That last part is the "live" in live streaming.
- `subscribe()` first replays the stored events, then adds the listener. This is how a late or reconnecting browser catches up.

This is the **observer pattern**. In Angular terms, it's like an RxJS `ReplaySubject`.

### 4b. `agentLoop` (bottom half)

**Job:** the conversation with Claude. Each pass through `while (true)`:

1. **Safety cap:** stop after 12 model calls.
2. **Ask the model:** send `system` + `tools` + the whole `messages` history. Claude has no memory between calls, so you resend everything each time; caching makes the repeated part cheap.
3. **Record cost:** `toUsage` → `model.completed`.
4. **Append the reply** to `messages` exactly as received, including thinking blocks.
5. **Emit what it said:** thinking blocks become `reasoning` events, and text becomes a `message` event (or, on the last turn, the answer).
6. **Branch on `stop_reason`:**
   - `end_turn`: finished, emit `run.completed`.
   - `tool_use`: run each requested tool, emitting `tool.started`/`tool.completed` around each. Send all results back in **one** user message, matched by `tool_use_id`, and loop.
   - `refusal` or `max_tokens`: fail with a clear message.
   - `pause_turn`: loop again so the model continues.
7. **Any thrown error** becomes `run.failed`.

Note `void agentLoop(...)` in `startRun`: `void` means "start this promise, don't wait for it". That's why the POST returns instantly.

**Check yourself:** where in this file would you add "wait for the user to approve before running a tool"? (That's Day 6.)

---

## 5. `server/src/claude.ts`: the Claude client

**Job:** create one API client (lazily, on first use) and pick the model.

**Read for:**
- `getModel()` reads `MODEL` from the environment **when called**, not at import time.
- `fallbackOptions(model)`: Opus and Sonnet can fall back to another model when busy; Haiku can't, so it gets `{}`.
- `describeApiError()` turns SDK errors (bad key, rate limit) into sentences a user can act on.

---

## 6. `server/src/agent/tools.ts`: what the agent can do

**Job:** describe the tools to Claude, and run them when asked.

**Read for:**
- `TOOLS` is what Claude *sees*: name, description and a JSON Schema for the input. `strict: true` means Claude's input always matches the schema. The descriptions are prompts too, so the wording changes how the model behaves.
- `executeTool` is a `switch` on the name. Any error becomes a normal result with `isError: true`. **Tool failures don't crash the run**; the model reads the error and tries again.
- **Two outputs per tool:** `forModel` is compact JSON text, capped at 50 rows to save tokens. `display` is structured data for the UI, capped at 200 rows. The model and the human see the same result, sized for each.
- `runQuery` opens a **separate DuckDB connection**, runs the guard, sets a timer that calls `interrupt()` after 15 seconds, and always closes the connection in `finally`.
- `purpose` is accepted but unused here. It exists only so the UI can show *why* each query ran.

**Check yourself:** what does the model see if `run_query` returns 3,000 rows? What does the UI show?

---

## 7. `server/src/agent/sqlGuard.ts`: the safety check

**Job:** decide whether a SQL string is safe to run.

**Read for:**
- It doesn't try to understand SQL with regular expressions. It asks **DuckDB's own parser** (`json_serialize_sql`) to turn the SQL into a syntax tree. The parser rejects anything that isn't a SELECT.
- `findProblem` walks the tree **recursively**. Arrays: check each child. Objects: check this node, then each value. It rejects table functions, file paths used as table names, and denied functions.
- `sql.replace(/'/g, "''")`: the SQL is put inside a SQL string literal, so quotes are doubled. Without that, the guard itself could be fooled.
- Proven by `server/scripts/test-sql-guard.ts`: 16 cases.

**Check yourself:** why is "ask the real parser" safer than "search the text for DROP or DELETE"? Think of `SELECT 'DROP' AS word`.

---

## 8. `server/src/agent/pricing.ts`: cost estimates

**Job:** convert token counts into dollars.

- Four token kinds with different prices: input, output, cache read (cheap) and cache write (a bit more than input).
- `addUsage` sums two `Usage` objects into a new one, without mutating either.
- These are estimates; the Claude Console is the bill.

---

## 9. `web/src/agent/buildTimeline.ts`: events in, view out

**Job:** the bridge between "what happened" and "what to show". It's a **pure function**: same events in, same view out, with no fetches, timers or state.

**Read for:**
- One pass over the events with a `switch (event.type)`.
- "Started" events **create** an item, push it to `view.items` and remember it in `byKey`. "Completed" events **look it up** by key and fill it in with `Object.assign`. That's how a card changes from running to done.
- `run.completed`/`run.failed` set the answer or error plus `totals`.
- `activity` (the spinner line) is computed at the end, only if there are no totals yet: it finds the last item still running.
- `toolLabel` turns tool names into human labels.

**Check yourself:** `Object.assign(item, ...)` mutates an object. Earlier you learned React needs new objects. Why is it safe here? (Hint: when was `item` created?)

---

## 10. `web/src/components/StepCard.tsx`: one step

**Job:** render one tool call (`StepCard`) or one model call (`ModelCallRow`).

**Read for:**
- `Extract<TimelineItem, { kind: "tool" }>` picks one member out of a union type.
- The summary line uses `purpose`, falling back to the table name, falling back to a default.
- `<details open={item.tool === "run_query"}>`: query cards start expanded, the others collapsed.
- `ToolResultView` switches on `display.kind`, the same discriminated-union pattern as events.
- The tooltip on `ModelCallRow` breaks tokens down by kind.

---

## 11. `ResultTable.tsx` and `lib/format.ts`: small helpers

- `ResultTable`: column headers from `columns`, cells from `rows[i][column.name]`, numeric columns right-aligned.
- `format.ts`: pure helpers shared by the data browser and the timeline. `formatCost` shows 4 decimals under a cent, because Haiku steps cost fractions of a cent.

---

## After the tour

Try to explain, out loud, everything that happens between clicking **Ask** and seeing the first step card, naming each file as you go. If you can do that, you're ready for the bug.
