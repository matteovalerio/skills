# Provider reference

`SKILL.md` is written in neutral terms: model **tiers**, agent **capabilities**, an
`AGENTS.md` entry file. This file maps them onto each supported tool. Model names and
features change often: before relying on a row, check it against the tool's current docs
and `/model` list, and update this file when it is out of date.

Last checked: 2026-12.

## Model tiers

| Tier | Used for | Claude Code | Codex | Gemini CLI |
|---|---|---|---|---|
| `fast` | mechanical inventory, stack inventory, inventory verification | `haiku` | the smallest / "mini" model offered | a Flash or Flash-Lite model |
| `standard` | flows, journeys, API contract, most verification, cold-read test | `sonnet` | the default coding model | a Pro model, or Flash if Pro is not available |
| `strong` | verification of P1/P2 findings | `opus` | the largest model, high reasoning effort | the strongest Pro model, high thinking budget |

If a tool can run subagents but cannot set a model per subagent, use one model for
everything (execution mode **B**) and pick it from the `standard` or `strong` row.

## Agent capabilities

| Capability | Claude Code | Codex | Gemini CLI |
|---|---|---|---|
| Subagents | yes (Task/Agent tool) | yes; spawned only when explicitly asked | yes |
| Model per subagent | yes: `model` parameter of the spawn | yes: `model` and `model_reasoning_effort` in a custom agent file, or passed when spawning; otherwise inherited from the parent | yes: `model` in the agent's frontmatter; `inherit` = session model |
| Read-only explorer | built-in `Explore` | custom agent with `sandbox_mode = "read-only"` | built-in `codebase_investigator`, or a custom agent whose `tools` are read-only |
| General agent (told it is read-only) | built-in `general-purpose` | default subagent, or custom agent with `sandbox_mode = "read-only"` | custom agent, or the default subagent |
| Where custom agents live | `~/.claude/agents/*.md` (user), `.claude/agents/*.md` (project) | `~/.codex/agents/*.toml` (user), `.codex/agents/*.toml` (project) | `~/.gemini/agents/*.md` (user), `.gemini/agents/*.md` (project) |

The skill writes only inside the KB folder (see `SKILL.md`, Phase 0). Prefer choosing the
model at spawn time. If custom agent files are needed, give the user their content and the
**user-level** path above, and let them create the files.

## Entry file and pointer

The KB entry file is always `<kb-path>/AGENTS.md`. The repo gets a **pointer** so the tool
loads it. The skill does not write it: it gives the user the file and the command below, and
the user creates them. The pointer is kept out of the team's commits: either a file the tool treats
as local, or a file listed in `.git/info/exclude` (per clone, never committed, unlike
`.gitignore`).

| Tool | Pointer | Content |
|---|---|---|
| Claude Code | `CLAUDE.local.md` in the repo root (add it to `.git/info/exclude` if it is not ignored already); if the installed version does not load it, a `CLAUDE.md` in the repo root added to `.git/info/exclude` (only if the repo has none) | `@<kb-path>/AGENTS.md`; Claude Code asks once to approve imports from outside the repo |
| Codex | `AGENTS.override.md` in the repo root, added to `.git/info/exclude` | See the warning below |
| Gemini CLI | `GEMINI.md` in the repo root, added to `.git/info/exclude`, if the repo has no `GEMINI.md`; otherwise no pointer: the user starts each session with the textual fallback below | `@<kb-path>/AGENTS.md`, plus the textual instruction below in case the import is not resolved |

The command the user runs from the repo root to keep the pointer out of git (once per clone;
undo by deleting the line from `.git/info/exclude`):

```sh
echo "<pointer-file>" >> .git/info/exclude
```

**Codex warning.** In each directory Codex loads only one file, and `AGENTS.override.md` wins
over `AGENTS.md`. A pointer in the repo root therefore **hides the team's `AGENTS.md`**.
Codex has no import syntax, so the override must say:

```markdown
Before any task in this repo, read these two files, in this order:
1. ./AGENTS.md — the team's instructions (still binding).
2. <kb-path>/AGENTS.md — the knowledge base for this repo; follow its routing table.
```

**Textual fallback** for any tool that does not resolve imports, or for a pointer that has to
coexist with an existing file: a line saying "Before any task in this repo, read
`<kb-path>/AGENTS.md` and follow its routing table."

Once the user has created the pointer, check that it works: a fresh session in the repo, asked what the
KB says about the repo type and the recorded commit, must answer without reading files. Ask
the **user** to run this check from their own terminal: a session that the agent launches
from inside its own session can inherit its settings (child-session or remote modes skip
instruction files), so its answer proves nothing either way. Until the user confirms, report
the pointer as unchecked.

## Execution mode by tool

| Tool | Default mode | Notes |
|---|---|---|
| Claude Code | A | |
| Codex | A | Ask for subagents explicitly in every spawn; set models at spawn time, or through user-level custom agents that the user creates |
| Gemini CLI | A | Set `model` per agent; `inherit` gives mode B |
| Any tool without subagents, or when the user prefers it | C | Manual sessions through task files (see `SKILL.md`) |
