# ShowWork

**A data-analysis agent that shows its work.**

![ShowWork answering "Which region grew fastest last year, and did partner discounts play a role?": the timeline fills in with each step, its SQL and results, then the answer](docs/media/showwork-demo.gif)

*One real run on Claude Haiku: about 20 seconds and $0.002.*

Ask a question about your CSV data in plain English. ShowWork's agent explores the tables, writes and runs SQL, and answers with figures taken from its query results. Every step streams live to a timeline you can inspect: why the agent ran each query, the exact SQL, the rows it got back, and the time, tokens and cost of each model call.

**Working now**
- An agent loop with three read-only tools: list tables, describe a table, run a query
- A SQL safety guard: only single SELECT statements over the loaded tables, with no file access (16 tests)
- A live timeline: reasoning summaries, a step card for each query with its purpose, SQL and results, and the final answer with run totals
- Clear recovery when a run is lost, for example when the server restarts mid-run

**Coming next**
- Plan before acting: the agent proposes a plan you can edit and approve
- Charts in step cards
- A saved event log, so past runs can be replayed
- Approval gates before any action that changes data, and steering mid-run

## Run it locally

Requirements: Node.js 22 or later. The app runs on Node 20, but on Windows the VS Code debugger can't attach on Node 20.20.x, so breakpoints never bind.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Add your Claude API key. Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`. Set a monthly spend limit in the Claude Console first. `MODEL` picks the Claude model: `claude-haiku-5-5` (cheapest, for development, and the default when unset), `claude-sonnet-5-5`, or `claude-opus-5-5` (best quality, for demos).

3. Start the server and web app together:

   ```bash
   npm run dev
   ```

4. Open http://localhost:5173

The server loads every CSV in `server/data/sample/` at startup. To regenerate the synthetic sample data:

```bash
npm run sample-data
```

## Stack

| Layer | Choice |
|---|---|
| Frontend | React + TypeScript + Vite |
| Backend | Node.js + TypeScript + Fastify |
| Data | DuckDB (in-process SQL over CSV files) |
| Agent | Claude API (`claude-opus-5-5`) via `@anthropic-ai/sdk` |

## Project layout

```
server/
  src/index.ts      HTTP routes
  src/db.ts         DuckDB: load CSVs, list and describe tables
  src/claude.ts     Claude API client
  src/agent/        agent loop, tools, SQL safety guard, event types
  scripts/          sample data generator
  data/sample/      synthetic demo CSVs
web/
  src/App.tsx       page layout and shared state
  src/components/   UI components
  src/api.ts        typed calls to the server
docs/               learning notes
DEVLOG.md           daily build log
```

## Sample data

`server/data/sample/` contains **synthetic** data (made up by a script, not real sales), with built-in patterns for the agent to find: regional differences, seasonality, a growth trend, and partner discounts.
