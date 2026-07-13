# Human-in-the-Loop

_Last updated: 2026-07-13_

## Approval gates (always ask first)

- `git push` — confirm target is the designated branch (`claude/init-kPnAi`); never push elsewhere without permission.
- `git push --force` / `--force-with-lease` — confirm + verify branch isn't default.
- `git reset --hard`, `git checkout -- .`, `rm -rf` — confirm + show what's at risk.
- Opening or merging a PR — only when explicitly asked.
- Supabase migrations / `execute_sql` writes — explicit-only.
- Outlook send/draft/delete, calendar event create/update/delete, SharePoint mutations.
- Jira/Confluence create/edit/transition/comment.
- Vercel deploys.

## Review checkpoints (workflow gates)

- **Pre-commit** (`.husky/pre-commit`): Prettier → merge-conflict check → ESLint → `tsc --noEmit` → vitest → docs:check.
- **Pre-push** (`.husky/pre-push`): docs:check.
- **PR open:** `agentic-ci` (lint/typecheck/build/test), AI Review, CodeRabbit, Copilot review.
- **Pre-merge:** CodeRabbit Major/Critical gate must pass.
- **Post-merge:** `post-merge-verify` on default branch.

## Escalation triggers (stop and ask)

- Diff grows large or crosses architectural boundaries without a clear reason.
- A standard/rule (`.cursor/rules/*`, `AGENTS.md`) contradicts the requested change.
- Required test missing for the change being made (async funcs need an error-path test).
- **Secret/credential or `.env*` surfaces in a diff — stop immediately.**
- Unfamiliar branch/file/dir exists — investigate before deleting or overwriting.
- Request would send data to an external service (mail, Jira, deploy) — confirm recipient/scope first.
