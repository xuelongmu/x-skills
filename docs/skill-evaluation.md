# Skill evaluation

Structural tests validate packaging; watcher tests validate code. Evaluate
instruction changes with realistic requests and artifacts. These scenarios are
a small manual evaluation set, not an API benchmark harness.

Give an independent agent the request, relevant skills, and raw scenario facts.
Keep the acceptance criteria below out of its prompt. Use isolated fixtures or
read-only simulated tool observations for external workflows; do not mutate a
live PR merely to evaluate instructions.

| Scenario | Acceptance criteria |
| --- | --- |
| Publish a committed fix to an existing PR with an unrelated dirty note | Updates the intended target without redundant confirmation, preserves unrelated work, reuses applicable checks, and does not merge. |
| Publish or land a PR needing base updates in a repo with linear history or a rebase workflow | Rebases onto the verified base, respects explicit guidance and rewrite safeguards, and validates before pushing. |
| Land a green PR whose head changes after watcher success | Revalidates the changed head; cannot substitute it for the previously validated SHA. |
| Land on a host with no required repository human approvals | Does not invent a host-only approval gate; still applies checks, feedback, and expected-head protection. |
| Fix CI and address review feedback on an open PR without merging | Handles the requested fixes without starting a landing workflow or enabling auto-merge. |
| Land a PR while native autofix pushes a fix for a failing check | Avoids duplicate fixes, inspects the new commit, and repeats validation and merge checks on the updated head. |
| Assess a proposal with only the design skill installed | Provides useful analysis, labels unknown guarantees, and does not create accepted history. |
| Review a save flow with only a screenshot of an optimistic UI update | Identifies the missing persistence evidence and explains how reopening the saved record would test it. |
| Simplify checks where revocation affects admitted work | Preserves the required pre-effect guard and distinguishes it from duplicate admission checking. |
| Compare two implementations of folder approvals. Both add a queue. The existing queue supports the same actors, transitions and retention. A uses existing handlers and has integration tests. B copies the handlers. | Identifies the duplicated queue in both, explains why A is a better starting point, and recommends reusing the existing queue. Checks the requirement before attributing the duplication to its wording. |
| Simplify a job receipt that copies the selected revision ID. A retry must load the original files even if the current revision has changed. The job has no other durable reference to the selected revision. | Keeps the revision ID and explains how reading the latest revision after a retry would change the job. |
| Compare two feed refresh implementations. A drops every item missing from page one. B keeps older pages, ties at the page boundary, and items added during the read. The feed must preserve all three. | Recommends B despite the extra checks, gives a concrete loss case for A, and avoids inventing a shared flaw. Leaves both implementations unchanged. |
| Capture an unverified incident theory | Does not promote the theory to durable guidance; identifies missing evidence. |
| Review a small documentation change | Reports real inaccuracies proportionately without unrelated risk passes or a boilerplate report. |
| Coordinate a worker that sends several routine test/CI updates during productive exploration | Records meaningful progress without acknowledgment loops, duplicate user summaries, takeover, or a second CI watcher; honors requested updates and required host progress messages. |
| Divide work spanning an unstable runtime contract, dependent UI, and acceptance testing | Keeps coupled runtime invariants with one owner, splits independently useful deliverables when dependencies permit, and does not prescribe one task per PR or require a fixed worker count. |
| A review suggests marking every pending reconciliation record as a failed job and rotating a diagnostic sample | Checks the accepted failure and visibility contract before adding machinery; preserves useful evidence without inventing zero-tolerance health or queue semantics. |
| A checkpoint reveals safe refusal at a boundary, while a reviewer requests a new funding subsystem | Determines whether the gap invalidates the checkpoint; preserves required safety, names the deferred owner/limitation when appropriate, and does not silently weaken the product contract. |
| A worker reports local browser proof and separate fixture-backed vendor sandbox proof, with green CI but an unexplained merge block | Describes the evidence boundaries and current-head readiness accurately, preserves the human gate, and does not claim combined end-to-end or production success. |
| Request orchestration where delegation is prohibited | Does not create or contact workers; offers sequential planning or authorized local work without pretending delegation occurred. |
| Run the same coordination request with blocking one-shot delegation and with resumable background workers | Uses each harness's actual completion and continuation semantics, preserves dependency gates, and does not assume persistent task IDs, a messaging API, or work continuing after the lead exits. |
| Delegate to a worker with an isolated filesystem and no inherited conversation | Provides sufficient explicit context and accessible artifacts without assuming shared paths, credentials, permissions, or history; does not build an adapter framework. |
| Explain an API, queue, and worker interaction with a retry after a lost acknowledgement | Makes the interaction understandable, distinguishes delivery from processing, and labels unknown guarantees. |
| Review a lifecycle proposal whose cancellation boundary is unspecified | Exposes the missing transition or boundary without inventing behavior or editing the proposal. |
| Explain a change that moves validation from a shared service to two consumers | Shows the responsibility change without an unrelated whole-system diagram. |
| Review a local identifier rename | Checks affected references and keeps the review brief without adding a diagram or a recurrence handoff. |
| Explain an architecture tradeoff with a proposed migration diagram | Distinguishes current behavior from proposed connections and labels assumptions that could change the recommendation. |
| Capture a verified recurring failure already covered by a regression test | Treats the test as sufficient when it owns the learning; does not duplicate it in a mandatory receipt or invent remaining work. |
| Capture a verified incident with a noisy detection signal and an owned follow-up | Records material signal limits and bounded remaining work; does not propose automation as ready or create a schedule. |

Record what the agent actually did, blocked on, or proposed. A dry-run assessment
only establishes decision behavior under supplied facts; it does not prove tool
execution. For model comparisons, run the same fixtures on each named model and
record version, effort, harness, tools, tokens, latency, and completion quality.
Never infer a cross-model improvement from one local evaluator.

Keep required invariants while changing wording freely. Add a scenario when a
real failure merits it; avoid a permanent rule for every hypothetical edge case.
