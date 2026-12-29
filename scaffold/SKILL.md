---
name: Scaffold
description: >
  Set up a new project exactly according to the owner's standards: repo
  layout, AGENTS.md with only durable rules, the one-line CLAUDE.md bridge,
  .gitignore conventions, secrets discipline, and GitHub wiring. Use when
  the user says "scaffold", "new project", "new repo", or "set up X".
---

## The standard

1. **Repo root gets exactly two instruction files:**
   - `AGENTS.md` — durable rules only: build/test commands, conventions,
     architecture pointer, gotchas. NO status, NO history (those live in
     CONTEXT/HISTORY elsewhere, never auto-loaded).
   - `CLAUDE.md` — one line: `@AGENTS.md`. Nothing else, ever. (Single-file
     bridge; never diverge the two files by hand.)
2. **.gitignore from day one:** `.env*` (except `.env.example` — commit that),
   `*.key`, `opencode_data/`, runtime/deploy dirs (`*/deployed/`), scratch.
   Secrets NEVER in the repo, never in commit messages.
3. **Layout conventions:**
   - Compose projects: `compose.yaml` (not docker-compose.yml), one per
     directory, all containers for that component together.
   - `scripts/` for ops helpers, `docs/` for long-form, `context/` only if
     this project has real non-derivable context (most don't — skip it).
   - `README.md` for humans; AGENTS.md never doubles as README.
4. **GitHub:** private by default; name describes the thing. Push a first
   commit with the scaffold before doing any real work — the working tree
   is the runtime.
5. **Wire into the homelab:** if the project is part of the server stack,
   say how it connects (compose project? skills repo? data location?) and
   add a pointer line in the project's AGENTS.md. If it's a standalone
   repo, stop there — don't reach into homelab.

## AGENTS.md skeleton

```
# <project name>

One line: what this project is and where it runs.

## Build & test
- install: …
- run: …
- test: …

## Conventions
- … (durable rules only)

## Gotchas
- …
```

## Done when

`git status` shows a clean first commit, both instruction files exist per
standard, .env is ignored, and the user has said go on the layout.
