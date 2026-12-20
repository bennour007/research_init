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

Khawarzm is a small, self-contained record for doing research with people and machines together. It keeps track of what was proposed, what was decided, what was built from it, and what the results said, in six plain markdown tables that any person or model can read and edit.

- **This file:** what it is and why.
- **[`PROTOCOL.md`](PROTOCOL.md):** the rules, on one page.
- **[`SKILL.md`](SKILL.md):** how an assistant applies them in chat.

## Why

Research with AI assistants and agents tends to fail in two ways:

1. **A proposal is mistaken for a decision.** Someone suggests a measure, it appears in a summary, and later an agent builds something nobody agreed to.
2. **Context is lost.** Conversations end or get compressed, agents start fresh, and what was settled has to be rebuilt from memory.

Khawarzm keeps the record outside any conversation, and makes the line between "proposed" and "decided" explicit and signed.

## The idea, from Peirce

The design follows Charles S. Peirce's account of inquiry and of signs.

- **Inquiry has a shape.** It starts from a doubt (a question), guesses an explanation (a hypothesis), works out what would follow (a prediction, with a measure), and tests it (a result). Any conclusion can be reopened by new facts. The five kinds of sign follow this cycle.
- **A sign must make a difference.** Peirce's pragmatic maxim says an idea means only what practical difference it makes. So every sign names what it is about (`object`) and what it changes (`consequence`), or it cannot be locked.
- **Asserting is taking responsibility.** Only the author locks, and signs in their own words. Each lock also states its breach clause (`retract_if`): what would reopen it.
- **The record is the shared ground.** Only what is in the tables counts as said between the people and machines on a project. Everything else is talk.

## How it works

```
   sources ─▶ claims ─▶ signs ──lock──▶ tasks ──executed upstream──▶ results
                          ▲                                             │
                          └──────── reopen · replace · keep ◀───────────┘
```

- **Research.** Papers become sources; what we take from them becomes claims, each marked with how it was read and the role it plays. Signs rest on claims through links.
- **Build.** Locked signs become tasks, arranged as a tree: core first, then extensions, then experiments. A task is ready when the tasks it depends on are done. The work itself happens upstream, in the project's code.
- **Results.** Each result tests a prediction or hypothesis. The author then keeps, reopens or replaces the signs it bears on, and the loop starts again.

The system never contains the work. It points to it by path, so it can sit inside any project layout.

## Using it

- **People** read the tables top to bottom; locked rows show the author's own words.
- **Assistants** in chat follow [`SKILL.md`](SKILL.md): read the state, propose changes as a delta, and write only when the author says so.
- **Agents** doing the build take ready tasks, carry them out upstream, and add results.

## Related work

Ideas borrowed from [Crux](https://discuss.huggingface.co/t/crux-an-open-source-toolbox-for-agentic-computational-research/190714) (tests fixed before the run), [Research Tree](https://pkg.go.dev/github.com/frudas24/research-tree) (supersession edges), [scibraid](https://pypi.org/project/scibraid/) (claims grounded in quotes), [Keep the Why](https://community.openai.com/t/keep-the-why-git-native-project-memory-for-coding-agents/1404573) (rejected ideas kept visible), [Beads](https://github.com/steveyegge/beads) and [Backlog.md](https://github.com/MrLesk/Backlog.md) (tasks with dependencies and "ready" work).

The readings of Peirce here are summarised from secondary knowledge. Check them against the *Collected Papers* before citing them.
