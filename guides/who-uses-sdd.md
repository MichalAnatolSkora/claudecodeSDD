# Who uses spec-driven development (and what they call it)

> Real teams and tools that do the same thing: **write down what you're building, before you build it.** Some call it spec-driven development; most call it something else. Handy when someone asks *"is this just a Claude Code fad?"* — it isn't.

---

## The short version

"Spec-driven development" is a new name for an old habit: decide what you're building and why, in writing, before the code. AI agents made the habit pay off sooner, because an agent with context guesses less.

Notes, not a survey. Tools change fast, so check before you quote this.

---

## AI-coding tools — who uses what

Most of them landed on the same idea: **one file the agent always reads first.**

| Tool / team | What they use | What it is |
|-------------|---------------|------------|
| **GitHub** (Microsoft) | [`spec-kit`](https://github.com/github/spec-kit) | A "Spec-Driven Development" toolkit: spec → plan → tasks, driven by slash commands. Works with Copilot, Claude Code, Gemini CLI, Cursor and others. |
| **Anthropic** | Claude Code + `CLAUDE.md` | An instruction file the agent reads every session, plus plan mode. The building blocks this repo uses. |
| **AWS** | **Kiro** | A spec-driven agentic IDE: each feature gets `requirements.md` (EARS-style acceptance criteria) / `design.md` / `TASKS.md`, plus steering files for project conventions. |
| **Cursor** | Project Rules (`.cursor/rules/*.mdc`) | Same idea as `CLAUDE.md` — conventions files the agent always reads. The older single-file `.cursorrules` is deprecated legacy. |
| **Cross-tool** | [`AGENTS.md`](https://agents.md) | A tool-neutral instructions-file convention, adopted by OpenAI Codex, Google Jules, Cursor, and many others. This repo ships one too — a thin pointer to `CLAUDE.md`. |
| **OpenSpec** | open-source workflow | A tool-agnostic spec-driven workflow for AI coding assistants: each change is a spec proposal (delta) reviewed before code and archived after it ships. |
| **Aider** | [conventions file](https://aider.chat/docs/usage/conventions.html) | Loaded when configured (`--read` / `.aider.conf.yml`). |
| **Continue.dev** | rules files (`.continue/rules/`, formerly `.continuerules`) | Per-repo rules. |
| **Cline** | `.clinerules` | Per-repo rules. |

---

## There's no single "SDD" — and every tool picks a side

- **Light but incomplete.** The rules-file tools give you one file the agent reads, and stop there. Nothing asks for a spec before a plan.
- **Complete but heavier.** Kiro is a whole IDE with its own file formats. spec-kit is open source and works with any agent, but comes with a scaffolder, generated files and more steps.

This repo sits in between: a few markdown files, five commands, nothing to install beyond copying them. If you outgrow it, your specs are plain files and go with you.

The other difference is where you may start. Spec-first tools expect a spec before any code. Many products start as a prototype instead, so `/sdd-prd` can read a working PoC and write the PRD from it. The spec-first rule starts with your *next* change.

---

## Engineering orgs — who did it before AI

These teams wrote things down before coding long before AI agents.

| Org | What they call it | What it is |
|-----|-------------------|------------|
| **Amazon** | Working Backwards / **PR-FAQ** | A new product starts as a fake press release + an FAQ, reviewed *before* any code. Plus the "6-page memo, read in silence, then discuss" meeting culture. (Book: *Working Backwards*, 2021.) |
| **Google** | **Design docs** + RFCs | Context, goals, non-goals, design, alternatives, rollout — a PRD + ADR + plan in one. (See Malte Ubl, [*Design docs at Google*](https://www.industrialempathy.com/posts/design-docs-at-google/).) |
| **Stripe** | **RFCs** | Long-form written proposals, treated with the same rigor as code. Decisions land in writing before code does, and the doc survives as memory. |
| **Basecamp / 37signals** | **Shape Up** | Work starts from a *pitch* — problem, appetite, solution sketch, rabbit holes, no-gos — which is basically a modern spec. ([Free book](https://basecamp.com/shapeup).) |
| **Microsoft** (broadly) | Design docs, post-mortems, ADRs | A long history across teams; GitHub (Microsoft-owned) productized it for the AI era with spec-kit. |

---

## Older ideas SDD borrows from

- **IETF RFCs** (1969–) — the original "write the spec before the code." Every internet standard starts as one.
- **ADRs** — Architecture Decision Records, formalized by Michael Nygard (2011). Now standard tooling, and the basis for this repo's ADR layer.
- **C4 model** (Simon Brown) — structured architecture diagrams: Context → Container → Component → Code.
- **Diátaxis** (Daniele Procida) — splits docs into Tutorial / How-To / Reference / Explanation.
- **Pre-mortems** (Gary Klein) — write the failure story *before* launch, to surface risks early. Maps to a spec's Risks / Open questions.

---

*Back to the method: [`spec-driven-development-guide.md`](spec-driven-development-guide.md).*
