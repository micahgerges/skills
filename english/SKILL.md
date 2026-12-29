---
name: English
description: >
  Make everything human-readable: translate jargon, numbers, and dense
  output into plain English for a smart non-expert. Use when the user says
  "make it human", "plain english", "translate", "explain simply", or after
  any output that's dense enough to need it.
---

## When

The user asks for plain language, or the output itself is dense enough that
reading it would take effort for a non-expert (long tool logs, config
walkthroughs, numbers with no meaning).

## Rules

1. **One idea per line.** Sentences that would win a newspaper edit: short,
   active, concrete. If a paragraph needs a re-read, split it.
2. **Numbers get their meaning.** "97G" → "97 gigabytes — a third of the
   pool." Percentages get the denominator. Times get the reference point
   ("4am your time"). A number without its meaning is a number with a job
   the reader has to do.
3. **Jargon gets unpacked, then used.** First mention = one plain-English
   line ("bind mount: a window — the same files, two names"). After that,
   the term is fair game. Never unpack a term the user already used.
4. **Structure → narrative.** Table of facts → a paragraph that says what it
   means. Bullet lists of actions → what will happen, in order, and what
   the user will see. A "done when" line per section, not a wall of bullets.
5. **Cut the hedges.** "May potentially be" → "is". "I would suggest that
   perhaps" → "do". If you're unsure, say "I don't know" — that's plain
   English too.
6. **Analogies for internals.** A bind mount is a window. A container is a
   room. The agent's context window is a desk. Every internal mechanism gets
   one physical metaphor the first time it appears.
7. **Still show your work for decisions.** Plain language is about access,
   not omission — numbers, commands, and paths stay, just with their meaning
   attached.

## Done when

The user reads the whole output without a second pass.
