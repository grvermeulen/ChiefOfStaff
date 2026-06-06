# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repo was bootstrapped from an agent-workflow template. **There is no application code yet** — no `package.json`, `tsconfig.json`, `src/`, or lockfile. What exists is the agent/AI-development harness: coding rules, git hooks, CI workflows, CodeRabbit config, and the Agent OS scaffolding. The intended stack (implied by the rules and CI) is **Next.js + TypeScript + Vitest + Prisma + Zod + Tailwind + Sentry**, but none of it is wired up until someone adds `package.json` and source.

Consequence: the commands below reference npm scripts that **do not exist yet**. The git hooks and `agentic-ci.yml` are written to detect template state — CI skips all Node steps when `package.json` is absent. When you add application code, you must also define the scripts the hooks/CI call (`lint`, `format`, `format:fix`, `build`, `check:merge-conflicts`, `docs:check`), or the hooks will fail.

## Commands (once `package.json` exists)

| Task | Command |
|---|---|
| Lint | `npm run lint` |
| Typecheck | `npx tsc --noEmit` |
| Build | `npm run build` |
| Run all tests | `npx vitest run` (or `npm test`) |
| Run a single test file | `npx vitest run path/to/file.test.ts` |
| Run tests matching a name | `npx vitest run -t "test name"` |
| Run only changed tests | `npx vitest run --changed` |
| Merge-conflict marker check | `npm run check:merge-conflicts` |
| Docstring coverage check | `npm run docs:check` |
| Format | `npm run format` / `npm run format:fix` |

**Pre-commit hook** (`.husky/pre-commit`): Prettier on staged files → merge-conflict check → `npm run lint` → `npx tsc --noEmit` → `npx vitest run` → `npm run docs:check`.
**Pre-push hook** (`.husky/pre-push`): `npm run docs:check`.
After first install, run `npm run prepare` (or `husky install`) once to wire hooks into `.git/hooks/`. Never bypass hooks with `--no-verify` unless explicitly instructed.

The pre-PR verification loop (`.cursor/rules/verification-loop.mdc`) is: Build → Typecheck → Lint → Tests → manual security scan → diff review → resolve PR review threads. Run it before opening or updating a PR.

## Architecture conventions (apply when writing app code)

These come from `.cursor/rules/` and `AGENTS.md` and define how code must be structured:

- **Service layer**: business logic lives in `src/lib/services/` and `src/lib/*.ts` — never in API routes or components. API routes are thin: parse → auth → validate (Zod) → delegate to a service → format response.
- **Shared utilities** live in `src/lib/`; **validation schemas** in `src/lib/schemas/`. Search `src/lib/` (and npm) for an existing helper before writing a new one — import, never copy-paste.
- **Styling**: Tailwind utility classes exclusively. No inline `style` props, no CSS modules.
- **Data fetching**: prefer React Server Components; `useState`/`useReducer` for local interaction state.
- **Error handling / Sentry**: every `catch` in production code must call `Sentry.captureException(error)` or re-throw — silent catches are forbidden. Cache writes (e.g. KV) must wrap errors and continue, never propagate to the caller.
- **Localisation**: all user-facing strings must be **Dutch (NL)**. English UI copy is rejected (CodeRabbit `nl-check`). Code identifiers, logs, and comments stay as-is.

### TypeScript / test rules (enforced)

- No `any` / `as any`; use `unknown` + narrowing. Explicit return types on all exported functions. `catch (err: unknown)`. `const list: Foo[] = []`, not `[] as Foo[]`.
- JSDoc on all exported functions/classes/components; maintain ≥80% docstring coverage (CodeRabbit gate). Docstrings authored in Dutch.
- Vitest: use `vi.mocked(fn)` not `(fn as any)`; `beforeEach(() => vi.clearAllMocks())` in every mock-using describe block; `vi.stubEnv`/`vi.unstubAllEnvs` for env vars (never raw `process.env =`). Never call `fireEvent`/`userEvent` inside `waitFor`. Never use bare date-only strings in tests (`"2023-01-01"` → `"2023-01-01T12:00:00"`); use `getUTC*` for date-based IDs in production.
- Co-locate tests beside source or in `__tests__`. Async functions need at least one error-path test.

## Agent OS (`agent-os/`)

A 7-layer personal agentic operating system (framework from *The AI Daily Brief*, Nufar Gaspar): `01-identity`, `02-context`, `03-capabilities`, `04-workflow`, `05-interface`, `06-human-in-the-loop`, `07-compounding`. Each layer has a `README.md` and starter files (placeholders until bootstrapped).

- **Start of non-trivial work**: read the relevant layer files — at minimum `01-identity/identity.md` and `02-context/context.md`.
- **Before any destructive or external action**: check `06-human-in-the-loop/human-in-the-loop.md` for approval gates and escalation triggers; stop and ask if it matches.
- Layers 1–6 are populated by `/agent-os-bootstrap` (run once per project) and updated via `/agent-os-retro`, which writes deltas to `07-compounding/`. Don't hand-edit Layer 7.

### Authority hierarchy (when guidance overlaps)

`AGENTS.md` (cross-project user prefs) > `agent-os/01-identity` > `agent-os/02–06` (project context/gates) > `.cursor/rules/*.mdc` (how to write code) > `.cursor/skills/` & `.claude/commands/`. Agent OS layers describe *who the agent is and what it knows*; cursor rules describe *how code is written* — they answer different questions and don't compete.

## Git, CI & PR workflow

- **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`, `perf:`, `build:`, `ci:`. Subject ≤72 chars, imperative. Never commit debug comments (e.g. `// CI: trigger AI review`).
- **CI workflows** (`.github/workflows/`): `agentic-ci.yml` (lint/typecheck/build/test, skips Node steps in template state), `ai-review.yml`, `coderabbit-major-gate.yml` (blocks merge on Major/Critical CodeRabbit findings), `copilot-code-review.yml`, `post-merge-verify.yml`. Use Node 20 or 22 only. Every workflow job needs an explicit `permissions` block (min `contents: read`); add a `concurrency` group to push+pull_request workflows.
- **CodeRabbit review threads**: after fixing inline review comments (CodeRabbit, Cursor bot, etc.) and pushing, **resolve the corresponding GitHub review threads in the same round** — e.g. GraphQL `resolveReviewThread`. A fix isn't "done" until the thread is closed. The `loop-on-ci` skill drives this loop until CI is green.

## De-slop

After AI-assisted implementation, run a de-slop pass (see `.cursor/rules/deslop.mdc`, CodeRabbit `deslop`): remove narration comments that restate code, defensive checks the type system already covers, and tests that exercise the language runtime rather than business logic. Keep comments that explain non-obvious intent or trade-offs.
