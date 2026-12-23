# Spec-Driven Development with AI Coding Agents

> **Built for teams of 1–10.** A practical guide to structuring your repository so AI coding agents (Claude Code, Copilot, Cursor) produce consistent, maintainable code instead of drifting away from your intent.

**This guide is the map: each section says what a piece is for and points to the guide that covers it.** New? Start with the one-page [SDD in 5 files](sdd-in-5-files.md). If you read only one deep guide, make it [The Feature Trio: spec → plan → tasks](spec-plan-tasks-guide.md) — the core loop everything below supports.

---

## Table of Contents

1. [Core Philosophy](#core-philosophy)
2. [When SDD Pays Off (and When It's Overhead)](#when-sdd-pays-off-and-when-its-overhead)
3. [The whole flow](#the-whole-flow)
4. [The Absolute Minimum](#the-absolute-minimum)
5. [The PRD Layer](#the-prd-layer)
6. [The trio: SPEC.md, PLAN.md, TASKS.md](#the-trio-specmd-planmd-tasksmd)
7. [The Three-Layer Documentation Model](#the-three-layer-documentation-model)
8. [Workflow for Changes](#workflow-for-changes)
9. [SDD in Teams](#sdd-in-teams)
10. [Architecture Decision Records (ADR)](#architecture-decision-records-adr)
11. [Migrating from a Legacy Repo to SDD](#migrating-from-a-legacy-repo-to-sdd)
12. [Runbook vs Postmortem](#runbook-vs-postmortem)
13. [Repository Organization](#repository-organization)
14. [Working with the Agent](#working-with-the-agent)
15. [Enforcing and Evaluating SDD](#enforcing-and-evaluating-sdd)
16. [Golden Rules](#golden-rules)

---

## Core Philosophy

**Spec-Driven Development (SDD)** means writing down what you want, what you've decided and what's off limits *before* you ask an agent for code.

The reason is simple: **an agent fills gaps with assumptions.** Each one is plausible, and each one can take the code a little further from what you meant. A spec closes the gaps while closing them is still cheap.

None of this is new. Amazon has written press releases before code for decades and Google runs on design docs. Who does what, and what they call it: [`who-uses-sdd.md`](who-uses-sdd.md).

---

## When SDD Pays Off (and When It's Overhead)

An agent handles a single, self-contained request well without any docs. What it can't do on its own is stay consistent *between* requests: with the rest of the code, with your conventions, with what you decided last month. That's what SDD is for. If you don't need it, SDD is overhead.

### Worth it when two or more of these are true

- You'll come back to this code after today.
- More than one person, or more than one agent, will edit it.
- It runs in production.
- The domain has rules you can't guess: finance, healthcare, B2B integrations.
- Some decisions are hard to reverse: the database schema, the auth model, the ORM.

### Just prompt when

- The code will be gone in a week: a spike, a hackathon, a learning exercise.
- It's a one-off: convert this CSV, write this query, analyse this file once.

### Not sure yet?

Start with [`sdd-in-5-files.md`](sdd-in-5-files.md) and add nothing else until something asks for it.

---

## The whole flow

Everything in this guide fits one pipeline. You almost never run all of it: **enter where your change starts and skip the rest.**

```
PRD  →  slice into  →  ┌ spec → plan → tasks ┐  →  implement + test  →  review  →  merge
(per    features       └────── the trio ─────┘     (test first)                    (spec
 era)                    one per feature,                                           freezes)
                         plus an ADR if the plan
                         makes a hard-to-reverse
                         decision
```

Most changes start at the trio. Which step to start from, depending on what you have, is in [`flow-guide.md`](flow-guide.md), along with every command. Write a PRD only when more than one person has to agree, or when building the wrong thing would be expensive.

**The stages, with their detail guides:**

1. **PRD** (optional) — [`prd-guide.md`](prd-guide.md): the product-level *what & why*, per era.
2. **Slice → features** — [`prd-guide.md`](prd-guide.md) § "Slicing the PRD into features": vertical slices, walking skeleton first.
3. **The trio** — [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md): the core loop. `/sdd-spec` drafts it and stops twice for your OK.
4. **Implement + test** — [`testing-guide.md`](testing-guide.md): `/sdd-build` works through the tasks, one test and commit at a time. The tests come from the acceptance criteria.
5. **Decisions** — [`adr-guide.md`](adr-guide.md): record the ones you don't want to argue about twice. `/sdd-spec` drafts one along with the plan when a decision is hard to reverse.

Under all of it sit `CLAUDE.md`, `ARCHITECTURE.md` and `DOMAIN.md`. That's where you start on day one (next section). `/sdd-architecture` drafts the second one, from the code or from the PRD.

---

## The Absolute Minimum

If you're starting today and don't want to overinvest in docs upfront, what's the smallest set of markdown files that still buys you SDD's benefits?

### The single most important file

**`CLAUDE.md`** at the repo root. If you do nothing else from this guide, do this: it's the one file the agent loads by itself. (Other tools have their own equivalent; many read `AGENTS.md`.) How to write a good one: [`claude-md-guide.md`](claude-md-guide.md).

### Five files and one loop

The starting set — `CLAUDE.md`, `README.md`, `ARCHITECTURE.md`, `DOMAIN.md` (skip it if your domain is generic CRUD), and one `SPEC.md` per change — and the loop every change runs through live on one page: [`sdd-in-5-files.md`](sdd-in-5-files.md). The least you can get away with is three: `CLAUDE.md`, `README.md`, one spec.

### Add the rest reactively, not proactively

Beyond the starter set, each new doc should be triggered by something concrete — not by *"the methodology mentions it."*

| File | Trigger to create it |
|------|----------------------|
| `docs/adr/ADR-001-*.md` | First non-trivial, hard-to-reverse decision (ORM choice, message broker, auth approach) |
| `RUNBOOK.md` / `OPERATIONS.md` | First production incident, or first deploy to a real environment |
| `TESTING.md` | You keep explaining the same test conventions to the agent |
| `.env.example` + `CONFIG.md` | Someone gets stuck setting the project up |
| `CONTRIBUTING.md` | First external contributor, or first time you forget your own commit convention |
| `CHANGELOG.md` | First time a user asks *"what changed in this version?"* |
| `docs/integrations/<vendor>.md` | First time the agent generates wrong code against an external API |
| `openapi.yaml` / `API.md` | First time the agent invents an endpoint convention your API doesn't use |
| `docs/schemas/` (current DDL) | First time the agent invents a column name |
| `docs/postmortems/<date>.md` | First incident worth not repeating |

A runbook written before anything runs in production is fiction. Wait for the trigger, then write while the problem is fresh.

### A rule of thumb for any candidate file

If you can't say *who reads this file, and when*, you don't need it yet.

---

## The PRD Layer

A **PRD (Product Requirements Document)** captures *what* you're building and *why* — the problem, who has it, what success looks like, what's out of scope, the constraints — before any code exists. It's the product-level layer above the specs; at 2–3 people it's often a one-pager or a paragraph in an issue, and solo you can usually skip it.

### Before the PRD: Research and Discovery

Before a PRD, someone figures out *what to build, for whom, why* — customer conversations, a look at competitors, a sanity check on the size of the problem. Keep it lean: **most 1–10 teams never create `docs/research/` at all** — a PRD that says *"based on ~6 customer conversations"* is honest and sufficient. If you do keep research artifacts: **synthesis, not raw data; PII out** (anonymize before commit — raw sources stay in your research tool); and **findings flow through a PRD, never straight into code.**

### PRD vs spec — two layers, same question

They look alike — both have scope sections — but they live at different layers, with different lifetimes:

| | PRD | Spec |
|---|---|---|
| **Scope** | The whole product / an era of the system | A single feature or change |
| **Lifetime** | Written per era, frozen after that era ships | Written before the PR, frozen after merge |
| **Granularity** | *"Build an order delivery platform"* | *"Add ZIP-per-batch compression to `BatchXmlMerger`"* |
| **Audience** | Humans — stakeholders, founders, product strategists | Developers **and the AI agent** about to write code |
| **Agent implements from it?** | **No** — it reads the PRD only to draft, review, or slice it | **Yes** — first artifact the agent reads to implement |
| **Frequency** | Once per era (so: rarely; 1–4 over a product's life) | Dozens or hundreds per year |
| **Owner** | Product / founder | Engineer driving the change |

The PRD answers *why this system exists*; specs answer *what changed this week*.

**The agent doesn't implement from the PRD.** It reads the PRD to draft, review, or slice it — never as a code-generation source; it implements from `SPEC.md → PLAN.md → TASKS.md`. So don't write implementation detail into a PRD *"for the agent"*: *"use Dapper"* or *"implement Y as middleware"* belongs in `PLAN.md`, an ADR, or `CLAUDE.md`.

**One PRD per era, frozen.** Once an era ships, its PRD freezes as history — feature changes live in specs, not PRD edits. The one exception is its **Feature breakdown**: the era's backlog of slices, re-ordered as shipped slices teach you — with no status column, because merged specs already show what shipped. A real direction shift — a new market, a major capability set, a pivot — gets a *new* dated PRD in `docs/prd/`, and the directory listing becomes the strategic timeline. Most projects have one PRD that lasts years.

Formats, two worked PRDs, the era-boundary heuristics, the commands that draft and review a PRD, and slicing it into features: [`prd-guide.md`](prd-guide.md).

---

## The trio: SPEC.md, PLAN.md, TASKS.md

Every feature runs through three short files, written in order: `SPEC.md` (*what & why*, with acceptance criteria as the test contract) → `PLAN.md` (*how*: decisions, file structure, constraints) → `TASKS.md` (*in what order*, each step ending in `→ verify:`). The spec is the first document the agent reads when implementing, the one the PR reviewer reads before approving, and the one future-you reads when wondering why the code is shaped this way.

> **The full method lives in [The Feature Trio: spec → plan → tasks](spec-plan-tasks-guide.md) :** what sections each file needs, three worked examples, the commands, and what to do when the spec turns out wrong. Starting points: [`templates/spec.md`](../templates/spec.md), [`templates/plan.md`](../templates/plan.md), [`templates/tasks.md`](../templates/tasks.md).

### Rules of thumb

- **A spec over ~150 lines is usually two specs.** Split it.
- **The spec ships before the code.** Written after the PR to explain code that exists, it's documentation — file it under `docs/`, not `specs/`.
- **Write open questions down.** Whatever you leave unsaid, the agent answers for you.
- **A task is one test and the code that passes it,** small enough to review in one sitting.
- **Tasks freeze messy.** When the plan changes halfway, update `PLAN.md` and add tasks. Don't tidy up the old ones, and keep the Notes.

### Spec status lifecycle

There's no status field to maintain — **git is the status**:

1. **On a branch / in an open PR** — the spec is being written, reviewed, and built. It's editable: open questions get answered, the plan and tasks get written alongside, the code follows.
2. **Merged** — shipped. The PR description links the spec (`Implements: specs/YYYY-MM-slug/`), so traceability lives in git. From this point the spec is *history*: never edit retroactively. It's frozen as the **intent you had at merge, not as a description of current behavior** — if the spec and the code later disagree, the code wins. If the feature changes, write a new spec that links the old one in its References. (Need to flag that a merged spec has gone stale without rewriting it? Append a dated, one-line erratum at the bottom — `Correction (YYYY-MM-DD): <what's now wrong> → see <newer spec / ADR / the code>` — append-only: a pointer, never an edit to the body, and never a substitute for a new spec when the feature actually changes.)

**Changing a spec mid-implementation is allowed — the freeze starts at merge.** If an acceptance criterion turns out wrong before merge, fix it in place, add a dated line to the trio's Notes saying what changed and why, and update `PLAN.md`/`TASKS.md` to match. After the merge, a change means a new spec.

A spec that sits on a branch for weeks with open questions should be answered and built, or deleted.

---

## The Three-Layer Documentation Model

Once you ship v1, the docs live on three different clocks. A repo that confuses them — editing old ADRs, treating the PRD as living, leaving specs perpetually unfinished — rots fastest.

### Layer 1: Stable — evolves with the code

- `CLAUDE.md` — conventions, stack, what NOT to do
- `ARCHITECTURE.md` — high-level structure, layers, boundaries
- `DOMAIN.md` — domain model, terminology glossary

The agent reads `CLAUDE.md` every session and the others when it points there. Change them only when fundamentals shift, and in the same PR as the change that moved them.

### Layer 2: Frozen — written once, then history

- `specs/2026-01-order-retry/` — one folder (or one file) per change; frozen once merged (git is the status), never edit after
- `docs/prd/` — one PRD per era, frozen once that era ships (all but its Feature breakdown)

Frozen as the intent you had at the time, not as a description of today's behavior: when a frozen doc and the code disagree, the code wins.

### Layer 3: Append-only — decisions and incidents

- `docs/adr/ADR-007-dapper-instead-of-ef.md`, `docs/adr/ADR-003-quartz-for-scheduler.md`
- `docs/postmortems/`, `CHANGELOG.md`

New entries are added; old ones never change. If you change your mind, write a new ADR with `Supersedes: ADR-007` — only the old one's status header moves. The history is the value.

---

## Workflow for Changes

Each feature (sliced out of the PRD — see [The whole flow](#the-whole-flow)) goes through the **trio**, compressed to fit the change — you compress small changes, you don't skip the discipline. A one-line tweak is a PR description, a bugfix a short `SPEC.md`, a small feature a one-file trio, a real feature the three-file trio; the full table is [`spec-plan-tasks-guide.md` § When to skip parts of the trio](spec-plan-tasks-guide.md#when-to-skip-parts-of-the-trio). Two rules sit on top of it:

- **If the change moves the stable layer, the same PR updates it.** A new component, boundary, data flow, or external dependency → the PR author updates `ARCHITECTURE.md`; a new domain concept → `DOMAIN.md`.
- **A large change (refactor, stack change, new pattern) gets an ADR along with its plan:** why, alternatives rejected, consequences. If the decision itself is still open, settle the ADR first.

### Concrete Example

Say you have a deployed `BatchXmlMerger` and want to add ZIP compression per batch:

```
specs/2026-02-order-zip-per-batch/
├── spec.md
│   # Goal: ZIP per batch instead of per order
│   # Affects: BatchXmlMerger, ReadyFileWriter
│   # Does NOT affect: SFTP delivery, order_log schema
├── plan.md
│   # Decisions: SharpZipLib (already in solution), streaming, not in-memory
│   # Files to modify: ...
│   # Files to add: ZipBatchWriter.cs
└── tasks.md
    # 1. ZipBatchWriter + unit tests
    # 2. Wire into BatchXmlMerger + integration test
    # 3. Quartz config migration (if interval changes)
```

In `CLAUDE.md` you add one line in the "Conventions" section: *"Batch compression: ZipBatchWriter, never ZipArchive directly."*

### Practical Workflow Tips

- **Context per task.** `CLAUDE.md`, the spec, and whatever the spec points to. Not every spec you've ever written.
- **Write the ADR late if you have to.** Sometimes you see the pattern only after the third similar implementation. Write it then.
- **Ask what this touches.** An *Impact on existing code* section catches *"ah, this breaks the `IBaseHandler<TSelf>` contract"* before four hours of debugging.
- **Link the spec from the PR:** `Implements: specs/2026-01-order-retry/`. That line gives you feature → spec → code → decision a year later.

---

## SDD in Teams

Solo, the docs protect future-you; add a second person and they become a shared source of truth. What changes is small: **one named owner per artifact, never "the team"**; review in the PR, author plus one reviewer; docs ride in the same PR as the code. The light version for 2–10 people — driver / reviewer / keeper, the spec lifecycle, ADRs as a shared decision log, onboarding, and the failure modes that actually hit small teams — is [`sdd-in-teams-guide.md`](sdd-in-teams-guide.md).

---

## Architecture Decision Records (ADR)

ADRs (Michael Nygard, 2011) fill the gap code leaves: **code shows *what* you did, not *why*.** Each ADR is a short, dated, immutable record of one decision — its context, the choice, the consequences, and the alternatives rejected.

**Write one when a decision** is hard to reverse (ORM, message broker, auth approach), has consequences beyond a single module, was made against the obvious choice (*"why Dapper when the .NET standard is EF?"*), or keeps resurfacing in discussions. **Don't** for naming and style (`CLAUDE.md`, `.editorconfig`), decisions inside one feature (`PLAN.md`), or things obvious from the stack. The test: if a year from now someone asks *"why the hell did we do it this way?"* — that's an ADR.

**Never edit the body of an Accepted ADR.** When the decision changes, write a new ADR with `Supersedes: ADR-NNN` and update only the old one's status header to `Superseded by ADR-NNN — YYYY-MM-DD`. Following the Supersedes links is what makes the decision lineage readable a year later.

Template: [`templates/ADR.md`](../templates/ADR.md); a compact real one: [`ADR-015`](../examples/order-export/docs/adr/ADR-015-delivery-retry-backoff.md) in the order-export example. The full how-to — the Nygard format section by section, MADR and the compact variant, four worked examples, the lifecycle, numbering, anti-patterns — is [`adr-guide.md`](adr-guide.md).

---

## Migrating from a Legacy Repo to SDD

Already have a five-year-old codebase with no `CLAUDE.md` and decisions buried in old Slack threads? Skip the "documentation sprint". Instead: **foundation first, in days** (`CLAUDE.md`, `ARCHITECTURE.md`, maybe `DOMAIN.md`, drafted by the agent from your code and cut hard by you); **specs go forward, never backward** (a spec for code that already shipped is a guess); **ADRs are reactive** (write one when the agent fights an unwritten decision). When a doc and the code disagree, the code wins. The week-by-week shape, the prompts, and worked examples: [`legacy-to-sdd-migration-guide.md`](legacy-to-sdd-migration-guide.md).

---

## Runbook vs Postmortem

Both cover incidents, on different clocks. A **runbook** entry is what the on-call does *right now* — symptoms → diagnosis → recovery → verification — and it's living: updated after every incident. A **postmortem** is what happened, why, and what changes — written once, blameless, then frozen. They're a sequence, not alternatives: a postmortem usually produces a runbook update. Write the first runbook entry when the first incident happens, not before. The full comparison and how to write entries that pass the 3 a.m. test: [`runbook-operations-guide.md`](runbook-operations-guide.md); a postmortem template: [`templates/postmortem.md`](../templates/postmortem.md).

---

## Repository Organization

Almost none of the files above exist on day 1. The earliest version of any SDD repo is:

```
/
├── README.md
├── CLAUDE.md
└── specs/
    └── <first-feature>/spec.md
```

Three files. Everything else is added when a specific trigger fires ([the trigger table](#add-the-rest-reactively-not-proactively)). Docs written on day 1 for a system that doesn't exist yet are mostly wrong. A year in, a healthy repo has the stable layer at the root, `docs/` for ADRs, PRDs, runbooks and integration notes, and `specs/` with one folder or file per change.

### Common variations

- **Monorepo, shared code** (services of one system) — one root `CLAUDE.md` for cross-service conventions plus a `CLAUDE.md` per service for service-specific stack/patterns; same split for `ARCHITECTURE.md` (root: service boundaries; per-service: internals). Reusable code lives in `packages/`, deployables in `apps/` (or `services/`). ADRs in one global `docs/adr/`.
- **Monorepo, no shared code** (independent apps under one roof) — drop `packages/`; each app under `apps/<name>/` is an island with its own deps, lockfile, tests, `docs/` (spec→plan→tasks + local ADRs), and `CLAUDE.md`. The root holds only the genuinely global: README-as-map, shared conventions, cross-cutting ADRs. In CI, add path filters so a change in one app builds only that app.
- **Small project / solo dev** — collapse `docs/` content into top-level files until it gets unwieldy. A single `ARCHITECTURE.md` covering both structure and runbook is fine for a long time.
- **OSS project** — heavier emphasis on `CONTRIBUTING.md` and `LICENSE`; lighter on `ROADMAP.md` and `RUNBOOK.md` (operational stuff is private). `CLAUDE.md` written with external contributors' agents in mind.

### The principle behind the layout

Every folder and every file should be there because **something pulled it into being** — a real reader, a real trigger, a real recurring need. If you're adding one because *"the template says to"*, stop.

---

## Working with the Agent

This guide covers *what* to write down; [`working-with-agents-guide.md`](working-with-agents-guide.md) covers *how to put it in front of the agent* — how it finds files, where the tokens go, how to start and end a session, and what to do when it drifts or can't build from a spec.

---

## Enforcing and Evaluating SDD

For most small teams it's enough that the agent reads good docs, one person reads the PR, and `/sdd-build` breaks the code to check the tests. Add a mechanical gate (a lock on Accepted ADRs, a scan for personal data) when the same mistake has really happened. Ready scripts and hooks: [`quality-gates-guide.md`](quality-gates-guide.md).

---

## Golden Rules

1. **Don't create documents just in case.** Wait until you've explained the same thing repeatedly, forgotten why, or watched someone get stuck.
2. **Five fresh files beat thirty stale ones.** And every file needs someone who keeps it up to date.
3. **The agent builds from the spec, not from the PRD.**
4. **ADRs never change; specs freeze at merge.** When a frozen spec and the code disagree, the code wins.
5. **Give the agent what this task needs,** not everything you have.
6. **Code shows what. Documentation shows why.** A short ADR today beats a perfect one never.

---

*Adapt to your stack and team size.*
