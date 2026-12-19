---
name: design-architecture
description: Recommend a direction when system ownership, durable state, execution, or a public contract is still open. Use for consequential choices before implementation. Route critique of an existing proposal to review-architecture when available.
---

# Design architecture

Start with the decision that becomes expensive to undo. What will a caller,
operator, or stored record depend on after the first write or rollout? Separate
that commitment from implementation details that can change later.

Ground the choice in current behavior, accepted decisions, and the user's
constraints. Trace who can write the relevant state and who must read it later.
Verify decisive platform guarantees against current primary sources. Label
assumptions and distinguish observed paths from proposed ones in any diagram.

## Find what changes the answer

Compare credible options, including keeping the existing design when viable.
Follow the same distinguishing event through each, such as retry after a lost
acknowledgement or rollback after a partial migration. Explain what survives,
who recovers, and which decisions would require changing existing data or clients.
Use [decision surfaces](references/decision-surfaces.md) for unfamiliar boundaries
or [consequence analysis](references/consequence-analysis.md) for deeper comparisons.

If an unknown could reverse the recommendation, identify the cheapest way to
resolve it and say which result favors which option. Run proportionate checks
within scope. A policy choice belongs to its owner. An experiment cannot decide
which guarantee the product owes its users.

## Recommend a direction

Give a default, its cost, and the first reversible step. Explain what would force
a different choice. Omit artificial alternatives and speculative scale claims.
Use the repository's format when applicable.

A design request ends with the recommendation. Leave acceptance to the decision
owner and follow the repository's ADR process for authorized records. Continue
into implementation only when requested. If asked to assess a proposal and the
review skill is unavailable, assess it directly.
