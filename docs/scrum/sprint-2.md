# Sprint 2 (19–24 Nov)

Brief's goal for this sprint: MVP complete, monitoring, documentation.

Issue and PR numbers below refer to this repository. "Old repository" means `devops-sailing-app`,
the first repository and the source of this one.

## Roles

| Role | Member |
| --- | --- |
| Product Owner | No formal PO. R1 proposed the product idea; the scope was agreed by the whole team. |
| Scrum Master | R6 (acted as Scrum Master in all sprints; ran the board and the daily plan) |
| Developers | everyone |

## Sprint Goal

Deliver the MVP end to end (boats and passages CRUD, GO/NO-GO windows, forecast service, UI) with
CI, monitoring, the SLO and documentation, ready for the Review.

MVP merged with CI green by 30 Nov, in the daily plan after the sprint (see below); Azure
deployment still pending (see Not done).

## Items selected at Planning

These items were not on the GitHub Project board (the board was set up on 24 Nov for the daily
plan below). Evidence: the branches of the old repository (22–23 Nov) and PR #1 in this one.

| Item | Owner | Done? |
| --- | --- | --- |
| Repository bootstrap, service skeletons, JSON request logs, Dockerfiles, compose and CI (old repository 22–23 Nov; this repository 23 Nov, PR #1 merged 24 Nov) | R1 | Merged, not deployed |
| Full build preview for team review (old repository branch `preview/full-build`, 22 Nov, not meant to be merged) | R1 | Not merged |
| Pipeline deploying to Azure (carried over from Sprint 1) | R1 | Not merged |
| Boats and passages CRUD with validation and migrations (old repository branch `crud`, 23 Nov) | R2 | Not merged |
| GO/NO-GO departure windows with pure scoring and degraded mode (old repository branch `scoring`, 23 Nov) | R3 | Not merged |
| Forecast service: Open-Meteo, database cache and timeouts (old repository branch `forecast`, 23 Nov) | R4 | Not merged |
| UI: boats, passages, GO/NO-GO timeline and current conditions (old repository branch `ui`, 23 Nov) | R5 | Not merged |
| Monitoring queries: request count, error rate, response time (old repository branch `r6/monitoring`, 22–23 Nov) | R6 | Not merged |

## Done

- Every role's part of the MVP was written on its own branch in the old repository by 23 Nov.
- **Repository restarted on 23 Nov.** The repository was rebuilt so that each role commits and
  opens pull requests for its own part, making individual contributions visible in the Git
  history. It went in role order: R1 committed the skeleton and CI first (23 Nov, PR #1), then each
  role added its part. The old repository was the source.
- The remaining work was split into a daily plan on the GitHub Project board (24 Nov, below).

## Not done (and why)

- **MVP not merged by the end of the sprint.** Because of the restart on 23 Nov, each part had to
  be added again to the new repository through its own reviewed PR. This happened in the daily plan
  below and finished on 30 Nov.
- **First green CD run / Azure deployment** (identity arrived; GitHub variables and SQL secret still
  to set). During the sprint the deployment was blocked waiting on the professor's managed identity
  (`sdd-3a-g6-github`, OIDC). `cd.yml` was merged on 30 Nov (PR #72); its first run on `main`
  failed at "Check configuration" because the GitHub variables and the SQL secret are not set yet.
  So nothing meets point 3 of the [Definition of Done](definition-of-done.md) ("Deployed") yet.
- **Azure dashboard and SLO on live traffic.** They need the deployment; the queries are ready in
  [docs/monitoring/](../monitoring/README.md).

## Review: feedback received

The Sprint Review was held on 25–26 Nov. The demo went ahead with no notable feedback.

## Retrospective agreements

- PO/SM did not rotate as the brief asks; next time assign them per sprint at Planning.
- Nothing else was recorded.

## After Sprint 2: daily plan Day 1–6 (24–29 Nov)

The professor asked every member for one commit a day for 6 days. The team turned the remaining
work into a daily plan on the GitHub Project board: one issue per role per day (issues #4–#39,
milestones "Day 1 · Tue 24 Nov" to "Day 6 · Sun 29 Nov"). Day 1 is also the last day of Sprint 2.
Some Day 6 items were merged on 30 Nov; they are listed here too.

Every PR below was approved by another team member and had CI green before merging. None is
deployed yet (see Not done above).

| Day | Item (issue) | Owner | PR, merged | Done? |
| --- | --- | --- | --- | --- |
| 1 · 24 Nov | Infrastructure as code, Bicep (#4) | R1 | #2, 24 Nov | Merged, not deployed |
| 1 · 24 Nov | API database dependencies (#5) | R2 | #40, 24 Nov | Merged, not deployed |
| 1 · 24 Nov | Distance helper (#6) | R3 | #41, 24 Nov | Merged, not deployed |
| 1 · 24 Nov | Forecast database dependencies (#7) | R4 | #53, 27 Nov | Merged, not deployed |
| 1 · 24 Nov | UI setup (#8) | R5 | #3, 24 Nov | Merged, not deployed |
| 1 · 24 Nov | Core monitoring queries (#9) | R6 | #42, 25 Nov | Merged, not deployed |
| 2 · 25 Nov | CI: UI format and syntax checks (#10) | R1 | #44, 25 Nov | Merged, not deployed |
| 2 · 25 Nov | Boats and passages migration (#11) | R2 | #47, 26 Nov | Merged, not deployed |
| 2 · 25 Nov | Forecast test fixture (#12) | R3 | #45, 25 Nov | Merged, not deployed |
| 2 · 25 Nov | Forecast cache migration (#13) | R4 | #60, 28 Nov (with the forecast service) | Merged, not deployed |
| 2 · 25 Nov | UI styles (#14) | R5 | #43, 25 Nov | Merged, not deployed |
| 2 · 25 Nov | Drill-down queries (#15) | R6 | #46, 25 Nov | Merged, not deployed |
| 3 · 26 Nov | Azure setup guide (#16) | R1 | #49, 26 Nov | Merged, not deployed |
| 3 · 26 Nov | API settings and test fixtures (#17) | R2 | #51, 26 Nov | Merged, not deployed |
| 3 · 26 Nov | GO/NO-GO scoring engine (#18) | R3 | #48, 26 Nov | Merged, not deployed |
| 3 · 26 Nov | Forecast settings (#19) | R4 | #54, 27 Nov | Merged, not deployed |
| 3 · 26 Nov | UI API client (#20) | R5 | #50, 26 Nov | Merged, not deployed |
| 3 · 26 Nov | SLO definition and queries (#21) | R6 | #52, 27 Nov | Merged, not deployed |
| 4 · 27 Nov | Health smoke test script (#22) | R1 | #58, 27 Nov | Merged, not deployed |
| 4 · 27 Nov | Boats and passages CRUD (#23) | R2 | #59, 28 Nov | Merged, not deployed |
| 4 · 27 Nov | Partial-failure doc (#24) | R3 | #57, 27 Nov | Merged, not deployed |
| 4 · 27 Nov | Forecast service (#25) | R4 | #60, 28 Nov | Merged, not deployed |
| 4 · 27 Nov | Plan page (#26) | R5 | #55, 27 Nov | Merged, not deployed |
| 4 · 27 Nov | Monitoring guide and traffic script (#27) | R6 | #56, 27 Nov | Merged, not deployed |
| 5 · 28 Nov | E2E smoke test and blue-green switch (#28) | R1 | #64, 28 Nov | Merged, not deployed |
| 5 · 28 Nov | Database tests and API image (#29) | R2 | #65, 29 Nov | Merged, not deployed |
| 5 · 28 Nov | Windows endpoint (#30) | R3 | #61, 28 Nov | Merged, not deployed |
| 5 · 28 Nov | Forecast database tests (#31) | R4 | #66, 29 Nov | Merged, not deployed |
| 5 · 28 Nov | Boats and passages pages (#32) | R5 | #62, 28 Nov | Merged, not deployed |
| 5 · 28 Nov | Scrum docs (#33) | R6 | #63, 28 Nov | Merged, not deployed |
| 6 · 29 Nov | CD pipeline and full local compose (#34) | R1 | #72, 30 Nov | Merged, not deployed (first CD run failed, see above) |
| 6 · 29 Nov | Clearer validation message and data model doc (#35) | R2 | #71, 30 Nov | Merged, not deployed |
| 6 · 29 Nov | Windows endpoint tests (#36) | R3 | #69, 30 Nov | Merged, not deployed |
| 6 · 29 Nov | Forecast image and partial-failure script (#37) | R4 | #70, 30 Nov | Merged, not deployed |
| 6 · 29 Nov | Local UI server config (#38) | R5 | #67, 29 Nov | Merged, not deployed |
| 6 · 29 Nov | README and decisions (#39) | R6 | #68, 30 Nov | Merged, not deployed |
