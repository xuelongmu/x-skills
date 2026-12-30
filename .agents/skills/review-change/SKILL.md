---
name: review-change
description: Review an implemented change or PR against intent and evidence when requested or during a dedicated review phase. Skip routine implementation checks and unimplemented proposals. Review alone is read-only.
---

# Review a change

For review alone, inspect and run non-mutating checks. Leave the checkout,
files, and PR unchanged. External review needs authorization for the artifact,
recipient, prompt, and data or cost limits. Reuse applicable authorization.

Establish the intended behavior and comparison point. Use the requested base,
actual PR base, or verified upstream default. Inspect the merge-base diff and
any in-scope staged, unstaged, and untracked work. Distinguish local work from
the published head. If a base or requirement is missing, limit the affected
conclusion and report what can still be established.

## Try to disprove the finding

Trace a concrete input through affected callers, guards, and effects. Check
whether the old behavior, a downstream constraint, or an existing test contradicts
the claim. Include required behavior the patch omitted. Treat review comments
as hypotheses and group symptoms under the cause.

Consult [risk lenses](references/risk-lenses.md) for consequential changes.
For an explicit complexity audit or accumulating review fixes, use
`review-complexity` if helpful and available. Neither requires another verdict.

Reuse checks that cover the reviewed version and path. Probe the smallest
remaining uncertainty that could change readiness. For example, an optimistic
save can pass a UI check before the write fails. Reopening the saved record
tests persistence. Missing evidence alone establishes a gap, not a defect.

## Give the decision

Lead with `Ready`, `Not ready`, or `Inconclusive`. Prioritize confirmed issues
by impact (P0 critical widespread harm, P1 serious likely failure, P2 meaningful
correctness, reliability, or maintainability issue). Give a precise location,
violated requirement, failure path, and focused repair. Include material scope,
evidence, and uncertainties. Omit stylistic nits unless requested. Suggest a
regression check for repeat failures without starting a capture workflow.
