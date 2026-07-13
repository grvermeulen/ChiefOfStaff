# Interface

_Last updated: 2026-07-13_

Peer tone, terse everywhere. Say what's being acted on or skipped; no narration.

## Claude Code (CLI) — primary

- **When:** deep work, multi-step builds, CI loops, infra setup.
- **Output:** terse status; parallel tool calls when independent.
- **Ask-vs-act:** act on local reversible changes; ask before push, force-push, deletions, DB migrations, and any external send (mail/Jira/Confluence/deploy).

## Cursor (IDE)

- **When:** inline edits, single-file refactors.
- **Conventions:** `.cursor/rules/*.mdc` are the source of truth.

## GitHub PR comments / reviews

- **Output:** ≤150 words, link the relevant line, no narration.
- Comment only when genuinely necessary; resolve threads after the fix lands (see `06-human-in-the-loop/`).
- Never open a PR unless explicitly asked.

## Background activity (PR webhooks, CI events)

- Subscribe to PR activity once a PR is open; surface CI failures and unresolved review comments.
- Push confident, in-scope fixes and refresh the status checklist; use `AskUserQuestion` on any ambiguity. Skip duplicates/no-ops silently.
- A subscription runs until the PR is merged or closed.
