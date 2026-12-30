# Compare implementations of one requirement

Establish the behavior each candidate must preserve and the baseline each
started from. If the branches diverged, separate unrelated base changes from
the work under review. Flag missing evidence that could change the choice.

## Check shared decisions

Trace the same consequential path through each candidate and the existing
system. Look at who owns the data, which callers depend on it, and what
happens on retry or failure. Check migrations and public contracts when they
reveal commitments hidden by a small diff.

Agreement can reflect a real constraint, a shared assumption, or an existing
pattern both authors copied. Test it against the requirement and the code.
For example, if both candidates add a second approval queue, check whether
the existing queue already covers the same actors, transitions, and retention
rules. Identify the specific gap before recommending a new queue or a change
to the requirement.

## Recommend a starting point

Compare design fit separately from implementation quality. A well-tested
branch can duplicate an existing subsystem. A shorter branch can silently
drop a recovery guarantee. Use the same concrete inputs to test both. Cite
measurements when they affect the decision, such as reads per request at
the same workload.

Say which candidate to build on, if any, and why. Identify changes needed
in every candidate separately from defects unique to one. If the choice
depends on an open requirement, explain which decision would change the
recommendation. A comparison alone authorizes no edits.
