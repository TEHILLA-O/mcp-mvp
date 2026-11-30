# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **Answering a question the data does not cover.** There are no unemployment, trade, capital importation or population series, and state inflation only exists where NBS Table 5 prints it. Impact: a chat answer that sounds right but has no source. Mitigation: without `DEEPSEEK_API_KEY` the chat falls back to a deterministic matcher over the stored tables.
- **Mixing annual and quarterly GDP.** They are separate series. Impact: a chart that compares the wrong periods.
- **A stale snapshot.** Runtime reads go through `gazette_snapshot` rather than the relational tables. Impact: a new NBS release is not shown until the ingest runs again.
- **Lint failing on install.** `npm run lint` breaks with the installed TypeScript 7 because typescript-eslint does not support it yet.

## What went wrong

1. **`npm run mcp:smoke` failed.** The script used a top level await that tsx could not run. Fixed on 1 November 2026 by wrapping it (`f97cb22`).

## Results

- 1 November 2026: 24 vitest passed, `tsc` clean, build and start worked, the health check and MCP `tools/list` and `tools/call` answered, and the ingest reproduced 2,463 observations.
- There is no CI workflow yet.
