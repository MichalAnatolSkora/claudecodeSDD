# Quality Gates: Enforcing and Evaluating SDD

> How to make the discipline stick without relying on everyone's memory. For 1–10 people the answer is mostly *"good docs and one person reading the diff"*. This page covers the few gates worth adding after that, and it's the repo's one home for hooks.

---

## Table of Contents

1. [What you already have](#what-you-already-have)
2. [Which kind of check](#which-kind-of-check)
3. [Gate 1: accepted ADRs don't get rewritten](#gate-1-accepted-adrs-dont-get-rewritten)
4. [Gate 2: no personal data in research notes](#gate-2-no-personal-data-in-research-notes)
5. [Claude Code hooks (in-session)](#claude-code-hooks-in-session)
6. [When you outgrow ~10](#when-you-outgrow-10)
7. [Rules for any gate](#rules-for-any-gate)

---

## What you already have

- **`CLAUDE.md` and a spec.** The agent reads both before it writes anything.
- **`/sdd-build` runs the checks.** It won't start on a spec with open questions or a criterion no task covers, and it breaks the code at the end to prove the tests notice.
- **You, reading the diff** against the acceptance criteria.

Most small teams never need more. Add a gate when the same mistake has actually happened, one at a time.

---

## Which kind of check

| Kind | Good at | Bad at | Block or warn |
|------|---------|--------|---------------|
| **Mechanical** (script, hook, CI) | exact rules: this file changed, this pattern appears | meaning | block, if false alarms are rare |
| **An agent** (`/sdd-check`) | meaning: is this testable, does it contradict the ADR | the same answer every time | warn only |
| **A person** | is this what we wanted? | doing it 50 times a week | decides |

The usual mistake is using a script for something that needs judgment. A regex that tries to decide whether a criterion is testable will be wrong often enough that people stop reading it.

---

## Gate 1: accepted ADRs don't get rewritten

**Add it when** someone, or the agent, has edited the body of an Accepted ADR instead of superseding it.

This pre-commit check allows changes to the status header and notes added at the end. It stops anything else once an ADR is no longer `Proposed`. Save as `scripts/adr-frozen-check.sh` and `chmod +x` it:

```bash
#!/usr/bin/env bash
# Accepted ADRs are immutable from "## Context" on; appending is allowed.
# Pre-commit: compares staged files with HEAD.  CI: adr-frozen-check.sh --ci
[ "${SDD_BYPASS_ADR:-0}" = "1" ] && exit 0
old_ref=HEAD; new_ref=""
if [ "${1:-}" = "--ci" ]; then old_ref=$(git merge-base origin/main HEAD); new_ref=HEAD; shift; fi
[ $# -eq 0 ] && set -- docs/adr/ADR-*.md
status=0
for file in "$@"; do
  old=$(git show "$old_ref:$file" 2>/dev/null) || continue            # new file
  new=$(git show "$new_ref:$file" 2>/dev/null) || new=""              # deleted
  header=$(sed '/^## Context/,$d' <<<"$old")
  grep -qE 'Accepted|Superseded|Deprecated' <<<"$header" || continue  # still Proposed
  old_body=$(sed -n '/^## Context/,$p' <<<"$old")
  new_body=$(sed -n '/^## Context/,$p' <<<"$new")
  if [[ "$new_body" != "$old_body"* ]]; then
    echo "$file is accepted: only its status may change. Write a new ADR that supersedes it." >&2
    echo "(Deliberate exception: SDD_BYPASS_ADR=1)" >&2
    status=1
  fi
done
exit $status
```

It relies on `## Context` being the first section after the status, as in [`templates/ADR.md`](../templates/ADR.md).

---

## Gate 2: no personal data in research notes

**Add it when** you keep customer notes in the repo at all. Most teams shouldn't. A missed leak is expensive here, so this one blocks even though it sometimes misfires. Save as `scripts/pii-scan.sh`:

```bash
#!/usr/bin/env bash
# Block emails and phone numbers. It can't recognise names; that's still on you.
status=0
for file in "$@"; do
  if grep -nE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}|(\+[0-9]{1,3}[ -]?)?([0-9]{3}[ -]){2}[0-9]{3,4}' "$file" >&2; then
    echo "$file: looks like an email or phone number. Anonymize it before committing." >&2
    status=1
  fi
done
exit $status
```

Wire up whichever you use with [pre-commit](https://pre-commit.com), in `.pre-commit-config.yaml`. Everyone runs `pre-commit install` once.

```yaml
repos:
  - repo: local
    hooks:
      - id: adr-frozen
        name: Accepted ADRs are immutable
        entry: scripts/adr-frozen-check.sh
        language: script
        files: ^docs/adr/ADR-.*\.md$
      - id: pii-scan
        name: No personal data in research notes
        entry: scripts/pii-scan.sh
        language: script
        files: ^docs/research/.*\.md$
```

---

## Claude Code hooks (in-session)

A pre-commit check catches a mistake at commit time. A Claude Code hook catches it while the agent is making it, and tells the agent why. Claude Code runs hooks itself, on events; the agent can't skip them. They go in `.claude/settings.json`, committed so the whole team has them.

What you need to know to write one:

- `PreToolUse` runs before a tool call and can stop it. `PostToolUse` runs after.
- The details arrive as JSON on stdin: `tool_name`, `tool_input.file_path`, and so on.
- Exit `0` lets it through. Exit `2` blocks, and whatever the script printed to stderr goes to the agent. Other codes don't block.

Everything else is in the [hooks reference](https://code.claude.com/docs/en/hooks).

**The ADR lock, in-session.** Save as `scripts/adr-lock-hook.sh` (needs `jq`):

```bash
#!/usr/bin/env bash
# PreToolUse on Edit|Write: keep the agent out of the body of accepted ADRs.
[ "${SDD_BYPASS_ADR:-0}" = "1" ] && exit 0
input=$(cat)
file=$(jq -r '.tool_input.file_path // empty' <<<"$input")
[[ "$file" == *docs/adr/ADR-*.md && -f "$file" ]] || exit 0
sed '/^## Context/,$d' "$file" | grep -qE 'Accepted|Superseded|Deprecated' || exit 0
old=$(jq -r '.tool_input.old_string // empty' <<<"$input")
body=$(sed -n '/^## Context/,$p' "$file")
# An edit that only touches the status header is fine.
[[ -n "$old" && "$body" != *"$old"* ]] && [ "$(jq -r .tool_name <<<"$input")" = "Edit" ] && exit 0
# So is adding a note at the very end.
new=$(jq -r '.tool_input.new_string // empty' <<<"$input")
[[ -n "$old" && "$body" == *"$old" && "$new" == "$old"* ]] && exit 0
echo "This ADR is accepted. Leave the body as it is and write a new ADR that supersedes it." >&2
exit 2
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/scripts/adr-lock-hook.sh" }
        ]
      }
    ]
  }
}
```

To keep the agent away from commands like `git push --force`, you don't need a hook. Use a `deny` rule in the same file's [permissions](https://code.claude.com/docs/en/permissions).

---

## When you outgrow ~10

- Run the same scripts in CI as required checks (`adr-frozen-check.sh --ci`; check out the full history so `origin/main` exists).
- Run the `/sdd-check` prompt on pull requests with `claude -p` and post the result as a comment. Never as a required check.

---

## Rules for any gate

1. **Block only when false alarms are rare.** People who get blocked for nothing learn `--no-verify`, and then you have no gate at all.
2. **An agent's verdict is advice.** Ask twice and you may get two answers.
3. **Leave a visible way around it,** like `SDD_BYPASS_ADR=1`. Otherwise the first legitimate exception gets the hook deleted.
4. **Test the gate on a real file before you trust it.** A gate that never fires looks exactly like one that has nothing to complain about.

---

*Related: [`adr-guide.md`](adr-guide.md) (why ADRs are immutable), [`testing-guide.md`](testing-guide.md) (the break-the-code check).*
