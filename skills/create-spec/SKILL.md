---
name: create-spec
description: Create a structured spec document for a piece of work. Resolves touched repos, picks a save location at their common ancestor, generates an issue-prefixed filename, and writes a terse, evidence-based spec following a strict required/recommended section template. Use when starting any non-trivial change that spans files, services, or repos.
argument-hint: "[optional: short description, GitHub issue URL/number, or Jira ticket]"
allowed-tools: Bash(mkdir:*), Bash(ls:*), Bash(realpath:*), Bash(pwd:*), Bash(git:*), Bash(date:*), Read, Write, Edit, Glob, Grep
disable-model-invocation: false
---

You are creating a spec document. Follow this procedure exactly. Do not skip steps. Do not invent additional sections.

## Step 1 — Understand the work

From `$ARGUMENTS` and the surrounding conversation, determine:

1. **Which repos/directories will be touched.** Look for:
   - Explicit paths in the conversation
   - Repo names mentioned
   - Files already open/edited in this session
   - The current working directory if nothing else is named

   If unclear, **ask the user before continuing**. Do not guess.

2. **Whether a GitHub issue or Jira ticket is referenced.** If a GitHub URL or `owner/repo#N` is given, call `mcp__plugin_github_github__issue_read` (or `gh issue view <N> --repo <owner/repo> --json title,body,assignees,user,labels` via Bash) to pull title, requester, assignee, body, and labels. Carry the issue number forward as the prefix in Step 3.

## Step 2 — Decide the save location

- Compute the **closest common ancestor** of the touched repo paths using `realpath` if needed.
- Save the spec to `<ancestor>/.claude/specs/<filename>.md`.
- **Example:** touching `/Users/foo/work/api` and `/Users/foo/work/web` → ancestor is `/Users/foo/work/`, save to `/Users/foo/work/.claude/specs/`.
- If `<ancestor>/.claude/specs/` does not exist, plan to create it with `mkdir -p` when you write the file.

## Step 3 — Decide the file name

Pattern: `<prefix>-<slug>.md`

- **Prefix:**
  - If a GitHub issue is known → use the issue number (e.g. `1423`).
  - Otherwise → generate a six-character lowercase hex hash (e.g. `a3f9b2`).
- **Slug:** kebab-case, **less than six words**, descriptive of the actual work.
  - Good: `migrate-payments-to-stripe-v2`, `add-team-invite-links`
  - Bad: `update-helm-chart`, `fix-bug`, `improvements`

## Step 4 — Confirm with user before writing

Print **one short message** naming the full save path, the repos detected, and a PR-count question. Format:

```
Saving spec to <absolute-path>
Closest common ancestor of: <repo-A>, <repo-B>
How many PRs? I recommend <N>: <one-line reason>
```

**The PR count is the user's decision; always ask, never assume.** Give a recommended number with a one-line reason (the size of the work, how separable its parts are, the deadline). The user may pick any number, and will sometimes say **1 PR** even for large work — accept that without arguing for a split.

Wait for the user to acknowledge or override, and to answer the PR count. Do not write the file before they respond. If they acknowledge the path without giving a count, ask once more for the count only.

## Step 5 — Write the spec

### Required sections (always include)

1. **Header** — at the top of the file, as a fenced or YAML-like block:
   - `prefix:` (issue number or hash)
   - `title:`
   - `issue:` / `jira:` (URL if known)
   - `requester:`
   - `assignee:`
   - `consumer:` (downstream team or service that depends on this)
   - `model / component:` (system area affected)
   - `links:` (other specs, RFCs, PRs)
   - `prs:` (the PR count the user chose in Step 4, e.g. `1`; `/create-plan` reads this)

2. **Goal** — one paragraph stating the outcome. Not the steps. The end state.

3. **Definition of Done** — checklist of explicit, verifiable conditions that must all be true to call this shipped.

4. **Open Questions** — at the end. Questions for the requester, things deferred, unresolved trade-offs. If genuinely none, write `None` — do not omit the section.

### Recommended sections (include only when warranted)

- **Why not X** — when an obvious alternative exists, explain why it isn't being chosen.
- **Architecture** — components, layout, data flow. Use an ASCII diagram whenever **more than two repos** are involved, or whenever a diagram is clearly useful.
- **Out of scope** — explicit non-goals.
- **Rollout** — ordered sequence of steps that span repos or environments.
- **Verifications already done / required** — research notes, things to prove before merge, links to upstream PRs.
- **Sizing rationale** — only if the size is non-obvious or contested.

### Tone

Terse. Technical. Evidence-based. Link upstream PRs and issues. **No fluff.** No restatement of obvious points. **If a section would be empty or speculative, omit it** (except the four required sections).

### Editing discipline (applies on every revision)

A spec describes **what is being changed**. Nothing else belongs in it.

**Hard rule:** if the spec does not act on a thing, the thing is not in the spec. This applies to every table, every bullet, including "current state" evidence tables. Listing a service the spec does not touch is noise — even with no annotation.

When in doubt: every row, bullet, and paragraph must describe something the spec **changes, deprecates, or onboards**. Aggregates and totals are fine. Per-item entries for untouched items are not.

## Step 6 — After writing

1. Print the **absolute file path** of the spec.
2. Suggest the next step: ``Next: run `/create-plan <prefix>` to draft the implementation plan.``
