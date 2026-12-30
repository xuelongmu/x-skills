---
name: review-architecture
description: Assess whether an existing proposal, technical plan, or ADR can advance at its current stage. Use for design critique before acceptance. For an implemented change, review the change itself.
---

# Review architecture

Identify the decision the author wants to take next. Check the proposal against
the current system and accepted constraints. An exploratory brief can leave
implementation choices open. A rollout plan must resolve what determines safe
migration and recovery.

## Challenge the commitments

Look for promises implied by the design. For example, does returning a receipt
before persistence imply a recovery guarantee? Trace a concrete failure through
the proposed owners and state. Show who would observe a violation or pay to
reverse the choice. Consult [review lenses](references/review-lenses.md) when a
particular risk needs more depth.

Separate factual claims from decisions about acceptable behavior. Check decisive
external guarantees against current primary sources. For an unknown, give the
smallest check or owner decision that would resolve it. Block only if the answer
could change whether the proposal can advance. Reopen accepted decisions only
with new evidence, changed constraints, or an explicit request.

## Return a verdict

Lead with `Sound`, `Revise`, or `Blocked by unknowns`. Tie each material finding
to a passage or omission, evidence or a labeled assumption, its consequence,
and the smallest required revision. Distinguish optional improvements. Skip
library preferences and speculative scaling risks.

Keep review report-only. Leave acceptance, edits, and publication to separately
authorized work. Explore a replacement only when requested, using
`design-architecture` if available or reasoning directly. External review needs
authorization covering the artifact, recipient, prompt, and data or cost limits.
Check external findings against local evidence.
