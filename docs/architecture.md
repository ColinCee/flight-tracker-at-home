# Architecture

How the flight tracker is laid out, how data moves through it and what configures it. Rules for changing it: [AGENTS.md](../AGENTS.md).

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
