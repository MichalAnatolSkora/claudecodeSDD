---
description: Write a change's spec, then its plan and tasks — stopping for your OK after each
argument-hint: [feature or bug | path or slug of an existing spec | tasks to add] (optional)
---

# Spec → plan → tasks

Input: `$ARGUMENTS`

One run takes a change from idea to ready-to-build, with **two stops**: I confirm the spec, then I confirm the plan and tasks. Never write the plan before I've confirmed the spec. No production code here.

## Find the target

- The input describes a new change → start a new spec.
- It names an existing spec (`specs/<slug>/` or `specs/<slug>.md`) → continue it from the first missing part.
- It's empty → continue the most recently modified spec under `specs/`, and tell me which one.
- The trio is complete and the input asks for more work on it → insert the new tasks where they belong in the order, adjust the Verification list if there is one, and leave unrelated tasks alone.

## Pick the shape

Read `CLAUDE.md` and the code the change touches first. For a bug, reproduce it.

| Change | Write |
|--------|-------|
| Typo, config tweak | Nothing — tell me it doesn't need a spec |
| Bug fix, however small | `specs/YYYY-MM-slug.md` with Goal, Out of scope, Acceptance criteria, Notes. No plan, no tasks |
| Small feature (1–3 files) | One file, `specs/YYYY-MM-slug.md`, with `## Spec`, `## Plan`, `## Tasks`, `## Notes` |
| Refactor | One file or a folder, by size. The acceptance criteria say what must *not* change and which tests prove it; if those tests don't exist, writing them is task 1 |
| Bigger | A folder, `specs/YYYY-MM-slug/`, with `spec.md`, `plan.md`, `tasks.md` |

`YYYY-MM` is this month, `slug` a few words from the title. Say which you picked and why, in one line. When torn, take the smaller one; if it outgrows one file later, split it into the folder.

## 1 · Spec — what and why

Draft these (for a bug fix, only the sections in the table):

- **Goal** — 1–3 sentences: what problem, for whom.
- **In scope** — observable outcomes. Skip it if the Goal already says it.
- **Out of scope** — what a reader could reasonably assume is included but isn't. Real exclusions only; don't pad the list.
- **Acceptance criteria** — `- [ ] AC1: …`, each concrete enough to be a test name, failure cases included.
- **Impact on existing code** — real paths you looked at.
- **Open questions** — `- [ ] …`, where you have no sensible default and I have to decide.
- **References** — related ADRs, earlier specs. Skip if none.

Where you do have a sensible default, write it down and mark it `[VERIFY]`. If the acceptance criteria **can't** be written yet (a new UX, an unfamiliar integration), say so and stop: that needs a throwaway spike first, and the spec comes from what it taught.

Run the Spec checks from `.claude/commands/sdd-check.md` on it and fix what fails. Save the draft (don't commit it) so nothing is lost if we stop here.

**Stop 1.** Show me the spec. Ask the open questions, point out the `[VERIFY]` guesses that matter most, and ask whether the acceptance criteria describe what I actually want. Then write my answers into the spec, remove the `[VERIFY]` marks, and tick each open question with its answer. If an answer changed a criterion, show me the changed lines and wait, unless I already told you to go on.

A bug-fix spec ends here → `/sdd-build`.

## 2 · Plan and tasks — how, and in what order

Read `ARCHITECTURE.md` and the Accepted ADRs in `docs/adr/`, if they exist. Then draft both together:

**Plan**
- **Technical decisions** — cite the ADR where one applies. If a decision is hard to reverse and has no ADR, draft one next to the plan (Status, Context, Decision, Consequences, Alternatives rejected) as `docs/adr/ADR-NNN-slug.md`. My OK on the plan makes it `Accepted`; then add it to **Active decisions** in `CLAUDE.md`.
- **Data model** — only if stored data changes.
- **File structure** — every file to create or modify.
- **Constraints** — the "do NOT"s: from the spec's Out of scope, plus traps you can see coming.

**Tasks**
- In execution order. Each one: `- [ ] 1. … → verify: <command or check>`.
- A task is one test **and** the code that passes it, so the suite is green after every task. Don't make "write the failing test" a task of its own.
- Name the acceptance criteria each task covers (`AC2`). In a folder, also add a **Verification** list to `tasks.md`: one row per criterion, with the task that proves it.

Leave **Notes** empty (in a folder, it goes at the end of `tasks.md`); the build fills it in.

Save the draft. Before showing me, run the Plan and Trio checks from `.claude/commands/sdd-check.md` on your own draft and fix what fails.

**Stop 2.** Show me the plan and tasks. Once I confirm → `/sdd-build`.
