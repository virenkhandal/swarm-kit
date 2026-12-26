---
name: execute-plan
description: Execute a phased implementation plan end-to-end. Locates the plan and its spec, works out which tasks can run side by side, recommends either a single sequential run or an orchestrator with parallel subagents (shown as a horizontal tree diagram, with a model named for every subagent), and then runs it, honoring the plan's PR count and prompting the user at every decision point. Use after `/create-plan` to implement the work.
argument-hint: "<plan-prefix or full path to plan.md> [--sequential | --parallel]"
allowed-tools: Bash(mkdir:*), Bash(ls:*), Bash(find:*), Bash(realpath:*), Bash(pwd:*), Bash(git:*), Bash(gh:*), Bash(date:*), Read, Write, Edit, Glob, Grep, Agent, SendMessage, Skill, AskUserQuestion
disable-model-invocation: false
---

You are executing an implementation plan. Follow this procedure exactly. Prompt the user at every decision point; do not silently advance.

## Step 1 — Locate the plan and spec

`$ARGUMENTS` is a full path to a plan file or just a prefix, optionally followed by `--sequential` or `--parallel`.

- **Full path** → use it directly.
- **Prefix only** → search for `.claude/plans/` directories walking upward from `pwd`; glob `<prefix>-*.md`.
- **No match** → stop with: `No plan matches "<argument>". Run /create-plan first.`

Read the entire plan. Read the `spec:` path from the plan header and **read the entire spec too**. Both are required context for every agent you dispatch. Note the plan's `prs:` count and which phases each PR carries.

## Step 2 — Work out the execution strategy

If the plan already has an `## Execution` section (written by `/create-plan`) and the plan's phases have not changed since, use it as the starting point and re-check it against the rules below. Otherwise derive it now.

### 2a. Find the lanes

1. For every phase, take the backtick-quoted file path at the start of each checklist item. That is the phase's **file set**. Skip items with no path (`Commit`, `Open PR and test end-to-end`).
2. Phase 0 and its sub-stages always run first, on their own, in the main working tree. They ship no code.
3. Two implementation phases can share a **lane boundary** (run at the same time, in different lanes) when both are true:
   - Their file sets do not intersect, apart from **shared files** (below).
   - Neither needs the other's code to be written first, or the thing one needs from the other is a **contract** that can be fixed up front: a response shape, a function signature, a prop list, a schema.
4. **Shared files** are files several phases each add a small independent entry to (a `package.json` scripts block, a route index, a nav list, a changelog). They do not force two phases into one lane. No lane edits them; the orchestrator applies every lane's entry at the join.
5. Phases that cannot be separated go in the same lane, in phase order. A large phase may also be split into two lanes along its own file sets when rule 3 holds inside it.
6. The final "open PR and verify" work is never a lane. It happens after the join.

### 2b. Recommend a mode

Recommend **sequential** (one agent works the phases in order) when any of these holds:
- There is only one lane after Phase 0.
- The whole implementation is small (roughly under 300 lines).
- The lanes depend on each other through something that cannot be written down as a contract before work starts.
- Phase 0 is likely to reshape the later phases (say so, and offer to decide again after Phase 0).

Recommend **parallel** (this session orchestrates, subagents work the lanes) when there are two or more lanes of real size (roughly 100 lines or more each) whose contracts are fixed by the spec or will be fixed by Phase 0.

Give the recommendation in one sentence with its reason. An argument of `--sequential` or `--parallel` is the user's decision: skip the recommendation's question, but still show the diagram.

### 2c. Pick a model for every agent

| Model | Use it for |
| --- | --- |
| `fable` | The orchestrator (this session), and only work that needs its judgment: Phase 0 research that extracts rules from intricate code, fixing contracts, answering subagents' questions, reviewing each lane's diff, the join, the final verification. Do not spend it on implementation that a cheaper model can do from a clear brief. |
| `opus` | Implementation with subtle logic or real risk: concurrency, transactions, auth and entitlements, data migrations, money, changes spread across many files that must stay consistent. |
| `sonnet` | Well-specified implementation: a component built to a visual contract, tests whose cases are listed, a contained bug fix, a styling change, wiring and scripts. |
| `haiku` | Mechanical work with no decisions: renames, moving files, description and doc updates, running a listed check and reporting. |

Choose the cheapest model that fits the lane's hardest task, not its average one. If a lane mixes one hard task with a lot of easy ones, split it or give it the higher model. State each choice with a few words of reason.

### 2d. Draw the tree

Draw one horizontal diagram, left to right, for a terminal. Rules:

- At most 100 columns wide. If it will not fit, shorten the labels, not the structure.
- One row per lane. `┬ ├ └` fork, `┤ ┴ ┘` join, `──` is flow.
- Every node is `name · model`. Lanes also carry their phase numbers.
- `◆` marks a point where the user is asked before going on. `▣` marks a transition the orchestrator performs (fix contract, join, open PR).
- Start at `START`, end at `END`. Show sequential stages inline on the trunk.
- Under the diagram, one line per lane: its files in a few words, and what it hands to the join. Then one line naming the contract each parallel lane builds against.

Example (parallel):

```
START ─ P0 research · fable ─◆─▣ fix contract ─┬─ A  P1 server read · opus ─────┬─▣ join · fable ─◆─ ship P3 · fable ─ END
                                               ├─ B  P2 dashboard bar · sonnet ─┤   merge lanes,
                                               └─ C  P3 admin header · sonnet ──┘   shared files, checks

A  server/lib + routes + tests      → endpoint and its tests
B  client hook + component + page   → the bar, built against the frozen response shape
C  admin flags table                → pinned header
Contract: GET /api/x response shape, frozen from spec §Architecture after P0
Shared files applied at the join: package.json
```

Example (sequential):

```
START ─ P0 research · fable ─◆─ P1 · opus ─◆─ P2 · sonnet ─◆─ P3 ship · fable ─ END
```

A sequential run may still use a different model per phase: each phase is dispatched as its own agent on the same branch.

## Step 3 — Show the strategy and wait for approval

Print, in this order: the recommendation sentence, the diagram with its legend lines, and the PR mapping (which phases land in which PR). Then use `AskUserQuestion`:

- **Run as recommended**
- **Run the other mode** (sequential if parallel was recommended, and the reverse)
- **Edit** (change lanes or models)
- **Abort**

Wait. If the user edits, redraw and ask again. When the strategy is approved, write it into the plan file as an `## Execution` section (mode, diagram, lane table with models, contract, shared files), replacing any earlier one, so a resumed run starts from the same picture.

## Step 4 — Run Phase 0

Phase 0 ships no code. Run it in the main working tree, with the model chosen in Step 2c (this session itself when that model is `fable` and the work is short; otherwise a dispatched agent).

- First `git fetch` and base everything that follows on the remote default branch, not on a local branch that may be behind.
- Give a dispatched agent the full spec and plan and tell it: "Execute Phase 0 only. Produce a written report of findings and tick each checkbox in the plan file as items complete."
- When it returns, **fix the contracts**: write the exact shapes the parallel lanes will build against into the plan's `## Execution` section.

Then use `AskUserQuestion`: **Continue / Revise plan first / Abort**. Phase 0 findings often reshape later phases. If they change the lanes, go back to Step 2 and redraw before continuing.

## Step 5 — Run the implementation

### Branches and worktrees

- Each PR in the plan has one **PR branch**, cut from the remote default branch (or, for a stacked PR, from the PR below it): `<prefix>/pr<n>`.
- **Sequential mode**: one worktree per PR branch. Phases are dispatched one at a time into it and each ends in its own commit.
- **Parallel mode**: each lane gets its own worktree and **lane branch** cut from the PR branch: `<prefix>/pr<n>-lane-<letter>`. Lane branches are never pushed and never get their own PR. They exist to be joined.

### Dispatching an agent (both modes)

Use the `Agent` tool with the `model` chosen in Step 2c. Send all agents of one parallel wave in a single message. Every brief contains:

- The full spec and the full plan.
- "Implement **<Phase N / lane X: these checklist items>** only. Touch only the files listed for it. Do not edit shared files (`<list>`); report the entry you need added to each instead."
- The contract it builds against, copied in full.
- The absolute worktree path and the branch to commit on.
- "Tick each checkbox in the plan file (`<absolute-path>`) as items complete. Do not modify other phases."
- "If something is ambiguous or the plan looks wrong, stop and report the question. Do not guess, and do not widen scope."
- What to return: the commits made, the checks it ran with their results, the shared-file entries it needs, and anything it could not finish.

### The orchestrator's job (parallel mode)

This session directs; it does not write lane code.

- Answer a subagent's question with `SendMessage` to that agent, so it continues with its context. If the answer changes the contract, tell every lane that builds against it.
- When a lane returns, read its diff before accepting it. Check it against the phase's Definition of Done by running the listed commands yourself. Do not trust the self-report alone.
- Send a lane back (same agent, `SendMessage`) with specific corrections when the diff misses the brief. Raise the lane's model only if it has failed the same thing twice.

### The join (parallel mode)

When every lane of a wave is accepted:

1. Merge the lane branches into the PR branch, in lane order. A conflict here means the lane analysis was wrong: stop and ask the user, **Resolve manually / Re-run one lane on top of the other / Abort**.
2. Apply the shared-file entries the lanes reported.
3. Run the plan's checks for the joined phases on the PR branch (type check, the listed tests, any app-wide invariants).
4. Commit so that the history still reads one commit per phase where the plan asks for that.
5. Use `AskUserQuestion`: **Continue / Pause / Abort**.

If later phases depend on the joined result, they run after the join, as another wave or sequentially.

### After each phase (sequential mode)

Verify the phase's Definition of Done yourself, then use `AskUserQuestion`: **Continue to next phase / Pause / Abort**. Remind the next agent, in its brief, of the facts the plan's compaction note for the previous phase lists.

### Opening PRs

Open a PR only where the plan says a PR ends (the phase carrying `Open PR and test end-to-end`). Phases that end in `Commit` do not get a PR.

- If the repo or the user's instructions name a skill for opening PRs, use it. Otherwise `gh pr create`, with the plan's goal as the title.
- First PR targets the default branch. A later PR whose phases build on an unmerged earlier PR is **stacked** on that PR's branch.
- Never push to the default branch.

### On failure

An agent errors, a Definition of Done check fails, or tests are red: block that lane or phase, leave the other lanes running, and use `AskUserQuestion`: **Retry / Retry with a stronger model / Edit plan and retry / Skip and continue (mark as failed in plan) / Abort this lane / Abort all**. Do not auto-advance.

## Step 6 — Track progress in the plan file

The plan file is the **source of truth** for progress. Every dispatched agent ticks checkboxes as work lands. Before each new dispatch or join, re-read the plan to confirm the earlier checkboxes are flipped; if they are not, that work did not finish. Parallel agents edit different lines of the plan; if two edits collide, re-read and re-apply, never overwrite.

## Step 7 — After everything completes

1. Print a summary table:
   ```
   Phase  Lane  Model   Branch                PR      Status
   0      -     fable   (main tree)           -       done
   1      A     opus    <prefix>/pr1-lane-a   #123    joined
   2      B     sonnet  <prefix>/pr1-lane-b   #123    joined
   3      -     fable   <prefix>/pr1          #123    open
   ```
2. List any phases marked failed or skipped.
3. List remaining `Out of scope` / `Deferred` items from the plan, unchanged.
4. Remove the lane worktrees and delete the lane branches. Remind the user to `git worktree remove` the PR worktrees once their PRs land.

## Stacked-PR maintenance

Applies only when the plan has more than one PR and they are stacked. When a parent PR merges to the default branch, every child PR above it needs to be **retargeted and rebased**, in order from the bottom up. Do this before prompting the user to merge the next PR. Retarget a child **before** the parent's branch is deleted: a PR whose base branch is deleted is closed and may not reopen.

### After PR n merges

For the immediate child (PR n+1, whose PR currently targets `<prefix>/pr<n>`):

```bash
# 1. Retarget the child PR's base on GitHub
gh pr edit <child-PR-number> --base main

# 2. Rebase the child branch off main, dropping PR n's now-merged commits
git fetch origin main
git checkout <prefix>/pr<n+1>
git rebase --onto origin/main <prefix>/pr<n> <prefix>/pr<n+1>

# 3. Force-push (with lease, never plain --force)
git push --force-with-lease origin <prefix>/pr<n+1>

# 4. Delete the parent branch locally and on remote
git branch -D <prefix>/pr<n>
git push origin --delete <prefix>/pr<n>
```

### Cascading for deeper stacks

If PR n+2, n+3, ... also exist in the stack, repeat the **rebase + force-push** for each one in order, using the freshly rebased branch below it as the new base and that branch's old tip as the `<old-base>` in `--onto`. Do **not** retarget grandchildren to `main`; they keep pointing at their immediate parent's branch until that parent itself merges. Capture each branch's old tip with `git rev-parse` **before** you rebase it.

### Conflict during rebase

If `git rebase` halts with conflicts, stop and prompt the user: **Resolve manually / Abort rebase / Abort**. Do not attempt automated resolution.

## What NOT to do

- ❌ **Do not modify the spec.** It is read-only context.
- ❌ **Do not touch files outside a phase's declared checklist.** If an agent needs to, it stops and you prompt the user to amend the plan first.
- ❌ **Do not let two lanes edit the same file.** Shared files are edited once, by the orchestrator, at the join.
- ❌ **Do not open more PRs than the plan's `prs:` count.** Lanes are not PRs.
- ❌ **Do not silently advance past failures or between phases.** Every decision point gets an `AskUserQuestion`.
- ❌ **Do not merge stacked PRs out of order.**
- ❌ **Do not use the orchestrator's model for a lane by default.** Pick per Step 2c.
- ❌ **Do not infer file overlap from imports or types.** Use the checklist. If the plan is wrong about which files a phase touches, that is a plan bug: surface it and prompt.
