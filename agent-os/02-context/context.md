# Context — Index

_Last updated: 2026-07-13_

## Mission

A **personal chief-of-staff app**: triages email (Outlook), calendar, and tasks; drafts replies; and surfaces a daily brief. Pulls from Microsoft 365 (Outlook mail/calendar, SharePoint) and Atlassian (Jira, Confluence). NL-first UI.

## Active priorities

1. **Stand up the app skeleton** — `package.json`, `tsconfig.json`, Vitest, Prisma, Tailwind; first green build + test. The repo is currently harness-only (no app code yet).

_(Add more here as they're committed to.)_

## Recent decisions

- 2026-07-13 — Agent OS bootstrapped (this file). Identity: full-stack build partner, correctness-first, blunt/terse, NL UI.

## External authorities

- **Jira / Confluence** — via Atlassian MCP (project + docs source of truth once populated).
- **Outlook / SharePoint** — via Microsoft MCP (mail, calendar, files).
- **Supabase / Vercel** — DB + deploy targets (MCP configured).
- **GitHub** — repo `grvermeulen/chiefofstaff`; branch `claude/init-kPnAi`.
- Coding standards: `.cursor/rules/*.mdc` and `AGENTS.md`.

## Open questions

- Product scope beyond triage + daily brief (undecided).
- Auth model and multi-user vs. single-user.
- Which store backs the app: Supabase (Postgres) vs. Prisma-managed DB — reconcile before schema work.
