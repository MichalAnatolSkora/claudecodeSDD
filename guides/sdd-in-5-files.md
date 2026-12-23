# SDD in 5 files

> The whole method on one page. Everything else in this repo is reference, for when a specific need shows up.

**Write down what you want before the agent writes code:** your conventions, your intent, and how you'll know it works. Agents fill silence with assumptions. These files remove the silence.

---

## The five files

| File | What it holds | Who reads it, when |
|------|---------------|--------------------|
| **`CLAUDE.md`** | conventions, commands, what NOT to do | the agent, every session |
| **`README.md`** | what the project is, how to run it | people |
| **`ARCHITECTURE.md`** | components and boundaries, one screen | the agent, when deciding where code goes |
| **`DOMAIN.md`** | your jargon | the agent, when naming things |
| **`specs/<date-slug>`** | the one change you're making now | the agent, before it writes code |

The first four change slowly. The fifth is new for every change and freezes when it merges.

**Start with three:** `CLAUDE.md`, `README.md`, one spec. Add `ARCHITECTURE.md` when the agent starts putting code in the wrong place, `DOMAIN.md` when it starts using the wrong words.

---

## A spec, minimum size

```markdown
# Reject empty URLs

## Goal
`shorten("")` stores a useless entry. Callers should get an error instead.

## Out of scope
- Checking whether the URL is well-formed or reachable

## Acceptance criteria
- [ ] AC1: `shorten("")` raises ValueError and stores nothing
- [ ] AC2: `shorten(None)` raises ValueError and stores nothing
- [ ] AC3: a valid URL still round-trips
```

The acceptance criteria matter most, because they become the tests. Out of scope comes second: it's what keeps the agent from helpfully building more than you asked for.

---

## The loop, per change

```
1. Spec              /sdd-spec     you confirm the acceptance criteria
2. Plan and tasks    (same run)    you confirm; a bug fix skips this
3. Build             /sdd-build    failing test → code → commit, per task
4. Break the code    (same run)    the tests must go red; don't trust green
5. Review and merge                the PR links the spec; merged = frozen
6. Corrected the agent?            add one line to CLAUDE.md
```

How much to write for which size of change: [the table in the README](../README.md#the-commands). When in doubt, write less; a one-file spec splits into three later without rewriting anything.

**Too big for one pass?** Build the thinnest version that works end to end, ship it, then spec the next slice. What you ship usually changes what should come next.

---

## Adding more

Add a document when something asks for it, never because a method mentions it.

| When | Add |
|------|-----|
| you keep explaining the test conventions | `TESTING.md` |
| first decision that's hard to reverse | an ADR in `docs/adr/` |
| first production incident | a runbook entry |
| more than one person has to agree on *what* to build | a one-page PRD |

Five current files beat thirty stale ones. The [longer trigger table](spec-driven-development-guide.md#add-the-rest-reactively-not-proactively) is in the overview; the guide worth reading next is [spec → plan → tasks](spec-plan-tasks-guide.md).

---

*Part of the [SDD guides repo](../README.md).*
