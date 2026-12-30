---
name: architecture
description: Help choose a system design or assess whether an existing proposal, technical plan, or ADR can advance. Use for consequential decisions about ownership, durable state, execution, or public contracts. Skip routine implementation planning and ordinary code review.
---

# Architecture

Follow the requested outcome. **Design** when the user needs a direction.
**Review** when they want a verdict on a proposal. If they request both, give
the verdict first and separate any proposed replacement from the assessment.

Identify what becomes expensive to undo after the first write or rollout.
Trace who owns the state, who can change it, and which callers rely on it.
Ground the analysis in current behavior and accepted decisions. Revisit an
accepted choice only when evidence, constraints, or the user's request warrant it.

Distinguish a testable claim from a decision about what the product promises.
Verify decisive external guarantees against current primary sources. For an
unknown that could change the answer, name the cheapest useful check or the
decision owner and explain how the answer would change.

## Design a direction

Compare credible options, including keeping the current design when viable.
Trace the same event through each, such as a lost acknowledgement or partial
migration. Explain what survives, who recovers, and what reversal would cost.
Consult [decision surfaces](references/decision-surfaces.md) for unfamiliar
boundaries or [consequence analysis](references/consequence-analysis.md) for
deeper comparisons.

Recommend a default, its trade-offs and the first reversible step. Use the
repository's decision format where applicable. Leave acceptance to the owner.

## Review a proposal

Judge the decision being requested at this stage. An early brief can defer a
library choice. A rollout plan must explain how to recover if a transition
fails partway through. Trace a concrete failure through the proposal. Use the
[review lenses](references/review-lenses.md) when a risk needs more scrutiny.

Lead with `Sound`, `Revise`, or `Blocked by unknowns`. Tie each finding to a
passage or omission, evidence or a labeled assumption, a concrete consequence,
and the smallest required change. Block only on gaps that prevent the proposal
from advancing. Distinguish design approval from deployment evidence.

A request for a verdict is read-only. Leave the artifact unchanged and avoid an
unsolicited redesign. External review needs authorization covering the artifact,
recipient, prompt, and data or cost limits. Check outside claims against local
evidence.

In either mode, edit records or implement a decision only when requested.
Follow the repository's ADR process and preserve accepted history.
