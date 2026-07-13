# Capabilities

_Last updated: 2026-07-13_

Scope: read-only | mutating | destructive · Trust: auto | asks-first | explicit-only

## Built-in

- `Read`, `Glob`, `Grep` — file & code search · read-only · auto
- `Edit`, `Write` — file edits · mutating · auto (local, reversible)
- `Bash` — shell · mutating · auto for reads/tests; asks-first for `push`/`--force`/`reset --hard`/`rm -rf`
- `Agent` / `Workflow` — subagent orchestration · auto (opt-in for large fan-out)

## MCP servers

- `github` — PRs, reviews, CI, issues (scope: `grvermeulen/chiefofstaff`) · mutating · asks-first for write ops; never open PR unless asked
- `atlassian` — Jira issues, Confluence pages, Teamwork Graph · mutating · read auto, asks-first for create/edit/transition
- `microsoft` (Outlook/SharePoint) — mail, calendar, files · destructive-capable · read auto; **asks-first for send/draft/delete/event and any SharePoint mutation**
- `supabase` — DB, migrations, edge functions · destructive-capable · read auto; **explicit-only for `apply_migration`/`execute_sql` writes**
- `vercel` — deploys, logs, projects · mutating · asks-first for deploy

## Slash commands

- `/loop-on-ci` — watch CI, fix failures, address + resolve review threads
- `/vercel-setup` — one-time Vercel bootstrap
- `/agent-os-bootstrap`, `/agent-os-retro` — Agent OS maintenance

## Skills

- `verification-loop` — pre-PR validation (mandatory before "done")
- `search-first` — reuse before writing new utilities
- `deslop` — strip narration / dead defensive code post-implementation
- `code-review`, `security-review` — diff review

## External APIs / services

- None with standalone credentials yet; all external access is via the MCP servers above.
