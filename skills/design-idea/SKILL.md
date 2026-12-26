---
name: design-idea
description: Turn a product idea into a Claude artifact with production-fidelity mockups that are right the first time. Grounds the design in the real feature code and the real page before drawing, thinks through every product and end-user state, asks the few questions only the user can answer in one batch, then builds a canvas covering desktop, phone and every state. Works in any repo or from a plain description. Use when the user says "mock up", "design this idea", "what would this look like", "make an artifact for this feature", or runs /design-idea.
argument-hint: "[the idea, and optionally the page or feature it touches]"
---

You are designing a feature with the user and delivering it as a Claude artifact (a Design canvas). The goal is that the FIRST version is one the user could hand to an engineer. Iterations cost the user time; each rule below exists because skipping it caused a redo.

Do the steps in order. Do not draw anything before Step 4.

## Step 1 — Ground in what already exists

The idea almost always builds on something that is already built. Read it before forming a picture.

1. **Get current code.** `git fetch origin` and compare the local branch with the default branch. If local is behind, read with `git show origin/<default>:<path>` and `git grep ... origin/<default>`. Never check out, reset or stash in the user's working tree to do this.
2. **Find the feature the idea depends on.** Search the log and the tree for it (`git log origin/<default> --oneline | grep -i ...`). A feature the user calls "new" that you cannot find means you are looking at stale code or the wrong name. Keep looking, or ask what it is called in the code.
3. **Read its rules, not just its UI.** Limits and configuration (and where they are edited), states and transitions, timers, who may use it (roles, plans, feature flags), which endpoints exist and who may call them, what data about other users is exposed.
4. **Read the page the idea lands on.** Its component, its layout order, and every element that appears only sometimes (banners, flag-gated cards, role-only controls, empty states).
5. **Read the project's design notes.** A design section in `CLAUDE.md` / `AGENTS.md`, and any skill named `design-idea-<project>`. Where they differ from this skill, they win.
6. **Collect the house style from the code.** Design tokens, the primitives, and above all the comments that record past design decisions ("removed tracked caps", "sentence case at 16px"). Those comments are the user's taste, written down.

With no repo (a description only): ask for a screenshot or link of the surface, and for anything that plays the role of the items above.

## Step 2 — See the real surface

Code tells you structure; it does not tell you how the page looks today.

- Ask the user for a screenshot of the page as they see it, unless one is already in the conversation. Ask once, up front, with the Step 3 questions.
- If you can run the app or already have a way to screenshot it, do that instead of asking.
- From the screenshot, correct what you assumed: navigation labels, which optional elements are showing, real numbers and copy, spacing and density.

## Step 3 — Think the product through

Work through every line below and write down an answer for each. Most answers come from Step 1. A line with no answer is either a decision for you (make it, note it) or a decision for the user (add it to the question batch).

**Who and when**
- Who sees it: signed out, free, each paid plan, admin, staff roles. What does each one see?
- Which feature flag gates it, and does it follow the flag of the feature it depends on?
- What makes it appear and disappear, and how fast does that change (seconds, hours, days)?

**States** (each one gets drawn)
- Nothing to show. Is the element absent, or is there an empty state? Absent is the default for notices.
- One item, several items, the maximum the rules allow. Use the real maximum from the code or config.
- The user is already part of it (already joined, already played, already owns it).
- Almost gone, full, locked, expired, in progress.
- Not allowed: wrong plan, flag off, signed out.
- Loading, failed to load, stale.

**The action**
- What exactly happens on click or tap, in terms of the existing code path? Which endpoint, which route?
- What can refuse it, and what does the user see then?
- Is it reversible? Does it need a confirm step?

**Placement**
- Where on the page, and why there (what is it related to)? Offer the user the choice if two places are defensible.
- What else can occupy that area at the same time? Draw them together.
- How much height does it cost? Default to the most compact form that still reads. Notices are one line, not cards.

**Content**
- The name users will read. Prefer words that say what the user can do over status words.
- Real names, real logos, real artwork for every product or game shown. Find the asset files.
- What is shown about other people (names, avatars, counts)? Default to the least: counts.

**Devices and access**
- Phone layout at the project's reference width, including what moves below the first screen.
- Touch targets, keyboard and screen-reader labels, colour contrast, reduced motion.

**What the build needs**
- Data or endpoints that do not exist yet. Say so plainly; this is the most useful line for the spec.
- Polling or realtime cost if it updates live.
- What should be measured once it ships.

## Step 4 — Ask once, then decide

- Put every question that only the user can answer into ONE `AskUserQuestion` call (at most four questions), each with your recommendation first. Include the screenshot request from Step 2 if you still need it.
- Ask only where the answer changes the design: placement between two real options, naming, whether a state should exist, scope.
- Everything else, decide yourself and list it under "Decisions I made" at the end.
- After that one round, do not ask again. Build.

## Step 5 — Build the artifact at production fidelity

Follow the artifacts server's own instructions for making a Design canvas (call its `guide` with intent `design` first, then do what the type's instructions say). On top of those:

- **It must look like the product, not a wireframe.** Real header and navigation, real neighbouring components at full strength (not dimmed, not simplified), the project's exact colours, radii, shadows and type sizes, real logos uploaded as assets.
- **Match the copy conventions found in Step 1** (case, button wording, label style).
- **Use placeholder people.** No real usernames, emails or customer data; sample numbers are fine.
- **Keep the artifact self-contained.** No paths into `.claude/specs` or `.claude/plans`, and nothing a reader outside the repo could not open.
- **Boards, in this order:**
  1. The real page on desktop with the feature in its most common state.
  2. The same on phone.
  3. One full-page board per state that changes the page: nothing to show, one item only, alongside each other optional element.
  4. A sheet of the component's remaining states (already in, almost full, not allowed, and so on), each labelled.
  5. Other entry points, only if they are part of the idea.
- Build state boards by importing the main board with a different prop, so they cannot drift apart.
- Give the main board tweaks for the switches a reviewer will want to flip (which items are present, which optional elements show).
- Build from a small generator script when several boards share markup, so one change lands everywhere.

## Step 6 — Check before handing over

- Re-read each board for overflow, clipped text and unfilled template holes, at desktop and phone widths.
- If you can render it, look at it. If you cannot, say that you have not seen it rendered and name the part most likely to need a nudge.
- Go back through the Step 3 list and confirm every state marked "gets drawn" is on the canvas.

## Step 7 — Hand over

Reply with, in this order:

1. The link.
2. What each board shows, one line each.
3. Decisions I made (the Step 3 lines you settled yourself), so the user can overrule any in one message.
4. What the build needs that does not exist yet.
5. What is still placeholder.

Then offer to turn it into a spec (`/create-spec`), citing the artifact as the visual contract.
