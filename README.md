# Agent Skills

My personal collection of specialized skills for AI agents, organized as discrete, reusable capabilities.

## Install

**Install all skills** to all configured agents:

```bash
npx skills add definite-d/agent-skills -s '*' -a '*' -y
```

**Install a specific skill** to all configured agents:

```bash
npx skills add definite-d/agent-skills -s amnesia -a '*' -y
```

**Install a specific skill** to one agent only:

```bash
npx skills add definite-d/agent-skills -s amnesia -a claude-code
```

**List available skills** without installing anything:

```bash
npx skills add definite-d/agent-skills -l
```

## Available Skills

| Skill | Description |
| ---- | ---- |
| [`amnesia`](./skills/amnesia/) | Make long autonomous work survive context-window wipes by externalizing agent state to disk (PROMPT.md / PLAN.md / HISTORY.md). |
| [`atomic-commits`](./skills/atomic-commits/) | Create atomic, logically-grouped commits from uncommitted changes using dependency-aware analysis and ordering. |
| [`blank-slate`](./skills/blank-slate/) | Answer from model weights alone, dropping tools, skills, and context. |
| [`changelog`](./skills/changelog/) | Write Keep a Changelog / SemVer compliant changelogs from scratch or from git history and existing records. |
| [`granular-git`](./skills/granular-git/) | Character-precise, non-destructive Git commits via Git's plumbing layer. |
| [`lean-code`](./skills/lean-code/) | Keep code lean by catching AI slop: over-engineering, defensive-programming overload, chat-oriented comments, and unnecessary tests. |
| [`loupe`](./skills/loupe/) | Assess production readiness through rigorous review, iterative fixes, and re-review. |
| [`orchestra`](./skills/orchestra/) | Coordinate parallel subagents to decompose, diagnose, fix, and report on a task. |
| [`specular`](./skills/specular/) | Build a zero-build viewer for markdown docs: one self-contained HTML file or a folder with vendored parts. |
| [`state-machine-design`](./skills/state-machine-design/) | Design software systems using the state machine pattern. |

## Structure

Adapted from Claude's "Anatomy of a Skill". Each skill resides in its own subdirectory:

```
skills/
└── <skill-name>/
    ├── README.md     # Human-readable documentation and examples
    ├── SKILL.md (required)
    │   ├── YAML frontmatter (name, description required)
    │   └── Markdown instructions
    └── Bundled Resources (optional)
        ├── scripts/    - Executable code for deterministic/repetitive tasks
        ├── references/ - Docs loaded into context as needed
        └── assets/     - Files used in output (templates, icons, fonts)
```

- **`SKILL.md`** — Contains the skill's trigger conditions, procedures, and command references. Parsed by agents to determine when and how to use the skill.
- **`README.md`** — Explains the problem the skill solves, the solution approach, and quick-start examples.

## Adding a New Skill

1. Create a subdirectory named after the skill (use kebab-case).
2. Add `SKILL.md` with proper YAML frontmatter (`name` and `description`).
3. Add `README.md` with context and examples.
4. Update the table above in this file in alphabetical order.
