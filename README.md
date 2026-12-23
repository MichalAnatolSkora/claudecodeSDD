# Spec-Driven Development with AI Coding Agents

Write down what you want before the agent writes code. Then have it build exactly that, test first.

This repo has five slash commands for Claude Code that run that loop, a set of templates, and guides for when you want the reasoning. It's built for teams of 1–10: plain markdown files in your repo, nothing to install beyond the commands, nothing that locks you in.

## Start using it

**1. Install the commands.** From your repo's root:

```bash
npx degit MichalAnatolSkora/claudecodeSDD/templates/.claude/commands .claude/commands --force
```

It only adds or updates the `sdd-*` files; your other commands stay. Run it again to update. (Installed before November 2026? Delete the old numbered files, `.claude/commands/sdd-1-*.md` to `sdd-7-*.md`.)

**2. Give the agent a `CLAUDE.md`,** if you don't have one:

```bash
[ -e CLAUDE.md ] || curl -fsSL https://raw.githubusercontent.com/MichalAnatolSkora/claudecodeSDD/main/templates/CLAUDE.md -o CLAUDE.md
```

Then paste this into Claude Code:

```text
Fill in the bracketed sections of CLAUDE.md from this repo. Leave everything above
"Project-specific conventions" as it is. Run the build and test commands before
writing them down. Under Conventions and Do NOT, keep only what you'd otherwise get
wrong. Delete sections that don't apply. Mark guesses [VERIFY] and show me the result
before saving.
```

Already have a `CLAUDE.md`? Keep it. Check that it says how to run the tests; the build depends on that. No tests in the project yet? `/sdd-build` will propose a setup first.

Commit `CLAUDE.md` and `.claude/commands/`.

**3. Pick a real change, something you'd do this week anyway,** and run:

```text
/sdd-spec <the change, in a sentence or two>
/sdd-build
```

`/sdd-spec` shows you the spec and waits. **Read the acceptance criteria properly: they decide what gets built and tested, and nobody else checks them.** Then it writes the plan and tasks and waits again. `/sdd-build` does the rest on a feature branch, one commit at a time. It never pushes.

**4. Finish as you normally would:** read the diff against the acceptance criteria, push, open a PR, merge. From then on the spec is history; the next change gets a new one.

**5. After the change,** if you had to correct the agent on something it will get wrong again, add one line to `CLAUDE.md`.

That's the whole method. Do it for three changes before reading any guide below.

## The commands

| Command | When | What it does |
|---------|------|--------------|
| `/sdd-spec` | every change | writes the spec, then the plan and tasks, stopping for your OK after each |
| `/sdd-build` | every change | checks the spec, then failing test → code → commit per task; finally breaks the code to prove the tests notice |
| `/sdd-check` | sometimes | read-only second opinion on a spec or PRD, best from a fresh session |
| `/sdd-prd` | rarely | drafts a PRD from an idea or a working PoC, then slices it into features |
| `/sdd-architecture` | once | a short `ARCHITECTURE.md` plus an ADR per big decision |

**How much to write:**

| Change | Write |
|--------|-------|
| One-liner, config tweak | nothing, just the PR |
| Bug fix | a short spec: goal, out of scope, acceptance criteria |
| Refactor | one file or a folder, by size; the criteria say what must not change |
| Small feature | one file: spec, plan, tasks |
| Bigger feature | a folder with three files |
| New product or direction | a PRD first, then slices |

Not using Claude Code? The command files are plain prompts; paste them into any agent, with your input in place of `$ARGUMENTS`. Keep `sdd-check.md` in the repo, because two of the others read it.

## Guides

Read when you need them, not before.

| Guide | Read it when |
|-------|--------------|
| [SDD in 5 files](guides/sdd-in-5-files.md) | you want the method on one page |
| [Spec → plan → tasks](guides/spec-plan-tasks-guide.md) ★ | you want to write better specs; the core guide, with three worked examples |
| [The whole flow](guides/flow-guide.md) | you're starting a product, or aren't sure which step comes next |
| [Overview](guides/spec-driven-development-guide.md) | you want the map: when SDD pays off, which file to add when |
| [Testing](guides/testing-guide.md) | the agent's tests pass and you don't trust them |
| [Writing CLAUDE.md](guides/claude-md-guide.md) | the agent keeps ignoring your conventions |
| [Working with agents](guides/working-with-agents-guide.md) | the agent drifts, stalls, or burns through tokens |
| [ADRs](guides/adr-guide.md) | you made a decision that's hard to reverse |
| [PRDs](guides/prd-guide.md) | more than one person has to agree on what to build |
| [Existing codebases](guides/legacy-to-sdd-migration-guide.md) | the repo is old and has no docs |
| [Teams](guides/sdd-in-teams-guide.md) | a second person joins |
| [Quality gates](guides/quality-gates-guide.md) | you want a hook to enforce something |
| [Runbooks](guides/runbook-operations-guide.md) | something broke in production |
| [Who uses SDD](guides/who-uses-sdd.md) | someone asks whether this is a fad |

## Templates and example

- [`templates/`](templates/) — the files by themselves, for writing by hand: [CLAUDE](templates/CLAUDE.md), [spec](templates/spec.md), [plan](templates/plan.md), [tasks](templates/tasks.md), [PRD](templates/PRD.md), [ADR](templates/ADR.md), [ARCHITECTURE](templates/ARCHITECTURE.md), [TESTING](templates/TESTING.md), [runbook](templates/runbook.md), [postmortem](templates/postmortem.md).
- [`examples/order-export/`](examples/order-export/) — a full set of documents for one fictional app, linked from PRD to spec to ADR. Docs only, no code.

The guides use .NET examples; nothing in the method depends on it.
