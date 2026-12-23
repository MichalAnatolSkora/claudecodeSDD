---
description: Read-only audit of a PRD or a spec / plan / tasks — whatever exists so far
argument-hint: [path to a PRD, spec folder, or spec file] (optional)
---

# Check

Audit, change nothing. Target: `$ARGUMENTS`. If empty, use the most recently modified spec under `specs/` — or the PRD in `docs/prd/` if that's newer — and tell me which.

`/sdd-spec` and `/sdd-build` already run these checks on their own. Run this by hand for a PRD, or for a second opinion in a **fresh session** — one that didn't write the draft catches more.

Run only the sections that apply to what exists. A bug-fix spec has no plan or tasks: that's fine, skip those.

## PRD

1. **Users** are specific people, not "users".
2. **Problem** describes what happens today and what it costs.
3. **Success criteria** have a number and a date.
4. **Out of scope** rules out what a reader would otherwise assume.
5. No implementation detail (languages, databases, class names).
6. **Risks** say what happens if they come true.
7. Sections don't contradict each other.
8. **Feature breakdown**, if present: end-to-end slices, not layers; thinnest working slice first; nothing from Out of scope.

## Spec

1. **Goal** states a problem, not just a feature name.
2. Every **acceptance criterion** could be turned into a test as written. Failure cases are covered.
3. **Out of scope** rules out what a reader would otherwise assume.
4. Paths under **Impact on existing code** exist.
5. No **open question** is still `[ ]`, and no `[VERIFY]` is left.
6. Nothing contradicts an Accepted ADR. Quote the ADR if it does.
7. **Intent**: in one sentence, what would a user get if exactly these criteria passed and nothing else? If that isn't the Goal, a criterion is missing or wrong.

## Plan

1. No decision contradicts an Accepted ADR or a boundary in `ARCHITECTURE.md`. Quote the line if it does.
2. Every path in **File structure** fits the repo's real layout.
3. Nothing from the spec's Out of scope crept in.

## Trio

1. Every acceptance criterion is covered by a named task, and by a row in the Verification list if there is one.
2. Every planned file has a task; no task touches an unplanned file.
3. Every task has a `→ verify:` that can actually be run or looked at.

## Output

List **only what fails**, each with the line it's about and a suggested fix. Then one last line: **ready to build**, or what blocks it. Don't edit any files.
