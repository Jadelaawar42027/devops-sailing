# Sprint 1 (11–18 Nov)

Brief's goal for this sprint: Skeleton deployed to Azure by the pipeline, then the first core feature end to end.

The sprint slipped by one day and ended on 19 Nov.

## Roles

The PO and Scrum Master did not rotate (see the Sprint 2 retrospective).

| Role | Member |
| --- | --- |
| Product Owner | No formal PO. R1 proposed the product idea; the scope was agreed by the whole team. |
| Scrum Master | R6 (acted as Scrum Master in all sprints) |
| Developers | everyone |

## Sprint Goal

Turn the proposal into a buildable plan: per-role guides, a shared API contract and a local
skeleton, and get the pipeline deploying to Azure.

Partly met: the Azure deployment was blocked waiting on the managed identity and carried into
Sprint 2.

## Items selected at Planning

This sprint was planning only, tracked in the group chat and in meetings, not in the repository.

| Item | Owner | Done? |
| --- | --- | --- |
| No repository evidence; tracked outside the repo | – | – |

## Done

- Per-role guides written for R1–R6.
- Shared API contract written.
- Local build started.

## Not done (and why)

- **Skeleton deployed to Azure by the pipeline.** Blocked: the pipeline logs in to Azure with the
  managed identity the professor provides (`sdd-3a-g7-github`, OIDC). It had not arrived yet, so the
  deployment was carried into Sprint 2.
- **First core feature end to end.** Not reached in this sprint; carried into Sprint 2.
- The sprint itself slipped by one day (ended 19 Nov instead of 18 Nov).

## Review: feedback received

Not recorded.

## Retrospective agreements

Not recorded.
