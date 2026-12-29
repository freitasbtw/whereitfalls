<p align="center"><img src="docs/assets/whereitfalls-brand.png" width="190" alt="WhereItFalls"></p>

# WhereItFalls

Which airports and communities lie beneath a possible satellite reentry path? WhereItFalls overlays orbital forecasts with population and airport data to highlight areas worth monitoring. The map shows an uncertainty corridor, not a predicted impact point.

[Run locally](#run-locally) · [Architecture](docs/ARCHITECTURE.md) · [Data sources](docs/DATA_SOURCES.md) · [API](docs/API.md)

![Globe view of the reentry dashboard](docs/assets/shots/dashboard-globe.png)

Built for FIAP Global Solution, Space Connect. This is a [team project](https://github.com/badmuriss/whereitfalls). For a first look, run the demo with cached fixtures before connecting Space-Track.

[Research and background](docs/RESEARCH.md)

## Solution pipeline

Python / FastAPI backend that:

1. **Ingests** reentry forecasts (Space-Track TIP + CelesTrak + Aerospace CORDS).
2. **Propagates** orbits across the reentry uncertainty window (`skyfield` / SGP4) into a ground-track.
3. **Computes** the ground risk corridor (`shapely`) and intersects airports, Brazilian regions, and population layers (`PostGIS`).
4. **Scores** risk per region and critical asset.
5. **Alerts** via a React 3D globe heatmap dashboard and subscriber webhooks.

Initial geographic focus: **Brazil** (low latitude increases rocket-body overflights, large DECEA airspace, Alcântara launch corridor).

## Status

**Working prototype.** Includes the FastAPI backend, real Space-Track TIP/GP ingestion with short-lived cache and demo fallback, orbital/risk services, `/v1` REST API, React + Vite "Orbital Mission Control" dashboard, and local Docker Compose setup.

## Repository structure

```text
whereitfalls/
├── docs/       # research, architecture, data sources, API spec, frontend spec
├── backend/    # FastAPI, Space-Track ingestion, orbit/risk engine, tests
├── frontend/   # React + Vite dashboard and brand assets
└── data/       # geographic seeds (Brazilian regions, airports, borders)
```

## Documentation

| Doc | Contents |
| --- | --- |
| [`docs/RESEARCH.md`](docs/RESEARCH.md) | Problem research, existing players, social/business case, sources |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System architecture, data flow, and components |
| [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) | Space-Track TIP, CelesTrak, CORDS, datasets, auth, rate limits |
| [`docs/API.md`](docs/API.md) | REST endpoint design and tier structure |
| [`docs/FRONTEND.md`](docs/FRONTEND.md) | Mission-control UI design system |
| [`docs/PLAN.md`](docs/PLAN.md) | MVP scope and delivery roadmap |

## Stack

`Python` · `FastAPI` · `APScheduler` · `skyfield` / `sgp4` · `shapely` / `geopandas` · `PostgreSQL` / `PostGIS` · `React` · `Vite` · `TypeScript` · `react-globe.gl` · `Docker`

## Run locally

```bash
cp .env.example .env
docker compose up --build
```

- Backend: `http://localhost:8002`
- Swagger UI: `http://localhost:8002/docs`
- Frontend: `http://localhost:5173`
- Local PostGIS: `localhost:55432`

### External credentials

- **Space-Track (optional for live TIP/GP feeds):** create a free account at `https://www.space-track.org/auth/createAccount` and set `SPACETRACK_USER` and `SPACETRACK_PASS` in `.env`. Without credentials or a reachable DB, the API falls back cleanly to cached demo fixtures.

```bash
# Integration smoke tests
curl -X POST http://localhost:8002/v1/ingest/spacetrack/smoke
curl -X POST http://localhost:8002/v1/ingest/spacetrack/sync
```

### Without Docker

```bash
cd backend && uv sync --dev && uv run pytest
cd ../frontend && npm install && npm run build
```
