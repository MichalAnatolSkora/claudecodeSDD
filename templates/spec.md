# [Feature name]

> `specs/YYYY-MM-slug/spec.md`. `/sdd-spec` writes this for you; delete sections you don't need (Goal, Out of scope and Acceptance criteria are the minimum).
> No status line: editable on a branch, frozen once merged.

## Goal

[1-3 sentences. What problem, for whom, in which system.]

## In scope

- ...
- ...

## Out of scope (deliberately, not now)

- ...

## Acceptance criteria

- [ ] AC1: [Concrete, testable. e.g. "POST /api/x with payload Y returns 201 and a row in event_log"]
- [ ] AC2: [A failure case. e.g. "POST /api/x without a partner id returns 400"]

## Impact on existing code

- [Which files / modules will change]
- [Which contracts or conventions this touches]

## Open questions

- [ ] [Question that must be answered before implementation starts]
- [ ] ...

## References

- [Link to related ADRs, prior specs, or docs]
- [Mockup, if the change has a UI: frozen export in this folder + live design-file link with export date — the image is reference, the acceptance criteria are the contract]

## Notes

- [YYYY-MM-DD]: [filled in during the build. With a separate `tasks.md`, keep them there instead]
