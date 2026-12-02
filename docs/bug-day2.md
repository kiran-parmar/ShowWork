# Day 2 bug hunt: the run that never ends

This is a real bug in today's code. I haven't fixed it, so you can.

## The bug report

> I asked a question and the timeline started filling in. While it was running, I saved a file in `server/src/` and the server restarted. Since then the page has shown **"Reading results and deciding the next step…"** with a spinning icon. It's been 10 minutes. The **Ask** button says **"Working…"** and is greyed out, so I can't ask anything else. The only way out is reloading the page.

## Reproduce it

You need your API key in `.env`. One run on Haiku costs about a cent.

1. Haiku is fast, so slow the agent down while you reproduce this. Put this as the first line inside `executeTool` in `server/src/agent/tools.ts`, and remove it when you're done:
   ```ts
   await new Promise((resolve) => setTimeout(resolve, 20_000)); // TEMP: slow down to reproduce the bug
   ```
   Each step now takes about 20 seconds.
2. Run `npm run dev` and open the **Ask** tab.
3. Ask one of the example questions.
4. While the first step card says "Running…", restart the server. **The file has to really change.** VS Code skips saving a file that has no edits, so nothing restarts. Either type a space in `server/src/index.ts` and save, then delete it and save again, or run this in Git Bash:
   ```bash
   touch server/src/index.ts
   ```
   Check the `[server]` lines in your terminal: the startup messages should print again.
5. Wait at least 40 seconds. Without the restart, the step finishes after about 20. With the bug, it says "Running…" forever.

## Done means (see "How it was tested" below for what was checked)

- After the server restarts mid-run, the page stops spinning within a few seconds and shows a clear error.
- The **Ask** button works again without reloading the page.
- A brief network drop that reconnects successfully does not end the run. The run keeps streaming.
- A normal run still shows its answer and totals, with no error.
- `npm run typecheck` passes.

---

## How it was fixed

### Why it happened: three facts that combine

1. **Runs live in server memory.** `runs` in `server/src/agent/run.ts` is a plain `Map` inside the Node process. When the process restarts, every run is forgotten. (Day 5's SQLite event log changes this.)
2. **The page only stops waiting when a final event arrives.** `useRun.ts` changed `status` only on `run.completed` or `run.failed`. A forgotten run never sends either, so `status` stayed `"running"` forever, which kept `busy` true and Ask locked.
3. **Often, nothing even errors.** Sometimes the stream ends and the browser's automatic reconnect gets a 404 (the new server doesn't know the run). But through the Vite dev proxy, the browser's connection can stay open and silent after the server dies. No error event, no message, nothing to react to.

And the spinner was separate again: `view.activity` is computed from the events alone, and the events can't know the stream died.

### The fix, in three parts

**1. The server sends a heartbeat the page can actually see** (`server/src/index.ts`).

Before: `": keep-alive\n\n"`. A line starting with `:` is an SSE **comment**. The browser reads it and throws it away, so page code never sees it.

After: `"event: ping\ndata: {}\n\n"` every `HEARTBEAT_MS` (15 s). That's a real, named event. `HEARTBEAT_MS` lives in `events.ts`, so the server and the page share one number.

The server guarantees: *while a run's stream is open, you'll hear from me at least every 15 seconds, even if the model or a query is slow.*

**2. The page notices when the run is gone** (`web/src/agent/useRun.ts`).

- **A watchdog timer.** `resetWatchdog()` starts a 45-second countdown (3 missed pings). Every event and every `ping` restarts it. If it ever reaches zero, `giveUp()` runs. This catches the silent case, and it's the answer to "`onmessage` can't run when nothing arrives": a **timer** runs code even when nothing happens.
- **`onerror` with `readyState`.** If the browser has given up reconnecting (`EventSource.CLOSED`, e.g. after the 404), give up immediately. If it's still retrying (`EventSource.CONNECTING`), do nothing: that's the "brief network drop" case, and the server resumes from `Last-Event-ID` when the reconnect succeeds.
- `giveUp()` closes the stream, sets `streamError`, and sets `status` to `"failed"`, which unlocks Ask.
- `close()` also clears the watchdog, so a finished run doesn't fire it later.

Named events need their own listener: `source.addEventListener("ping", ...)`. `onmessage` only receives events with no `event:` name.

**3. The page shows it** (`web/src/components/RunPanel.tsx`).

- New banner for `streamError`.
- The spinner now also needs `status === "running"`.

### Why `streamError` is separate state, not a fake `run.failed` event

The timeline is built only from events the **server** recorded. "Lost the connection" happened in the **browser**, so it isn't one of the server's events. Inventing a `run.failed` event would make the timeline claim the server said something it didn't. That's a bad trade for a tool whose whole point is showing exactly what happened.

### How it was tested (on a separate copy of the app, ports 3995 and 5199)

- **Restart mid-run:** the "Lost the connection" message appeared 35 seconds after the restart. Spinner stopped, Ask enabled.
- **Normal run:** finished in 89.5 s with 4 steps, the answer and totals, and no false error. `ping` events were visible in the raw stream.
- **Brief network drop:** not tested directly. It relies on EventSource's built-in reconnect and the 45-second allowance.
