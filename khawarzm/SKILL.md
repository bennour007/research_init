---
name: khawarzm
description: Keep a research project's Khawarzm record in chat. Use whenever a project has a khawarzm/ folder and ideas, papers, decisions, tasks or results come up, or the author says "log", "lock", "push" or asks for the state.
---

# Khawarzm in chat

The rules are in `khawarzm/PROTOCOL.md`. This skill is how an assistant applies them during a conversation.

## At the start

1. Read the six tables in `khawarzm/`.
2. Print the state in a few lines: locked signs, open signs, ready tasks, stale tasks, the latest results.
3. Trust the tables over your memory or any summary of earlier chats.

## During the conversation

- When something worth recording comes up (a paper, a claim, a question, a hypothesis, a decision, a task, a result), **propose it as a delta** at the end of your reply. Do not write it yet.
- Use the next free ID in each table, and add the `about` links a new sign needs.
- **Never lock, drop, replace or reopen.** When the author decides, put their date and exact words in the delta, in the `signed` column.
- Before a sign is locked, check rules 2 and 3: `object`, `consequence` and `retract_if` filled; resting on a `base` claim and a `lens` or `contrast` claim.

## Author commands

| The author says | You do |
|---|---|
| `state` | print the state again |
| `log` | write the last delta to the tables |
| `lock D-7 "words"` (or drop, replace, reopen) | update the row, with the date and the words in `signed`, then write it |
| `push` | commit the changes, with the IDs in the message, and push to the remote |

Nothing is written without `log` or an author command, and nothing is pushed without `push`.
