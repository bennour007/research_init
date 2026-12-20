# Khawarzm protocol

Version 0.1 · status: proposed, to be locked by the author

Every rule here has a stable ID. Cite the ID when you apply a rule, for example "blocked by I-9".

| Prefix | Kind of rule |
|---|---|
| P | principle |
| V | vocabulary |
| I | invariant (checkable) |
| PR | procedure |

The machine-readable version is [`schema.yaml`](schema.yaml). If the two disagree, this file wins and the mismatch is a bug. For the ideas behind the rules, see [`README.md`](README.md).

---

## §0 How to use this protocol

- **New to it:** read §1 to §9 once.
- **Already working:** jump to the ID you need. Classes and their columns are in §3–§4, word lists in §5, checkable rules in §6, step-by-step procedures in §8.
- **Changing the protocol:** a change is a decision like any other. Record it as a sign with `object: protocol` in `research/LEDGER.md` (PR-2, PR-4).

---

## §1 Purpose and scope

Khawarzm is a shared record of a research project's **signs**. It records:

- what was said and by whom;
- what each sign is about;
- what difference it makes;
- on what terms it would be withdrawn.

It tracks how ideas move from possibility, through fact, to working rule, and how locked ideas become code and results.

**It does:**

- keep proposals apart from decisions;
- keep the record across sessions, agents and context compaction;
- give build agents only what has been decided;
- send results back to the signs they test.

**It does not:**

- decide anything (the author does);
- replace notes, papers or code;
- run analyses.

---

## §2 Principles

| ID | Principle | In practice |
|---|---|---|
| P1 | **Commens** | Only what is recorded in `research/` counts as said. Conversation that is not recorded is talk. |
| P2 | **Complete signs** | Every sign names what it is about (`object`) and what difference it makes (`consequence`). |
| P3 | **Assertion is a contract** | Only the author locks. A lock has terms (`value`), an obligation (`consequence`), a signature (an `assert` act with the author's words), and a breach clause (`retract_if`). |
| P4 | **Fallibilism** | Locked rows are never edited; they are replaced. The history only grows. |
| P5 | **Categories in order** | Nothing moves from possibility (`open`) to rule (`locked`) without a fact in between: a source's text, a result, or the author's recorded judgement. |
| P6 | **Levels of interpretation** | `research/` records what signs say; `build/` records what agents do with them. The two meet only through `PLAN.md`, the `object` key, and results. |

---

## §3 Classes

Each class is one table, in one file.

| Class | File | Peircean role | One row is |
|---|---|---|---|
| **Source** | `research/SOURCES.md` | dynamical object | a paper or document |
| **Claim** | `research/CLAIMS.md` | immediate object: the source as read | one statement taken from a source |
| **Sign** | `research/LEDGER.md` | sign under inquiry | a question, hypothesis, prediction, measure or decision |
| **Link** | `research/LINKS.md` | reference | a typed edge between two IDs |
| **Act** | `research/LOG.md` | speech act | one change of record, with who and on what evidence |
| **Plan** | `research/PLAN.md` | the handoff | locked signs compiled for build (a document, not a table) |
| **Module** | `build/MODULES.md` | — | where an `object` lives in code |
| **Gate** | `build/GATES.md` | — | a condition that work must pass |
| **Task** | `build/TASKS.md` | dynamic interpretant | a unit of work that implements locked signs |
| **Run** | `build/RUNS.md` | — | one execution of code |
| **Result** | `build/RESULTS.md` | Secondness: fact | what a run showed, and which sign it tests |
| **Proposal** | `build/RESULTS.md`, second table | — | a build agent's suggestion back to research |

**Sign kinds** follow the cycle of inquiry (V-1):

| Kind | Prefix | Mode | Meaning |
|---|---|---|---|
| question | Q | doubt | what is unsettled |
| hypothesis | H | abduction | a guess that would explain or extend |
| prediction | P | deduction | what we would observe if a hypothesis holds |
| measure | M | operational interpretant | how an observation is computed |
| decision | D | rule, once locked | a model, method or protocol choice |

---

## §4 Attributes

Dates are ISO (`YYYY-MM-DD`). IDs are a prefix plus a number, never reused (I-6). A cell left empty is written `—`.

### §4.1 Source: `research/SOURCES.md`

| Column | Definition |
|---|---|
| `id` | `S-nn` |
| `ref` | author, year, short title |
| `doi` | DOI or URL, or `—` |
| `file` | path in `seeds/`, or `—` |
| `added` | date |

### §4.2 Claim: `research/CLAIMS.md`

| Column | Definition |
|---|---|
| `id` | `C-nn` |
| `source` | a Source `id` |
| `claim` | the statement, one line, in our words |
| `quote` | the source's own words, at most 25, or `—` |
| `locator` | page, section or figure |
| `read` | how it was read (V-3) |
| `role` | what it does for this project (V-4) |
| `by` | who recorded it (V-7) |
| `date` | date |

One source can carry several claims, each read differently and playing a different role.

### §4.3 Sign: `research/LEDGER.md`

| Column | Definition | Required to lock |
|---|---|---|
| `id` | prefix (V-1) + number | ✓ |
| `kind` | V-1 | ✓ |
| `object` | what part of the model, method or world it is about; the join key to `build/` | ✓ |
| `title` | the sign, short | ✓ |
| `value` | the terms: the rule, number or definition | ✓ for D and M |
| `consequence` | the interpretant: what it changes and how we would see it | ✓ |
| `retract_if` | the breach clause: what would reopen it | ✓ |
| `status` | V-2 | |
| `by` | who proposed it (V-7) | |
| `date` | date proposed | |

For a **prediction**, `consequence` is the expected observation and `retract_if` is the null: the observation that would refute it. Long text belongs in `research/notes/<id>.md`, not in the table.

### §4.4 Link: `research/LINKS.md`

| Column | Definition |
|---|---|
| `from` | an ID |
| `rel` | V-5 |
| `to` | an ID |
| `note` | optional, one line |

### §4.5 Act: `research/LOG.md`

Append only: rows are added at the bottom and never edited or removed.

| Column | Definition |
|---|---|
| `seq` | 1, 2, 3, … |
| `date` | date |
| `id` | the row acted on |
| `act` | V-6 |
| `by` | V-7 |
| `evidence` | the author's words, a claim ID, or a result ID |
| `where` | the session, tool or agent in which the act happened |
| `hash` | the chain value (§10) |

### §4.6 Plan: `research/PLAN.md`

A document with fixed sections:

- plan ID and date;
- the locked signs it includes;
- method;
- predictions and their measures;
- gates;
- what is out of scope.

It contains locked signs only (I-8).

### §4.7 Module: `build/MODULES.md`

| Column | Definition |
|---|---|
| `id` | `MOD-nn` |
| `object` | the same key as in LEDGER |
| `files` | paths in `R/` |
| `purpose` | one line |
| `status` | planned · built · tested |

### §4.8 Gate: `build/GATES.md`

| Column | Definition |
|---|---|
| `id` | `G-nn` |
| `kind` | V-11 |
| `condition` | what must hold |
| `check` | the command, script or reviewer that decides it |
| `applies_to` | task or module IDs |
| `status` | open · passed · failed |
| `date` | date of the last decision |

### §4.9 Task: `build/TASKS.md`

| Column | Definition |
|---|---|
| `id` | `T-nn` |
| `object` | the key |
| `implements` | sign IDs, all locked (I-9) |
| `module` | a `MOD` ID |
| `role` | V-8 |
| `agent` | who is doing it |
| `gate` | a `G` ID that must pass first, or `—` |
| `status` | V-9 |
| `date` | date |

### §4.10 Run: `build/RUNS.md`

| Column | Definition |
|---|---|
| `id` | `RUN-nnnn` |
| `task` | a `T` ID |
| `commit` | git commit of the code that ran |
| `config` | parameter file or settings |
| `seed` | random seeds |
| `output` | path in `output/` |
| `metrics` | the `METRIC name=value` lines the code printed (I-14) |
| `date` | date |

### §4.11 Result: `build/RESULTS.md`

| Column | Definition |
|---|---|
| `id` | `R-nn` |
| `run` | `RUN` IDs |
| `tests` | a P or H ID (I-11) |
| `verdict` | V-10 |
| `effect` | the size of what was found |
| `noise` | the variation it should be compared with |
| `report` | path in `writing/agents/` |
| `note` | one line |

### §4.12 Proposal: `build/RESULTS.md`, second table

| Column | Definition |
|---|---|
| `id` | `X-nn` |
| `by` | V-7 |
| `about` | the ID it concerns |
| `proposal` | one line |
| `reason` | one line |
| `date` | date |
| `status` | pending · accepted → the new LEDGER ID · declined |

---

## §5 Vocabularies

| ID | Field | Allowed values |
|---|---|---|
| V-1 | sign `kind` | question · hypothesis · prediction · measure · decision |
| V-2 | sign `status` | open · locked · parked · dropped · replaced |
| V-3 | claim `read` | full · abstract · summary · memory |
| V-4 | claim `role` | base (what the project builds on) · lens (a framing it adopts) · contrast (a view it tests against) |
| V-5 | link `rel` | about (sign → claim) · questions · extends · frames · needs · predicts · measured_by · tests · supports · refutes · replaces |
| V-6 | act | propose · cross-check · assert · retract · replace · park · drop · reopen · note |
| V-7 | `by` | author · assistant:name (a model in a research conversation) · agent:name (a build agent) · source |
| V-8 | task `role` | write · review · test-code · test-concept · test-results · interpret · report |
| V-9 | task `status` | open · blocked · stale · done |
| V-10 | result `verdict` | supports · refutes · inconclusive |
| V-11 | gate `kind` | decision (approve before work) · revision (approve a change) · test (pass a check) |

---

## §6 Invariants

| ID | Rule |
|---|---|
| I-1 | A `locked` sign has an `assert` act in LOG by `author`, with the author's own words in `evidence`. |
| I-2 | A `locked` sign has `object`, `title`, `consequence` and `retract_if` filled, and `value` for D and M. |
| I-3 | A `locked` sign is linked, directly or through other signs, to at least one claim with role `base`, and to one with role `lens` or `contrast`. |
| I-4 | A locked row is never edited. Its `status` changes only together with a LOG act (`replace`, `retract`). A change of content is a new row plus a `replaces` link. |
| I-5 | A claim read only from `memory` cannot be the evidence for a lock. |
| I-6 | IDs are never reused or renumbered. |
| I-7 | Only the author may `assert`, `retract`, `replace`, `park`, `drop` or `reopen`. Assistants and agents may `propose`, `cross-check` and `note`. |
| I-8 | `PLAN.md` contains locked signs only. |
| I-9 | A task implements locked signs only. If one of them is replaced or retracted, the task becomes `stale` until the plan is compiled again. |
| I-10 | A prediction is locked before any run that tests it. A result never edits a prediction. |
| I-11 | Every result tests a P or H. |
| I-12 | Build agents never write in `research/`, `writing/author/`, `writing/submission/`, `seeds/` or `data/`. |
| I-13 | Every LOG row carries the hash chain (§10). |
| I-14 | Metrics are printed by code as `METRIC name=value` lines, never typed by hand. |

---

## §7 Lifecycles

**A sign:**

```
                 fact + assert (author)
   open ────────────────────────────────▶ locked
    │  ▲                                    │
    │  └──── reopen (author) ────────┐      ├── retract_if met ──▶ retract ──▶ open
    │                                │      │
    ├──▶ parked (kept, not pursued) ─┘      └── new row + replaces ──▶ replaced
    └──▶ dropped (closed, with reason)
```

**A task:**

```
   open ──gate passed──▶ work ──▶ done
    │
    ├──▶ blocked   (a sign it needs is not locked, or its gate failed)
    └──▶ stale     (a sign it implements was replaced or retracted; I-9)
```

---

## §8 Procedures

| ID | Procedure | Who | Steps |
|---|---|---|---|
| PR-1 | **Open a session** | anyone | Read the state: open and locked signs, pending proposals, blocked and stale tasks. Build agents read `AGENTS.md` first. Never start from memory or from a summary. |
| PR-2 | **Propose** | anyone | Add a LEDGER row with status `open` and your `by`. Add at least one `about` link to a claim. Append a `propose` act to LOG. |
| PR-3 | **Cross-check** | assistant, agent | Review a row. Append a `cross-check` act with your verdict in `evidence`. Status does not change. |
| PR-4 | **Lock** | author | Check I-2, I-3 and I-5. Set status `locked`. Append an `assert` act with the author's own words. |
| PR-5 | **Replace** | author | Add the new row. Link `new replaces old`. Set the old row's status to `replaced`. Append a `replace` act. Mark dependent tasks `stale`. |
| PR-6 | **Park, drop, reopen, retract** | author | Change the status. Append the act with its reason. |
| PR-7 | **Compile the plan** | assistant drafts, author approves | Write `PLAN.md` from locked signs only, listed by ID. Append a `note` act naming the plan version. |
| PR-8 | **Hand off** | build agent | Read `AGENTS.md`, `PLAN.md` and `build/`. Write `ARCHITECTURE.md`, `ROLES.md`, `MODULES.md`, `GATES.md` and `TASKS.md`. The author approves the architecture and the gates (a `decision` gate). |
| PR-9 | **Run** | build agent | Run code at a recorded commit. The code prints `METRIC` lines. Add a RUNS row. |
| PR-10 | **Report a result** | build agent | Add a RESULTS row that tests a P or H. Put the MVP report in `writing/agents/`. |
| PR-11 | **Feed back** | author | Review results and proposals. Record the outcome in LOG, for example `retract` if a `retract_if` was met. An accepted proposal becomes a new `open` LEDGER row, with `by` set to the agent that proposed it. |
| PR-12 | **Recover after context loss** | anyone | The files are the source of truth. Re-read the state (PR-1). Never rebuild a decision from memory or from a summary. If a status is unclear, ask the author. |
| PR-13 | **Close a session** | anyone | End with a ledger delta: every row added or changed, by ID. |

**Ledger delta format** (PR-13):

```
Ledger delta
- new: D-12 · open · <title> · by assistant:name
- changed: H-03 open → locked · "<author's words>" · 2026-12-20
- proposal: X-04 · pending · about T-07
```

---

## §9 Roles and permissions

| Actor | May | May not |
|---|---|---|
| **author** | everything | — |
| **assistant** (a model in a research conversation) | propose, cross-check and note; draft `PLAN.md` | assert, retract, replace, park, drop, reopen (I-7) |
| **build agent** | write in `build/`, `R/`, `output/`, `writing/agents/`; propose through `build/RESULTS.md` | write in `research/` or the author's folders (I-12) |
| **source** | be cited as evidence through its claims | — |

**By folder:**

| Folder | Author | Assistant | Build agent |
|---|---|---|---|
| `research/` | write; only the author locks | write open rows and acts (I-7) | read |
| `build/`, `R/`, `output/`, `writing/agents/` | write | read | write |
| `writing/author/`, `writing/submission/` | write | read | read |
| `seeds/`, `data/` | add | read | read |
| `khawarzm/` | write (PR-2, PR-4) | read | read |

---

## §10 Integrity

**Hash chain (I-13).** Each LOG row's `hash` is the first 8 hex characters of a SHA-256 over the previous row's hash and this row's fields:

```sh
printf '%s' "$PREV|$SEQ|$DATE|$ID|$ACT|$BY|$EVIDENCE|$WHERE" | sha256sum | cut -c1-8
```

- The first row uses `PREV=00000000`.
- An actor who cannot run this writes `pending`. The next actor with a shell fills pending hashes in order.
- Editing any earlier row breaks every hash after it, so a quiet rewrite shows.

**Quote checks.** A claim with `read: full` carries a `quote` and a `locator`. Anyone can check it against the PDF in `seeds/`.

**Staleness (I-9).** When a sign is replaced or retracted, every task that implements it is marked `stale`.

---

## §11 Glossary

| Peirce | Protocol |
|---|---|
| sign (representamen) | a LEDGER row's `title` and `value` |
| object (dynamical) | a source |
| object (immediate) | a claim: the source as read |
| object (of a sign) | the `object` column |
| immediate interpretant | what a row says |
| dynamic interpretant | what a build agent does with it: tasks, code |
| final interpretant | what inquiry settles on: results and the ledger over time |
| abduction · deduction · induction | hypothesis · prediction · run and result |
| assertion | an `assert` act: the author's lock |
| fallibilism | `retract_if`, replacement, an append-only LOG |
| Firstness · Secondness · Thirdness | open · fact (result, source text) · locked |
| commens | `research/`: what counts as said |
