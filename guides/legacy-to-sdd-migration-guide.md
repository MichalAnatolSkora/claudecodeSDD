# Migrating a legacy repo to SDD

> How to add spec-driven development to a codebase you already have — without a two-week doc sprint, without faking the history of old decisions, and without stalling feature work. The agent drafts; you judge. That split is what makes it cheap.

---

## Table of Contents

1. [What migration is (and isn't)](#what-migration-is-and-isnt)
2. [Start with a 30-minute audit](#start-with-a-30-minute-audit)
3. [Week 1: the foundation](#week-1-the-foundation)
4. [Week 2 on: specs for new work only](#week-2-on-specs-for-new-work-only)
5. [Month 1 on: ADRs when something triggers them](#month-1-on-adrs-when-something-triggers-them)
6. [As needed: operational docs](#as-needed-operational-docs)
7. [More audit prompts](#more-audit-prompts)
8. [What goes wrong](#what-goes-wrong)
9. [What it looks like (worked examples)](#what-it-looks-like-worked-examples)

---

## What migration is (and isn't)

You have a codebase. Maybe a `README`, maybe an old `ARCHITECTURE.md` nobody trusts. You want to use AI agents seriously. Where do you start?

**It is *not*:**

- Two weeks of full-time doc writing.
- Producing every file the method mentions.
- Writing specs for features you already shipped.
- Rewriting the docs you already have.

**It *is*:**

- Writing the 3–5 highest-value docs first, with the agent doing most of the typing.
- Using the spec → plan → tasks flow for *new* work from day one.
- Leaving old features undocumented until you touch them again.
- Adding the rest (ADRs, runbooks) only when something triggers it.

The agent drafts, you judge. That's what keeps it affordable.

---

## Start with a 30-minute audit

Before you write anything, have the agent survey the repo.

**Prompt:**

```text
Audit this repo and report:
1. Existing .md files — filename, rough age, one-line description.
2. The 5 most common code patterns in src/ (e.g. "all repositories follow X").
3. Up to 5 things that look like deliberate decisions (custom code where a
   library exists, unusual structure, workarounds with comments).
4. The domain — 5–10 business terms or abbreviations that show up in code/docs.
5. The test situation — frameworks, conventions, obvious gaps.

Output a markdown report. Don't propose changes yet — just survey.
```

The report tells you two things: what you already have (keep it — don't rewrite good docs), and what's *implicit* in the code but written nowhere. That second thing is the raw material for `CLAUDE.md`. Everything the audit doesn't surface, you don't need yet.

**When a doc contradicts the code, the code is the source of truth.** A legacy repo's docs lag its code by years; the code is what actually runs. When the audit surfaces a conflict, fix the doc or archive it — don't split the difference. Mark anything you can't verify against the code `[VERIFY]` rather than restating it as fact. And until the migration sweep is done, put one line in `CLAUDE.md`: *"Existing docs may be stale — when a doc and the code disagree, the code wins."* That single sentence stops the agent from faithfully implementing a doc that's been wrong since 2021.

---

## Week 1: the foundation

Week 1 produces `CLAUDE.md`, `ARCHITECTURE.md`, an ADR or two, and maybe `DOMAIN.md`. Don't try for more.

### Day 1 — `CLAUDE.md`

The one file the agent reads every session. Draft it from the audit:

**Prompt:**

```text
From your audit, draft a CLAUDE.md. Sections:
- Project overview (1 paragraph)
- Stack (tech, versions, key libraries)
- Commands (run, test, lint — run each one first to check it works)
- Conventions (the patterns to follow — be specific)
- Do NOT (the anti-patterns — name them)
- File organization (where things live)
- Active decisions (placeholder; empty is fine on day 1)

Under 200 lines. Mark anything you're unsure of [VERIFY].
```

Then cut hard. The agent invents conventions that aren't real, misses the unwritten ones (team habits, decisions made in Slack), and pads with the obvious ("uses async/await"). Keep only what the agent would otherwise get wrong. Aim for ~150 lines, all specific to your repo. (Full how-to: [`claude-md-guide.md`](claude-md-guide.md).)

### Day 2–3 — `ARCHITECTURE.md`

Run the shipped command [**`/sdd-architecture`**](../templates/.claude/commands/sdd-architecture.md) (it picks its *from code* mode on an existing codebase). It scans the source and follows imports to the real boundaries (not the folder names), then drafts a short, structural `ARCHITECTURE.md`: components one line each, where I/O and cross-cutting concerns live, and the main data flow including the failure path. It also drafts an ADR for each big decision already in force (the ORM, the scheduler, the service shape), and marks every inference `[VERIFY]`. It describes what's there rather than what should be. Not on Claude Code? Paste the command file's body into your agent.

Review it with someone who knows the system — the agent draws boundaries that aren't enforced and misses ones that are.

### Day 4 — `DOMAIN.md` (skip if the domain is generic)

**Prompt:**

```text
Read src/, README, and any docs. List every business term or abbreviation that
appears more than once. For each: a 1–2 sentence definition from how it's used,
and an example location. Mark uncertain ones [VERIFY DOMAIN EXPERT].
```

Have a domain expert check it — the agent gets definitions *almost* right, and almost-right is wrong here. Skip the file entirely if your domain is plain CRUD; a glossary that says *"User: a person who uses the system"* is noise.

### Day 5 — the first ADR

`/sdd-architecture` drafted an ADR for each big decision it found. Keep the ones the agent would fight or a new hire would question, and delete the rest. The agent can't know *why* a decision was made, so fill in the Context yourself and say that it's written after the fact:

```markdown
## Context

This documents a decision originally made around 2022, written down today
because the agent keeps proposing [the rejected alternative]. Sources: team
memory and code archaeology — some detail is reconstructed.
```

No big decisions found? Skip this day. (Format and lifecycle: [`adr-guide.md`](adr-guide.md).)

---

## Week 2 on: specs for new work only

From week 2, every non-trivial change goes through the trio.

- **Don't** write specs for shipped features — reverse-engineered specs are fiction.
- **Don't** write specs for code you're not touching.
- **Do** write a spec for anything you'd explain in more than a paragraph: new features, real refactors.

If you need to describe how an *existing* feature works (say, to onboard someone), that's `ARCHITECTURE.md` or a `docs/<feature>.md` — not a spec. **Specs describe what changed, not what exists.**

[Install the commands](../README.md#start-using-it), then it's `/sdd-spec` and `/sdd-build`. ([`flow-guide.md`](flow-guide.md), [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md).)

**No tests in the area you're changing?** Make the first task a few tests that pin down what the code does *today*. Without them `/sdd-build` can't tell whether it broke something.

---

## Month 1 on: ADRs when something triggers them

Write an ADR when:

1. The agent suggests something that contradicts an unwritten decision → write it down, reference it from `CLAUDE.md`, correct the agent.
2. You're tempted to re-open a settled decision → write the ADR that closes the door (or `Supersedes` it).
3. A new hire asks *"why is this done this way?"* twice → a twice-asked question is an ADR waiting to happen.

Don't write twenty in week 1 to "document the architecture". Most would be guesses. (Mechanics: [`adr-guide.md`](adr-guide.md).)

---

## As needed: operational docs

Runbook, changelog, onboarding notes, integration docs: each when something asks for it, not on day 1. The triggers are in [the overview's table](spec-driven-development-guide.md#add-the-rest-reactively-not-proactively).

---

## More audit prompts

The foundation prompts are in Week 1. A few more for digging:

**Find implicit decisions** — the prompt lives in [`adr-guide.md` § Find implicit decisions worth an ADR](adr-guide.md#find-implicit-decisions-worth-an-adr). Run it after the foundation is in, then pick the one or two candidates that earn an ADR.

**Find undocumented conventions:**

```text
Read 5 random files from each major directory in src/. Find patterns that repeat
but aren't in CLAUDE.md. For each: the convention (1 sentence), an example file,
and whether it's universal or partial. I'll decide what to add to CLAUDE.md.
```

---

## What goes wrong

The common migration mistakes:

1. **The big-bang doc sprint.** Two weeks, 50 files, a wall of agent-confusing text — stale by week 3. Docs written away from the code change that motivated them drift immediately. *Fix:* foundation across week 1, then forward-only.
2. **Documenting decisions you weren't there for.** An `ADR-001` about *"why we chose Java in 2018"* with a made-up Context. *Fix:* document it as understood *today*, dated today, noting it's reconstructed.
3. **Specs for shipped code.** A *"spec for the 2022 auth system"* is a guess. *Fix:* describe existing features in `ARCHITECTURE.md` or `docs/<feature>.md`; specs are for what changes.
4. **`CLAUDE.md` as a wall of text.** 2,000 lines means the important rules get the same weight as filler. *Fix:* it's a pointer file — what matters and where to look. Under 200 lines; cut the generic.
5. **`CLAUDE.md` from `tree -L 3`.** *"src/ is for source code"* — the agent already knows. *Fix:* only write conventions the agent would otherwise get wrong.
6. **ADRs from `git log`.** The log has the *what*, not the *why* — and the why is the whole point. *Fix:* the agent drafts the structure; a human supplies the why.
7. **A runbook before any incident.** Untested *"restart the service"* steps become a 3 a.m. landmine. *Fix:* first incident → first entry, the next day.
8. **Mirroring Confluence/Notion wholesale.** Most of it is discussion and status, not repo content. *Fix:* during the audit, link the pages that are still authoritative, distill the load-bearing ones into the repo, leave the rest.
9. **Archiving old docs on day 1.** The old doc is partly right; your fresh draft is partly wrong. *Fix:* keep both until the new one clearly wins — usually month 2+.
10. **Measuring by doc count.** The migration is done when the agent mostly follows your conventions without being told, not when every document exists.

---

## What it looks like (worked examples)

Same shape, different sizes.

**Solo Python web app** (5 years old, just a `README` + tests; illustrative, like the other two). Day 1: agent drafts `CLAUDE.md`; you cut 40% as obvious → ~120 lines. Day 2–3: `ARCHITECTURE.md` (Flask routes → services → repos → DB). Day 4: skip `DOMAIN.md` (generic CRUD). Day 5: `ADR-001 — Flask, not FastAPI` (the agent kept suggesting FastAPI). Week 2: first feature (rate limiting) gets a spec. Month 3: first prod incident → first runbook entry.

**.NET monorepo** (8 services, mid-sized team). A root `CLAUDE.md` for the shared rules (logging, errors, naming, DI) plus a small per-service `CLAUDE.md` each. Root `ARCHITECTURE.md` rewritten for the current state; the old one archived only after the new one stabilizes (month 2+). Confluence: link the authoritative pages, distill the degrading ones, leave the rest. ~3 weeks across all services in parallel. The trap: pressure to "unify everything" — resist; the root file holds only the genuinely shared rules.

**C# legacy** (200+ files, no docs) **and OSS projects** follow the same Week-1 shape. For OSS, the `CLAUDE.md` is written for *external contributors' agents* — scope, conventions, no-gos, and a pointer to `CONTRIBUTING.md` — and the trigger is the first low-quality AI-driven PR.

---

*After the migration, [`flow-guide.md`](flow-guide.md) takes over.*
