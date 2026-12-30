# x-skills

Portable workflow skills for Claude Code and Codex.

See the [changelog](CHANGELOG.md) for additions, behavior changes, and removals.

## Skills

| Skill | What it does | Claude Code | Codex | Source |
|---|---|---|---|---|
| orchestrate | Coordinate owners and verify that their work fits together | `/orchestrate` | `orchestrate` | canonical |
| steward-research | Trace claims to experiments and identify limits on reproduction | `/steward-research` | `steward-research` | canonical |
| capture-learning | Prevent a verified problem from recurring at its source | `/capture-learning` | `capture-learning` | canonical |
| review-change | Review a change or PR in a dedicated review phase against intent, design, and verification | `/review-change` | `review-change` | canonical |
| review-complexity | Audit or simplify overengineering, compare implementations of one requirement, or investigate complexity added by review fixes | `/review-complexity` | `review-complexity` | canonical |
| self-review | Assess your own change before someone else reviews it, fix what is in scope, and raise open design choices as questions | `/self-review` | `self-review` | canonical |
| design-architecture | Explore consequential system choices and recommend a repo-grounded architecture before implementation | `/design-architecture [decision]` | `design-architecture` | canonical |
| review-architecture | Assess implied commitments and risks before accepting a proposal | `/review-architecture [artifact]` | `review-architecture` | canonical |

Each skill can be installed independently.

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

Update installed skills from this repository in the intended scope.

```bash
npx skills@latest update --source xuelongmu/x-skills
```

Use `--global` for a global installation. For retired entries still present,
follow the removal steps below. Use **Install** to add new skills. Restart
the selected agents after refreshing.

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

See the [skill layout audit](docs/skill-layout.md) for source ownership and
validation.

## Design notes

Skills specify outcomes, meaningful constraints, and non-obvious operational
knowledge. Agents choose the method and proportionate verification. Supporting
references load only for the relevant mode or risk.

- Use design to choose an approach and architecture review to challenge a
  proposal. A recommendation leaves acceptance with the decision owner.
- Change review assesses readiness. Complexity review asks which parts of
  the implementation the requirement actually needs.
- Coordination keeps coupled decisions with one owner. Hosts supply the worker
  mechanics and the user sets the scope of delegation.
- A regression test can preserve a lesson on its own. Research handoffs must
  distinguish recorded observations from reproducible conclusions.

The review and learning workflows synthesize ideas from immutable snapshots of
[Compound Engineering](https://github.com/everyinc/compound-engineering-plugin/tree/5f5bc6b96518c69decdec955b353f49631f921da),
[Matt Pocock's skills](https://github.com/mattpocock/skills/tree/6654f6b60cd9d5be8b54c6fafe44346dabeb3b76),
and [Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills/tree/d2c37ef6225dd8726cdd369a8030307f48592d26).

Recurrence checks also draw on HumanLayer's
[design-control-loop](https://github.com/humanlayer/skills/blob/3c2629142c5d437428269b1b722b08c0b87f574d/plugins/design-control-loop/skills/design-control-loop/SKILL.md)
and [build-iterated-agentic-loop](https://github.com/humanlayer/skills/blob/3c2629142c5d437428269b1b722b08c0b87f574d/plugins/build-iterated-agentic-loop/skills/build-iterated-agentic-loop/SKILL.md).
These inform the guidance; they do not add an autonomous workflow.

See [evaluation scenarios](docs/skill-evaluation.md) for checking behavior after
instruction changes. Structural checks do not prove agent behavior.
