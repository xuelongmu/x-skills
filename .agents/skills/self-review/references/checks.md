# Self-review checks

Apply the checks that match the inventory. Each one gives the principle, ways
to verify it, and a recurring failure it catches. Search with the repository's
own terms.

## 1. Reuse before you build

For each new item, name the existing thing that already represents the same
concept or lifecycle. Look in the codebase, the SDK, the server and the
platform. Extend it, or write one line on why it can't be extended.

- Search the schema and the domain modules for the same noun: approval,
  proposal, request, setting, opt-out, revision, event.
- When a design says "as with X", confirm the diff calls X's code instead of
  copying it.
- Before wrapping a library, read how it caches state: tokens, connections,
  retries, locks. Never construct a stateful client per call.
- Before adding locks, retries, rate limiters, path allowlists or permission
  checks, prove the SDK or server doesn't already do it. A client-side copy of
  server policy drifts and brings its own races.
- Find how the nearest sibling solves the same problem, such as versioning a
  resource or refreshing a view, and copy that pattern.
- Before building a control, check whether a native element already provides
  it. For example, `<video controls>` already plays inline.

Reuse fits only when the lifecycles match. If reusing something needs a list
of exceptions, it is a lookalike. Say so and don't force it.

Catches:

- a second approval flow beside an existing one
- a custom play button over a native player
- a file lock or rate limiter duplicating the SDK's own

## 2. Fix the cause where it lives

- If a guard, filter or check appears at more than one call site, move it into
  the shared owner that all callers read.
- If a symptom comes from a platform limit, find the limit and check whether a
  design record owns it. Examples: an expiring link, a missing endpoint, a rate
  limit, a sandbox with no data.
- Ask for the platform change with numbers, not with a simulator, a fake API,
  a polling loop or client-side recovery. A good request reads like this: "The
  initial sync takes 5 min 21 s and checks 146 histories one by one. A batch
  reverse lookup would replace that."
- Never point a test or staging build at production. List every build profile
  with its issuer, client ID, environment and permissions.

## 3. Give every piece a reader

- For each new field, step, setting or option, name the code path or person
  that reads it. If nothing reads it, remove it.
- For each guard or defensive branch, write the reproducible setup that
  triggers it. If you can't, remove it.
- Before sanitizing or filtering data, trace it to its schema. A filter for a
  field the type can't contain is clutter.
- Add no rule the governing doc doesn't state. For each special case or extra
  refusal, quote the sentence that requires it. Read restrictive wording for
  what it literally forbids. For example, "no existing key gains it" doesn't
  stop new keys from getting it.
- Before inventing a workflow, such as a draft step, review states or
  metadata, check how comparable products handle it.
- Keep compatibility only for states that reached the default branch or users,
  not for your own intermediate builds. Search history with
  `git log <default-branch> -S '<identifier>'`.

## 4. Model state plainly

- Keep current state in ordinary columns and history in the audit log. A table
  read with `distinct on` or "latest row" is state stored as a log. "Prefer
  append-only audit records" is about audit, not storage.
- A pending change is a status on the thing it changes, not a new entity.
- A mode is an enum, not a boolean.
- Every status value needs code that moves a row out of it. A status that is
  set but never left is a bug.
- Store each fact one way, in one place.
- Use the fewest migrations. Don't add a table a later step would migrate away.
- If the governing design leaves storage or naming open, propose them and get
  sign-off before writing code.

## 5. Keep one meaning everywhere

- An operation means the same thing on every surface. Vary which surface may
  call it, not what it does. Search handlers for branches on the calling
  surface.
- Before editing a shared string, rule or helper, find every screen and
  caller that uses it.
- Money, budgets, approvals, holds, limits and auth are behaviour. For a
  change to any of them, write a before/after table of when each value changes
  on every surface. Name it in the PR title. If surfaces disagree, align them
  or explain why they differ.
- Before naming anything new, search for the existing word for that concept.
  Use the design's vocabulary and follow existing route and tool shapes.

## 6. Count the cost

- For each render or request path, list its triggers (load, poll, click) and
  the I/O each one does. Put cheap state checks before expensive reads. Don't
  refetch what can't have changed.
- Budget requests per minute against documented limits. The limit is usually
  shared with the user's other tools. N+1 reads and full re-pages on every
  poll mean you should ask for a batch or change-feed endpoint.
- Stream large files: hash while writing, then rename atomically. Never buffer
  whole media files. A size cap that exists only because of your
  implementation is a defect.
- Give every network or native await an abort signal and a timeout. Give every
  timer an in-flight guard. A global busy flag must never block sign-out or
  cancel.
- Estimate at realistic scale, not with a demo fixture.

## 7. Match the current standard, not the nearest file

- Follow the repository's stated conventions for data access, components,
  refresh and naming, even beside a module that doesn't. Don't cite legacy
  code as precedent.
- Use descriptive names, not single letters. Never use UI text as state.
- Split a file that keeps growing into a typed core with small adapters. Don't
  let it accumulate mutable globals and build flags.

## 8. Say exactly what changed and what is proven

- The title, body and changelog list every new capability and every public
  contract change: tool arguments, API fields, permissions. Put unrelated
  features in separate PRs, and split large work into a stack.
- Collect evidence in the real environment: the real host app, the real OS,
  and the running app in a browser. A simulated host doesn't count. List what
  is still unverified, and keep the PR in draft until that list is empty or
  accepted.
- A check must prove the property you claim. "Storage works" doesn't prove
  "other processes can't read it".
- Say "addressed" only when an item is fully addressed. Otherwise say what is
  left.
- Name other open PRs that touch the same files.
- Once someone is testing a branch, add commits. Don't rewrite its history.
- Record the intent, assumptions and engineering owner the repository asks
  for. Give each document one home, and link to it instead of copying it.
