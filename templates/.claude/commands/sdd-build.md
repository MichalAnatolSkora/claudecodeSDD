---
description: Build a confirmed spec — test first, one commit per task, then break the code to prove the tests
argument-hint: [path to the spec folder or file] (optional)
---

# Build

Target: `$ARGUMENTS`. If empty, use the most recently modified spec under `specs/` and tell me which one.

## Before the first task

1. Read the spec (plus plan and tasks, if it has them), `CLAUDE.md`, and `TESTING.md` if present.
2. Run the checks in `.claude/commands/sdd-check.md` that apply to what exists. Anything failing — an open question, a criterion with no task, a contradicted ADR — → stop and tell me. Don't build on it.
3. On the default branch? Create `feature/<slug>`, without the date. Spec not committed yet? Commit it first, together with any ADR and `CLAUDE.md` line that came out of it. Leave unrelated uncommitted changes alone; if they touch files you need, ask.
4. Run the test suite once. Red for any reason other than an unfinished task you're resuming → stop and tell me. No test setup at all → propose the smallest one that fits the stack; once I agree, commit it first and put the command in `CLAUDE.md`.

**Resuming?** Start at the first unticked task; skim Notes and `git log` for where things stand. Uncommitted work on that task? Look at it, then finish it or start the task over; tell me which.

**No task list** (a bug-fix spec)? Each acceptance criterion is one task, in order, ticked and committed as it passes. For a bug, the first failing test reproduces it.

## Each task, in order

1. **Red** — write the failing test from the acceptance criterion. Run it; it must fail because the behaviour is missing, not because of a typo. If it passes straight away because an earlier task already covered it, keep the test and move on; the check at the end will prove it.
2. **Green** — the minimum code that passes. Nothing speculative.
3. **Verify** — run the task's `→ verify:` step, or the whole suite if it has none.
4. **Tick and commit** — mark the task `[x]` and commit it together with the code. In a trio, acceptance criteria get ticked only at the very end.

Scaffolding and refactoring tasks with nothing new to assert skip Red; they still get verified and committed.

## When something doesn't fit

- **Can't build it as written** (missing information, a file the plan doesn't list) → stop and name the gap. Don't improvise around it.
- **An acceptance criterion turns out wrong** → stop and show me. If I agree, fix the spec in place, add a dated line to Notes saying why, adjust plan and tasks, carry on. The spec is only frozen once merged.
- **The change would also alter behaviour the spec doesn't mention** → stop and ask, unless it's trivial; then it's a dated line in Notes.
- **Anything else surprising** → a dated line in Notes.

## After the last task — don't trust green

1. For each acceptance criterion, name the test that asserts it (add it to the Verification row, if there is one). No such test → write it.
2. Break the implementation on purpose, once for each thing a criterion promises (flip a condition, return a wrong value). The test must go **red**. One that stays green proves nothing: fix the test.
3. Restore the code. Run the full suite; confirm it's green and that none of your breakage is left, including new files (`git status`).
4. Tick any acceptance criteria still open and commit.

## Finish

Report briefly: what was built, which tests survived being broken (and the fix), and anything I should check by hand. Then propose, without applying:

- a line for `CLAUDE.md`, `ARCHITECTURE.md` or `DOMAIN.md` — **only** if this change moved a convention, a boundary or a term;
- the PR description, starting `Implements: ` and the path of the spec;
- if a PRD's Feature breakdown has a row this changes, what to re-slice.

Don't push or open the PR unless I ask.
