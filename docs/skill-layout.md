# Skill source layout

Each [listed skill](../README.md#skills) lives under `.agents/skills/<skill>/`.
Codex discovers that tree directly. The `npx skills` installer exposes
complete directories to Claude Code through symlinks or Windows junctions.
There are no checked-in host links or duplicated implementations.

## Storage and installation contract

Use `npx skills` for installation, refresh, migration, and removal, following the
[README](../README.md).
Use the source filter shown there to scope updates.

The canonical directory is `.agents/skills` for project scope or
`~/.agents/skills` for global scope. Host links must include references, scripts,
and metadata. Removing only one host's link must preserve a canonical copy still
used by another host.

This topology was checked against `vercel-labs/skills` 1.5.23 at
[revision 435076e](https://github.com/vercel-labs/skills/tree/435076e78988e1e6ec40d00b0b1d76bdbbc5419a).

## Ownership audit

| Skills | Canonical ownership |
| --- | --- |
| architecture | One package handles open decisions and report-only proposal reviews. The requested outcome determines which guidance applies on both hosts. |
| capture-learning | The test or document that owns the behavior also owns the safeguard. |
| review-complexity | Simplification and comparison share the same requirement and safety checks. |
| self-review | The author checks their own change before handing it off. Architecture and complexity guidance are optional. |
| steward-research | Research handoffs preserve provenance and distinguish observation from reproduction. |

`.codex/skills` and `.claude/skills` are empty. Add a real host-specific variant
only when instructions or lifecycle meaningfully differ. Capability selection
alone does not require another implementation. Host-specific review approval
policies, browser tool-name catalogs, and sign-off labels are no longer embedded
in portable workflows. Any unavailable capability must be reported accurately;
it does not waive required evidence or authorization.

## Bundled resources

- `architecture/references/` contains design comparisons, decision surfaces,
  and review lenses. Both modes work without any other package.
- `capture-learning/references/` helps locate the owner of a safeguard.
  `self-review/references/` expands the author's checks.
- `review-complexity/references/comparative-review.md` applies only to comparisons
  of implementations of the same requirement. Both hosts use the same guidance.

Resolve all resources relative to the active skill directory. Store
executable helpers in `scripts/` and product metadata in `agents/openai.yaml`.
Every `SKILL.md` uses only Agent Skills standard frontmatter.

## Validation

Repository tests cover skill metadata, source layout, and bundled-resource
links. Installation, updates, host links, and removal belong to `npx skills`.
Review installation and migration guidance for accuracy without locking its
wording or command formatting in tests.

With Python 3.12 or later, Git, and `uv` available, run all checks from the
repository root. `uv` provides the test dependencies in an isolated environment:

```bash
uv run --no-project --with-requirements tests/requirements.txt python -B -m unittest discover -s tests -v
```

The layout audit discovers skill directories without a separate name inventory.
It calls the upstream [Agent Skills reference validator](https://github.com/agentskills/agentskills/tree/69ef37e9424c0a7ea9dd2293b559e43ec8176379/skills-ref),
pinned in `tests/requirements.txt`, for frontmatter and naming rules. Upstream
labels the library as a reference implementation for demonstration purposes;
review coverage when updating its revision. Small local checks cover YAML field
types that it does not enforce, canonical source ownership, and Codex
`agents/openai.yaml` metadata. PyYAML handles field types and Codex metadata.

To run only the upstream validator for one skill:

```bash
uv run --no-project --with-requirements tests/requirements.txt skills-ref validate .agents/skills/architecture
```

This standalone command does not run the local checks described above.

The resource audit relocates each skill on its own and checks relative links.
Optional skills may deepen an assessment, but no installation requires a sibling.

Use the [evaluation scenarios](skill-evaluation.md) for instruction behavior.
Compare completion, scope, unnecessary questions and checks, and justified
boundaries. Do not claim cross-model validation from phrase assertions.
