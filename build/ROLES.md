# Roles

Division of labour between agents. Written by build agents (PR-8), approved by the author.

## General instructions

- Work from `research/PLAN.md` only. Implement locked signs only (I-9).
- Never write in `research/`, `writing/author/`, `writing/submission/`, `seeds/` or `data/` (I-12).
- Every task cites the signs it implements and passes its gate first.
- Suggestions for the research go to `build/RESULTS.md` as proposals.

## Roles

| role | does | checks against | writes |
|---|---|---|---|
| write | writes the code for a task | the task and its signs | `R/` |
| review | reviews code for correctness and clarity | the task, the code style | review notes in `build/` |
| test-code | tests that the code does what it says | unit tests, the gates | tests in `R/`, `build/RUNS.md` |
| test-concept | tests faithfulness of the code to the locked signs | `research/PLAN.md` | notes in `build/` |
| test-results | tests that results are robust | noise, seeds, the gates | `build/RESULTS.md` |
| interpret | says what results mean for the predictions | `retract_if` of each prediction | `build/RESULTS.md` |
| report | writes the MVP report | results and plan | `writing/agents/` |

## Specific instructions

<!-- Per role or per task, as needed. -->
