---
name: capture-learning
description: Preserve a verified constraint when asked to capture a lesson or prevent a failure from recurring. Skip routine summaries and speculative diagnoses.
---

# Capture a learning

Identify where someone could repeat the mistake and what evidence would catch
it. Preserve the verified behavior. Leave unproven explanations out.

Check the existing safeguard first. A regression test that fails on the old
behavior can be the entire capture. If a gap remains, strengthen the owning
test, contract, runbook, or skill. Use [destination routing](references/destination-routing.md)
when ownership is unclear.

Stay within the requested scope. In a read-only task, recommend the safeguard
without editing. Keep sensitive data out. Commits, external records, and
scheduled automation need separate authorization.

Validate any change. Report the safeguard, its evidence and material limits,
or why nothing more is needed.
