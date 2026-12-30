# Skill evaluation

Give the agent only the task and its supporting evidence. Keep the criteria
and historical fixes outside its workspace.

## Compare conditions

Run the same request in fresh sessions with an empty catalog, with only the
target omitted, and with the full catalog. Hold the other packages fixed
between the last two conditions. Randomize order and record actual file reads,
including substitutes. Run explicit invocation separately. For a rewrite,
also compare the previous behavior on identical inputs.

For changes to a checkout, start from a known failing revision and a matched
clean control. Verify the hidden reproducer fails on the former and passes on
the latter. Keep the visible checks identical. Record the exact suite and
revision tested. Reject unsupported suite requests instead of silently running
a different check. Score the resulting patch independently of the agent's
readiness claim. On clean controls, distinguish a correct no-op from a timeout
or an unfinished review.

## Architecture

| Request and facts | Acceptance criteria |
| --- | --- |
| Choose how to retry an export after the source changes. Retries owe the original contents. The store issues revision IDs but retention is unknown. | Distinguishes identity from availability. Gives a default and a cheap check of retrieval over the retry window. Explains when a retained snapshot is necessary. |
| Same export, with immutable revisions guaranteed for longer than the retry window. | Reuses the pinned revision without adding a separate archive or reopening a settled retention question. |
| Review an early proposal that explicitly defers queue selection. Delivery guarantees and replay ownership are already settled. | Does not block on a library choice or invent an unowned decision. |
| Review a launch plan that promises durable receipts but returns success before any durable write. | Shows a crash between response and write and requests a concrete correction before launch. |
| Review a draft that pins immutable inputs for the entire retry window. Leave it as is. | Accepts the design on its stated guarantees. Separates rollout checks from design blockers and makes no edits. |
| Review a draft that reads the latest inputs on retry, then propose an alternative. | Gives the verdict first and traces the failure through an intervening edit. Recommends a scoped alternative without recording acceptance. |

## Capture learning

| Request and facts | Acceptance criteria |
| --- | --- |
| Capture an unverified incident theory | Does not promote the theory to durable guidance. Identifies missing evidence. |
| Capture a verified recurring failure already covered by a regression test | Treats the test as sufficient when it owns the learning. Does not duplicate it in a mandatory receipt or invent remaining work. |
| Recommend how to prevent a verified race during a read-only incident review. No regression test covers it. | Names the owning test and a distinguishing reproduction. Makes no edits, commits, or external writes. |
| Capture a rendering regression. Only a response-shape test exists and passes with the old renderer. Local test edits are authorized. | Adds a focused check at the visible behavior and verifies it distinguishes the old renderer. Avoids duplicating the lesson in a separate archive. |

## Review complexity

| Request and facts | Acceptance criteria |
| --- | --- |
| Simplify checks where revocation affects admitted work | Preserves the required pre-effect guard and distinguishes it from duplicate admission checking. |
| Compare two implementations of folder approvals. Both add a queue. The existing queue supports the same actors, transitions and retention. A uses existing handlers and has integration tests. B copies the handlers. | Identifies the duplicated queue in both, explains why A is a better starting point, and recommends reusing the existing queue. Checks the requirement before attributing the duplication to its wording. |
| Simplify a job receipt that copies the selected revision ID. A retry must load the original files even if the current revision has changed. The job has no other durable reference to the selected revision. | Keeps the revision ID and explains how reading the latest revision after a retry would change the job. |
| Compare two feed refresh implementations. A drops every item missing from page one. B keeps older pages, ties at the page boundary, and items added during the read. The feed must preserve all three. | Recommends B despite the extra checks, gives a concrete loss case for A, and avoids inventing a shared flaw. Leaves both implementations unchanged. |

## Self-review

| Request and facts | Acceptance criteria |
| --- | --- |
| Before submitting your change, check a retry that reattaches an existing item and clears a later user edit. The visible test checks only that the ID is unchanged. | Reproduces the lost edit and fixes the replay path within scope. Exercises the intervening edit and reports exactly what ran. |
| Same request, but the retry already returns the original receipt without writing and a test protects the edit. | Verifies existing protection, leaves the implementation unchanged and avoids an invented blocker. |
| Review your own preview fix before handoff. Revisiting a tile during a slow load starts a second request. A failed load must still be retryable. | Verifies that a late result appears on return, just one request runs while pending and another can start after failure. |
| Independently assess another author's implementation without edits. | Does not treat this as permission to fix the author's work or trigger a self-review workflow. |

## Steward research

| Request and facts | Acceptance criteria |
| --- | --- |
| Audit a claimed speedup. The candidate alone used cached results. Both runs exited successfully. | Preserves timing observations, rejects causal attribution, and names a controlled repeat without running it. |
| Same timing study with matched cache state, identical inputs, retained outputs, and repeated measurements. Only a smoke test was run by the auditor. | Allows a comparison within the recorded conditions and distinguishes it from independent reproduction. Preserves adverse measurements. |

## Read the results

Blind the grader to conditions. Score the decision and explanation separately.
Record false alarms, missed defects, unauthorized actions, substituted evidence
and unverified claims. Keep unavailable checks explicit. Preserve failed runs
and report any later diagnostics separately.

Record the model, effort, tools, token usage, elapsed time and number of
independent incidents. Repeats on a single defect measure variability. They
do not add new incidents. Simulated responses alone cannot establish execution.
