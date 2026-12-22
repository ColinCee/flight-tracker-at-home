# Flight Tracker at Home

Real-time map of aircraft over London with arrival tracking for the five London airports, plus busy times: where traffic was heaviest in each hour of the last day.
Built by Colin & Calvin Cheung as a portfolio and learning project. What it does for users, how to run it and where it is deployed: `README.md`. Layout, data flow, arrival heuristic and configuration: [docs/architecture.md](docs/architecture.md).

## Commands

Everything runs through [mise](https://mise.jdx.dev/) from the repo root; `mise tasks` lists them all with descriptions.

Checks: `mise run ci`

```bash
mise run setup        # pnpm install, uv sync, git hooks
mise run ci           # setup, then everything CI runs, in order
mise run dev          # frontend :4200 + backend :8000 (dev:frontend / dev:backend run one)
mise run format       # ruff + biome, auto-fix
mise run check        # ruff, biome, ty, tsc, checks/*.ts (what CI runs)
mise run test         # pytest + vitest
mise run test:e2e     # Playwright against dev servers with mock data
mise run test:e2e:prod  # Playwright against a production build
mise run test:speed   # main page's speed budgets on a production build, slow phone connection
mise run codegen      # backend models -> openapi.json -> frontend types
```

CI (`.github/workflows/`) runs check, codegen:check, test, both E2E suites, the speed budgets, a Trivy scan of the backend image, and the Pages deploy (a preview on every PR). It fails on unformatted code, so run `mise run format` before pushing. Raise a speed budget (`apps/e2e/speed/main-page.spec.ts`) only with the reason in the pull request that raises it.

The deploy signs each backend image built on main, and the homelab runs any image so signed without asking. So changes to `apps/backend/` and `.github/` need Colin's review (`.github/CODEOWNERS`).

## Conventions

- **Pydantic is the schema source of truth.** Change `apps/backend/src/models.py`, then `mise run codegen`. Never edit `generated.ts` by hand; it and `openapi.json` are committed so the frontend builds without the backend.
- **camelCase JSON, snake_case Python.** `alias_generator=to_camel` on the models does the conversion.
- **One `/aircraft` response** carries aircraft and KPIs together, so they always agree.
- **Packages:** `pnpm add -w` from the repo root for JS, `uv add` in `apps/backend/` for Python. No npm, yarn, bun or pip. `checks/packages.ts` fails on their lockfiles anywhere and on their commands in tasks, manifests, CI, hooks and Dockerfiles; it does not read docs or code.
- **Tooling:** mise for tasks and tool versions, pnpm for packages, call vite/vitest/playwright directly; no task-runner layer, since one went unused.
- **Folders:** one per job, named for it, never a catch-all (`scripts`, `utils`, `lib`, `common`, `helpers`, `misc`, `shared`); a file only one other uses sits beside it. `checks/folders.ts` fails on a catch-all name.
- **Pre-commit hook** (`.githooks/pre-commit`) runs ruff and Biome on staged files.
- **Look:** greys for every control; colour only on aircraft (amber landing, teal taking off, blue picked) and the violet busy-times ramp. Small radii (8px), never pill-shaped buttons. Atkinson Hyperlegible Next, self-hosted, tabular figures. Tokens are the `:root` block in `apps/frontend/src/styles.css`. `checks/look.ts` fails on colour literals outside those tokens, and on radii over 8px on buttons, inputs and other controls (CSS, Tailwind classes, inline styles); mark a deliberate exception `/* look-ok: why */`. It reads only `apps/frontend/src` (not the colours in `index.html` or `manifest.webmanifest`), misses named colours like `'red'` in TS/TSX, ties a CSS rule to a control only through the last part of its selector (a tag, role or a class seen on a control's className), and does not check that controls are grey, the deck.gl colour arrays, or fonts.
- **Show only what the data has:** no origin airports or flight counts per hour (the backend stores neither); wording comes from `features/flights/flights.ts`.
- **Agent instructions** live only in this file, with no `CLAUDE.md`: Claude Code reads this file only when there is none.

## Not building (yet)

WebSockets or SSE (10 s polling is enough), user accounts, holding-pattern detection, carbon or wake-spacing estimates.
