# React in an hour: just what ShowWork uses

You know Angular and TypeScript, so this maps React ideas onto ones you already have. Read it alongside the files it points to.

## 1. Components are functions that return markup

```tsx
export function TableView({ name }: { name: string }) {
  return <h2>{name}</h2>;
}
```

- No class, decorator, or module registration. A component is a function; its inputs are **props** (like Angular `@Input()`).
- The HTML-like syntax is **JSX**. `{...}` drops into TypeScript. Use `className`, not `class`.
- Use it like a tag: `<TableView name="orders" />`.

**See:** `web/src/components/TableView.tsx`

## 2. State: `useState`

```tsx
const [selected, setSelected] = useState<string | null>(null);
```

- `selected` is the current value; `setSelected(x)` changes it **and re-renders** the component.
- Never assign directly (`selected = "x"` does nothing). Always call the setter.
- If the new value depends on the old one, pass a function: `setSelected(current => current ?? "orders")`.

**See:** `web/src/App.tsx` (`tables`, `selected`, `error`)

## 3. Re-rendering is the mental model

When state or props change, React **calls your component function again** and updates the page to match what it returns. There's no two-way binding like Angular's `[(ngModel)]`; data flows down through props, and changes flow up through callbacks.

```tsx
<TableList tables={tables} selected={selected} onSelect={setSelected} />
```

`TableList` can't change `selected` itself. It calls `onSelect(name)`, and `App` updates its state. This "lift state up" pattern is how components share data.

**See:** how `App.tsx` passes `onSelect` and `onUploaded` into `TableList.tsx`

## 4. Side effects: `useEffect`

Use it for anything that isn't rendering: fetching data, timers, subscriptions.

```tsx
useEffect(() => {
  let cancelled = false;
  api.getTable(name).then(d => !cancelled && setDetail(d));
  return () => { cancelled = true; };   // cleanup: runs before the next effect or on unmount
}, [name]);                             // dependency list: re-run when `name` changes
```

- `[]` means "run once after the first render" (like `ngOnInit`).
- `[name]` means "run again whenever `name` changes" (like `ngOnChanges` for that input).
- The cleanup function stops a slow, outdated response from overwriting a newer one.
- In development, `<StrictMode>` runs effects twice on purpose to expose missing cleanups. That's expected.

**See:** `web/src/components/TableView.tsx`

## 5. Lists and conditionals are just TypeScript

```tsx
{tables.map(t => <li key={t.name}>{t.name}</li>)}      // like *ngFor; `key` must be unique and stable
{error && <div className="banner error">{error}</div>}   // like *ngIf
{selected ? <TableView name={selected} /> : <p>Upload a CSV</p>}
```

## 6. Refs: reaching a DOM element

```tsx
const fileInput = useRef<HTMLInputElement>(null);
<input ref={fileInput} type="file" hidden />
<button onClick={() => fileInput.current?.click()}>Upload CSV</button>
```

Like Angular `@ViewChild`. Use it sparingly: here it's only for opening the hidden file picker.

**See:** `web/src/components/TableList.tsx`

## 7. Events

`onClick={run}`, `onChange={handleFile}`. Pass the function itself; don't call it (`onClick={run()}` would run it during rendering).

## Day 1 exercises (about 30 to 45 minutes)

Do these yourself; they're small on purpose.

1. **Add a count badge** to the "Datasets" header showing how many tables are loaded. *(Hint: `tables.length` in `TableList.tsx`.)*
2. **Make the preview size adjustable.** Add a `<select>` with 10 / 20 / 50 rows in `TableView.tsx`, keep it in state, and pass it to the server as `?limit=`. You'll need a small server change in `index.ts` and `api.ts`. *(Practises state, effects with two dependencies, and an API change end to end.)*
3. **Highlight numeric columns** in the preview by right-aligning cells whose column type is `BIGINT`, `DOUBLE`, or `DECIMAL`.

## Coming on Day 2

Streaming data into React state (from Server-Sent Events), and rendering a growing list of step cards.
