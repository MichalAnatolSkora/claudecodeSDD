# Working with AI Coding Agents

> How the agent finds things in your repo, why it misses some of them, what to do when it drifts or stalls, and where the tokens go.

---

## Table of Contents

1. [Core Philosophy](#core-philosophy)
2. [How the Agent Reads Your Repo](#how-the-agent-reads-your-repo)
3. [When the Agent Loads a File — and Why It Sometimes Doesn't](#when-the-agent-loads-a-file--and-why-it-sometimes-doesnt)
4. [How Many Files Is Too Many](#how-many-files-is-too-many)
5. [Token Economy](#token-economy)
6. [Starting and Ending Sessions](#starting-and-ending-sessions)
7. [Working on Specs, ADRs, and Refactors](#working-on-specs-adrs-and-refactors)
8. [Universal Prompting Patterns](#universal-prompting-patterns)
9. [Claude Code Building Blocks](#claude-code-building-blocks)
10. [When the Agent Drifts](#when-the-agent-drifts)
11. [When the Agent Can't Build from the Spec](#when-the-agent-cant-build-from-the-spec)

---

## Core Philosophy

Think of the agent as a very fast colleague who joined this morning. It writes good code in whatever style you point it at. It knows only what's in front of it, and it fills every blank with a confident guess. Your job is to leave fewer blanks.

Three things follow:

1. **It searches, it doesn't browse.** Asked to fix a bug in the order export, it greps for *order export* and reads what matches. It won't stumble on the ADR that explains the odd workaround unless something points there.
2. **More docs isn't more context.** Past a point, extra files mean more near-matches, more stale pages read as truth, and less attention for the line that mattered.
3. **What isn't committed doesn't count.** Claude Code keeps [notes of its own](https://code.claude.com/docs/en/memory) between sessions, but they live on your machine and nobody reviews them. Conventions go in `CLAUDE.md`, decisions in `docs/adr/`, intent in `specs/`. Then your colleague's agent knows them too.

---

## How the Agent Reads Your Repo

A file gets read because:

1. **It loads by itself.** `CLAUDE.md`, every session.
2. **You named it.** The surest way.
3. **`CLAUDE.md` said to.** *"Before writing SQL, read `DOMAIN.md`."*
4. **Something it read pointed there.** The spec mentions ADR-007, so it opens ADR-007.
5. **A search found it.** Depends on the file having a name and words that match.

If a file matters and only the last one applies, add a pointer.

---

## When the Agent Loads a File — and Why It Sometimes Doesn't

It isn't random, but it can look that way: the same prompt can lead to different searches on two runs, similar file names get mixed up, and sometimes it decides it can answer without looking.

- **Name the file.** *"Read `ARCHITECTURE.md` § Order export and the latest spec"* beats *"look at the relevant docs"*.
- **Give files names that can't be confused.** Not `notes.md`, `v2.md`, or three variations on `order-retry.md`.
- **Ask.** *"Which files did you read for this, and why?"* If an important one is missing, point at it before going on.

---

## How Many Files Is Too Many

You'll run out of attention long before you run out of context window. Signs you're there:

- It contradicts a doc you just wrote, so it never read it.
- It asks about something that's documented, so it couldn't find it.
- It follows an old or superseded file.

What helps, most useful first:

1. **A map in `CLAUDE.md`:** for this kind of task, read that. ([How](claude-md-guide.md#the-many-docs-case).)
2. **Delete or archive** what's no longer true. Two docs that disagree are worse than none.
3. **Better file names.**
4. **An index file** in a folder that has grown past a dozen entries.

With a handful of docs you need none of this.

---

## Token Economy

Everything the agent reads and writes costs tokens, and a full context makes it slower and less attentive. You don't need to count. You need to know where the waste is.

**Two facts explain most of it.** Each turn sends the whole conversation again, so long sessions cost more per question. And output costs several times more than input, so a wrong 400-line answer is dear, while the spec that would have prevented it is cheap.

### Where tokens get wasted

1. **Whole files when you need one function.** Name the function.
2. **Unfiltered command output.** `git log` with 2,000 commits, `find` with 800 results, a full test run when one test matters.
3. **Rewriting a file to change three lines.** Ask for an edit.
4. **Explaining the project every session.** That's what `CLAUDE.md` is for.
5. **One endless session.** Unrelated old work is still being sent along, and still distracting.

### Practical patterns that save tokens

- **One change, one session.** The spec and ticked tasks are on disk, so nothing is lost: `/clear`, then `/sdd-build` picks up where it stopped.
- **`/compact` with a hint** when you have to stay in a long session: *"/compact keep the decisions about the retry policy"*.
- **Send big reading jobs to a subagent.** It reads forty files in its own context and gives you back a page.
- **Keep `CLAUDE.md` short.** It's in every request.
- **Put related questions in one message.**

### Prompt caching

Claude Code reuses the unchanged beginning of a conversation at a fraction of the price, without you doing anything. It works as long as the beginning stays the same and you don't leave it too long. So don't edit `CLAUDE.md` in the middle of a session if it can wait until the end. Current prices and lifetimes: [prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).

### Seeing what's used

`/context` shows what fills the window right now. `/usage` shows what the session has consumed. Don't ask the agent to estimate it; it can't see the numbers and will make them up.

### When not to bother

Short tasks, exploring, or when phrasing the perfect prompt takes longer than the answer.

---

## Starting and Ending Sessions

**A new change:** `/sdd-spec "<what you want>"`.

**Continuing one:** `/sdd-build`. It finds the first unticked task. Or `claude --continue` if you want the conversation back as well.

**A change to something that already exists,** when you're not sure what it touches yet:

```text
I want to change [behaviour] in [feature]. Don't write code yet.
Read the code and any ADR that applies, then tell me which files change,
which conventions apply, and what could break.
```

**Before you close a session** where you decided things or corrected the agent:

```text
Before we stop: what did we decide that isn't written down in a spec or ADR?
What did I correct you on that should be a line in CLAUDE.md? List them, don't edit.
```

Put the answers where they belong: the spec's Notes, an ADR, `CLAUDE.md`. A separate session-notes file is one more thing to go stale.

---

## Working on Specs, ADRs, and Refactors

**A decision was reversed.** After writing the ADR that supersedes the old one:

```text
ADR-014 supersedes ADR-003. Update Active decisions in CLAUDE.md. Then list the code
and docs that still follow ADR-003. Don't change them yet.
```

**A big refactor landed.** The docs now describe the old shape:

```text
Compare ARCHITECTURE.md with the code in [paths]. List what's no longer true
and propose the edits.
```

Writing and building specs is covered by the commands: [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md).

---

## Universal Prompting Patterns

Short lines worth adding to almost any prompt:

| Say | To avoid |
|-----|----------|
| *"Don't write code yet. Tell me what you'd do."* | code you have to throw away |
| *"If anything's ambiguous, ask first."* | silent assumptions |
| *"For each decision, name the doc behind it. No doc? Mark it [ASSUMPTION]."* | invented conventions |
| *"Only touch the files in the plan. If you need another one, stop and say so."* | scope creep |
| *"Follow the pattern in `AuthMiddleware.cs`."* | a third way of doing the same thing |

Vague orders get generic results: *"use best practices"*, *"make it production-ready"*, *"just figure it out"*. Say what you'd check in review instead.

---

## Claude Code Building Blocks

The five commands cover the method. When something else keeps repeating:

| You want | Use | Where |
|----------|-----|-------|
| a prompt you keep typing | a **slash command** or **skill**; commands in `.claude/commands/` still work, skills can also carry extra files | `.claude/commands/<name>.md` or `.claude/skills/<name>/SKILL.md` |
| a lot of reading without filling your context | a **subagent**; just ask for one | ad hoc, or `.claude/agents/<name>.md` |
| something that must happen every time, whatever the agent thinks | a **hook** | `.claude/settings.json`, see [quality gates](quality-gates-guide.md#claude-code-hooks-in-session) |
| rules for one part of the codebase | a **rule** with a path filter | `.claude/rules/<name>.md` |

Commit them, and wait until you've typed the prompt several times before you package it.

---

## When the Agent Drifts

Point at the document, not at "our conventions":

```text
Stop. This contradicts ADR-007: we use Dapper, not EF. Re-read it and revise.
```

If it comes back a second time, give it a choice:

```text
You keep suggesting EF. Either follow ADR-007, or make the case for replacing it
and we'll discuss it as a new ADR. Don't mix the two.
```

Sometimes it's right, and the ADR doesn't cover this case. Then write the new ADR.

If the same drift shows up in new sessions, the correction isn't written down anywhere the agent looks. Add the line to `CLAUDE.md`.

---

## When the Agent Can't Build from the Spec

It stalls, goes in circles, or writes obviously wrong code even though the spec is finished. The temptation is to forget the spec and prompt until something runs. Usually the spec or plan is missing something, so work down this list:

1. **Would a person also have to ask here?** Then the gap is in the spec. Fix that.
2. **Make it smaller.** *"Only AC1. Test first, then the minimum code. Stop there."*
3. **Show it an example.** Most wrong code comes from missing context: name the file to copy the pattern from, the ADR, the integration doc.
4. **Listen when it objects.** *"I can't"* sometimes means it found a real contradiction.
5. **Write the hard part yourself.** A tricky algorithm, subtle concurrency. The acceptance criteria are still your tests. Put what you learned in Notes and hand the rest back.

**And sometimes the spec is the problem.** If you've rewritten it three times during the build, or it's longer than the code, stop. Either you didn't know enough yet and need a [spike](spec-plan-tasks-guide.md#when-you-cant-write-the-acceptance-criteria-yet), or the change was too small to need a spec.

---

*Related: [`claude-md-guide.md`](claude-md-guide.md), [`spec-plan-tasks-guide.md`](spec-plan-tasks-guide.md).*
