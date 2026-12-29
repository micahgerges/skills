---
name: Hack
description: >
  In-depth hack mode: when told to "hack it", "make it work", "workaround
  this", or when a clean solution is blocked and shipping matters, give the
  agent the fastest reliable path to a working result — with the tradeoffs
  recorded, the safety lines kept, and the cleanup flagged.
---

## When

The user says hack, jerry-rig, workaround, "just make it work", "fake it",
or a clean path is blocked (vendor bug, missing feature, deadline).

## Method

1. **Define the target before touching anything.** What must work when this
   is done? One sentence. Everything else (cleanliness, elegance) is
   explicitly sacrificed — the user asked for the hack, not an apology.
2. **Understand the surface you're hacking.** Five minutes of reading beats
   an hour of flailing: what's the failure point, what does the config knob
   actually control, what's the cheapest reversible lever? Prefer, in order:
   **config/env flags → wrappers → monkey-patches → surgery**.
3. **Keep every non-negotiable intact.** No sudo on the host. No deleting or
   overwriting data. No breaking the safety nets (verify-gates, watchdogs,
   permissions). No secrets printed or committed. The hack lives around the
   guard rails, never through them.
4. **Reversibility is part of the design.** If the hack is a file change,
   keep the .bak or note the exact revert command. If it's a flag flip,
   note the old value. A hack you can't undo at 2am is a hack that becomes
   an incident.
5. **Verify end-to-end, not just that it didn't crash.** The failure mode of
   hacks is "works in the test, fails in the real path." Run the real path
   once before calling it done.
6. **Mark and record.** Leave a `# HACK(2026-12-26): <what & why>` comment
   at every hack site. If the hack becomes permanent, it goes in
   `/homelab/HISTORY.md` as one dated line (was but is no more = when it's
   fixed). The hack is never the silent part.
7. **End with the cleanup list.** Explicitly say: what's hacky, what must be
   replaced by a clean solution, when (next pass / next session / never).
   The user decides the deadline; the agent states the debt.

## Done when

The real path works, the hack is marked in the code, and the cleanup debt is
written down where the user will find it.
