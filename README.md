# skills

My hand-written opencode skills. Every skill here is something I chose to
write — vendor/community skills live in `opencode/skills-vendors/` and are
**disabled by default** (commented out in `opencode/config/opencode.json`).

## Conventions

- One skill per directory: `<skill-id>/SKILL.md`. The directory name IS the
  skill ID (lowercase-kebab, what you type after `@`).
- The `description:` frontmatter is the only thing the model sees when
  deciding to load a skill — write it like you mean it.
- Optional `opencode/autoinvoke: false` in frontmatter = manual-only
  (loadable via `@<id>`, never self-triggered by the model).
- Supporting files live beside `SKILL.md`: `scripts/`, `references/`.
- Keep the body imperative and short — it's loaded verbatim into context.
- Promotion rule: anything in here that turns out to be a *rule I always
  want enforced* graduates into the global AGENTS.md and gets deleted from
  here.

## Structure

```
skills/
├── _template/          # copy me to start a new skill
│   └── SKILL.md
└── <skill-id>/
    ├── SKILL.md
    ├── scripts/        # optional
    └── references/     # optional
```

## Wiring

Cloned on the server at `/homelab/opencode/skills/` and registered as the
LAST entry in the `skills` array of `opencode/config/opencode.json` —
last-wins precedence, so these outrank any vendor skill with a colliding ID.
