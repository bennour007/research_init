# Khawarzm protocol

The rules of the system, in one page. For the ideas behind them, see [`README.md`](README.md).

## 1. What the system is

Khawarzm is a self-contained record of a research project. It lives in one folder: three documents and six tables.

```
khawarzm/
├── README.md      what it is and why
├── PROTOCOL.md    these rules
├── SKILL.md       how an assistant applies them in chat
│
├── sources.md     papers
├── claims.md      what we take from them
├── signs.md       questions, hypotheses, predictions, measures, decisions
├── links.md       how signs and claims relate
├── tasks.md       the build, as a tree of tasks
└── results.md     what the build showed
```

The work itself happens **upstream**, outside this folder: code, data, outputs, writing. The record points to that work by path, and never contains it.

## 2. The loop

```
   sources ─▶ claims ─▶ signs ──lock──▶ tasks ──executed upstream──▶ results
                          ▲                                             │
                          └──────── reopen · replace · keep ◀───────────┘
```

1. **Research:** papers become sources, and what we take from them becomes claims. Questions, hypotheses, predictions, measures and decisions become signs, linked to the claims they rest on.
2. **Lock:** the author locks the signs that are settled.
3. **Build:** tasks implement locked signs. They are carried out upstream, in code.
4. **Results:** each result tests a prediction or hypothesis, and goes back to the author, who keeps, reopens or replaces the signs it bears on.

## 3. The tables

Each table is a markdown pipe table. Every row has an ID that is never reused. An empty cell is written `—`. Long explanations go in a separate note, never in a cell.

### sources.md: papers

| Column | Meaning |
|---|---|
| `id` | `S-1`, `S-2`, … |
| `ref` | author, year, short title, DOI |
| `file` | where the PDF is, or `—` |

### claims.md: what we take from papers

| Column | Meaning |
|---|---|
| `id` | `C-1`, `C-2`, … |
| `source` | a source ID |
| `claim` | the statement, one line, in our words |
| `quote` | the source's own words, at most 25, or `—` |
| `page` | page, section or figure |
| `read` | how it was read: full · abstract · summary · memory |
| `role` | what it does here: base · lens · contrast |

One paper can carry several claims, each read differently and playing a different role.

### signs.md: the inquiry

| Column | Meaning |
|---|---|
| `id` | prefix by kind (`Q-1`, `H-2`, `P-1`, `M-3`, `D-7`) |
| `kind` | question · hypothesis · prediction · measure · decision |
| `object` | what part of the model, method or world it is about |
| `title` | the sign, short |
| `value` | the terms: a rule, a number, a definition |
| `consequence` | what it changes, and how we would see it |
| `retract_if` | what would reopen it |
| `status` | open · locked · dropped · replaced |
| `by` | who proposed it: author, or the assistant's or agent's name |
| `signed` | for the author's decisions: the date and the author's own words |

For a prediction, `consequence` is what we expect to observe, and `retract_if` is the observation that would refute it.

### links.md: relations

| Column | Meaning |
|---|---|
| `from` | an ID |
| `rel` | about · questions · extends · frames · needs · predicts · measured_by · tests · replaces |
| `to` | an ID |

`about` ties a sign to the claims it rests on. `replaces` ties a new sign to the one it supersedes.

### tasks.md: the build

| Column | Meaning |
|---|---|
| `id` | `T-1`, `T-2`, … |
| `stage` | core · extension · experiment |
| `implements` | the locked sign IDs it builds on |
| `after` | the task IDs it depends on, or `—` |
| `files` | where the work lives upstream |
| `check` | what must pass for it to count as done |
| `status` | todo · doing · done · blocked · stale |

- **Stages** order the work: first the core (the base model or replication), then the extensions on top of it, then the experiments that answer the questions. A task may only depend on tasks in its own or an earlier stage.
- **A task is ready** when it is `todo` and every task in `after` is `done`.
- **A gate** is a task whose `check` the next tasks depend on, for example "the core reproduces the source paper".

### results.md: what came back

| Column | Meaning |
|---|---|
| `id` | `R-1`, `R-2`, … |
| `task` | the task that produced it |
| `version` | the version of the code it ran on |
| `tests` | a prediction or hypothesis ID |
| `verdict` | supports · refutes · inconclusive |
| `effect` | the size of what was found |
| `noise` | the variation it should be compared with |
| `output` | where the output is upstream |

## 4. The six rules

| # | Rule |
|---|---|
| 1 | Only the author locks, drops, replaces or reopens a sign, and records the date and their own words in `signed`. Anyone else may add `open` signs. |
| 2 | A sign can be locked only when `object`, `consequence` and `retract_if` are filled, and `value` too for decisions and measures. |
| 3 | A locked sign rests, through `about` links, on at least one `base` claim and one `lens` or `contrast` claim, and not on claims read only from `memory`. |
| 4 | A locked row is never edited. A change is a new row, linked to the old one by `replaces`, and the old row's status becomes `replaced`. |
| 5 | Tasks implement locked signs only. If a sign a task implements is replaced or reopened, the task becomes `stale`. |
| 6 | Every result names the version of the code it ran on, and the prediction or hypothesis it tests. |

## 5. Who does what

| Actor | May | May not |
|---|---|---|
| **author** | everything | — |
| **assistant** (a model in a research conversation) | add sources, claims, links and `open` signs; draft tasks | lock, drop, replace or reopen; edit a locked row; fill `signed` |
| **agent** (a model doing the build) | carry out ready tasks upstream; update task status; add results; add `open` signs | the same as an assistant |

## 6. Reporting changes

Anyone who changes the tables ends their turn with a **delta**: every row added or changed, by ID.

```
Delta
- new: D-12 · open · noise size μ · by assistant
- changed: D-7 open → locked · signed 2026-12-20 "go with 0.1"
- new: T-4 · core · implements D-7 · after T-2
- new: R-2 · tests P-2 · supports
```
