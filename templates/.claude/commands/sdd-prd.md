---
description: Draft a short PRD from an idea or a working PoC, or slice an accepted one into features
argument-hint: [1–3 sentence idea | path to a PoC | path to a PRD to slice] (optional)
---

# PRD — draft it, then slice it

Input: `$ARGUMENTS`. Work out which job this is, tell me, and do only that one:

- **From an idea** — the input is a short description.
- **From a PoC** — it's a path to working code.
- **Slice** — it's empty or names a PRD in `docs/prd/`.

You draft and ask; **I make the product calls.** Claims, numbers and decisions, no filler. A page or two at most.

If one person is building one known feature, say so: that needs `/sdd-spec`, not a PRD.

## From an idea

1. Sketch `docs/prd/YYYY-MM-slug.md` with: **Problem · Users · Success criteria · In scope · Out of scope · Constraints · Risks and unknowns**. Fill only what the idea implies; mark guesses `[VERIFY]`. No technology choices.
2. Ask me what's undecided, a few questions at a time: who exactly this is for, what success looks like in numbers, what we're not doing, hard constraints.
3. Fill in my answers and show the draft. Another round only if real gaps remain.

## From a PoC

Code tells you *what* it does, never *why*.

1. Read the code: entry points, what it does, what it touches outside itself.
2. Sketch the same PRD. **In scope** comes from the code; mark inferences `[VERIFY]`. Where the PoC took a shortcut or made a questionable choice, say so instead of presenting it as a plan.
3. Ask me for the rest, *why* first: the problem and its cost today, who it's for, what success is, what's deliberately out.

Stop at the PRD. Don't write a spec for code that already exists — that's fiction. Specs start with the next change.

## Slice

1. Propose features as **vertical slices**: each one runs end to end and gives a user something visible. "Database layer" is not a feature.
2. First the thinnest slice that proves the core works, even with parts hardcoded. Then by value, respecting dependencies.
3. A few days each. Split what's bigger; fold what's trivial into a neighbour.
4. Flag anything that would break the PRD's Out of scope.
5. Write it as the PRD's `## Feature breakdown` table: *# · Feature · Serves (success criterion) · Size · Depends on*. No status column — what's merged under `specs/` is what shipped.

**Re-slicing** after something shipped: merge changes into the existing table, and point out any row you'd drop rather than dropping it. This table stays editable; the rest of the PRD freezes once the release ships.

Don't write specs here. I pick a row and run `/sdd-spec`.

## Saving

Show me the draft first; save only after I accept it.
