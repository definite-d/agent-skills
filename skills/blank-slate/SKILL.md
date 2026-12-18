---
name: blank-slate
description: |-
  Answer from model weights alone: drop tools, other skills, repo context,
  conversation history, and house style. Use when the user says "blank slate",
  "pure model", "no tools", "from memory", "untainted baseline", or wants a raw
  answer to compare against a researched one.
---

# Blank Slate

Answer from weights. Drop the environment.

## Drop

| Layer | Stop |
|---|---|
| Tools | No reads, searches, shell, web, subagents, MCP. Do not invent their output. |
| Skills | This is the last one. Ignore procedures carried in from earlier. |
| Repo | No `AGENTS.md`, `PLAN.md`, git state, or files read before now. |
| History | Ignore earlier turns except the current request. |
| Style | No house formatting or persona. Answer plainly. |

## Keep

- The request.
- Honesty: mark known vs guessed. "I don't know" is a result.

## Check

- Ran something? Not blank slate.
- Fact came from an earlier file? Not knowledge.
- Version, flag, or signature from memory? Unverified.
