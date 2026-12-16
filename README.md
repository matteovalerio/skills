# skills

Agent skills that work across coding agents: **Claude Code**, **Codex** and **Gemini CLI**.
Each skill is a folder with a `SKILL.md` that follows the open
[Agent Skills](https://agentskills.io) format, plus optional reference files.

## Skills

| Skill | What it does |
|---|---|
| [`repo-mapper`](repo-mapper/SKILL.md) | Maps a backend, frontend or fullstack repo into a verified knowledge base for agents: an `AGENTS.md` router plus `overview/`, `architecture/`, `flows/`, `data/`, `gotchas/` and `operations/`. Every statement has a `file:line` citation and is checked by an adversarial verifier before it is written. Works with or without subagents. |
| [`desloppify`](desloppify/SKILL.md) | Cleans up agent-written code so it reads like a careful human wrote it: clear names and flat flow, comments only where they earn their maintenance cost, small single-purpose functions with logic separated from I/O so they can be unit tested. Reviews the current diff by default, reports findings, then fixes them without changing behavior. |

## Install

### Claude Code, from the plugin marketplace

```
/plugin install repo-mapper --marketplace matteovalerio/skills
/plugin install desloppify --marketplace matteovalerio/skills
```

On Claude Code versions before 2.1.275, add the marketplace first:

```
/plugin marketplace add matteovalerio/skills
/plugin install repo-mapper@matteovalerio-skills
```

Updates: `/plugin marketplace update matteovalerio-skills`, or turn on auto-update for this
marketplace in `/plugin` → Marketplaces.

### Any agent, with the `skills` CLI

```sh
npx skills add matteovalerio/skills --skill repo-mapper        # into the current project
npx skills add matteovalerio/skills --skill repo-mapper -g     # for your user, all projects
```

Add `-a claude-code`, `-a codex` or `-a gemini-cli` to target one agent only.

### Manually

Clone once and link the skill where your agent looks for it, so `git pull` updates it:

```sh
git clone https://github.com/matteovalerio/skills.git ~/src/skills

# Claude Code
ln -s ~/src/skills/repo-mapper ~/.claude/skills/repo-mapper
# Codex
ln -s ~/src/skills/repo-mapper ~/.codex/skills/repo-mapper
# Gemini CLI (also reads ~/.agents/skills)
ln -s ~/src/skills/repo-mapper ~/.gemini/skills/repo-mapper
```

Create the target folder first if it does not exist, then restart the agent.
Check that it is loaded by asking the agent which skills it has (Gemini CLI: `/skills list`).

## Use

Ask in plain language: the agent picks the skill from its description.

```
Map this repo into a knowledge base for agents.
Refresh the knowledge base in ~/docs/my-api after the last commits.
Desloppify the changes on this branch.
Review the code you just wrote for readability, but don't change anything yet.
```

`repo-mapper` starts by asking a few setup questions: which agent you use, where to put the
knowledge base, which environments are safe to query. It writes only inside the knowledge
base folder: the small pointer that loads it into the repo is shown to you, and you create
it. It never runs anything against
shared environments: it prepares read-only queries for you to run.

## Provider support

| | Claude Code | Codex | Gemini CLI |
|---|---|---|---|
| Subagents with a model per agent (mode A) | ✓ | ✓ | ✓ |
| Manual sessions via task files (mode C) | ✓ | ✓ | ✓ |
| Tested end to end | ✓ (mode A) | not yet | not yet |

Model tiers and per-tool details: [`repo-mapper/references/providers.md`](repo-mapper/references/providers.md).

## Contributing

One folder per skill, with a `SKILL.md` whose frontmatter has `name` and `description`. Keep
skills provider-agnostic: name model tiers and capabilities, not specific models or tools,
and put tool-specific details in a `references/` file.
