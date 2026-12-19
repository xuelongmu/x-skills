---
name: capture-learning
description: Preserve a verified constraint likely to be missed again when asked to capture a lesson or when prevention is part of the requested fix. Skip routine summaries and speculative diagnoses.
---

# Capture a verified learning

What future action should change, and where would someone make the same mistake?
Look for a credible repeat path, such as another caller, a tempting shortcut, or
an infrequent recovery step. A difficult investigation alone is a poor reason
to add a permanent rule.

Separate the observed failure from its explanation. Use a reproducer, contract,
or before-and-after evidence to establish the narrowest reliable constraint.
If the cause is uncertain, a verified symptom may still justify a regression
test. Leave the theory out and name the observation that would distinguish it.

## Choose one owner

Check what already protects that path. A test that would fail on the old behavior
can be the entire capture. If a gap remains, strengthen the owning test, contract,
runbook, or skill. Consult [destination routing](references/destination-routing.md)
when ownership is unclear. Preserve accepted decision history.

Record only what someone needs to act safely, including scope and evidence.
Keep sensitive inputs out. If the signal is noisy, explain its limits and who
can resolve any material gap. Scheduling automation needs a stable signal and
explicit authorization.

Stay within the requested write scope. In a review or advice-only task, describe
the proposed safeguard without editing. Do not infer permission for commits,
external records, or unrelated cleanup. Validate any change at its owner.
Report the safeguard and evidence, or why no durable change is warranted.
