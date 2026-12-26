---
name: create-plan
description: Create a phased implementation plan from an existing spec. Locates the spec by path or prefix, mirrors its location into `.claude/plans/`, and writes a checkbox-driven plan broken into phases mapped onto the PR count the user chooses (asked every time; may be 1), with goals, diffs, definitions of done, deferred work, and risks, then recommends how to execute it (sequential, or an orchestrator with parallel subagents and a model per subagent) and offers to start. Use after `/create-spec` and before writing implementation code.
argument-hint: "<spec-prefix or full path to spec.md>"
allowed-tools: Bash(mkdir:*), Bash(ls:*), Bash(find:*), Bash(realpath:*), Bash(pwd:*), Bash(git:*), Bash(date:*), Read, Write, Edit, Glob, Grep, Skill, AskUserQuestion
disable-model-invocation: false
---

You are creating an implementation plan from a spec. Follow this procedure exactly. Do not skip steps. Do not invent additional sections.

## Step 1 — Locate the spec

`$ARGUMENTS` is either a full path to a spec file or just a prefix (issue number or hash).

- **If a full path is provided** → use it directly.
- **Otherwise** → search for `.claude/specs/` directories walking upward from `pwd`. Within each found directory, glob for `<prefix>-*.md`.
- **If no matching spec is found**, stop and tell the user:

  ```
  No spec matches "<argument>". Run /create-spec first.
  ```

- **Read the entire spec** before writing anything. The plan must be consistent with the spec's Goal, Definition of Done, and Out of Scope sections.

## Step 2 — Decide the save location

Mirror the spec's directory but replace `specs` with `plans`. The filename matches the spec exactly.

- **Example:** spec at `/Users/home/.claude/specs/173-migrate-payments-to-stripe-v2.md` → plan at `/Users/home/.claude/plans/173-migrate-payments-to-stripe-v2.md`.

Print the **absolute path** and the **relative path** (from `pwd`), and in the same message settle the **PR count**:

- **The spec header has `prs:`** → state it and ask the user to confirm or change it: `Spec says <N> PR(s). Keep that?`
- **No `prs:` in the spec** → ask: `How many PRs? I recommend <N>: <one-line reason>`. Base the recommendation on the size of the work, how separable its parts are, and the deadline.

**The PR count is the user's decision; always ask, never assume.** The user may pick any number, and will sometimes say **1 PR** even for large work — accept that without arguing for a split.

Wait for the user to acknowledge or override the path and to answer the PR count. Do not write the plan before both are settled.

If `<ancestor>/.claude/plans/` does not exist, create it with `mkdir -p` when you write the file.

## Step 3 — Write the plan

### Header (always)

A YAML-like block at the top. Mirror the spec's header fields and add:

- `spec:` — **full absolute path to the spec**
- `description:` — one-line description of the work
- `prs:` — the PR count settled in Step 2

Keep `prefix`, `title`, `issue`, `requester`, `assignee`, `consumer`, `model / component`, `links` consistent with the spec.

### Phasing rules

Break the work into **phases**. Optimize for easy human review. **The number of PRs is the count the user chose in Step 2** — it is not derived from the number of phases.

- **Phase 0 — Pre-implementation.** Group all research, sanity tests, dev verification, etc. Multi-stage if needed: `Phase 0A`, `Phase 0B`. **Phase 0 ships no code.**
- **Group scaffolding / boilerplate into the earliest implementation phase.** Get directory layout, CI matrix entries, base config landed early so later work is pure feature work.
- **Map phases onto the chosen PR count.**
  - **As many PRs as phases** → each phase = one PR. Each phase should touch a disjoint set of files whenever possible, so several PRs can be open at once. **Estimated diff ≤ 400 lines per phase**; if larger, split the phase.
  - **Fewer PRs than phases (including 1 PR)** → phases are ordered stages on one branch, each ending in its own commit. Group consecutive phases into the chosen number of PRs and say which phases each PR carries. The 400-line limit does not apply; state the total estimated diff per PR instead. Do not add phases, PRs, or a "split if too large" risk to work around the user's count.
- In every phase's `**PR:**` field, name the PR it belongs to (e.g. `PR 1 of 1`). Put the `Open PR and test end-to-end` checkbox only in the **last phase of each PR**; earlier phases in that PR end with a `Commit` checkbox instead.

### Phase format

Use exactly this structure for each phase:

```markdown
## Phase N — <short name>

**PR:** PR <n> of <total> — _(link once opened)_
**Goal:** _(one-sentence description of what this phase delivers)_
**Estimated diff:** ~X lines across Y files

### Checklist
- [ ] `<path/to/file>` — <what is added / changed / removed>
- [ ] `<path/to/file>` — <what is added / changed / removed>
- [ ] ...
- [ ] Open PR and test end-to-end   ← last phase of a PR; otherwise `Commit`

### Definition of Done
- [ ] <explicit condition, e.g. "image published with tag vX.Y">
- [ ] <explicit condition, e.g. "CI green on `main`">
- [ ] <explicit condition, e.g. "endpoint returns expected shape">
- [ ] <explicit condition, e.g. "pod ready on cluster Y">

> **Note to implementing agent:** run `/compact` after this phase merges (or, when the next phase is in the same PR, after this phase is committed). Before compacting, retain in working notes:
> - <specific fact #1 the next phase needs (e.g. exact API signature, schema field name, env var, decision rationale)>
> - <specific fact #2 ...>
> - <specific fact #3 ...>
```

Every action gets a checkbox so the implementing agent can tick items off as they land.

**Compaction notes are mandatory and must be phase-specific.** Generic notes ("run /compact") are not enough — `/compact` lossy-summarizes the whole conversation, so the next phase loses prior-phase details unless they're explicitly carried in working notes. For every phase except the final one, list 3–6 concrete artifacts the *next* phase will need: exact function signatures, schema field names, response shapes, decision rationale, env vars introduced, CLI flag sets, file paths to recordings/fixtures, or rough edges that may resurface. Skip the note entirely on the final phase (label it as such, e.g. "this is the final phase — no `/compact` needed").

To decide what goes in a phase's compaction note: scan the **next phase's** Checklist and Definition of Done, and ask "what would I need to know from this phase to write that one without re-reading the source?" That set is what the note must preserve.

### Closing sections (after all phases)

Include only the ones that apply:

- **Deferred / post-rollout** — work explicitly split into a separate PR series.
- **Out of scope** — checkbox list for tracking; explicit non-goals carried over from the spec.
- **Risks to watch** — failure modes that could derail a phase, **each with a trigger condition** (e.g. "if migration backfill exceeds 30 min → abort and roll back").

### Execution section (always, last in the file)

End the plan with an `## Execution` section that says how the plan should be run. Derive it exactly as `/execute-plan` does: read the `execute-plan` skill that ships beside this one (`../execute-plan/SKILL.md`, relative to this skill's directory) Step 2 (2a lanes, 2b mode, 2c models, 2d diagram) and apply those rules to this plan. Do not restate or re-invent the rules here. The section contains, in order:

- **Mode:** `sequential` or `parallel`, with the one-sentence reason.
- **Diagram:** the horizontal tree from Step 2d, in a fenced block, at most 100 columns.
- **Lanes:** a table of lane, phases or checklist items, files in a few words, model, and why that model.
- **Contract:** what each parallel lane builds against, and where it is fixed (the spec section, or "after Phase 0").
- **Shared files:** files the orchestrator edits at the join.

This section is the one place a plan may name things a phase does not edit (shared files, contracts). When the phases change in a revision, redo this section.

## Step 4 — What NOT to include

- ❌ **No tests or long code snippets.** The plan describes what a phase does and its Definition of Done; the implementing agent writes the code.
- ❌ **No commentary blocks restating the spec.** Reference the spec by section instead (e.g. "see spec §Architecture").
- ❌ **No narrative summaries between phases.** A reviewer should be able to read one phase in isolation.
- ❌ **No prose where a checkbox will do.**
- ❌ **No "leave alone", "no-op", "keep as is" rows or bullets.**
- ❌ **If a phase doesn't touch a thing, the thing doesn't appear in the phase.** List untouched items once under "Deferred" if worth tracking; otherwise omit entirely.

### Editing discipline (applies on every revision)

**Hard rule:** A plan describes the work that the implementing agent will do. Anything else is noise.

- If a phase doesn't touch a thing, the thing doesn't appear in the phase.
- No "keep" row, no "skip" checkbox, no "for context" mention.
- **If a whole phase is dropped, renumber the remaining phases.**

## Step 5 — After writing

1. Print the **absolute file path** of the plan.
2. Print the **relative file path** (from `pwd`).
3. Remind the user:

   ```
   The implementing agent should tick checkboxes inline as work lands.
   Each phase ends with a /compact recommendation listing the specific facts to preserve for the next phase.
   ```

## Step 6 — Offer to start

1. Print the plan's Execution recommendation: the mode with its reason, the diagram, and the model for each lane or phase.
2. Use `AskUserQuestion` with one question, "Start executing this plan now?", and these options, the recommended mode first and marked "(Recommended)":
   - **Start, parallel** — this session orchestrates and subagents work the lanes shown in the diagram.
   - **Start, sequential** — one agent at a time works the phases in order.
   - **Not now** — stop here; the user will run `/execute-plan <prefix>` later.
3. On a start answer, invoke the `execute-plan` skill with `<prefix> --parallel` or `<prefix> --sequential`. The mode is then already decided: `/execute-plan` shows the diagram and goes on without asking for the mode again.
4. On "Not now", print: ``Next: run `/execute-plan <prefix>` when ready.``
