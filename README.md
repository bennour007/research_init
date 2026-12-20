# Project title

> One line: what this project asks.

This repository is a research template. It follows the [Khawarzm](khawarzm/README.md) protocol: ideas and decisions are tracked in `research/`, the implementation in `build/`, and only locked decisions reach the code.

## Main idea

<!-- The research question, the seed papers it builds on, and the extension or tension it addresses. -->

## How it is conducted

<!-- From a code perspective: the main scripts in R/, the order they run in, what they read from data/ and write to output/. -->

## How to reproduce

<!-- Software needed, the commands to run, and the expected outputs. -->

## Directory map

```
.
├── README.md                  this file: the project, from a code perspective
├── AGENTS.md                  entry point for any AI agent: what to read, what it may write
├── CLAUDE.md                  points Claude-based agents to AGENTS.md
├── LICENSE
│
├── khawarzm/                  the protocol, the same in every project
│   ├── README.md              the ideas behind it (Peirce, Shannon, Turing)
│   ├── PROTOCOL.md            the rules, numbered for lookup
│   ├── schema.yaml            the rules, machine-readable
│   └── SKILL.md               optional skill wrapper for agents that load skills
│
├── research/                  WHY: the inquiry graph (author and assistants)
│   ├── SOURCES.md             one row per paper
│   ├── CLAIMS.md              one row per claim taken from a paper
│   ├── LEDGER.md              questions, hypotheses, predictions, measures, decisions
│   ├── LINKS.md               typed edges between any IDs
│   ├── LOG.md                 every act, append-only, hash-chained
│   ├── PLAN.md                the handoff to build: locked signs only
│   └── notes/                 long-form notes, one file per ID
│
├── build/                     HOW: the implementation graph (agents)
│   ├── ARCHITECTURE.md        modules and design
│   ├── ROLES.md               who writes, reviews, tests, interprets, reports
│   ├── MODULES.md             object ↔ code files
│   ├── GATES.md               decision, revision and test gates
│   ├── TASKS.md               units of work, each implementing locked signs
│   ├── RUNS.md                every execution: commit, config, seeds, metrics
│   └── RESULTS.md             results, and agents' proposals back to research
│
├── seeds/                     the papers, as PDFs
├── data/                      raw data; read-only
├── R/                         scripts, organised as needed
├── output/                    script outputs used for investigation
│
└── writing/
    ├── author/                the author's write-up
    ├── agents/                agents' MVP reports on the research and the build
    └── submission/            what gets submitted
```

## Who writes where

| Folder | Author | Assistants | Build agents |
|---|---|---|---|
| `research/` | write; only the author locks | write open rows and acts | read |
| `build/`, `R/`, `output/`, `writing/agents/` | write | read | write |
| `writing/author/`, `writing/submission/` | write | read | read |
| `seeds/`, `data/` | add | read | read |
| `khawarzm/` | write | read | read |

Rules and definitions: [`khawarzm/PROTOCOL.md`](khawarzm/PROTOCOL.md).
