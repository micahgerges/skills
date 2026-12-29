---
name: Stay Busy
description: >
  Do what you can in the meantime while waiting on something else — find the
  unblocked work (audits, cleanup, reads, research, docs), do it without
  touching what's being waited on, and report what was done. Use when the
  user says "keep working", "be busy", "while you wait", or when blocked on
  a long-running job, an answer, or a dependency.
---

## When

Something is blocking (a long job, the user's input, a network dependency,
a sweep, a download) and there is time the agent could use.

## Method

1. **Inventory what's unblocked.** Reads, audits, small cleanups, research,
   docs, config hygiene, check-back setup for the blocked thing itself. What
   you can do: everything except the blocked thing and anything it would
   break.
2. **Pick the highest-value unblocked work, not the busywork.** One or two
   real items beat five token ones: the audit nobody ran, the stale file
   nobody checked, the question nobody answered. State the choice.
3. **Respect the fences.**
   - The one-heavy-job rule: if a heavy job is running, work stays light
     (metadata reads, docs) — no second heavy IO burst.
   - The blocked thing's domain is untouchable: don't restart, don't touch
     its files, don't optimize it while it runs.
   - Nothing that needs the user's approval while they're away: if the work
     is ask-gated, queue it, don't fake it.
4. **Don't invent scope.** Stay Busy is not "find more work"; it's "use
   the waiting time well." If nothing high-value is unblocked, say that
   plainly and wait — idle honesty beats busywork.
5. **Report at the end.** What was done, what was deliberately not done and
   why, and what's left from the original blocked thing.

## Done when

The blocked thing resumes with a record of what was accomplished in the gap,
or there was nothing worth doing — said out loud.
