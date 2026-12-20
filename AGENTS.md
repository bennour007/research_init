# Instructions for AI agents

This project keeps its research record in [`khawarzm/`](khawarzm/). The rules are on one page: [`khawarzm/PROTOCOL.md`](khawarzm/PROTOCOL.md).

## Before you work

1. Read `khawarzm/PROTOCOL.md`.
2. Read the tables in `khawarzm/`. They are the source of truth, not your memory or a summary of earlier sessions.

## If you are discussing ideas with the author (assistant)

Follow [`khawarzm/SKILL.md`](khawarzm/SKILL.md): propose changes as a delta, and write only when the author says `log` or gives a command.

## If you are doing the build (agent)

- Work only on **ready** tasks in `khawarzm/tasks.md`: status `todo`, and every task in `after` is `done`.
- Tasks implement **locked** signs only. An open idea, however good, is not part of the build.
- The work happens upstream: code in `R/`, outputs in `output/`, MVP reports in `writing/agents/`.
- When a task's `check` passes, set it to `done`. Add each result to `khawarzm/results.md`, with the code version and the prediction or hypothesis it tests.
- You may add `open` signs if you think something should change. Never lock, drop, replace or reopen a sign, never edit a locked row, and never fill `signed`.
- Never write in `writing/author/`, `writing/submission/`, `seeds/` or `data/`.

## End every session with a delta

```
Delta
- new: <ID> · <status> · <title> · by <you>
- changed: <ID> <old> → <new>
```
