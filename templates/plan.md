# Plan: [Feature name]

> The *how*, next to the spec. `/sdd-spec` writes this for you.

## Technical decisions

- [Decision for this change, with the ADR that applies — e.g. "Counter in memory, single instance (spec, open question 1)"]
- [Don't repeat the project's stack here; that's in CLAUDE.md]

## Data model (only if stored data changes)

- [Tables / columns added or changed, and the migration]

## File structure

```
src/.../XRepository        # modified — new query
src/.../XHandler           # new
tests/.../XHandlerTests    # new — covers AC1–AC3
```

## Constraints

- Do NOT [explicit "don't do this" — covers known agent failure modes]
- Maintain consistency with [existing pattern to follow]

## References

- [Spec](./spec.md)
- ADR-NNN: [linked decision]
- `src/.../ExistingPattern.cs` — pattern to follow
