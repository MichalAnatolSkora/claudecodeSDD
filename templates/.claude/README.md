# SDD commands

Five Claude Code slash commands. Install and first steps: the [repo README](https://github.com/MichalAnatolSkora/claudecodeSDD#start-using-it).

**Every change:**

| Command | What it does |
|---------|--------------|
| `/sdd-spec <feature or bug>` | Writes the spec, stops for your OK, then the plan and tasks, stops again. A bug fix gets only a short spec |
| `/sdd-build` | Checks the spec, then builds it: failing test, code, commit, next task. Ends by breaking the code to prove the tests work |

**Now and then:**

| Command | What it does |
|---------|--------------|
| `/sdd-check [path]` | Read-only second opinion on a PRD or spec — best in a fresh session. `/sdd-spec` and `/sdd-build` already run the spec checks themselves |
| `/sdd-prd <idea or PoC path>` | Drafts a one- or two-page PRD. Run again on the accepted PRD to slice it into features |
| `/sdd-architecture` | Once per project: `ARCHITECTURE.md` plus ADRs, from the code or from the PRD |

With no path, `/sdd-spec`, `/sdd-build` and `/sdd-check` take the most recent spec and tell you which.

**When it doesn't go straight:**

- Can't write the acceptance criteria yet? Spike on a throwaway branch, then `/sdd-spec` with what you learned.
- A criterion turned out wrong during the build? Fix the spec before merge, with a dated line in Notes.
- What you shipped changed what comes next? `/sdd-prd` re-slices the list.

There are no status fields: a spec on a branch is editable, a merged one is history. When an old spec and the code disagree, the code wins.
