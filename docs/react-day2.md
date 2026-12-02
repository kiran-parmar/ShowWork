# Day 2 React: streaming data into the UI

Today's new ideas, each tied to a file in ShowWork.

## 1. Custom hooks: reusable stateful logic

`web/src/agent/useRun.ts` is a **custom hook**: a function whose name starts with `use` and that calls other hooks. It bundles "start a run, open the stream, collect events" so `RunPanel` just does:

```tsx
const { events, status, startError, start } = useRun();
```

Think of it like an Angular service with state, except each component that calls it gets its own copy.

## 2. Server-Sent Events with `EventSource`

```ts
const source = new EventSource(`/api/runs/${runId}/events`);
source.onmessage = (message) => { const event = JSON.parse(message.data); ... };
```

- A one-way stream from server to browser over plain HTTP. Simpler than WebSockets when only the server talks.
- The browser reconnects by itself if the connection drops, sending the last event id so the server resumes (`Last-Event-ID` in `server/src/index.ts`).
- You must call `source.close()` when done, or it keeps reconnecting.

## 3. Functional state updates (important with streams)

```ts
setEvents((current) => [...current, event]);
```

Events arrive many times per second. If you wrote `setEvents([...events, event])`, `events` would be the value from when the handler was created (a **stale closure**), and you'd lose events. Passing a function always gets the latest value.

Also notice `[...current, event]` creates a **new array**. React only re-renders when state is a new object; `current.push(event)` would change the array in place and React wouldn't notice.

## 4. Derived data: compute, don't store

`buildTimeline(events)` in `web/src/agent/buildTimeline.ts` turns the raw event list into timeline items. The view is **computed from** the events instead of stored in its own state. One source of truth means things can't get out of sync, and the same function will work for replaying saved runs later.

`useMemo` only recomputes when `events` changes:

```tsx
const view = useMemo(() => buildTimeline(events), [events]);
```

The dependency list works like `useEffect`'s.

## 5. Hidden vs unmounted

In `App.tsx` the two tabs use `hidden={tab !== "ask"}` instead of `{tab === "ask" && <RunPanel />}`. Conditional rendering **unmounts** the component, which destroys its state and closes the stream. `hidden` just hides it, so a run keeps streaming while you browse data.

## 6. `<details>` for expandable cards

Step cards use the native HTML `<details>`/`<summary>` element: expand and collapse with no state code, keyboard-accessible for free.

## Day 2 exercises

1. **Copy SQL button.** In `StepCard.tsx`, add a small button next to the SQL that copies it: `navigator.clipboard.writeText(sql)`. Bonus: show "Copied" for 2 seconds (state + `setTimeout`).
2. **Row count in the collapsed header.** For finished query steps, show "· 5 rows" in the summary line so you don't have to expand the card. (`item.display?.kind === "rows"`.)
3. **"New question" button.** After a run finishes, add a button that clears the timeline. You'll need to add a `reset` function to `useRun` that clears `events` and sets status back to `"idle"`.
