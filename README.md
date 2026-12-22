# ✈️ Flight Tracker at Home

Real-time aviation dashboard showing aircraft around the London airspace with London airport arrival tracking.

**▶ Live: [flight-tracker-at-home.pages.dev](https://flight-tracker-at-home.pages.dev)**

[![CI](https://github.com/ColinCee/flight-tracker-at-home/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/ColinCee/flight-tracker-at-home/actions/workflows/ci.yml?query=branch%3Amain)
[![Deploy](https://github.com/ColinCee/flight-tracker-at-home/actions/workflows/deploy.yml/badge.svg?branch=main&event=push)](https://github.com/ColinCee/flight-tracker-at-home/actions/workflows/deploy.yml?query=branch%3Amain)
[![Live](https://img.shields.io/website?url=https%3A%2F%2Fflight-tracker-at-home.pages.dev&label=live&up_message=online&down_message=offline)](https://flight-tracker-at-home.pages.dev)
[![API](https://img.shields.io/website?url=https%3A%2F%2Fapi.colincheung.dev%2Fhealth&label=api&up_message=online&down_message=offline)](https://api.colincheung.dev/health)

![Screenshot](docs/screenshot.png)

## What it does

- Live aircraft over a grey map of London (OpenFreeMap tiles): amber when landing, teal when taking off, red for an emergency squawk
- One panel: "N flights in the sky over London", filters for Landing / Taking off / Low, and the nearest flights
- Search by callsign, registration, airline or aircraft type
- Tap a flight for a card: airline, type, what it is doing in plain words ("Landing at Heathrow"), height, speed, climb or descent
- Busy times: how busy each hour of the last day was, and where, as flat H3 hexagons

## Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, Vite 8, Tailwind CSS |
| Map | MapLibre GL JS, react-map-gl, Deck.gl |
| State | TanStack Query (auto-polling) |
| Backend | Python 3.14, FastAPI |
| Data | [adsb.fi](https://adsb.fi/) open data, with [adsb.lol](https://adsb.lol/) (ODbL) as backup |
| E2E Tests | Playwright |
| Monorepo | pnpm workspaces + mise tasks |
| Deploy (FE) | Cloudflare Pages |
| Deploy (BE) | Docker image on the homelab + Cloudflare Tunnel |

## Run locally

Requires [mise](https://mise.jdx.dev), which manages all tool versions (pnpm, Node, Python, uv).

```sh
mise install        # install runtimes
mise run setup      # install all dependencies + git hooks
mise run dev        # start frontend (localhost:4200) + backend (localhost:8000)
```

Other commands (tests, checks, codegen) are listed in [AGENTS.md](./AGENTS.md#commands) and by `mise tasks`.

## How it works

```
adsb.fi / adsb.lol API → Backend (FastAPI + 10s cache) → Frontend (React + Deck.gl)
```

The backend fetches aircraft positions from adsb.fi, falling back to adsb.lol (either can be any ADSBx v2 endpoint: `ADSB_API_URL`, `ADSB_FALLBACK_URL`), marks aircraft approaching the five London airports, and caches results with a 10-second TTL. The frontend polls the backend and renders aircraft on a map with real-time KPIs.

Architecture and configuration are in [docs/architecture.md](./docs/architecture.md), conventions for contributors (and coding agents) in [AGENTS.md](./AGENTS.md).

## Deployment

| Component | Platform | Trigger |
|-----------|----------|---------|
| Frontend | Cloudflare Pages | Auto-deploy on merge to `main`; preview deploys on PRs |
| Backend | Docker image on GHCR | Built and pushed on merge to `main`; run by [homelab](https://github.com/ColinCee/homelab) |
| Networking | Cloudflare Tunnel | `api.colincheung.dev` → backend container |

The workflow badges at the top show current CI and deploy status.
