# Writing Good Architecture Decision Records (ADRs)

> Code shows *what* you did; an ADR records *why*. The format, when to write one, how to replace one, and four worked examples.

---

## Table of Contents

1. [Framing — what an ADR is and isn't](#framing--what-an-adr-is-and-isnt)
2. [When to write an ADR (and when not)](#when-to-write-an-adr-and-when-not)
3. [The Nygard format, section by section](#the-nygard-format-section-by-section)
4. [Alternative formats](#alternative-formats)
5. [Status lifecycle in depth](#status-lifecycle-in-depth)
6. [The Supersedes pattern in depth](#the-supersedes-pattern-in-depth)
7. [Worked examples](#worked-examples)
8. [Numbering, naming, file organization](#numbering-naming-file-organization)
9. [Cross-referencing ADRs](#cross-referencing-adrs)
10. [ADRs and the trio](#adrs-and-the-trio)
11. [The ADR review process](#the-adr-review-process)
12. [Agent-assisted drafting](#agent-assisted-drafting)
13. [Anti-patterns](#anti-patterns)

---

## Framing — what an ADR is and isn't

An **Architecture Decision Record** is a short, dated, immutable document capturing:

- A decision the team made
- The context that made it necessary
- The alternatives considered
- The consequences accepted

Michael Nygard introduced the format in [2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). The motivation: *"code shows what you did, but not why."* A year later you're staring at unusual code; without an ADR, the why lives only in someone's head — and that person might have left.

### What an ADR is NOT

- **Not a spec.** A spec describes a feature being built. An ADR describes a *decision* about how the system is shaped. Specs freeze after merge; ADRs are immutable from the day they're Accepted.
- **Not a design document.** Long structural explanations belong in `ARCHITECTURE.md`. An ADR is 1–2 pages, focused on *one* decision.
- **Not a post-mortem.** Post-mortems describe what went wrong; ADRs describe what was chosen. Different artifact, different lifecycle.
- **Not living documentation.** Once Accepted, you don't edit an ADR. You write a new one that supersedes it.

The most common mistake is over-scoping — turning the ADR into a mini-architecture document. Keep each one to a single decision.

---

## When to write an ADR (and when not)

### Write an ADR when a decision

- **Is hard to reverse.** ORM choice, message broker, authorization approach, primary database, deployment platform.
- **Has consequences beyond a single module.** Logging convention across the system. Error-handling protocol. Versioning strategy.
- **Was made against the obvious choice.** *"Why Dapper when the .NET standard is EF?"*, *"Why custom auth when OAuth libraries exist?"* These are the decisions that get re-litigated most.
- **Keeps resurfacing in discussions.** If you've explained the same choice three times in PR review, write the ADR. It ends the cycle permanently.
- **Trades off something important.** *"Faster build at the cost of test isolation."* The trade-off is the artifact's value.

### Do NOT write an ADR for

- **Variable naming, formatting, code style** — that's `CLAUDE.md` or `.editorconfig`.
- **Decisions inside a single feature** — that's `PLAN.md`.
- **Things obvious from the stack** — *"we use async/await"* — wasted ceremony.
- **Reversible conventions** — if changing your mind would take an afternoon, it's a convention, not an ADR.

**The practical test:** *"If a year from now someone asks 'why the hell did we do it this way?' — that's an ADR."*

If the answer would be *"because we always did"* or *"someone decided in a Slack thread"*, you needed an ADR you don't have.

---

## The Nygard format, section by section

The canonical sections, in order. Each has a specific job; cutting one breaks the artifact.

### `# ADR-NNN: <Short title>`

The title is a **noun phrase**, not a question or a verb. *"Dapper as the Data Access Layer"*, not *"Should we use EF or Dapper?"* and not *"Use Dapper instead of EF."* The decision is the headline; the deliberation lives below.

`NNN` is sequential from 001, zero-padded for sort order. Don't skip numbers; don't reuse.

### `## Status`

One of: `Proposed`, `Accepted`, `Superseded by ADR-NNN`, `Deprecated`, `Rejected`. Include the date. For `Superseded`, the link to the replacement is mandatory.

```
## Status
Accepted — 2026-05-20
```

### `## Context`

Why this decision was necessary. The *forces* that pushed the choice — technical, business, social. 3–6 sentences usually. The future reader uses this section to verify whether your forces still apply.

What belongs here:
- The system constraint that made the decision necessary
- Constraints from other (already-decided) ADRs that bound the option space
- Quantitative considerations (e.g., *"10k+ records per batch"*)
- Team / org constraints (e.g., *"team knows T-SQL, not LINQ"*)

What does NOT belong: the decision itself. Save that for `Decision`.

### `## Decision`

What you chose. Should be **short — 2 to 4 sentences**. Not a tutorial; not an explanation of how the chosen tool works. Just the choice, plus enough constraint that the agent (and the future engineer) can act on it.

```
## Decision
We use Dapper as the sole data access layer. Repositories are
hand-written, one class per aggregate. SQL lives in constants in
the repo class, not in `.sql` files.
```

If you find yourself writing more than ~4 sentences here, you're explaining; explanation lives in `Context` (why) or `Consequences` (what happens).

### `## Consequences`

What follows from the decision. Both positive *and* negative — an ADR with only positives is propaganda, not documentation.

Split into **Positive / Negative / Neutral**:

- **Positive** — the benefits you got
- **Negative** — what you gave up; what becomes harder
- **Neutral** — side effects that aren't clearly good or bad; constraints they introduce on later decisions

The Negative section is the one future readers value most. *"We chose X; here's what X cost us"* tells them whether to keep paying that cost.

### `## Alternatives rejected`

The options you considered and chose not to take. One short bullet per alternative: name + one-sentence reason.

This is the single most important section for future readers. Without it, the ADR reads as *"we did X because we did X."* With it, the reader can verify whether the rejected alternatives still deserve rejection — and, if not, write the supersede.

### `## References` (optional but useful)

Spike PRs, comparison documents, meeting notes, links to specs that prompted the decision. Anything that would let a future reader trace the evidence.

---

## Alternative formats

### MADR (Markdown Any Decision Records)

A *richer* template than Nygard, not a lighter one: on top of Context and the decision outcome it adds **Decision Drivers**, **Considered Options**, and a **Pros and Cons** subsection per option. Choose MADR when you want the option analysis spelled out inside the record — high-stakes choices where reviewers should see the full comparison, not just the winner and a bullet list of rejects.

Format: same one-markdown-file-per-decision shape, more required sections. Document the choice in `CLAUDE.md` so the team is consistent.

### The compact variant (this repo's example)

The repo's own worked example, [`ADR-015`](../examples/order-export/docs/adr/ADR-015-delivery-retry-backoff.md), uses a sanctioned compact layout, a good fit for 1–10 teams: title as `# ADR-015 — <title>`, a one-line `**Status:** Accepted · **Date:** 2026-02` instead of a Status section, `## Alternatives considered` instead of "Alternatives rejected", and Consequences as **Good:** / **Cost:** / **Follow-up:** bullets. Same information, less scaffolding. The Nygard layout above stays the default.

The format matters less than the *consistency*. Pick one; use it everywhere.

---

## Status lifecycle in depth

| Status | Means |
|--------|-------|
| `Proposed` | Up for discussion. Anything in it may still change. |
| `Accepted` | In force. From here only the status line may change, never the body. |
| `Superseded by ADR-NNN` | Replaced. The new ADR's Context says what changed. |
| `Deprecated` | Not recommended any more, no replacement yet. Rare. |
| `Rejected` | A proposal that didn't make it. Keep the file so its number isn't reused. |

One exception to "never the body": when an ADR is deprecated or superseded you may append a dated note at the end ([Example 4](#example-4-a-deprecated-adr-with-no-replacement)).

Working alone, or when the decision is already made, write the ADR as `Accepted` straight away. `Proposed` is for a decision that's genuinely still open.

---

## The Supersedes pattern in depth

**The key rule:** you never edit the body of an Accepted ADR. You change only the status header, and you write a new ADR with the new decision.

This is what keeps the history reconstructible. Someone reading the repo in 2030 can trace the decision lineage by following Supersedes links.

### Single supersede

The basic case: ADR-014 replaces ADR-003.

```markdown
# ADR-014: Quartz Configuration from Database
## Status
Accepted — 2026-05-20
Supersedes: ADR-003
```

And in ADR-003:

```markdown
# ADR-003: Quartz with Configuration in appsettings.json
## Status
Superseded by ADR-014 — 2026-05-20
## Context
[unchanged — history must stay]
...
```

Two header changes total; no body edits.

### Supersede chains

If ADR-031 later replaces ADR-014, only ADR-014's status changes. ADR-003 keeps pointing at ADR-014. Each one names its immediate replacement.

### Partial supersedes

ADR-007 allows `Dapper.Contrib` for simple CRUD. A year later you want to drop it altogether and keep the rest. Write ADR-019 with `Supersedes: ADR-007 (partial: the Dapper.Contrib clause)` and say in its body what still stands.

---

## Worked examples

### Example 1: A fresh Accepted ADR

```markdown
# ADR-007: Dapper as the Data Access Layer

## Status
Accepted — 2026-01-15

## Context
The system processes orders with HDR/DTL files, where critical needs include:
- batch query performance (10k+ records per order)
- full control over SQL (`legacy_import` schema with many joins)
- debugging simplicity — team knows T-SQL better than LINQ

EF Core would be the natural choice for a new .NET 8 project, but:
- EF migrations don't align with our existing DDL-diff process
- LINQ-to-SQL produces unpredictable plans on complex queries
- our repositories would write raw SQL via `FromSqlRaw` anyway

## Decision
We use Dapper as the sole data access layer. Repositories are hand-written,
one class per aggregate (`OrderImportRepository`, `OrderLogRepository`).
SQL lives in `const string` at the top of the repo class, not in `.sql` files.

## Consequences

**Positive:**
- Full control over generated SQL
- Easier code review (you see exactly what hits the database)
- No hidden N+1
- Smaller dependency graph

**Negative:**
- Manual DTO ↔ record mapping (boilerplate)
- No change tracking — updates require explicit SQL
- Integration tests matter more than with EF (less "free" type validation)

**Neutral:**
- DDL migrations handled by separate tooling (DbUp or custom scripts)
- `Dapper.Contrib` only for simple CRUD, never for joins

## Alternatives rejected

- **EF Core 8** — see Context
- **NHibernate** — abandoned by community; younger devs don't know it
- **Linq2Db** — interesting, but smaller community and less familiar to the team

## References

- Spike: PR #87 (EF vs Dapper comparison on `order_log` query)
- Discussion: architecture meeting notes 2026-01-10
```

A few things to notice:

- Decision is **3 sentences**. No tutorial on how Dapper works.
- Context explains *why this team specifically* — generic forces would be a red flag.
- Consequences includes negatives by name. *"Manual DTO mapping is boilerplate"* — that's honest.
- Alternatives Rejected names each option; the future reader can verify they still deserve rejection.

### Example 2: A Superseded ADR pair

**The original (ADR-003) after supersede — header changed only:**

```markdown
# ADR-003: Quartz.NET with Configuration in appsettings.json

## Status
Superseded by ADR-014 — 2026-05-20

## Context
[unchanged — original 2025-03-10 content stays intact]
We need a scheduling system for batch jobs. Quartz.NET is the .NET standard;
config in appsettings.json is the natural fit because...

## Decision
[unchanged — the original decision text]

## Consequences
[unchanged]

## Alternatives rejected
[unchanged]
```

Notice: only the Status header changed. The body is exactly as written in 2025-03-10. Someone reading the repo in 2030 sees both the original decision and the fact that it was later replaced.

**The replacement (ADR-014):**

```markdown
# ADR-014: Quartz Configuration from Database Instead of appsettings

## Status
Accepted — 2026-05-20
Supersedes: ADR-003

## Context
ADR-003 (2025-03-10) established Quartz configuration in appsettings.json.
Since then new requirements emerged:
- Different schedules per environment (DEV / TEST / PROD)
- Ability to change cron expressions without a deployment
- Audit trail of schedule changes for compliance

The original rationale in ADR-003 doesn't address these — config flat files
can't be changed at runtime, and they aren't auditable.

## Decision
Quartz job definitions live in `app.quartz_jobs` (DB table). The application
reads from the table at startup and on a 60-second poll. Schema migrations
for the table follow our standard DDL-diff process.

## Consequences

**Positive:**
- Per-environment schedules without separate config files
- Cron changes without deployment
- Audit trail via the table's `updated_at` and `updated_by` columns

**Negative:**
- One more table to operate (backups, migrations)
- 60-second polling adds startup-time latency on schedule changes
- Local dev requires a populated table (handled via seed script)

**Neutral:**
- ADR-003 stays as historical context; new jobs go to the DB; existing
  appsettings-based jobs migrate in spec `2026-07-quartz-db-migration`

## Alternatives rejected
- **Keep appsettings.json** — see Context; doesn't meet new requirements
- **Per-environment config files** — solves env split, not runtime change
- **Feature flag service** — overkill for cron strings; we don't have one

## Migration
- Existing jobs stay on appsettings until end of Q3 2026
- New jobs go to the DB table immediately
- Full migration tracked by spec `specs/2026-07-quartz-db-migration/`

## References
- Spike: PR #142 (DB-backed config prototype)
- Original: ADR-003
```

Notice the `Migration` section — useful when the supersede has phased rollout. Treat it as optional; include when relevant.

### Example 3: A Proposed ADR under discussion

A `Proposed` ADR looks like an `Accepted` one with two tells: the **Status** line reads `Proposed — <date>`, and it carries an **`## Open questions (resolve before Accept)`** block — e.g. *"HMAC vs mTLS for signing the webhook calls? what's the partner-side retry policy? does the polling-fallback interval change?"*. While it's `Proposed`, anyone may edit the content. Once those questions are answered they collapse into the Decision and Consequences, the `Open questions` block disappears, and Status flips to `Accepted` (after which the body freezes).

### Example 4: A Deprecated ADR with no replacement

Rare but useful when you know an approach has problems but haven't decided what's next.

```markdown
# ADR-011: Synchronous Webhook Retries with Exponential Backoff

## Status
Deprecated — 2026-09-04

## Context
[Original 2025-08 content — unchanged]
...

## Decision
[Original — unchanged]

## Consequences
[Original — unchanged]

## Deprecation note (2026-09-04)
This approach causes head-of-line blocking when one slow partner saturates
the worker pool. We've seen this twice in production. A queue-based async
model would be better, but we haven't committed to a specific queue
technology yet (Redis Streams? RabbitMQ? Postgres LISTEN/NOTIFY?).

For now: do NOT add new partners to this pattern. Existing partners stay
until a replacement ADR is written. Tracking in `specs/2026-10-webhook-async-discovery`.
```

Notice: the body still isn't edited. A *new section* (`Deprecation note`) is appended at the bottom, with its own date. The original Decision and Consequences stay intact.

---

## Numbering, naming, file organization

### Numbering

- Sequential from `001`, zero-padded to 3 digits (`ADR-007`, not `ADR-7`).
- **No gaps.** If a `Proposed` ADR is abandoned, never delete the file — flip its Status to `Rejected` with a one-line note why. The number stays visible on disk, so "scan `docs/adr/` for the highest number" always gives the right next one, and nothing ever gets silently reused. Renumbering breaks every external reference.
- **No sub-numbers.** No `ADR-002.1`, no `ADR-002-v2`. Decision changes → new top-level number with `Supersedes`.

### Filenames

`ADR-NNN-<short-slug>.md` — slug is kebab-case, ideally 2–4 words.

Good: `ADR-007-dapper-data-layer.md`, `ADR-014-quartz-db-config.md`
Bad: `ADR-007-the-decision-about-using-dapper-instead-of-entity-framework-core.md`
Worse: `ADR-007.md` (no slug — hard to navigate)

### Directory

`docs/adr/`. 
No subfolders by topic: the numbers and the Active decisions list in `CLAUDE.md` are enough to find things.

---

## Cross-referencing ADRs

ADRs are most valuable when they're *findable* from where the decision shows up.

### From code

A short comment with the ADR number, at the top of the affected file or method:

```csharp
// ADR-007: Dapper-only data access. No EF here.
public sealed class OrderRepository
{
    ...
}
```

The agent (and humans) can grep for `ADR-` to find every reference. Avoid prose explanations of *why* — that's what the ADR is for; just link.

### From PRs

In the PR description: *"Implements `specs/2026-05-x/`. Follows ADR-007 (Dapper)."* The PR has a permanent trail back to the decision.

### From other ADRs

When ADR-019 builds on ADR-007 without superseding, reference it in Context: *"Per ADR-007, data access goes through hand-written repositories. This ADR extends that…"*

### From `CLAUDE.md`

A short "Active decisions" list, by number with one-line summaries:

```markdown
## Active decisions (Accepted ADRs)
- ADR-001 — Repository per aggregate
- ADR-007 — Dapper for data access (not EF)
- ADR-014 — Quartz config in DB (supersedes ADR-003)
```

Do **not** list Superseded or Deprecated ADRs here — the agent should not treat them as authoritative.

---

## ADRs and the trio

How ADRs connect to the spec → plan → tasks loop (see [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md)):

- **`PLAN.md` cites the ADRs that constrain it.** The plan's § Technical decisions lists the Accepted ADRs it must respect (ADR-007 Dapper, ADR-014 Quartz, …); `/sdd-spec` and `/sdd-build` check the plan against them.
- **Hard decisions graduate into ADRs.** When a genuinely hard call surfaces during spec review or implementation, it leaves the trio: write a new ADR, reference it from the plan, and add it to `CLAUDE.md` § Active decisions. That's exactly how this repo's example [ADR-015](../examples/order-export/docs/adr/ADR-015-delivery-retry-backoff.md) came out of the `delivery-retry` trio.
- **Solo case:** you accept your own ADR. The value is the written alternatives, not the ceremony.

---

## The ADR review process

The ADR goes in the same PR as the change it explains, or in its own PR if the decision needs discussing first. Merged as `Accepted` means decided. What to look for when reviewing one:

- **Context** says why a decision was needed, and those reasons are true.
- **Alternatives rejected** are options somebody actually considered.
- **Consequences** names at least one real cost.
- It doesn't contradict another Accepted ADR. If it does, one of them has to supersede the other.

---

## Agent-assisted drafting

Two commands already draft ADRs: `/sdd-architecture` writes the first ones, and `/sdd-spec` writes one when a plan makes a decision that's hard to reverse. For everything else, three prompts.

### Draft a new ADR from a decision summary

**Prompt:**

```text
I just decided to use [X] instead of [Y] for [reason].

Draft an ADR with: Status, Context, Decision, Consequences,
Alternatives rejected.
Use the next available number (scan docs/adr/ for the highest).
Status: Accepted, today's date.

Ask me which alternatives I actually considered; don't invent them.

Show me the draft before saving. Anything you're unsure about,
mark [VERIFY].
```

### Draft a Supersedes ADR

**Prompt:**

```text
ADR-NNN currently says [old approach]. We're changing to [new approach]
because [reason].

Draft a new ADR that supersedes ADR-NNN. Use the next available number.
Status: Accepted, today's date.

Include a Migration section if relevant (when does the new ADR take effect;
what happens to code following the old one).

Don't edit ADR-NNN yet. I'll change its Status header after this draft is final.
```

### Find implicit decisions worth an ADR

**Prompt:**

```text
Scan src/ for code that looks like a deliberate decision (custom code
where a standard library exists, workarounds with explanatory comments,
unusual patterns).

For each candidate:
1. Describe what was decided (one sentence)
2. Best guess at why (cite comments / commit messages)
3. Mark whether this is worth a new ADR

Return a list. Don't draft the ADRs — I'll pick which to formalize.
```

---

## Anti-patterns

1. **Editing an accepted ADR.** The history stops being reliable. Supersede it instead. ([A hook can enforce this](quality-gates-guide.md#gate-1-accepted-adrs-dont-get-rewritten).)
2. **Written long after, pretending otherwise.** Sometimes you have to write one years later. Then say so in Context: *"Decided around 2022, written down in 2026 from memory and the code; some detail is reconstructed."*
3. **An ADR for something reversible.** *"camelCase for JSON keys"* is a line in `CLAUDE.md`.
4. **No alternatives.** If there was only one option, there was no decision.
5. **A manual in the Decision section.** Two to four sentences. How the tool works is in the tool's docs.
6. **Written by the agent, read by nobody.** It will invent a plausible Context and generic alternatives. Check both.
7. **A stale Active decisions list.** The agent trusts the list in `CLAUDE.md`. Update it in the same PR as the ADR.

---

*Related: [`claude-md-guide.md`](claude-md-guide.md) (the Active decisions list), [`legacy-to-sdd-migration-guide.md`](legacy-to-sdd-migration-guide.md) (ADRs for a codebase that never had them).*
