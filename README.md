# x-skills

Portable workflow skills for Claude Code and Codex.

See the [changelog](CHANGELOG.md) for additions, behavior changes, and removals.

## Skills

| Skill | What it does | Claude Code | Codex | Source |
|---|---|---|---|---|
| publish | Publish intended changes to a new or existing PR | `/publish` | `publish` | canonical |
| land | Carry requested landing through merge, or handle requested PR sharing to Slack | `/land` | `land` | canonical |
| orchestrate | Lead delegated tasks and workers toward a shared outcome | `/orchestrate` | `orchestrate` | canonical |
| steward-research | Audit or organize research for reproducibility and handoff | `/steward-research` | `steward-research` | canonical |
| capture-learning | Preserve a verified reusable constraint worth retaining to prevent recurrence | `/capture-learning` | `capture-learning` | canonical |
| review-change | Review a change or PR in a dedicated review phase against intent, design, and verification | `/review-change` | `review-change` | canonical |
| evaluate-skill | Author scenarios, compare skill conditions, and interpret benefit, regressions, and overhead | `/evaluate-skill` | `evaluate-skill` | canonical |
| review-complexity | Audit or simplify overengineering, compare implementations of one requirement, or investigate complexity added by review fixes | `/review-complexity` | `review-complexity` | canonical |
| design-architecture | Explore consequential system choices and recommend a repo-grounded architecture before implementation | `/design-architecture [decision]` | `design-architecture` | canonical |
| review-architecture | Review a design proposal or ADR draft and return an evidence-backed architecture verdict | `/review-architecture [artifact]` | `review-architecture` | canonical |

- `publish` stops after creating or updating the PR. Install `land` in the same
  scope for its shared PR workflow. The CLI does not install dependencies
  automatically.
- For CI fixes and review feedback without merging, use your host's native
  autofix feature where available or ask the agent to handle the specific fixes.
- `land` can publish a missing PR. Only a landing request authorizes merging.
- `land` includes the former `publish-slack` workflow. Ask it to share the PR in
  Slack to create a draft with the Vercel preview; ask explicitly to send when
  a draft is not desired.

## Setup

Use the [`npx skills`](https://github.com/vercel-labs/skills) CLI for all
installation, refresh, and removal operations. The repository has one populated
source subtree:

- `.agents/skills` contains host-neutral sources. The CLI stores one canonical
  copy in `.agents/skills` (project) or `~/.agents/skills` (global). Codex reads
  it directly; Claude Code receives a symlink or, on Windows, a junction.

### Install

Run the installer from the project where you want to use the skills:

```bash
npx skills@latest add xuelongmu/x-skills
```

The CLI discovers the repository's canonical skills and lets you choose the
skills, supported agents, and installation scope. Restart each selected agent
after installation.

### Refresh

Refresh installed skills and reconcile upstream deletions with:

```bash
npx skills@latest update
```

Choose the project, global, or combined scope when prompted, and confirm removal
of skills deleted upstream. The update command has no repository filter, so it
can update skills installed from other sources in the selected scope. It reports
new skills without installing them. To opt into a newly reported skill, run the
installer from the **Install** section again and select that skill. Restart each
selected agent after the refresh.

### Remove or migrate a legacy installation

Use the interactive removal command:

```bash
npx skills@latest remove
```

Project-local removal is the default. Add `--global` to remove a global
installation. Select only entries installed from this repository.

For the retired pre-rename entry, run this legacy cleanup separately:

```bash
npx skills@latest remove code-meta-reviewer
```

For a legacy installation, move any source checkout outside the agent's managed
skills directory before removal. The CLI handles managed copies and links
without deleting link targets. Then reinstall with the command in **Install**.

The `land` watcher is bundled at `scripts/land_watch.py`. Skills resolve bundled
resources relative to the active `SKILL.md`; run watcher commands from the PR
repository so `gh` resolves the correct repository.

See [the skill layout audit](docs/skill-layout.md) for migration scope,
intentional exceptions, CLI constraints, and duplication counts.

## Design notes

Skills specify outcomes, meaningful constraints, and non-obvious operational
knowledge. Agents choose the method and proportionate verification. Supporting
references load only for the relevant mode or risk.

- `publish` and `land` share publication and base synchronization guidance.
  Only `land` uses the PR watcher to verify readiness before merging.
- Required approvals, merge methods, and branch cleanup follow the target
  repository and user on every host. Base synchronization preserves shared
  history by default; an authorized rebase uses `--force-with-lease`.
- The watcher keeps its 30-second polling and 15-minute feedback grace defaults.
  Its [contract](.agents/skills/land/references/watcher.md) documents overrides,
  exit codes, and the validated head that must be passed to merging.
- When native autofix pushes a commit, `land` inspects the change and repeats
  validation on the new head without starting a second fix loop.
- Review and architecture skills preserve distinct user intents without
  requiring a fixed series of passes or reports. Missing optional sibling skills
  do not block assessment. Design recommendations do not create accepted ADRs.
- `orchestrate` owns host-neutral coordination judgment: task boundaries,
  dependencies, quiet progress handling, review scope, and checkpoint handoff.
  The same source is intended for Claude Code, Codex, and other skill-capable
  harnesses; it adapts to blocking, background, or non-resumable workers without
  requiring a particular tool API. `agents/openai.yaml` is optional Codex UI
  metadata, not an execution dependency. Other harnesses have not been runtime-tested.
  The skill does not authorize delegation or external changes beyond the user's
  request.
- Reusable learnings belong in their owning test, contract, runbook, or skill.
  Avoid general advice and duplicated rules.

The review and learning workflows synthesize ideas from immutable snapshots of
[Compound Engineering](https://github.com/everyinc/compound-engineering-plugin/tree/5f5bc6b96518c69decdec955b353f49631f921da),
[Matt Pocock's skills](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76),
and [Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills/tree/d2c37ef6225dd8726cdd369a8030307f48592d26).

Recurrence checks also draw on HumanLayer's
[design-control-loop](https://github.com/humanlayer/skills/blob/3c2629142c5d437428269b1b722b08c0b87f574d/plugins/design-control-loop/skills/design-control-loop/SKILL.md)
and [build-iterated-agentic-loop](https://github.com/humanlayer/skills/blob/3c2629142c5d437428269b1b722b08c0b87f574d/plugins/build-iterated-agentic-loop/skills/build-iterated-agentic-loop/SKILL.md).
These inform the guidance; they do not add an autonomous workflow.

Use [evaluate-skill](.agents/skills/evaluate-skill/SKILL.md) to design scenarios,
compare revisions, and measure discovery separately from instruction quality.
The [controlled scenarios](docs/controlled-scenarios.md) and bundled fixtures
support simulated decisions. The packet helper does not isolate or run models.

See [evaluation scenarios](docs/skill-evaluation.md) for checking behavior after
instruction changes. Structural checks do not prove agent behavior.
