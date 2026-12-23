# Tasks: [Feature name]

> In execution order, each with its own check. `/sdd-spec` writes this; `/sdd-build` ticks it off, so an interrupted build resumes at the first open box.

## Implementation (in execution order)

- [ ] 1. [One behaviour: its test and the code that passes it] → verify: [command that now passes]
- [ ] 2. [Next one. The suite is green after every task] → verify: [how to confirm]
- [ ] 3. ...

## Verification (against acceptance criteria)

- [ ] AC1: [short form] — task 1
- [ ] AC2: [short form] — task 2

## Post-merge

- [ ] Update the stable layer **only if this change moved it**: a new/changed convention → one line in CLAUDE.md; a changed component, boundary, or data flow → ARCHITECTURE.md; a new domain term → DOMAIN.md
- [ ] Close related issues / tickets

## Notes (append as you work)

- [YYYY-MM-DD]: [observation, blocker, decision made on the fly — or an acceptance criterion fixed before merge, and why]
