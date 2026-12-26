# swarm-kit

Claude Code skills that carry a piece of work from an idea to an open pull request.

```
/design-idea ─ /create-spec ─ /create-plan ─ /execute-plan ─ /panel-review ─ open PR
└──────────────────────────────── /swarm ────────────────────────────────┘
```

| Skill | What it does |
| --- | --- |
| `/design-idea` | Turns a product idea into a production-fidelity mockup artifact, grounded in the real code and page, covering desktop, phone and every state. |
| `/create-spec` | Writes a terse, evidence-based spec to `.claude/specs/`, with a Goal, a Definition of Done and the PR count you choose. |
| `/create-plan` | Turns a spec into a phased, checkbox-driven plan in `.claude/plans/`, with an execution strategy. |
| `/execute-plan` | Runs the plan, either one phase at a time or as an orchestrator with parallel subagents, with a model chosen for each agent. |
| `/panel-review` | Reviews a branch with independent reviewers on different models, one lens each; a second agent tries to refute every finding. Report only. |
| `/swarm` | Sizes an objective, chains the skills above, verifies each piece of work with a different model, and stops for two approvals: the roster, and before the PR. |

Each skill works on its own. `/swarm` never merges.

## Install

```
/plugin marketplace add virenkhandal/swarm-kit
/plugin install swarm-kit@swarm-kit
```

Start a new session afterwards. If a skill name collides with one you already have, call it with the prefix, for example `/swarm-kit:swarm`.

## Notes

- Written for Claude Code. The skills use its subagents, per-agent model selection, worktrees and question prompts.
- `/design-idea` publishes through the Claude artifacts connector.
- Specs and plans are working files under `.claude/specs` and `.claude/plans`. The skills never commit them.
- Project rules come from the repo's `CLAUDE.md` / `AGENTS.md`. Name a skill there for plan review, debugging, code review or opening PRs and `/swarm` uses it for that step.
- `/design-idea` reads a design section in those files, or a skill named `design-idea-<project>`, for a project's tokens and conventions.
