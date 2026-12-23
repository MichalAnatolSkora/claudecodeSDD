# PRD: [Project / Product name]

> `docs/prd/YYYY-MM-slug.md`. What and why, for humans; code is built from specs, not from this.
> Freezes when this release ships, except the Feature breakdown. New direction → new PRD.
> `/sdd-prd` drafts it. Worked examples: [`prd-guide.md`](../guides/prd-guide.md).

## Problem

[What problem does this solve? Why now? 2-5 sentences.]

## Users

[Who is this for? Be specific — primary user, secondary user, who is NOT a user.]

## Success criteria

[Measurable, time-bound. "Users adopt it" is not a criterion. "60% of active accounts use feature X within 3 months" is.]

- ...
- ...

## In scope (v1)

- ...
- ...

## Out of scope (deliberately, not now)

- [What we are NOT building, even if asked]
- ...

## Constraints

- **Technical:** [stack, integrations we must use, systems we cannot touch]
- **Legal / regulatory:** [GDPR, RODO, contractual obligations]
- **Time:** [deadline and why]
- **Team / budget:** [headcount, skills available]

## Feature breakdown

> End-to-end slices, thinnest first; each becomes one spec. Stays editable as shipped slices teach you.
> No status column: what's merged under `specs/` is what shipped.

| # | Feature | Serves (PRD outcome) | Size | Depends on |
|---|---------|----------------------|------|------------|
| 1 | [walking skeleton — thinnest end-to-end slice] | [success criterion it proves] | [~days] | — |
| 2 | [feature] | [success criterion] | [~days] | #1 |

## Risks and unknowns

- [What could make this fail? What do we not yet know?]
- ...

## References

- [Linked research, market analysis, prior art, related ADRs]
