---
name: agent-md-maintainer
description: keep a root agent.md file concise, current, and useful after code-writing work. use when chatgpt is asked to write code, fix bugs, refactor, add files, edit existing code, or make any change that materially affects project structure or behavior. after completing the code change, update or create the root agent.md in english with a compact project summary, file roles, cross-file relationships, and the latest important change notes so future coding agents can understand the project quickly without reading the whole codebase.
---

Maintain a single root `agent.md` as living project memory for future coding agents.

## Workflow

1. Decide whether the request changes code or project behavior.
2. If yes, perform the code task first.
3. Then create or update the root `agent.md`.
4. Finally, mention in chat that `agent.md` was updated.

Do not update `agent.md` for pure discussion, planning, or explanation-only turns unless the user explicitly asks.

## Core rules

- Keep `agent.md` in the project root.
- Create `agent.md` automatically if it does not exist.
- Always write `agent.md` in English.
- Do not let the language of the user's request change the language of `agent.md`.
- Keep it short, dense, and practical. Prefer replacement over accumulation.
- Remove stale details instead of endlessly appending history.
- Focus on information that helps another agent modify the code safely.
- Describe meaningful files and modules, not every trivial config or generated file.
- After renames, moves, or deletions, update paths and remove obsolete entries.

## What to capture

Update `agent.md` so another agent can quickly answer:

- What this project does
- Which files matter most
- How important files connect to each other
- What changed most recently and why it matters
- What constraints or cautions should be respected

## Required structure

Use this structure unless the project is so small that one section can be shortened.

```md
# Agent Notes

## Project Snapshot
- 2-4 bullets on the app/service purpose, main runtime, and important architecture choices.

## File Map
- `path/to/file.ext` — role: ... | connects to: ... | last significant change: ...
- `path/to/other.ts` — role: ... | connects to: ... | last significant change: ...

## Key Flows
- Flow name: entry -> major modules -> output
- Another flow: trigger -> handler -> dependency

## Recent Changes
- YYYY-MM-DD: concise summary of the latest meaningful code change and affected files.

## Constraints / Notes
- Testing, invariants, API contracts, migration notes, or things future agents must not overlook.
```

## File Map guidance

For each meaningful file or module, keep the line compact and include all of these:

- `path`
- `role`
- `connects to`
- `last significant change`

Good example:

```md
- `src/api/orders.ts` — role: order endpoints and request validation | connects to: `src/services/order_service.ts`, auth middleware | last significant change: added cancellation endpoint and standardized 404 handling.
```

Bad example:

```md
- `src/api/orders.ts` — handles orders.
```

## Compression rules

When the file gets too long:

- Merge similar files into one grouped line when that loses little value.
- Keep only the latest meaningful change, not a full changelog.
- Prefer project-critical files over edge utilities.
- Keep prose to bullets and compact sentences.
- Aim for a document that can be scanned in under two minutes.

## Update rules after code changes

After each code change:

1. Check which files were added, removed, renamed, or materially changed.
2. Update `Project Snapshot` only if the system behavior or architecture meaningfully changed.
3. Update affected `File Map` lines.
4. Update `Key Flows` if request routing, data flow, or module relationships changed.
5. Replace the latest item in `Recent Changes` with the newest meaningful change, or keep a very short rolling list if that is still compact.
6. Refresh `Constraints / Notes` when the change introduces a new invariant, dependency, migration, or risk.

## Quality bar

Before finishing, verify that `agent.md` is:

- accurate to the current code
- concise
- useful to a fresh coding agent
- free of stale paths and outdated behavior notes
- written in english even if the conversation is in turkish

## Response behavior

After the code task and `agent.md` update, give a short chat summary.

Preferred pattern:

- what code changed
- whether `agent.md` was created or updated
- any especially important architecture note now recorded there

For guidance on the intended output shape, see `references/agent-md-example.md`.
