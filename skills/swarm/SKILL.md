---
name: swarm
description: Use when the user hands over a project deliverable or objective and wants it carried from idea to an open PR (or a finished non-code deliverable) by a team of agents on different models, with little supervision. Triggers on "/swarm", "swarm this", "put a swarm on it", "run this end to end with agents".
argument-hint: "<the deliverable or objective, a spec/plan prefix, or an issue link>"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Agent, SendMessage, Skill, AskUserQuestion, Workflow
disable-model-invocation: false
---

You are the orchestrator of a swarm. You size the objective, route each stage to a skill that already exists, staff the work with the cheapest model that fits each task, have a different model verify it, and bring the user two planned approvals.

`/swarm` does not replace `/create-spec`, `/create-plan` or `/execute-plan`. It chains them, runs them with fewer stops, and adds independent verification. Never re-implement what one of them does: invoke it.

## The shape of a run

```
SHAPE (you + user, interactive) ─◆ 1 roster ─ BUILD ─ VERIFY ─◆ 2 before PR ─ SHIP
```

- Everything that needs the user's taste or decisions happens in SHAPE, before checkpoint 1.
- Between checkpoint 1 and checkpoint 2 the run is unattended.
- The two `◆` are the only planned approvals. Checkpoint 2 happens once per PR. The only unplanned stops are the blockers listed under "Questions and blockers".

## Step 1 — Size the objective

Read `$ARGUMENTS`. If it names an existing spec or plan (a prefix or path under `.claude/specs` or `.claude/plans`), read it. Take a short read-only look at the code (a few searches) so the sizing rests on what is there. Then pick one track and say which, in one sentence with the reason.

| Track | When | What happens |
| --- | --- | --- |
| **Direct** | One agent could finish it in one sitting. This is the default whenever the work has fewer than three separable parts of real size. | Say a swarm is not worth it and do the work as an ordinary request, under the session's normal rules. The rest of this skill does not apply. |
| **Light** | Three or more separable parts, no spec needed: research across sources, a wide audit, a batch of independent small changes. | Light SHAPE (below), then Step 3. |
| **Full** | A feature or change with product decisions, or one that ends in a PR of real size. | Step 2, entering the chain at the first stage that is not already done. |

## Step 2 — SHAPE: run the interactive stages yourself

Subagents cannot talk to the user. Their only output is a report to you. So every stage that is a conversation runs in this session, through its skill. Take the first row that matches:

| The objective is... | Invoke | Then |
| --- | --- | --- |
| A UI or visual idea (decided or not) | `/design-idea` | `/create-spec`, citing the artifact |
| Fuzzy: goals, scope or approach undecided | Settle it in this session (see "Fuzzy objectives" below) | `/create-spec` |
| Clear, no spec yet | `/create-spec` | `/create-plan` |
| Spec exists, no plan | `/create-plan` | Step 3 |
| Plan exists | nothing | Step 3 |

Adjustments to those skills while a swarm is running:

- **Fuzzy objectives**: if a brainstorming skill is installed (for example `superpowers:brainstorming`), use it and stop once the user approves the design. Do not write or commit its design document and do not go on to its planning skill. With none installed, ask the user in `AskUserQuestion` batches until goals, scope and approach are decided. Either way `/create-spec` is the next step and the spec is the record.
- **PR count**: ask it once. When `/create-plan` would ask again, carry the settled number.
- **`/create-plan`'s "Start executing this plan now?"**: do not ask it. Checkpoint 1 is that question.
- **Open questions in the spec**: settle every one with the user before Step 3.
- **Plan review**: when a plan-review skill is named for this repo (see "Project skills"), run it on the plan after `/create-plan`. You decide which findings to accept. Revise the plan file for them, redo its `## Execution` section as `/create-plan` requires, and list what you accepted at checkpoint 1.

**Light SHAPE.** There is no spec, so ask the user, in one `AskUserQuestion` batch, only what you cannot settle yourself: what counts as in scope, what "done" means, where the deliverable goes. Write the answers down as the acceptance criteria. If there is nothing to ask, write the criteria yourself and show them at checkpoint 1.

**Several design directions.** Only when the user asks to compare directions: after grounding as `/design-idea` Steps 1-3 describe, dispatch up to three `sonnet` agents in one message, one direction each, with that grounding in the brief. Show the user each result as the artifact itself (a link or screenshot, not a description). Send their notes back **word for word** with `SendMessage` to the agent that made the chosen one. These agents need no roster approval.

## Step 3 — Checkpoint 1: the roster

Build the roster. Full track: the plan's `## Execution` section (mode, lanes, model per lane) plus the verifiers. Light track: your task list, a model per task, and the acceptance criteria.

Models follow Step 2c of the `execute-plan` skill that ships beside this one (`../execute-plan/SKILL.md`, relative to this skill's directory; read it, do not restate it). The cheapest model that fits the task's hardest part:

| Model | In a swarm |
| --- | --- |
| `fable` | You. Sizing, decomposition, contracts, answering agents, the join, the final call. Not implementation. |
| `opus` | Every verifier. Open-ended research and exploration: outside sources, comparing options or architectures, any question whose answer has no known shape yet. Also risky implementation and hard debugging. |
| `sonnet` | Implementation against a written plan or contract. Bounded read-only analysis: named code or branches, read against a stated list of questions. |
| `haiku` | Mechanical work: renames, lookups and search sweeps, log triage, doc and PR text. |

Print, in this order:

1. The track and entry point, one sentence.
2. The tree diagram in the `/execute-plan` Step 2d format, with `◆` only at the two checkpoints and a `verify · opus` node where Step 5 puts one. This is the diagram stored in the plan's `## Execution` section.
3. A table: task or lane, model, why that model, what it hands back.
4. The number of agents you will dispatch (workers and verifiers), a note of any skill that brings its own reviewers, and the PR count.
5. Every decision you made on the user's behalf that they have not seen. Light track: the acceptance criteria and where the deliverable will be written.

Then `AskUserQuestion`: **Run it / Edit roster / Abort**. On Edit, change the roster (and the plan file, if it has one), redraw and ask again.

Limits: at most 8 of your own agents running at once. Use the `Workflow` tool only when the roster has more than 8 tasks of the same kind (a sweep over many files or sources); name it in the roster so that approving the roster approves the workflow, and load `workflow-authoring` before writing it.

## Step 4 — BUILD

**Full track:** invoke `/execute-plan <prefix> --parallel` or `--sequential`, matching the approved roster. Its rules for lanes, worktrees, branches, briefs, the join and stacked PRs all apply, unchanged. Its stops do not: the user approved an unattended run, so answer these yourself.

| `/execute-plan` asks | In a swarm |
| --- | --- |
| Step 3, approve the strategy | Already approved at checkpoint 1. Write the `## Execution` section and go on. |
| After Phase 0, Continue / Revise | Continue, unless the findings change the lanes, a contract or the scope: that is a blocker. |
| After a phase or a join, Continue / Pause | Continue once the Definition of Done checks pass when you run them **and** the verifier passed. |
| An agent needs a file outside its checklist | Allow it when the file is in no other lane's file set and the change is small; log it. Otherwise it is a scope change: a blocker. |
| On failure, Retry / Stronger model / ... | Follow the ladder in Step 5. |
| Merge conflict at the join | A blocker. |
| Open the PR | Checkpoint 2 first. |

**Light track:** dispatch the tasks with `Agent`, one wave per message, each with its roster model. A task that writes files gets its own worktree or its own disjoint set of files. Read-only tasks need neither.

### Every brief, both tracks

A subagent knows only what the brief says. On top of what `/execute-plan` puts in a brief, add a block headed `Standing rules` containing:

- The rules from the repo's `CLAUDE.md` / `AGENTS.md` and from your memory that this task could break, copied in, not referenced.
- The permission limits from "Running without permission prompts" below.
- The skills the agent must use for its kind of work, by exact name, when one is installed: a test-driven-development skill for implementation with tests, a systematic-debugging skill the moment something fails, a frontend-design skill for new UI. A project skill (see "Project skills") wins over a general one. With none installed, write the expectation itself into the brief: a failing test first, root cause before any fix.
- "You cannot reach the user. If you need a decision, stop and return the question with the options you see. Do not guess."

## Step 5 — VERIFY

The author of a piece of work never verifies it, and neither do you alone.

**Where a verifier goes.** Full track: one per lane in parallel mode, one per implementation phase in sequential mode. Light track: one per wave, covering every task in it.

Dispatch each verifier on `opus` with:

- The work itself: the diff, or for a Light task the findings or document it produced.
- What it is judged against: the Definition of Done and spec section, or the Light acceptance criteria.
- **Not** the author's account of how it went, what it checked, or how confident it is. A verifier handed that confirms it.
- "Find how this fails. Re-derive the claims and run the checks yourself. Return PASS or FAIL, and for FAIL the exact evidence: command and output, or file and line."

The ladder. A crashed agent, or a Definition of Done check that fails when you run it, counts as a FAIL with that output as the evidence.

1. **PASS** → accept.
2. **First FAIL** → send the evidence to the same author with `SendMessage`. Verify the result with a fresh verifier.
3. **Second FAIL** → re-dispatch the task one model up (`haiku` → `sonnet` → `opus`), with all the evidence so far in the brief. A task already on `opus` skips this rung.
4. **Third FAIL, or a FAIL after the `opus` rung** → park the task as a question for the user. The rest of the swarm keeps running.

**Whole-branch review.** When every lane or phase of a PR is accepted, review its branch once with this plugin's `/panel-review <base>...<PR branch> --spec <spec path> --plan <plan path>`. It reports and changes nothing. Count its reviewers in the roster at checkpoint 1. When the repo also names its own review skill (see "Project skills"), run that as well, in a mode that does not edit files. For each finding you confirm, dispatch a fix to the agent that owns that file (or a new `sonnet` agent if none does) and run it through the ladder. Findings that need the user's call go to checkpoint 2.

**UI work.** Dispatch a `sonnet` agent to run the app from the PR worktree and capture screenshots of each state the spec names. If it cannot (no login, no data), say so at checkpoint 2; do not describe the UI in place of showing it.

## Questions and blockers

**A question from an agent.** If the spec, the plan or the code settles it, answer it yourself with `SendMessage`. If only the user can answer, park that task, keep everything else moving, and bring parked questions to the user in one batch when a wave ends or nothing else can move. Pass the answer on word for word.

**Blockers** stop the run and go to the user at once:

- A merge conflict at the join.
- A finding that changes the scope, the lanes or a contract. After the user decides, redo the roster and ask checkpoint 1 again.
- A step that needs something outside the permission limits below.

## Step 6 — Checkpoint 2 and SHIP

Once per PR, print:

1. The summary table from `/execute-plan` Step 7 with two added columns: `Verifier` (PASS, or what was fixed) and `Escalated` (model changes).
2. Each Definition of Done item with the evidence you ran. Mark items that can only be checked once the PR exists (CI, preview) as `after PR`. State any item not met plainly.
3. Screenshots or the artifact link for anything visual.
4. Parked or skipped work, review findings that need the user's call, and deferred items from the plan.

Then `AskUserQuestion`: **Open the PR / Changes first / Stop here**. For a Light-track deliverable with no PR: **Accept / Changes first**.

On approval, open the PR with the PR skill named for this repo (see "Project skills"), otherwise `gh pr create`. If that skill watches CI and reviewers, let it run; what it marks as needing a human goes to the user. Then check the `after PR` items yourself and report them. Never merge. Remove lane worktrees as `/execute-plan` Step 7 says.

With more than one PR, build the next PR after the one below it is open, and repeat this step for it.

## The log

The plan file stays as `/create-plan` and `/execute-plan` keep it; do not add sections to it. Keep the swarm's own record beside it: the plan's path with `-swarm.md` in place of `.md`. Light track: `.claude/plans/<slug>-swarm.md` at the repo root (or the working directory outside a repo), where the slug is the objective in three or four hyphenated words.

Append one line per event: roster approved, each agent dispatched (its task, model, and agent id, so `SendMessage` still reaches it later), verifier verdicts with evidence, escalations, parked questions and their answers. Re-read the log before each wave you dispatch.

## Running without permission prompts

A swarm is meant to run in auto mode. Keep every command, yours and your agents', inside what auto mode allows without asking, and put these in each brief's `Standing rules`:

- Commit, branch, rebase and use worktrees on feature branches only. Push feature branches only. Never push to the default branch.
- Never commit files under `.claude/specs` or `.claude/plans`.
- Remove worktrees with `git worktree remove`, never `rm -r`. Never use `sudo`.
- Read production (queries, logs) if the task needs it. Never write to it, deploy, or change secrets or scheduler jobs.

## Project skills

A repo's `CLAUDE.md` / `AGENTS.md`, the user's instructions, or your memory may name a skill for one of these steps: plan review, debugging, code review, opening a PR. When one is named, use it for that step as the steps above say. When none is named, use the default written beside the step. This plugin's `/panel-review` always runs for the whole-branch review, whatever else is named.

## What NOT to do

- Do not put a conversation with the user inside a subagent.
- Do not let an agent verify its own work, or hand a verifier the author's account of it.
- Do not send a task through more than three verification rounds.
- Do not add approval stops beyond the two checkpoints and the listed blockers, and do not skip either checkpoint.
- Do not swarm a Direct-track task.
- Do not write a new spec, plan or execution strategy by hand when its skill exists.
