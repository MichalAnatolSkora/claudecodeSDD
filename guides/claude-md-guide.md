# Writing a Good CLAUDE.md

> The one file the agent reads every session. What goes in, what stays out, and how to keep it from turning into a wall of text.

---

## Table of Contents

1. [What CLAUDE.md is — and isn't](#what-claudemd-is--and-isnt)
2. [What goes in CLAUDE.md](#what-goes-in-claudemd)
3. [Writing principles](#writing-principles)
4. [Good vs bad: side-by-side examples](#good-vs-bad-side-by-side-examples)
5. [Sizing by project scale](#sizing-by-project-scale)
6. [The many-docs case](#the-many-docs-case)
7. [Anti-patterns](#anti-patterns)
8. [Template and worked example](#template-and-worked-example)
9. [Maintenance discipline](#maintenance-discipline)

---

## What CLAUDE.md is — and isn't

It does two jobs: it holds the **rules** the agent must follow, and it's the **map** to everything else. Both only cover what the agent would get wrong without them.

It isn't a README (that's for people), an architecture document (that's `ARCHITECTURE.md`), or a description of what's obviously there. *"`src/` contains source code"* costs tokens every session and says nothing.

---

## What goes in CLAUDE.md

A useful CLAUDE.md has these sections, roughly in this order:

### 1. Project overview (1 paragraph)

One paragraph: what the system does, who uses it, what success looks like. The agent uses this to choose idioms and avoid out-of-scope proposals.

> *"This is a B2B order export platform. It processes order data from internal databases, generates partner-specific files (XML or CSV), and delivers them via SFTP to ~12 banking and logistics partners. Used by operations team and partner integration engineers. Success = files delivered on time, with auditable history of every transmission."*

### 2. Stack (versions matter)

The tech the agent should treat as fixed. Versions matter — the agent's idioms for .NET 6 are different from .NET 8.

> - .NET 8, ASP.NET Core
> - Dapper (not EF Core — see ADR-007)
> - MS SQL Server 2022
> - Quartz.NET 3.x for scheduling
> - Serilog for logging, with `IBaseHandler<TSelf>` correlation contract
> - FluentValidation for input validation
> - NUnit + Testcontainers for integration tests

### 3. Commands

How to run, test and lint, exactly as typed. The agent needs these all day, and `/sdd-build` can't do its job without the test command. Include what has to be running first.

> - Test: `dotnet test` (Docker must be running, for Testcontainers)
> - One test: `dotnet test --filter "FullyQualifiedName~RateLimit"`

### 4. Conventions (specific, with examples)

The patterns the agent should follow. Each line should be specific enough that the agent can act on it without guessing.

> - All repositories follow the pattern in `src/Repositories/OrderRepository.cs`: SQL in `const string` at the top of the class, methods named after the intent (`GetOrdersByStatus`, not `Get`).
> - Handlers are pure (no I/O); I/O lives in repositories. See `src/Application/Handlers/_pattern.md`.
> - SQL keywords UPPERCASE, identifiers `snake_case` (`app.order_log`, `id`, `created_at`).
> - Logging: every method that touches the database calls `_logger.LogInformation` with the operation name and the order id (or batch id).

### 5. Do NOT (anti-patterns by name)

The mistakes the agent would otherwise make. Start this list from mistakes it has actually made.

> - Do NOT propose Entity Framework, DbContext, or LINQ-to-SQL (see ADR-007).
> - Do NOT add `MediatR` or CQRS. Handlers are called directly from controllers.
> - Do NOT use `Console.WriteLine` for logging — Serilog only.
> - Do NOT create new top-level folders without an ADR.
> - Do NOT write code in the `_archived/` folder; it's reference-only.

### 6. Active decisions (Accepted ADRs)

A one-line summary per active ADR. Update this when you add or supersede an ADR.

> - **ADR-001** — Repository per aggregate, hand-written SQL in constants
> - **ADR-007** — Dapper for data access (not EF Core)
> - **ADR-014** — Per-environment Quartz config in database (supersedes ADR-003 from 2026-Q3)

Including this list serves two purposes: the agent gets the current decision set without reading every ADR file, and the next contributor sees what's settled vs unsettled. (For how to write the ADRs themselves — format, lifecycle, Supersedes pattern — see [`adr-guide.md`](adr-guide.md).)

### 7. Documentation map (essential if you have > 10 docs)

A table that tells the agent which doc to read for which type of task.

> | Task | Read first |
> |------|------------|
> | Adding a new SQL query | `DOMAIN.md` (terminology), `src/Repositories/OrderRepository.cs` (pattern) |
> | New API endpoint | `ARCHITECTURE.md` § API, `docs/adr/ADR-005-rest-conventions.md` |
> | Background job | `ARCHITECTURE.md` § Scheduling, ADR-014 |
> | Production incident | `docs/runbooks/` (find by symptom) |
> | New external integration | `ARCHITECTURE.md` § Integrations |
> | Deployment / rollback | `OPERATIONS.md` § Release |

### 8. What to skip

Tell the agent what *not* to read. Especially valuable as the repo grows.

> - Do NOT read `docs/_archived/` unless I explicitly ask — it's historical.
> - Do NOT treat shipped specs under `specs/` as current instructions — they're history; the code wins.
> - Do NOT load `docs/postmortems/` for routine work — only relevant when an incident is being investigated.

## Writing principles

1. **Write down what the agent gets wrong.** If it would guess right without the line, delete the line.
2. **Be specific.** Names, versions, file paths. *"Follow `src/Repositories/OrderRepository.cs`"* beats *"use the repository pattern"*.
3. **Keep it short.** Anthropic suggests [under 200 lines](https://code.claude.com/docs/en/memory). The longer it gets, the less any one line weighs.
4. **Add lines when something happens:** you corrected the same thing again, an ADR was accepted, a line turned out wrong. Don't try to think of every rule in advance.
5. **Adding a line? Look for one to delete.** Corrections only ever add. Nothing else pushes back.

---

## Good vs bad: side-by-side examples

The difference between a useful CLAUDE.md line and a useless one is usually about specificity. Examples:

### Conventions

**Bad:**
> Use the repository pattern.

**Good:**
> All repositories follow `src/Repositories/OrderRepository.cs`: SQL in `const string` at the top of the class, public methods named after intent (`GetOrdersByStatus`, not `Get`). No business logic inside repositories.

### Do NOT

**Bad:**
> Avoid bad practices.

**Good:**
> Do NOT use Entity Framework. We use Dapper (ADR-007). Don't propose `DbContext`, EF migrations, or LINQ-to-SQL — those are forbidden in this repo.

### Doc map

**Bad:**
> | Database stuff | See `docs/` folder |

**Good:**
> | Writing a new SQL query | `DOMAIN.md` for terminology, `src/Repositories/_pattern.md` for query style, `docs/schemas/app.sql` for current schema |

### Stack

**Bad:**
> Modern .NET stack.

**Good:**
> .NET 8 (not .NET Framework or .NET 6). ASP.NET Core minimal APIs (not MVC controllers). Dapper 2.x (not Dapper.Contrib for joins). MS SQL Server 2022.

The pattern across all of these: *specific names, version numbers, file paths, and explicit prohibitions* beat abstract intentions.

---

## Sizing by project scale

It doesn't grow with the codebase. A tiny project needs 20–40 lines, most need 80–200. If yours is heading past that, the question is what to move out:

- **Only matters in one part of the code?** A rule in `.claude/rules/` with a [path filter](https://code.claude.com/docs/en/memory), or a `CLAUDE.md` in that folder. Both load only when the agent works there.
- **Explains a decision?** An ADR, with one line here.
- **Describes structure?** `ARCHITECTURE.md`.
- **Just your own preference?** `~/.claude/CLAUDE.md`, which applies to all your projects.

---

## The many-docs case

With thirty documents in the repo, the agent finds the wrong one as easily as the right one. Four things help:

**A map by task, not by file.** The agent thinks *"I need a new endpoint"*, so that's how the table should read: *new endpoint → `ARCHITECTURE.md` § API*.

**What to skip.** Archived docs, merged specs, old research.

**Who wins.** *"If a doc and the code disagree, the code wins, and tell me. If `CLAUDE.md` and an ADR disagree, the ADR wins."*

**Only listed ADRs count.** The Active decisions section is the gate. Everything else in `docs/adr/` is history.

`CLAUDE.md` can also pull in a file with `@path/to/file`. That saves copying, not tokens: the file loads every session.

---

## Anti-patterns

1. **Generic advice.** *"Write clean code"*, *"follow SOLID"*. It changes nothing.
2. **Generated and never cut.** Whatever `/init` or the agent drafts will be half obvious. Delete that half.
3. **Stale lines.** A superseded ADR or an old version number here does more damage than anywhere else, because this file gets believed.
4. **No Do NOT section.** The known traps are the best lines you have.
5. **Pointers with nothing in them.** *"See `docs/X.md`"* makes the agent open the file just to find out whether it matters. Give the gist in one sentence, then the link.

---

## Template and worked example

Two ready files, so this guide doesn't repeat them:

- **[`templates/CLAUDE.md`](../templates/CLAUDE.md)** — the starter. A project-agnostic **behavioral layer** on top (four sections: *Think Before Coding*, *Simplicity First*, *Surgical Changes*, *Goal-Driven Execution*), then a separator, then the **project layer** — the sections from [What goes in CLAUDE.md](#what-goes-in-claudemd), bracketed for you to fill in. Cut what you don't need; don't add anything you can't justify in a sentence.
- **[`examples/order-export/CLAUDE.md`](../examples/order-export/CLAUDE.md)** — the project layer filled in for a fictional app: stack, conventions, Do NOT, a curated Active decisions list, a doc map, what to skip.

### Why two layers

- **The behavioral layer addresses meta-mistakes** the LLM makes by default — assuming, hiding confusion, overcomplicating, drifting beyond scope. These rules apply regardless of stack or domain.
- **The project layer addresses repo-specific mistakes** the agent would make from its priors (proposing EF when you use Dapper; reaching for MediatR; inventing file paths).
- **Portable.** On a new project you keep the behavioral layer verbatim and rewrite only the project layer.
- **Short on lines?** If you work alone, move the behavioral layer to `~/.claude/CLAUDE.md`. It then applies to every project, and the repo file is only about this one.

**About the attribution.** The behavioral layer isn't original to this repo: it's a literal copy of [community-shared coding rules](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) (in turn inspired by Andrej Karpathy's style of LLM-coding discipline), and the template carries an attribution block. Keep it. If you adapt sections 1–4, mark what's verbatim, what's adapted, and what you wrote yourself — silently rewriting and dropping the attribution is the one thing not to do. And adopt before you adapt: the upstream wording is tighter than most teams' first draft.

---

## Maintenance discipline

- **ADR accepted or superseded:** update Active decisions in the same PR.
- **Stack upgraded, folder moved, command changed:** same PR.
- **The agent repeats a mistake:** add a line.
- **The file feels long:** read it top to bottom once and delete what you can't justify.

A good source of lines is the agent. At the end of a session, **prompt:**

```text
What did I correct you on today that should be in CLAUDE.md? List it, don't edit.
```

---

*Related: [`working-with-agents-guide.md`](working-with-agents-guide.md) (how the agent finds files), [`adr-guide.md`](adr-guide.md).*
