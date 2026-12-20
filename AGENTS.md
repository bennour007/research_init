# Instructions for AI agents

This project follows the Khawarzm protocol. The rules are in [`khawarzm/PROTOCOL.md`](khawarzm/PROTOCOL.md); IDs such as I-9 or PR-8 refer to it.

## 1. Know your role

| You are | When | You may write |
|---|---|---|
| **assistant** | you discuss ideas with the author | open rows and `propose` / `cross-check` / `note` acts in `research/`; a draft `PLAN.md` |
| **build agent** | you implement, test, run or report | `build/`, `R/`, `output/`, `writing/agents/` |

Only the **author** locks, retracts, replaces, parks, drops or reopens (I-7). If you are not sure which role you have, ask.

## 2. Read before you work (PR-1)

1. `khawarzm/PROTOCOL.md` §2 (principles), §6 (invariants) and §8 (procedures).
2. The state: `research/LEDGER.md` (what is open and locked) and `build/TASKS.md` (what is blocked or stale).
3. **Build agents** also read `research/PLAN.md` and `build/`.

The files are the source of truth. Never rebuild a decision from memory or from a conversation summary (PR-12). If a status is unclear, ask the author.

## 3. Rules that matter most

- Implement **locked signs only** (I-8, I-9). An open idea, however good, is not part of the plan.
- **Never write** in `research/`, `writing/author/`, `writing/submission/`, `seeds/` or `data/` as a build agent (I-12).
- Every task cites the signs it implements, and passes its gate first.
- Code prints its metrics as `METRIC name=value` lines. Never type a metric by hand (I-14).
- Every result tests a prediction or hypothesis (I-11). MVP reports go in `writing/agents/`.
- To suggest a change to the research, add a **proposal** to `build/RESULTS.md` (§4.12). Never edit the ledger.

## 4. Handing off from research to build (PR-8)

From `research/PLAN.md`, write:

1. `build/ARCHITECTURE.md`: the design and the modules.
2. `build/ROLES.md`: who writes, reviews, tests code, tests concepts and faithfulness to the plan, tests results, interprets and reports.
3. `build/MODULES.md`, `build/GATES.md` and `build/TASKS.md`.

Then stop: the author approves the architecture and the gates before any code is written.

## 5. Close every session (PR-13)

End with a delta:

```
Ledger delta
- new: <ID> · <status> · <title> · by <you>
- changed: <ID> <old> → <new> · <evidence> · <date>
- proposal: <X-ID> · pending · about <ID>
```
