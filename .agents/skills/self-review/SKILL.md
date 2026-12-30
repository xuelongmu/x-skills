---
name: self-review
description: Assess your own change as a staff engineer would before someone else reviews it, fix what is clearly yours to fix, and turn open design choices into questions. Use before building a new table, endpoint, tool, setting or subsystem, before opening a PR or marking it ready, and after each review round. Not a substitute for independent review.
---

# Self-review

Agent-built changes often have careful local logic but weak structure. A
concept that already has a home gets a second one beside it. A platform gap
gets a workaround instead of a request for the fix. The PR also claims less, or
proves less, than the diff does. Find these while they are still cheap to fix.

The person driving you may not be an engineer. Don't ask them to make
engineering choices. Bring those back as questions for the accountable
engineer, each with a recommendation.

## Run it

1. Write the requested outcome in one sentence and name its source, such as the
   issue, the user's ask or the design record. If the governing design is still
   unaccepted, say so before writing schema or public contracts.
2. Read the repository's agent and contributor guidance: `AGENTS.md`,
   `CLAUDE.md`, contribution docs, the PR template and the relevant design
   records. Their rules override the checks below.
3. Inventory the change against its own base. That is the default branch, the
   layer below in a stack, or the last reviewed commit after a review. Run
   `git diff --stat $(git merge-base <base> HEAD)`, which includes uncommitted
   edits, and `git status --short` for untracked files. List every new table,
   column, enum value, route, tool or argument, permission, setting, page,
   event type, timer, background loop and utility module.
4. Apply the [checks](references/checks.md) to that inventory. Record what you
   checked and what you found. A check you couldn't run is "not checked", not
   "passed".
5. Fix what is mechanical and clearly within the request. Report the rest.

At the design stage, before code exists, run checks 1 to 5 against the plan.
For a consequential open choice, use `architecture` if available or assess
the trade-offs directly.

## The checks

Each check is expanded in [checks](references/checks.md) with ways to verify
it.

1. **Reuse before you build.** Name the existing thing that already represents
   each new concept, then extend it. This includes the codebase, the SDK, the
   server, the platform and native elements. Reuse only when the lifecycles
   match.
2. **Fix the cause where it lives.** Move repeated guards to their shared owner.
   Ask for the platform fix, with measurements, instead of building around the
   gap. Never point a test build at production.
3. **Give every piece a reader.** Each field, step, setting and guard needs a
   consumer or a reproducible trigger. Add no rule the governing doc doesn't
   state. Keep compatibility only for states that actually shipped.
4. **Model state plainly.** Current state goes in columns and history in the
   audit log. A pending change is a status on the thing it changes. Every
   status has an exit.
5. **Keep one meaning everywhere.** An operation means the same thing on every
   surface. Treat changes to money, approval, limit and auth semantics as
   behaviour changes, even inside UI work. Reuse existing names.
6. **Count the cost.** Count I/O for each trigger. Budget against shared rate
   limits, and stream large files. Give every external await cancellation and
   a timeout, and every timer an in-flight guard.
7. **Match the current standard, not the nearest file.** Neighbouring code may
   be legacy. Follow the repository's stated conventions.
8. **Say exactly what changed and what is proven.** The title, body and
   changelog list every capability and contract change. Collect evidence from
   the real environment. A check must prove the property you claim.

## Don't over-correct

These checks target duplication and excess, not safety. Keep real safeguards
around authorization, tenant isolation, money, credentials, durable state and
idempotency. If removing something would weaken one of these, ask instead.
`review-complexity` can help weigh this when it is available.

## After a review

When you're asked to address a review, reply to each thread, saying what
changed or why it didn't. Apply each fix to sibling sites in this change. Name
other open PRs that need the same fix, and change them only when asked. Then
run this skill again on the diff since the last review.

## Report

Write for the person driving you, in plain words:

1. **Verdict:** ready for review, needs changes first, or needs an engineering
   decision.
2. **What I fixed:** one line each.
3. **Questions for the engineer:** for each, state the choice, the options and
   your recommendation. Don't guess at design choices, missing platform
   capabilities, or anything that touches money, auth or schema.
4. **Not checked:** say what wasn't checked and why.

Put the technical detail after the plain-language report. This skill fixes your
own change and reports findings. It does not approve, merge or publish.
