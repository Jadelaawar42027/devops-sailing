# AI usage

Required by point 8 of the [Definition of Done](docs/scrum/definition-of-done.md). The same rule
applied to every role: AI was used only to draft and to help organise ideas. The code and docs were
written and reviewed by the team member who owns them, and verified by tests and by pull request
review from another member. Each author can explain every line of their work.

PR numbers refer to this repository. Every PR was approved by another member and had CI green
(ruff lint and format check, pytest with the 70% coverage gate, Prettier and JS syntax check of the
UI, image builds) before merging.

## R1: Pipeline & Azure Lead

Used AI to organise ideas and draft outlines for the pipeline: the order of the CD steps (build,
push, Azure login with OIDC, Bicep, UI upload, smoke tests), how to split the Bicep into modules,
and the blue-green switch. R1 wrote and adjusted the workflows, Bicep and scripts. Verified by CI on
every PR and by review (PRs #1, #2, #44, #49, #58, #64 and #72, each approved by another member).
The CD workflow and the Bicep are only fully verified by the first green CD run, which is still
pending (see [Sprint 2](docs/scrum/sprint-2.md)).

## R2: Passage API

| Date/commit | Member | Tool | Prompt | Disposition | What changed & why | In my own words, how this works |
|---|---|---|---|---|---|---|
| 2026-11-24 / `api/deps` (#40) | Jose Miguel Reyes (R2) | Claude | Plan the API's database dependencies | Accepted | — | Adds SQLAlchemy (so that there is communication to the database through Python), Alembic (versions the schema) and pyodbc (the driver for Azure SQL / SQL Server) to the pinned requirements, plus `alembic.ini`, which tells Alembic where the migrations live. |
| 2026-11-25 / `api/migrations` (#47) | Jose Miguel Reyes (R2) | Claude | Alembic migration layout for boats and passages | Accepted | — | `0001_boats_and_passages.py` creates the `boats` and `passages` tables, with `passages.boat_id` as a foreign key to `boats.id` and an index on it, and a `downgrade()` that drops them again. Alembic records the applied version in its `alembic_version` table, so a fresh database gets every migration and an existing one only the new ones. `env.py` connects Alembic to our database settings. `script.py.mako` is the template for future migrations. |
| 2026-11-26 / `api/config` (#51) | Jose Miguel Reyes (R2) | Claude | Settings for the database and forecast service | Accepted | — | `config.py` reads the database URL and the forecast service URL and timeout from environment variables only, so no secrets are in the code. For Azure it builds the SQL Server URL from `DB_*` variables with encryption on, and only trusts a self-signed certificate locally. `conftest.py` gives the tests a ready app and client on a local SQLite file, so tests never touch Azure, plus a sample boat and passage to reuse. |
| 2026-11-27 / `api/crud` (#59) | Jose Miguel Reyes (R2) | Claude | Validation rules for boats and passages | Accepted | — | Full CRUD for `/boats` and `/passages`, defined in `routers/boats.py` and `routers/passages.py`; `GET /passages?boat_id=` filters by boat. `models.py` maps the two tables to Python classes with SQLAlchemy, and `db.py` creates the database connection and gives each request its own session. `schemas.py` validates input before it reaches the database (e.g. speed above 0 and at most 40 kn, gusts not below the wind limit, valid coordinates, unknown fields rejected), and invalid input returns 422, as does a passage for a boat that does not exist. Before deleting a boat, the router checks for passages and returns 409 "Boat {id} has passages; delete them first", so no passage is left pointing at a deleted boat. On startup (lifespan in `main.py`), `prepare_database` creates the database if missing (local only) and runs the Alembic migrations up to the latest (`upgrade head`), retrying while Azure serverless SQL wakes up. An exception handler turns any SQLAlchemy `OperationalError` into a clean 503 instead of a 500. `test_boats.py` and `test_passages.py` cover every endpoint, the 404s, the 409 and each validation rule. |
| 2026-11-28 / `api/db-resilience` (#65) | Jose Miguel Reyes (R2) | Claude | Tests for migrations, retries and the database-down case | Accepted | — | `test_db.py` checks that migrations create the tables and can run twice safely, that preparing the database retries and then gives up with an error (Azure serverless SQL can be paused), that a database error returns 503 not 500, that the database URL comes from the environment, and that the create-database-if-missing step skips SQLite. The Dockerfile installs Microsoft's ODBC driver (`msodbcsql18` and `unixodbc`), which pyodbc needs to reach SQL Server. It also copies `alembic.ini` and `migrations/` into the image, so the migrations can run on Azure. |
| 2026-11-29 / `api/messages` (#71) | Jose Miguel Reyes (R2) | Claude | Wording of validation messages | Accepted | — | Clearer 422 message for the user, and `docs/data-model.md` documents boats, passages and the one-to-many link between them, matching the migration. |

## R3: Scoring Engine

## R3: Scoring Engine

| Date/commit | Member | Tool | Prompt | Disposition | What changed & why | In my own words, how this works |
|---|---|---|---|---|---|---|
| 2026-11-24 / `scoring/geo` (#41) | Hernán Chacón (R3) | Claude | Distance between two coordinates at sea | Accepted | — | `geo.py` has one pure function, `distance_nm`, that uses the haversine (great-circle) formula to get the distance in nautical miles between the start and end of a passage. The windows endpoint divides it by the planned speed to know how long the passage takes. |
| 2026-11-25 / `scoring/fixture` (#45) | Hernán Chacón (R3) | Claude | A realistic forecast to test the scoring | Accepted | — | `forecast_front_passing.json` is a saved hourly forecast (wind, gusts, waves) in the same format the forecast service returns, on a day when a front passes. The scoring tests use it, so they check a realistic case without calling Open-Meteo. |
| 2026-11-26 / `scoring/engine` (#48) | Hernán Chacón (R3) | Claude | GO/NO-GO rule and its edge cases | Accepted | — | `scoring.py` is pure functions with no network or clock. For each departure hour it checks every forecast hour until arrival against the boat's wind, gust and wave limits, taking the worst value of the start and end points. One hour over a limit makes it NO-GO, with which limit failed, by how much and when; exactly at the limit is GO, missing data is NO-GO, and a passage longer than the forecast gets no windows. `forecast_client.py` calls the forecast service with a 10 s timeout and turns any failure into one error the endpoint can handle. `test_scoring.py` covers these cases and the recorded fixture. |
| 2026-11-27 / `docs/partial-failure` (#57) | Hernán Chacón (R3) | Claude | Structure of the partial-failure scenario | Accepted | — | `docs/partial-failure.md` explains what happens when the forecast service, Open-Meteo or the database fails, what the user sees in each case, and how to repeat the test with `scripts/partial-failure.sh`. |
| 2026-11-28 / `scoring/windows` (#61) | Hernán Chacón (R3) | Claude | Response of the windows endpoint and degraded mode | Accepted | — | `GET /passages/{id}/windows` loads the passage and its boat, gets the forecast for the start and end points, and returns every departure hour as GO or NO-GO plus a summary (how many GO, the first GO). If the forecast service is down it answers fast with a 503 `degraded` and a clear message, while boats and passages keep working. `main.py` registers the new router and a shared HTTP client. |
| 2026-11-29 / `scoring/windows-tests` (#69) | Hernán Chacón (R3) | Claude | Test cases for the windows endpoint | Accepted | — | `test_windows.py` uses a fake forecast service to check that windows are scored, a stale forecast is flagged, a forecast service that is down or slow gives a clear 503, CRUD keeps working meanwhile, past departures are not listed and a missing passage returns 404. |

## R4: Forecast/Conditions service

Used AI to draft and organise ideas for the forecast service: the Open-Meteo request parameters,
how to cache forecasts in the service's own database, and timeout and retry handling. R4 wrote the
service, the cache and the image. Verified by `services/forecast/tests/test_forecast.py` and
`test_db.py` (migrations, retries, 503 when the database is down), by
`scripts/partial-failure.sh`, and by review of PRs #53, #54, #60, #66 and #70.

## R5: Frontend

Used AI to help organise ideas for the UI pages: the layout of the plan, boats and passages pages,
form markup and how the API client shows clear errors. R5 wrote the HTML, CSS and JavaScript.
Verified by the Prettier and JS syntax checks in CI, and by review of PRs #3, #43, #50, #55, #62
and #67.

## R6: Reliability/Docs/Scrum

Used AI to draft and organise ideas for the KQL queries (parsing the JSON log lines, percentiles,
the SLO and error budget), the dashboard guide and the structure of the Scrum docs. R6 wrote the
queries, the SLO and the docs. Verified by review of PRs #42, #46, #52, #56, #63 and #68. The
queries can only be run against real data once the app is deployed to Azure.
