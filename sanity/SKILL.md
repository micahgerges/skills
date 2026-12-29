---
name: Sanity
description: >
  Sanity-check mode: when the agent has just claimed a significant,
  surprising, or unlikely achievement — or the user is skeptical of the
  reasoning, process, or conclusion ("really?", "prove it", "sanity check
  this") — verify the claim thoroughly and honestly before it stands.
---

## When

The user challenges a conclusion, or the agent's own result is significant
enough that the base rate of it being wrong is high: a breakthrough, a
"never seen this before," an unexpected number, a causal story that feels
too clean.

## The method

1. **State the claim precisely.** One sentence. If it can't be stated
   without hedges, it isn't verified yet.
2. **Re-derive it with an independent method.** Different instrument, different
   path, different data. Same-method verification is confirmation, not
   evidence. If the claim is about a measurement, measure it a second way;
   if it's about behavior, reproduce the trigger in a fresh context.
3. **Hunt the false positive.** Every claim has the artifact that produces
   it: caching, warm-up, contamination (ngram acceptance, stale reads),
   regression to mean, unparse, denominators, timing. Name the artifact
   candidate explicitly, then test for it — "no reason it's wrong" is not a
   test.
4. **Check the control.** What would this result look like if the claim were
   false? Run that case. The control that makes the claim survive is the
   real evidence; the headline number is the garnish.
5. **Verify the pipeline, not just the endpoint.** A green result from a
   broken path happens: scripts exit 0 on failure, logs lie, caches hide.
   Confirm the inputs were what you think (paths, versions, processes) before
   believing the output.
6. **Report the honesty grade.** Three lines: verified / assumed / unknown.
   Assumed and unknown are not failures — they're the map of what the next
   check should target. Never upgrade assumed to verified by repetition.
7. **If it fails the check:** retract loudly, immediately, with the evidence.
   A failed sanity check is worth more than the original claim — say so.

## Done when

The claim has an independent method behind it, the false-positive artifact
has been tested for, and the report separates verified from assumed.
