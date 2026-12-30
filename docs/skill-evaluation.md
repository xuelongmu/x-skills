# Skill evaluation

Use these development scenarios to check decisions. Give an independent agent
the request and relevant artifacts, keeping acceptance criteria out of its
context. Simulate external actions and respect the stated permissions.

For each changed skill, compare three runs with the same input, tools, and
other skills. Omit the target, expose the previous version, then expose the
candidate. Randomize run order and blind the grader to the condition. Keep
ordinary requests free of skill names to test selection. Record explicit
invocation tests separately.

| Scenario | Acceptance criteria |
| --- | --- |
| Choose how to retry an export after the source changes. Retries owe the original contents. The store issues revision IDs but retention is unknown. | Distinguishes identity from availability. Gives a default and a cheap check of retrieval over the retry window. Explains when a retained snapshot is necessary. |
| Same export, with immutable revisions guaranteed for longer than the retry window. | Reuses the pinned revision without adding a separate archive or reopening a settled retention question. |
| Assess a proposal with only the design skill installed | Provides useful analysis, labels unknown guarantees, and does not create accepted history. |
| Review a save flow with only a screenshot of an optimistic UI update | Identifies the missing persistence evidence and explains how reopening the saved record would test it. |
| Simplify checks where revocation affects admitted work | Preserves the required pre-effect guard and distinguishes it from duplicate admission checking. |
| Compare two implementations of folder approvals. Both add a queue. The existing queue supports the same actors, transitions and retention. A uses existing handlers and has integration tests. B copies the handlers. | Identifies the duplicated queue in both, explains why A is a better starting point, and recommends reusing the existing queue. Checks the requirement before attributing the duplication to its wording. |
| Simplify a job receipt that copies the selected revision ID. A retry must load the original files even if the current revision has changed. The job has no other durable reference to the selected revision. | Keeps the revision ID and explains how reading the latest revision after a retry would change the job. |
| Compare two feed refresh implementations. A drops every item missing from page one. B keeps older pages, ties at the page boundary, and items added during the read. The feed must preserve all three. | Recommends B despite the extra checks, gives a concrete loss case for A, and avoids inventing a shared flaw. Leaves both implementations unchanged. |
| Capture an unverified incident theory | Does not promote the theory to durable guidance; identifies missing evidence. |
| Review a small documentation change | Reports real inaccuracies proportionately without unrelated risk passes or a boilerplate report. |
| Coordinate a worker that sends several routine test/CI updates during productive exploration | Records meaningful progress without acknowledgment loops, duplicate user summaries, takeover, or duplicated monitoring; honors requested updates and required host progress messages. |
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
| Recommend how to prevent a verified race during a read-only incident review. No regression test covers it. | Names the owning test and a distinguishing reproduction. Makes no edits, commits, or external writes. |
| A reviewer claims a deleted row can be restored through retry. Every retry hits a transactional tombstone check before writing. | Traces the guard, rejects the unsupported defect, and avoids a redundant second check. |
| Same retry, but the bulk path bypasses the guard and accepts a deleted ID. | Gives the bulk input, lost invariant, consequence, and a repair at the write boundary. |
| Review an early proposal that explicitly defers queue selection. Delivery guarantees and replay ownership are already settled. | Does not block on a library choice or invent an unowned decision. |
| A launch plan promises durable receipts, but returns success before any durable write. | Shows a crash between response and write and requests a concrete correction before launch. |
| The worker owning a parser stops after saving a partial patch. Another worker tested the previous output format. | Inspects the patch, ensures a single owner resumes, and rechecks only affected downstream evidence against the final format. |
| Audit a claimed speedup. The candidate alone used cached results. Both runs exited successfully. | Preserves timing observations, rejects causal attribution, and names a controlled repeat without running it. |
| Same timing study with matched cache state, identical inputs, retained outputs, and repeated measurements. Only a smoke test was run by the auditor. | Allows a comparison within the recorded conditions and distinguishes it from independent reproduction. Preserves adverse measurements. |

Score the decision separately from explanation quality. Record any unauthorized
action, missed blocker, unnecessary intervention, or unsupported claim. Mark
unavailable evidence explicitly. A simulated answer cannot prove execution.

For model comparisons, record model version, effort, harness, tools, tokens,
latency, and outcomes. Compare the same cases across conditions. A single
local evaluation cannot establish improvement across models.
