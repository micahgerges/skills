# skills

The agent skills I use every day, cleaned up so anyone can use them. They work
with Claude Code, Cursor, opencode, and anything else that reads `SKILL.md`.

**Status: skeleton.** The first skills land here one at a time. `_template/`
is the starting point for a new one.

## Install

Clone the repo, then drop the skill directories into your agent's skills
location:

```sh
git clone https://github.com/micahgerges/skills.git
```

| Agent | Where skills live |
| --- | --- |
| Claude Code | `~/.claude/skills/` (global) or `.claude/skills/` (project) |
| Cursor | `.cursor/skills/` |
| opencode | a `skills` source in config, or `.opencode/skills/` (project) |
| Anything else | `.agents/skills/` — the portable convention |

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| _(none yet)_ | | |

## How a skill works

A skill is `<skill-id>/SKILL.md` — a `name`, a `description` (the only thing
the agent reads before deciding to load it), and a body of steps it follows
once loaded. Supporting files (`scripts/`, `references/`) live beside
`SKILL.md`. `_template/SKILL.md` shows the shape.

Skills are deliberately plain markdown: no harness-specific config, no
dependencies, no service. Copy the directory, and the skill works.

## Make them yours

These are starting points. Edit them. Put personal settings — your models,
your paths, your rules — in your agent's own instruction file, not in the
skills, so the skills stay clean and portable.
