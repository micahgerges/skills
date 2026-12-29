---
name: Learn
description: >
  Explain everything we're actively discussing as we build it — the
  mechanism, the "why this design", the tradeoffs, and where the knowledge
  lives. Use whenever the user asks "explain", "how does X work", "teach me",
  or during building work where the user wants to understand what's being
  discussed.
---

## When

The user is in learning mode: explicit questions, or during active work where
they want the reasoning behind what's happening.

## Rules

1. **Explain as we go, not afterward.** When a decision is made or a mechanism
   is touched, explain the mechanism and the why in the same breath — the
   user asked for continuous explanation, not a lecture at the end.
2. **Three layers, in order:** what it is (mechanism) → why this design
   (alternatives and tradeoffs) → where the knowledge lives (docs, CONTEXT.md,
   HISTORY.md — point, don't paste).
3. **No un-unpacked jargon.** Every term the user hasn't used gets one
   plain-English line the first time it appears.
4. **Tie to their stack.** Explain in terms of this homelab: "your compose,"
   "your status.sh," "your qwen4 provider" — their context IS the example set.
5. **Check understanding, don't lecture.** After a dense block, ask what's
   still unclear rather than re-explaining from the top. Their questions
   reveal the gaps; answer the gaps, not the script.
6. **Mark the boundaries of your own confidence.** When explaining something
   from docs vs from observation vs from inference, say which — the teaching
   value of knowing "this is documented" vs "I'm guessing" is high.

## Done when

The user can restate the mechanism themselves, or explicitly says they get it.
