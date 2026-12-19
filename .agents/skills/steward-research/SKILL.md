---
name: steward-research
description: Audit or prepare research for reproduction and handoff. Use when provenance, experimental validity, or preserving results is an outcome. Skip ordinary fact-finding, product testing, and benchmark execution alone.
---

# Steward research

Start with the claim another person needs to verify. An audit is inspect-only.
Preserve unfinished work. Do not infer permission to rerun costly experiments,
delete artifacts, stop processes, or upload data.

## Trace the result

Use existing records to connect the claim to its inputs, run, and outputs.
Keep enough detail for another person to repeat the relevant step.

- Identify input versions, provenance, access restrictions, and split.
- Link code revision, environment, command, configuration, seeds, and any
  reused checkpoint or cache to the output it actually produced.
- Inspect representative outputs and diagnostics. Retain units, uncertainty,
  failures, and excluded observations with reasons.

For a comparison, check what varied besides the claimed intervention. A changed
split or a warm cache can invalidate attribution even when both runs completed.
State what the observations still support and the smallest controlled repeat
that could settle the claim. Keep negative results. Append corrections and treat
post-result methodology changes as new experiments.

## Prepare the handoff

Follow repository conventions for source, configuration, and canonical fixtures.
Keep restricted data, generated media, weights, and caches separate. Record
retrieval instructions without committing secrets or private machine paths.
When promoting reusable tooling, validate inputs before costly work, protect
existing outputs, record transformations, and test fragile conversions.

Distinguish locating an artifact, checking configuration, passing a smoke test,
and independently reproducing a result. Report the strongest verified claim,
where the evidence lives, excluded work, and the next useful action. Follow the
repository's publication process only when requested.
