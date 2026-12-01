# Sailing Passage Go/No-Go Planner

Save a boat with the wind, gust and wave limits it can safely sail in, and a passage (start, end,
planned speed). The planner pulls the marine forecast from Open-Meteo and shows every hourly
departure in the next three days as **GO** or **NO-GO**, with the reason: which limit failed, by
how much, and when.

**Live:** not deployed. Azure rejects our Static Web App because the shared subscription has reached its limit of Free Static Web Apps (`InvalidSkuName`, tracking IDs 682b1d14-d20d-4da7-96bf-aa83925aad22 and bbff536d-2ec2-4b90-ad73-cae24eb105e8). CI, image push, OIDC login and validation of every other resource pass. Reported to the professor. Run locally with `docker compose up --build`.

## Architecture

```mermaid
flowchart LR
  user([Browser]) -->|static files| swa["Static Web App<br/>sdd-3a-gN-ui<br/>HTML/JS"]
  user -->|"HTTPS, CORS: UI origin only<br/>/boats /passages /passages/{id}/windows"| api
  user -->|"HTTPS /current"| fc

  subgraph aca["Container Apps environment sdd-3a-gN-env (Consumption, 0-1 replica each)"]
    api["API service<br/>sdd-3a-gN-api<br/>FastAPI: CRUD + scoring"]
    fc["Forecast service<br/>sdd-3a-gN-forecast<br/>FastAPI: Open-Meteo proxy + cache"]
  end

  api -->|"HTTP /forecast, 10 s timeout"| fc
  fc -->|"HTTPS, 4 s timeout"| om[(Open-Meteo<br/>weather + marine)]
  api --> apidb[("Azure SQL serverless<br/>sdd-3a-gN-api-db<br/>boats, passages")]
  fc --> fcdb[("Azure SQL serverless<br/>sdd-3a-gN-forecast-db<br/>forecast_cache")]
  aca -.->|stdout JSON logs| law[("Log Analytics<br/>sdd-3a-gN-logs<br/>dashboard + SLO queries")]

  gh["GitHub Actions"] -->|"SHA-tagged images"| ghcr[(GHCR)]
  ghcr --> aca
  gh -->|"OIDC login, Bicep, SWA upload"| aca
```

Two services, each with its own container and database, talking over HTTP (brief §3a). Why this
split: [docs/decisions.md](docs/decisions.md). Data model: [docs/data-model.md](docs/data-model.md).

| Path | What |
| --- | --- |
| `services/api` | Boats and passages CRUD, `GET /passages/{id}/windows` (scoring in `app/scoring.py`) |
| `services/forecast` | `GET /forecast` and `GET /current` from Open-Meteo, cached in its own database |
| `ui/` | Static UI: planner (timeline + current conditions), passages, boats |
| `infra/` | Bicep for every Azure resource |
| `.github/workflows` | `ci.yml` (every PR and push), `cd.yml` (merge to main) |
| `scripts/` | Smoke tests, demo traffic, partial-failure test, blue-green |
| `docs/` | Decisions, data model, monitoring + SLO, Azure setup, Scrum |

## Run locally

Needs Docker. From a clean clone:

```bash
docker compose up --build
```

| | |
| --- | --- |
| UI | http://localhost:8090 |
| API + Swagger | http://localhost:8010/docs |
| Forecast + Swagger | http://localhost:8011/docs |

SQL Server runs in compose with one database per service; migrations run when each service starts.
The first start takes a minute while SQL Server initialises. On Apple Silicon, Docker Desktop needs
Rosetta enabled (Settings → General) for the SQL Server image.

Add a boat, then a passage, then open the planner. To fill the dashboard with data:
`scripts/traffic.sh`.

## Tests

```bash
cd services/api        # or services/forecast
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
ruff check . && ruff format --check .
pytest --cov=app        # CI fails below 70% coverage
```

UI: `npx prettier@3.3.3 --check ui`. Tests never touch Azure; they use SQLite and fake HTTP backends.

| Test | Command |
| --- | --- |
| Unit + API tests | `pytest` in each service |
| Scoring fixtures and edge cases | `services/api/tests/test_scoring.py` |
| Partial failure (service down / Open-Meteo down) | `scripts/partial-failure.sh` and `scripts/partial-failure.sh upstream`, see [docs/partial-failure.md](docs/partial-failure.md) |
| End-to-end against a running system | `API_URL=... UI_URL=... scripts/smoke-e2e.sh` |

## How deploy works

- **CI** (`.github/workflows/ci.yml`, every PR and push): ruff lint, ruff format check, pytest
  with coverage (fail under 70%), pip-audit (report only), Prettier check of the UI, Docker image
  build of both services.
- **CD** (`.github/workflows/cd.yml`, merge to `main`): runs CI, pushes `ghcr.io/<owner>/<repo>/{api,forecast}:<commit sha>`,
  logs in to Azure with OIDC (no stored credentials), applies `infra/main.bicep` with the new
  images (migrations run on startup), uploads the UI to Static Web Apps with the service URLs
  written into `ui/config.js`, then fails the run unless `/health` answers 200 on all three and the
  end-to-end smoke test passes.
- **Blue-green** (optional, GitHub variable `DEPLOY_STRATEGY=bluegreen`): new revisions are
  tested on a `green` label URL at 0% traffic before traffic moves (`scripts/bluegreen.sh`).

Reproduce the Azure setup: [docs/azure-setup.md](docs/azure-setup.md).

## Monitoring

Structured JSON request logs → Log Analytics. Dashboard queries, the SLO (99% of windows requests
under 1 s over 1 h) and how to pin them: [docs/monitoring/](docs/monitoring/README.md).

## Team

| Role | GitHub | Main areas |
| --- | --- | --- |
| R1 Pipeline & Azure Lead | [Jadelaawar42027](https://github.com/Jadelaawar42027) | `infra/`, CI and CD workflows, `scripts/` (smoke tests, blue-green), Azure setup |
| R2 Passage API | [JoseReyes999](https://github.com/JoseReyes999) | `services/api`: boats and passages CRUD, validation, migrations, data model |
| R3 Scoring Engine | [hernach-cr](https://github.com/hernach-cr) | `services/api/app/scoring.py`, windows endpoint, scoring tests, partial-failure doc |
| R4 Forecast/Conditions service | [AFG64](https://github.com/AFG64) | `services/forecast`: Open-Meteo client, cache, image, partial-failure script |
| R5 Frontend | [ngonzaleze25](https://github.com/ngonzaleze25) | `ui/`: plan, boats and passages pages, API client, local nginx |
| R6 Reliability/Docs/Scrum | [Toby2200](https://github.com/Toby2200) | `docs/monitoring` (queries, SLO), Scrum docs, README and decisions |

Product Owner and Scrum Master did not rotate each sprint as the brief asks; the sprint notes say
who did what.

Scrum: [Definition of Done](docs/scrum/definition-of-done.md), sprint notes in [docs/scrum/](docs/scrum/).
AI use: [AI_USAGE.md](AI_USAGE.md).
