# Flight Tracker at Home

Real-time map of aircraft over London with arrival tracking for the five London airports, plus busy times: where traffic was heaviest in each hour of the last day.
Built by Colin & Calvin Cheung as a portfolio and learning project. What it does for users, how to run it and where it is deployed: `README.md`.

## Layout

```
apps/
├── frontend/          React 19 + Vite + Tailwind + TanStack Query, deployed to Cloudflare Pages
│   ├── src/api/       Orval-generated client (generated.ts) + hooks that poll it
│   ├── src/features/  flights/ (list, card, wording), busy/, controls/, map/; tests next to the code
│   ├── src/sheet/     Bottom sheet (a side panel on wide screens) that holds the panels
│   └── openapi.json   Backend schema, exported by `mise run codegen`
├── backend/           Python FastAPI; image pushed to GHCR, run by the homelab repo
│   ├── src/main.py            Endpoints + 60 s heatmap snapshot task
│   ├── src/models.py          Pydantic models: the API contract
│   ├── src/airplanes_live.py  Upstream client: fetch, parse, enrich
│   ├── src/cache.py           10 s cache, KPIs, stale fallback
│   ├── src/weather.py         MET Norway weather, 30 min cache
│   ├── src/spatial_snapshot.py H3 binning + DuckDB parquet history
│   ├── src/mock_data.py       Fixtures served when MOCK_DATA=true (E2E)
│   └── src/log_config.json    Every line one JSON object (level, logger, msg), uvicorn's too
└── e2e/
    ├── tests/         Playwright specs against the dev servers
    ├── smoke/         Production-build smoke test (vite build + preview)
    ├── speed/         Speed budgets: bytes, requests, LCP and CLS of the main page
    └── profiling/     mobile-perf.mjs: phone performance snapshot of any URL
```

## Commands

Everything runs through [mise](https://mise.jdx.dev/) from the repo root; `mise tasks` lists them all with descriptions.

Checks: `mise run ci`

```bash
mise run setup        # bun install, uv sync, git hooks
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

## How data flows

```
adsb.fi, else adsb.lol (ADSBx v2, 60 nm around central London)
  -> airplanes_live.py: parse, enrich (destination, climbing, descending)
  -> cache.py: 10 s TTL, fetched only when a request finds it stale; KPIs; serves stale data on upstream failure
  -> GET /aircraft (aircraft + KPIs in one response, plus refresh_interval_ms)
  -> useAircraftData polls at that interval -> AircraftLayer (deck.gl) + the sheet

every 60 s: cache -> H3 cells (resolution 8) -> historical_heatmap.parquet (1-2 days)
  -> GET /heatmap (all history per cell; unused by the frontend)
  -> GET /heatmap/hourly (last 24 complete hours, resolution 7 cells, per-hour totals) -> BusyLayer
```

Endpoints: `/aircraft`, `/weather`, `/heatmap`, `/heatmap/hourly`, `/health`, and `/debug/airplanes_live` only when `ENABLE_DEBUG_ENDPOINTS=true` (it calls upstream on every request). Swagger UI is at `/docs`.

**Arrival heuristic.** An aircraft counts as inbound to an airport (LHR, LGW, STN, LTN, LCY) when it is within 25 km, at or below 4,000 ft, level or descending, its track is within 15° of a runway heading, and its bearing from the airport lies inside an 8° cone along the extended centreline. The cone stops aircraft on a parallel downwind leg from counting. The thresholds are the `APPROACH_*` constants in `airplanes_live.py`; Hypothesis properties in `apps/backend/tests/test_arrival_properties.py` check each condition, and the downwind case, against them.

**Units** stay aviation-native as the feed gives them: feet, knots, ft/min.

**Upstream.** adsb.fi and adsb.lol need no key; both terms ask for credit on the site. If adsb.fi fails or answers with no aircraft, the backend tries `ADSB_FALLBACK_URL` (adsb.lol), and the cache serves its last good data while both fail. A failing primary logs at error once it has lasted `PRIMARY_FAILING_ERROR_AFTER_S`, so the homelab's errors-logged alert sees it. `airplanes_live.py` is the upstream client; it keeps an earlier source's name.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `CACHE_TTL` | `10` | Aircraft cache TTL, seconds |
| `CORS_ORIGINS` | `http://localhost:4200` | Comma-separated origins; Pages preview URLs are always allowed |
| `MOCK_DATA` | off | `true` serves fixtures (E2E) |
| `ENABLE_DEBUG_ENDPOINTS` | off | `true` adds `/debug/airplanes_live` |
| `ADSB_API_URL` | adsb.fi | Any ADSBx v2 point endpoint, a template with `{lat}`, `{lon}`, `{radius}` |
| `ADSB_FALLBACK_URL` | adsb.lol | Same form; tried when the primary fails or has no aircraft; empty disables |
| `HEATMAP_DB_PATH` | `apps/backend/historical_heatmap.parquet` | Heatmap history file |
| `VITE_API_BASE_URL` (frontend build) | `http://localhost:8000` | Backend URL; CI sets it from a repo variable |

## Conventions

- **Pydantic is the schema source of truth.** Change `apps/backend/src/models.py`, then `mise run codegen`. Never edit `generated.ts` by hand; it and `openapi.json` are committed so the frontend builds without the backend.
- **camelCase JSON, snake_case Python.** `alias_generator=to_camel` on the models does the conversion.
- **One `/aircraft` response** carries aircraft and KPIs together, so they always agree.
- **Packages:** `bun add` from the repo root for JS, `uv add` in `apps/backend/` for Python. No npm, yarn or pip. `checks/packages.ts` fails on their lockfiles anywhere and on their commands in tasks, manifests, CI, hooks and Dockerfiles; it does not read docs or code.
- **Tooling:** mise for tasks and tool versions, bun for packages, call vite/vitest/playwright directly; no task-runner layer, since one went unused.
- **Folders:** one per job, named for it, never a catch-all (`scripts`, `utils`, `lib`, `common`, `helpers`, `misc`, `shared`); a file only one other uses sits beside it. `checks/folders.ts` fails on a catch-all name.
- **Pre-commit hook** (`.githooks/pre-commit`) runs ruff and Biome on staged files.
- **Look:** greys for every control; colour only on aircraft (amber landing, teal taking off, blue picked) and the violet busy-times ramp. Small radii (8px), never pill-shaped buttons. Atkinson Hyperlegible Next, self-hosted, tabular figures. Tokens are the `:root` block in `apps/frontend/src/styles.css`. `checks/look.ts` fails on colour literals outside those tokens, and on radii over 8px on buttons, inputs and other controls (CSS, Tailwind classes, inline styles); mark a deliberate exception `/* look-ok: why */`. It reads only `apps/frontend/src` (not the colours in `index.html` or `manifest.webmanifest`), misses named colours like `'red'` in TS/TSX, ties a CSS rule to a control only through the last part of its selector (a tag, role or a class seen on a control's className), and does not check that controls are grey, the deck.gl colour arrays, or fonts.
- **Show only what the data has:** no origin airports or flight counts per hour (the backend stores neither); wording comes from `features/flights/flights.ts`.
- **Agent instructions** live only in this file, with no `CLAUDE.md`: Claude Code reads this file only when there is none.

## Not building (yet)

WebSockets or SSE (10 s polling is enough), user accounts, holding-pattern detection, carbon or wake-spacing estimates.
