# Project title

> One line: what this project asks.

This repository is a research template. Its research record is kept with [Khawarzm](khawarzm/README.md): what was proposed, decided, built and found, in six tables in `khawarzm/`. The work itself happens in the folders around it.

## Main idea

<!-- The research question, the seed papers it builds on, and the extension or tension it addresses. -->

## How it is conducted

<!-- From a code perspective: the main scripts in R/, the order they run in, what they read from data/ and write to output/. -->

## How to reproduce

<!-- Software needed, the commands to run, and the expected outputs. -->

## Directory map

```
.
├── README.md            this file: the project, from a code perspective
├── AGENTS.md            instructions for any AI agent
├── CLAUDE.md            points Claude-based agents to AGENTS.md
├── LICENSE
│
├── khawarzm/            the research record (self-contained)
│   ├── README.md        what it is and why
│   ├── PROTOCOL.md      the rules, on one page
│   ├── SKILL.md         how an assistant applies them in chat
│   ├── sources.md       papers
│   ├── claims.md        what we take from them
│   ├── signs.md         questions, hypotheses, predictions, measures, decisions
│   ├── links.md         how signs and claims relate
│   ├── tasks.md         the build, as a tree of tasks
│   └── results.md       what the build showed
│
├── seeds/               the papers, as PDFs
├── data/                raw data; read-only
├── R/                   scripts, organised as needed
├── output/              script outputs used for investigation
│
└── writing/
    ├── author/          the author's write-up
    ├── agents/          agents' MVP reports
    └── submission/      what gets submitted
```

## How the record and the work connect

```
 khawarzm/ (the record)                        upstream (the work)
 ─────────────────────                         ───────────────────
 sources.file   ─────────────────────────────▶ seeds/
 tasks.files    ─────────────────────────────▶ R/
 results.output ─────────────────────────────▶ output/
 results        ◀───────────────────────────── runs of the code in R/
```

## Who writes where

| Folder | Author | Assistants and agents |
|---|---|---|
| `khawarzm/` | everything | add rows, update tasks and results; never lock or edit locked rows |
| `R/`, `output/`, `writing/agents/` | write | write |
| `writing/author/`, `writing/submission/` | write | read |
| `seeds/`, `data/` | add | read |
