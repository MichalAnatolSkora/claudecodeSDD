---
description: Once per project — a short ARCHITECTURE.md plus an ADR per hard-to-reverse decision, from existing code or a PRD
argument-hint: [path to scan, or path to the PRD] (optional)
---

# Architecture — once per project

Write a one-screen `ARCHITECTURE.md` in the repo root, and an ADR in `docs/adr/` for each decision that's hard to reverse. Input: `$ARGUMENTS`

Pick the mode and tell me which: **from code** if there's a codebase, **from the PRD** if there's little or no code yet.

`ARCHITECTURE.md` has: **Components** (one line each) · **Boundaries** (what each layer may and may not do; where logging, validation and auth live) · **Data flow** (the main path, including how it fails). A Mermaid diagram only if it's clearer than the list.

An ADR has: **Status · Context · Decision · Consequences · Alternatives rejected**.

## From code

1. Scan the entry points, main modules, data layer and external calls. Follow the imports, not the folder names.
2. Draft `ARCHITECTURE.md`. Describe what's there, not what should be. Questionable things get recorded, not fixed.
3. Draft an ADR for each big decision already in force (database, framework, service shape). Say in Context that it's written after the fact and what in the code shows it. Leave the *why* as a question for me — code can't tell you.
4. Mark inferences `[VERIFY]`.

## From the PRD

1. Read the PRD. Constraints often settle the answer (EU-only data → region).
2. Ask me about what's still open **and** needed by the first slice, a few at a time: hosting, datastore, one service or several, how it talks to other systems, auth. Leave everything else for later.
3. Draft `ARCHITECTURE.md` and one ADR per decision I made.

## Saving

Show me the drafts first. Once I approve: save, set each ADR to `Accepted — <today>`, number them after the highest existing `ADR-NNN`, and add one line per ADR to **Active decisions** in `CLAUDE.md`.
