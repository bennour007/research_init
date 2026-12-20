# Khawarzm

```
                 .==---==--:
                -%%%#**##****+-..
              .-%%##%%#*+=---==---:::.:...
             :=++++====---:....:::::..:::---.
           .=+**++==-:::::-:..     ....   ..:..
         :=++****+==--:.........           ...:::.
       .+**#***++=------:......               ..:---:
      -%%%%%%%%#**+++=---==-.  .               ...::=-.
     =###@########%%#%#*+=++*+:....  .  ....   .. ..:==
   :*@%#*@###*=++===---====+*#*=:.......  ....   ....:=:
  -+#%#%=+@#*=--........::-=++*##*-:::....      ...::.::
  =*#@#%*-%*--::....::::----====+#%#**=-:::.... ...:=-:-.
  -##@###-#===-::.........::-+*###**+++**+=--..:...:-+=-.
  -##@=**:+*+----:..  ...-+####*+=::.:-=+*##+=:.::.:-+**.
  -*#%==*--*+=+-:::..:-+*##*+--:::-::::::-+#%#*-.-=-==*=
  -***-=*--++*===:--=*%%#*+=+====--:::::::-==##*-.++-==
  =*=+=-+=:+#+*++++*#%**+=====--:::::::..:::-=###-:*++=
 .+*+-=+=+=-#*++*++%%**+======-:....:::. .:-=-=##*:=##-
  :+#+:=+*+-+*+*+#=#%####*++*#%%#+*--::-##%@#==+%#*-*=
   -#%#=+**#*=++**:%%%@%#######%@%%#+===@%##*+**###=:
    +#%%%#**#%#%+-*@%%%@%#**##*=%%*#=--*#**%#+***#*=
     :=*#%%##%%*+*=%%#++====++==+====- -#-=*+=-:++-.
        -#%%@@##+=:*@#+=:.::---:::--++. =+::::.:=.
         *@%@@%+*-:=@#**=----::--=*+++:.:=::::-+-
        .*%%%@#-=-::+%%%#*+=-::=*+=++*:..:-:-++*.
        .*%%%%*-=---:*##*+=--=*=+*=*++--=-+=.-*.
         *%%%%*--==:-#**+===+*+==*#%@###+::-::*:
         =%##%#=-*+::#%*++==++=++*##%@%*+**=:.*+
         =#**%%+-*+.:+*%#*++#+#@%#***+**++%**+*=
         -*+#%#=-*+.=#=+#++##*@%##*+=-=++*##+%#-
         -*+%%#=+#-.+%#+=++#*#%*##*+=**-===@##*=.
        .=**%%*+##:-%%#++*%@@%*+*++#@@%+==*%%#==
       :=*#####*#+.*%%#+%*#%%#*+==*%@@%%#*%@++#:
     .**+#%%*#**#-.###**%***#+##*#@%@@%*%@%#+=%*:
    -##+*%%**%**+:.#%#%%##*#@%%%#%##%#*+*@**##=+*:
   =##=+#%+=*#=#=..#@@@%%##%#**=+--*++===*--**#++:
   -+=-+%*=*#=+#-.:#%@@@@##%#**+*=-==+==:==-##*#+.
    =-=%*==#+=%*-.:%@%@@@@%@@@@#%@#++=*++=*#%%#+
    .=*=-=*+-*%=:.:%@@%%@@%%@@@@%@%@%%%%%#%@@%%*=:.
     -+=+**=-*%=:.-@@@@%%@%@%%@@@@@@@@@@@@%%%##%@%%#+=:.
      -*#%*-+%%=:.+@@@@@@@@@@%%@@@@@@@@@@%%####%%%%%#*=-.
       :=*+-+#*-..+%@%%@@%%%%%%%###%%##*+==-:-=====-..
                    .. ....        ...
```

*Named after Muhammad ibn Musa al-Khwarizmi (c. 780–850), whose name gave us the word "algorithm". Portrait: the engraving from the 1983 USSR stamp, redrawn in ASCII.*

Khawarzm is a protocol for doing research with people and machines together. It keeps one shared record of what has been proposed, what has been decided, what was built from it, and what the results said. It's made of plain markdown tables, so any person, chat model or coding agent can read and write it, and nothing is lost when a conversation ends or its context is compacted.

- **This file** explains the ideas behind it.
- **[`PROTOCOL.md`](PROTOCOL.md)** holds the rules, numbered so you can look any of them up.
- **[`schema.yaml`](schema.yaml)** holds the same rules for machines.

---

## Why it exists

Research with AI assistants and agents fails in two familiar ways:

1. **A proposal gets mistaken for a decision.** An assistant suggests a measure, the suggestion appears in a summary, and three steps later an agent is implementing something nobody agreed to.
2. **Context is lost.** Long conversations are compressed, agents start fresh, and what was settled has to be rebuilt from memory, which brings back problem 1.

Khawarzm fixes both by keeping the record outside any conversation, and by making the difference between "proposed" and "decided" explicit, checkable and signed.

---

## The framing: Peirce, with Shannon and Turing

The protocol is built on Charles S. Peirce's theory of signs and of inquiry. Shannon and Turing explain why it has to be written down.

### Inquiry has a fixed shape

For Peirce, inquiry starts from a real **doubt** and moves through three kinds of reasoning:

- **Abduction:** guess an explanation (a hypothesis).
- **Deduction:** work out what would follow if the guess were right (a prediction).
- **Induction:** test it against facts (a run and its result).

It ends in a belief that guides action, but only provisionally. Any belief can be reopened by new facts. Peirce called this **fallibilism**.

In Khawarzm, the kinds of entry follow this cycle:

```
   question ──▶ hypothesis ──▶ prediction ──▶ measure ──▶ run ──▶ result
    (doubt)     (abduction)    (deduction)                (induction)
                                    │
                               decisions fix the rules along the way
```

### Every entry is a sign

A Peircean sign has three parts: the sign itself, the **object** it stands for, and the **interpretant**, the effect it produces in whoever reads it. Peirce's pragmatic maxim says a concept means no more than the practical difference it makes.

So every row in the ledger has a `title` (the sign), an `object` (what part of the model or world it is about), and a `consequence` (what would change, and how we would see it). **A row without a consequence cannot be locked.** It does not mean anything yet.

### A lock is an assertion, and an assertion is a contract

Peirce treated asserting a proposition as taking responsibility for its truth. In Khawarzm, only the **author** asserts. A lock has:

| Contract | In the ledger |
|---|---|
| terms | `value` |
| obligation | `consequence` |
| signature | an `assert` act in the log, with the author's own words |
| breach clause | `retract_if`: what result would reopen it |

Assistants and agents can propose and cross-check. They can never lock.

### The categories order the statuses

Peirce's three categories give the life of an entry its logic:

- **Firstness**, possibility: open ideas.
- **Secondness**, brute fact: a source's text, a run's result.
- **Thirdness**, law and habit: locked decisions that govern what follows.

Nothing should jump from possible to rule without passing through a fact.

### The record is the commens

Peirce called the shared mind that speaker and interpreter must form, for communication to work, the **commens**. Here that is the `research/` folder: **only what is recorded there counts as said** between the people and machines on a project.

### Two levels of interpretation, two graphs

Peirce distinguished what a sign says (its immediate interpretant), what it actually does in someone who reads it (its dynamic interpretant), and where inquiry would finally settle (its final interpretant). Khawarzm keeps these apart:

- **`research/`** holds what signs say: the inquiry graph, the *why*.
- **`build/`** holds what agents do with them: the implementation graph, the *how*.
- **Results** and the ledger over time are where inquiry settles.

### Shannon and Turing: why it is written down

Shannon showed that a message survives a noisy channel only if it is encoded with enough structure to be recovered. A long conversation is a noisy channel: compaction is the noise. Fixed tables with fixed fields are the encoding that lets the record be recovered exactly.

Turing's machine reads and writes symbols on a tape according to rules. The log is that tape: an append-only sequence of acts, each chained to the one before it by a hash, which any machine following the protocol can read, extend and check.

---

## How it works

### The tables

Each kind of entry is a table in its own markdown file. The graph is what you get by joining them on their IDs.

```
 SOURCES ─┬─▶ CLAIMS ─────about────▶ LEDGER ◀──── LINKS (typed edges between any IDs)
 (papers) │  (each claim:           (Q, H, P,          
          │   quote, page,           M, D)       LOG (every act, append-only,
 seeds/*.pdf  how it was read)         │              hash-chained, signed)
                                       │ locked signs only
                                       ▼
                                    PLAN.md  ─────────────────▶ the handoff
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
       MODULES ◀── object ── TASKS ── gate ──▶ GATES         RESULTS ──tests──▶ P / H
       (R/ files)            │                                ▲  (and PROPOSALS back
                             ▼                                │   to the author)
                           RUNS ── output/ , METRIC lines ────┘
```

### Research: from seeds to a plan

1. **Seeds.** Put the papers in `seeds/`. Add one SOURCES row per paper, and one CLAIMS row per claim you take from it, with how it was read (full text, abstract, summary, memory) and its role (base, lens, contrast).
2. **Inquiry.** Questions, hypotheses, predictions, measures and decisions go in the LEDGER as `open`, linked to the claims they rest on. Anyone may propose; every proposal is logged.
3. **Locking.** The author locks a row once it names its object, its consequence and its breach clause, and rests on at least one base claim and one framing claim.
4. **The plan.** `PLAN.md` is compiled from locked rows only. It is the only research file build agents work from.

### Build: from the plan to results

1. **Architecture.** Agents read the plan and write `build/ARCHITECTURE.md`, `ROLES.md`, `MODULES.md`, `GATES.md` and `TASKS.md`. The author approves the architecture and the gates.
2. **Work.** Each task implements locked signs, passes its gate, and records its runs. Code prints its metrics as `METRIC name=value` lines.
3. **Results.** Each result tests a prediction or hypothesis. Agents write MVP reports in `writing/agents/`. Their suggestions go back as proposals, never straight into the ledger.

### Where they meet

- **Down:** `PLAN.md` (locked signs only) and the `object` key, which names the same thing in LEDGER, MODULES and TASKS.
- **Up:** RESULTS (which prediction a run tests, and the verdict) and PROPOSALS.
- **Staleness:** if a locked sign is replaced, every task built on it is marked stale until the plan is compiled again.

---

## A worked example

1. A paper claims that its mechanism implies path dependence (`C-03`, role `base`, read `full`). A second paper defines path dependence as contingency, self-reinforcement and lock-in (`C-07`, role `lens`).
2. The assistant proposes a question, `Q-01`: "Is path dependence actually present in the base model?", linked `about` both claims, with a `propose` act in the log.
3. The author proposes a hypothesis, `H-02`, and the assistant derives a prediction, `P-02`: "If H-02 holds, replays of the same world end with different leaders." It needs a measure, `M-01`, so `P-02` stays open until `M-01` is defined.
4. The author agrees the measure and locks `M-01` and `P-02`. The log records the author's words, and `P-02` carries its null in `retract_if`.
5. `PLAN.md` is compiled. An agent writes task `T-04` implementing `M-01`, behind gate `G-01` ("the base model reproduces the paper's figures"). Once the gate passes, runs are recorded, and `R-02` tests `P-02` with verdict `supports`.
6. Later, the author replaces `M-01` with `M-02`. `T-04` becomes stale automatically, and nobody builds on the old definition by accident.

---

## Using it

- **People:** read the tables top to bottom. Locked rows show who signed them and in what words. Long explanations live in `research/notes/<ID>.md`.
- **Assistants** in research conversations: follow PR-1 (read the state) at the start, propose and cross-check during, and end every substantive reply with a ledger delta (PR-13).
- **Build agents:** start from [`AGENTS.md`](../AGENTS.md) at the project root.
- **Skills:** agents that load skills can use [`SKILL.md`](SKILL.md). Copy it to the agent's skills folder.

---

## Related work

Khawarzm borrows ideas from:

- [Research Ledger Lite](https://t46.github.io/blogs/research_ledger_lite.html): a hash-chained, platform-independent ledger.
- [Crux](https://discuss.huggingface.co/t/crux-an-open-source-toolbox-for-agentic-computational-research/190714): hypotheses with tests fixed before the run.
- [Research Tree](https://pkg.go.dev/github.com/frudas24/research-tree): research as a graph with supersession edges.
- [scibraid](https://pypi.org/project/scibraid/): claims grounded in verified quotes.
- [Keep the Why](https://community.openai.com/t/keep-the-why-git-native-project-memory-for-coding-agents/1404573): rejected ideas kept visible in the repository.
- [Omnigraph](https://github.com/ModernRelay/omnigraph): a typed schema enforced on every write.

The readings of Peirce here (the pragmatic maxim, assertion as responsibility, the categories, the commens, the three interpretants) are summarised from secondary knowledge. Check them against the *Collected Papers* and the Peirce–Welby correspondence before citing them in published work.
