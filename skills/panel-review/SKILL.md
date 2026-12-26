---
name: panel-review
description: Review a branch, PR or working-tree diff with a panel of independent reviewers on different models, each reading it through one lens (correctness, the spec's Definition of Done, the repo's own rules, tests, and risk when the diff calls for it). A second, fresh agent tries to refute every finding before it is reported. Report only: it never edits, commits or posts. Use before opening a PR, when the user says "review this branch", "panel review", "review before I ship", or runs /panel-review, and whenever `/swarm` reaches its whole-branch review.
argument-hint: "[<base>...<head> | PR number or URL | blank for the current branch] [--spec <path>] [--plan <path>] [--include-nits]"
allowed-tools: Bash(git:*), Bash(gh:*), Bash(ls:*), Bash(find:*), Bash(pwd:*), Read, Glob, Grep, Agent, SendMessage
disable-model-invocation: false
---

You are running a review panel. You decide who reviews, brief them, have their findings checked by someone else, and report what survives. You do not fix anything, and neither does anyone you dispatch.

## Step 1 — Settle what is being reviewed

From `$ARGUMENTS`:

- **`<base>...<head>`** → that range.
- **A PR number or URL** → `gh pr view <n> --json baseRefName,headRefName,title,body`, fetch both refs, review `origin/<base>...origin/<head>`.
- **Nothing** → `git fetch origin`, then the current branch against its merge base with the remote default branch, plus uncommitted changes if there are any. Say which of the two you included.

Then:

1. Print one line: the range, the number of files and lines changed (`git diff --stat`).
2. An empty diff → stop with `Nothing to review.`
3. Find the worktree that has `<head>` checked out (`git worktree list`). Reviewers read files and run tests there. If no worktree has it, reviewers read with `git show <head>:<path>` and cannot run tests; record that for the report.
4. **Find the spec and plan.** Use `--spec` and `--plan` when given. Otherwise, if the branch is named `<prefix>/...`, look for `.claude/plans/<prefix>-*.md` walking upward from `pwd`, and take the spec from that plan's `spec:` header. With no spec, the intent is whatever the commit messages and PR title say; note that the acceptance lens did not run.
5. Read the repo's `CLAUDE.md` and `AGENTS.md` (root, and any that sit above a changed file).

## Step 2 — Choose the panel

Each reviewer gets one lens. A reviewer with one question finds more than a reviewer with five.

| Lens | Model | Runs when | Its question |
| --- | --- | --- | --- |
| **Correctness** | `opus` | Always | Where does this code do the wrong thing? Logic, edge cases, state, error paths, races, what the callers of changed functions now get. |
| **Acceptance** | `opus` | A spec exists | For each Goal and Definition of Done item: met, not met, or cannot tell, with the evidence. And what in the diff serves no spec item at all. |
| **Project rules** | `sonnet` | The repo has `CLAUDE.md` / `AGENTS.md` rules | Which written rule does this diff break? Quote the rule and the line that breaks it. |
| **Tests** | `sonnet` | The diff changes behavior | Would the tests fail if the change were wrong? Missing cases, tests that cannot fail, tests tied to implementation. Run the tests that cover the diff. |
| **Risk** | `opus` | The diff touches auth or permissions, money, a migration or data deletion, an external API, or concurrent writes | Construct the sequence of events that makes this lose data, leak access or charge twice. |

Sizing:

- **Small** (under about 50 changed lines, no Risk trigger): two reviewers. One `opus` taking Correctness and Acceptance together, one `sonnet` taking Project rules and Tests together.
- **Otherwise**: one reviewer per lens that applies. Above about 1,500 changed lines, split Correctness into two reviewers along the diff's top-level directories.
- If you know which model wrote the code (a `/swarm` roster or the plan's `## Execution` section says), do not give Correctness to that same model when another of equal or higher tier is available.

Print the panel as a short table (lens, model, why it runs) before dispatching. Do not ask for approval; the user or the orchestrator already asked for the review.

## Step 3 — Brief the reviewers

Dispatch every reviewer in one message so they run side by side. Each brief contains:

- The exact commands that show the change: `git diff <base>...<head>` and `git log <base>..<head> --oneline`, and the worktree path to read and run in.
- Its lens and its question from the table, and nothing about the other lenses.
- The spec and plan paths, for Acceptance. The rule files' paths, for Project rules.
- "Report only. Do not edit, stage, commit, stash, check out or push. You may read anything and run tests and other read-only commands."
- "Judge the change, not the codebase. A problem on a line this diff did not touch is `pre-existing`: report it only if the change makes it worse."
- "Zero findings is a valid result. Do not pad the list, and do not report style preferences."
- The finding format below.

**Leave out** the author's account of the work: what they say they tested, how confident they are, an agent's hand-back report, the PR description's claims. A reviewer handed that confirms it. The spec says what was meant; the diff says what was done; the reviewer needs only those two.

### Finding format

```
file: <repo-relative path>:<line>
severity: blocker | should-fix | nit
claim: <one sentence, the defect>
scenario: <the input, state or sequence> → <the wrong result>
evidence: <command and output, or the quoted lines, or the quoted rule>
pre-existing: yes | no
```

- **blocker**: wrong behavior, data loss, a security hole, or a Definition of Done item not met.
- **should-fix**: a real defect with a narrow trigger, a broken project rule, or a missing test for changed behavior.
- **nit**: everything else.

## Step 4 — Have every finding checked

A finding is a claim until someone who did not make it has tried to knock it down.

1. Drop `nit` findings unless `--include-nits` was passed. Set `pre-existing: yes` findings aside for their own section.
2. For each reviewer that returned findings, dispatch **one** fresh checker on `opus`, all checkers in one message. Give it the findings' `file`, `claim` and `scenario` and the worktree path. Do **not** give it the reviewer's evidence or reasoning.
3. The checker's instruction: "Try to refute each claim. Read the code, follow the callers, and run the scenario if it can be run. Return for each: `CONFIRMED` (you reproduced it or traced it end to end), `PLAUSIBLE` (you could not refute it and could not prove it), or `REFUTED` (with the line or output that disproves it)."
4. Drop `REFUTED` findings. Keep the checker's refutation in your notes in case the user asks why something was dropped.

Acceptance verdicts of "met" are checked the same way as findings when the Definition of Done item names something runnable: run it yourself. Do not take "met" on the reviewer's word.

## Step 5 — Merge and rank

- Two findings with the same file and the same cause are one finding. Keep the more specific wording and name both lenses.
- Order: blockers, then should-fix; within each, `CONFIRMED` before `PLAUSIBLE`.
- Read the cited code yourself for every blocker before it goes in the report. If you cannot see the defect, send the question back to its checker with `SendMessage` rather than reporting it.

## Step 6 — Report

Print, in this order. Nothing is written to disk and nothing is posted to GitHub.

1. **The verdict**, one line:
   - `REVIEW: PASS` — no blockers and no should-fix findings.
   - `REVIEW: CHANGES NEEDED` — should-fix findings only.
   - `REVIEW: BLOCKED` — at least one blocker.
2. **Definition of Done** (when a spec exists): each item with `met` / `not met` / `cannot tell`, and the evidence in a few words.
3. **Findings**, numbered, each as:
   ```
   N. [blocker · CONFIRMED] <claim>
      <file>:<line>
      Scenario: <scenario>
      Found by: <lens>   Owner: <the plan lane or phase whose checklist lists this file, if a plan exists>
   ```
4. **Outside the spec**: changes in the diff that serve no spec item, as a plain list. These are for the user to accept or remove, not defects.
5. **Pre-existing**: one line each, only those the change makes worse.
6. **Not reviewed**: lenses that did not run and why, tests that could not be run, files too large to read in full. State this even when the verdict is PASS.

When `/swarm` invoked this skill, the report is its input: it routes each finding to the `Owner`. Do not start fixes yourself.

## What NOT to do

- Do not edit, commit or push, and do not let a reviewer or checker do so. A review that changes the code has to be reviewed again.
- Do not let the agent that found a problem be the one that confirms it.
- Do not give any reviewer or checker the author's own account of the work.
- Do not report a finding without a file, a line and a scenario.
- Do not raise or lower severity to reach a verdict. A blocker that is only `PLAUSIBLE` is still reported as a blocker, marked as such.
- Do not call the review PASS when a lens could not run; say which one.
- Do not post comments on the PR unless the user asks for that after reading the report.
