# The whole flow, end to end

> Every step from idea to merge: what you run, what you get, when to skip it. Most changes only touch steps 3–6.

---

## At a glance

```
 idea ──► /sdd-prd ──► /sdd-prd ──► /sdd-spec ──► /sdd-build ──► review ──► merge
          the PRD      slice it     one slice     test-first               spec freezes
          └─ only for a new product ─┘  ▲                                     │
                                        └──────── next slice ─────────────────┘
```

| You have… | Start at |
|-----------|----------|
| a new product or change of direction | step 1, `/sdd-prd "<idea>"` |
| a working PoC and nothing written down | step 1, `/sdd-prd <path to the PoC>` |
| an accepted PRD | step 2, `/sdd-prd` again |
| a feature you already know you want | step 3, `/sdd-spec "<feature>"` |
| a bug | step 3, `/sdd-spec "<bug>"`; you get a short spec only |
| a one-liner | none of this; just make the change |

---

## Step 0 — Set up, once

Install the commands and get a `CLAUDE.md`: [README § Start using it](../README.md#start-using-it).

`/sdd-architecture` is for when the project is big enough that the agent puts code in the wrong place. On an existing codebase it describes what's there. For a new product run it after step 2 instead: it reads the PRD and asks you the few decisions the first slice needs. It also writes an ADR for each. → [`adr-guide.md`](adr-guide.md)

## Step 1 — Idea → PRD

`/sdd-prd "<1–3 sentences>"` sketches a page or two, then asks you what it can't know: who it's for, what success is in numbers, what you're not building. You get `docs/prd/YYYY-MM-slug.md`.

From a PoC, it reads the code for the *what* and asks you for the *why*. It never writes specs for code that already exists; those start with your next change.

For a second opinion, run `/sdd-check` on the PRD in a fresh session.

**Skip it** when you're solo, or the what and why fit in a paragraph. → [`prd-guide.md`](prd-guide.md)

## Step 2 — PRD → features

`/sdd-prd` on the accepted PRD proposes slices that each work end to end, thinnest first, and saves them as the PRD's Feature breakdown once you agree.

The list is a guess. When a shipped slice teaches you something, run it again. That table is the one part of a PRD that stays editable. → [`prd-guide.md` § Slicing](prd-guide.md#slicing-the-prd-into-features)

## Step 3 — Feature → spec, plan, tasks

`/sdd-spec "<feature>"`, one run with two stops:

1. **The spec.** Answer the open questions. Then ask yourself: *if exactly these criteria passed and nothing else, would I have what I want?* The agent can check that code matches the spec. Only you can check that the spec matches what you meant.
2. **The plan and tasks.** Look at the file list and the decisions. Anything surprising here is cheaper to fix now than in the diff.

→ [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md)

## Step 4 — Build

`/sdd-build` checks the spec, creates a branch if you're on the default one, and works through the tasks: failing test, code, tick, commit. At the end it breaks the code on purpose; a test that stays green gets fixed.

Interrupted? Run it again. It picks up at the first open box.

If it stops and says it can't build something, that's a gap in the spec. Fill the gap rather than telling it to figure it out. → [when the agent can't build from the spec](working-with-agents-guide.md#when-the-agent-cant-build-from-the-spec)

## Step 5 — Review

Run the built-in `/code-review`, plus `/security-review` if the change touches auth, input or secrets. Then read the diff yourself against the acceptance criteria: does each one hold, and is there anything nobody asked for?

`/sdd-build` doesn't push. Do that, and open the PR, when you're happy with the diff.

## Step 6 — Merge

- The PR description starts `Implements: specs/<slug>`.
- If the change moved a convention, a boundary or a term, the same PR updates `CLAUDE.md`, `ARCHITECTURE.md` or `DOMAIN.md`. Usually it didn't.
- The spec is now history. A later change gets a new spec. When an old spec and the code disagree, the code wins.

---

## When work loops — three rules

1. **Can't write the acceptance criteria yet?** Spike first on a throwaway branch, then write the spec from what it taught. The spike never becomes the code. → [details](spec-plan-tasks-guide.md#when-you-cant-write-the-acceptance-criteria-yet)
2. **The code shows a criterion was wrong?** Fix the spec before merge: edit it in place, with a dated line in Notes saying why. → [details](spec-plan-tasks-guide.md#when-the-code-shows-the-spec-was-wrong)
3. **A shipped slice changed the backlog?** `/sdd-prd` again, then pick the next one.

---

## And plan mode?

Claude Code's plan mode is fine for a change you'll finish in one sitting and never need to explain. Its plan disappears with the session. Write a spec when you want the acceptance criteria to become tests, when the work may be interrupted, or when someone will later ask why.

---

*The map of everything else is the [overview](spec-driven-development-guide.md).*
