# Workflow

_Last updated: 2026-07-13_

## Template-level (linked, not duplicated)

- **Verification loop** — `.cursor/rules/verification-loop.mdc`: build → typecheck → lint → tests → security scan → diff review → resolve PR threads. Run before opening/updating any PR.
- **De-slop** — `.cursor/rules/deslop.mdc`: post-implementation cleanup pass.
- **Search-first** — `.cursor/rules/search-first.mdc`: search `src/lib/` + npm before writing new helpers.
- **Loop-on-CI** — `/loop-on-ci`: drive CI green + resolve CodeRabbit threads.

## Project-specific

### App skeleton bring-up (current)

- **Trigger:** first feature work, before any `src/` code lands.
- **Steps:** add `package.json` + scripts the hooks/CI expect (`lint`, `format`, `format:fix`, `build`, `check:merge-conflicts`, `docs:check`) → `tsconfig.json` → Vitest → Tailwind → Prisma → `npm run prepare` (wire Husky) → first green build + test.
- **Gate:** verification loop must pass before commit; confirm before push (see `06-human-in-the-loop/`).
- **Retro hook:** run `/agent-os-retro` after skeleton lands.

_(Add named workflows — daily-brief generation, email-triage, release checklist — as they're defined.)_
