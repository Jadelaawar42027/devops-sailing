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

Used AI to draft and organise ideas for the boats and passages CRUD: validation rules for the
inputs, the Alembic migration layout and the wording of validation messages. R2 wrote the API code
and migrations. Verified by `services/api/tests/test_boats.py`, `test_passages.py` and `test_db.py`
(including the database-down case), and by review of PRs #40, #47, #51, #59, #65 and #71.

## R3: Scoring Engine

Used AI to help organise ideas about the GO/NO-GO rule and its edge cases (exactly at the limit,
missing forecast data, passages that end beyond the forecast) and the great-circle distance. R3
wrote the scoring logic and recorded the forecast fixture. Verified by
`services/api/tests/test_scoring.py` (recorded fixture with a front passing, plus edge cases) and
`test_windows.py` (stale forecast and forecast-down cases), and by review of PRs #41, #45, #48, #57,
#61 and #69.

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
