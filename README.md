# enterprise-platform-iumbit

IUMBIT application repository for the Enterprise Platform.

This repository owns the IUMBIT Helm chart, per-environment values, and the
ArgoCD GitOps manifests. The platform repository only registers this repository;
it does not own the IUMBIT chart or its namespaces.

## Architecture

The chart deploys the refactored IUMBIT stack:

- PostgreSQL 18 with three databases: `iumbit_auth`, `iumbit_core`,
  `iumbit_checkit`.
- Apache Kafka 3.8 in KRaft mode.
- Three Liquibase migration jobs.
- IAM Auth, Backend Core, Backend Checkit and API Gateway.
- Shell Web, MF Core Web, MF Checkit Web and the NGINX edge proxy.

The edge proxy routes the public traffic:

| Path | Target |
| --- | --- |
| `/` | `shell-web` |
| `/core/` | `mf-core-web` |
| `/checkit/` | `mf-checkit-web` |
| `/api/`, `/docs/`, `/actuator/` | `api-gateway` |

## Branch model

| Git branch | Environment | Namespace | ArgoCD sync |
| --- | --- | --- | --- |
| `main` | prod | `apps-iumbit-prod` | manual |
| `qa` | qa | `apps-iumbit-qa` | manual |
| `dev` | dev | `apps-iumbit-dev` | automated |

`gitops/applicationset.yaml` renders each Application with the chart and values
from the branch mapped to that environment (`targetRevision`). Changes must be
promoted `dev -> qa -> main`. Jenkins updates image tags directly on `dev`; `qa`
and `prod` are updated through pull requests.

Local-lab starts with only `iumbit-dev` automated. Enable `qa`/`prod` automated
sync after the dev stack is validated.

## Layout

```text
chart/                       Helm chart
environments/dev/            dev values (namespace apps-iumbit-dev)
environments/qa/             qa values (namespace apps-iumbit-qa)
environments/prod/           production values (namespace apps-iumbit-prod)
gitops/applicationset.yaml   ArgoCD ApplicationSet for dev/qa/prod
legacy/multi-tenant/         archived tenant ApplicationSet (not deployed)
```

## Secrets

- `dev` uses plain Secret values for local-lab.
- `qa` uses placeholder values and must be replaced before enabling its sync.
- `prod` uses a SealedSecret (`secrets.sealed: true`). Replace every
  `REPLACE_WITH_KUBESEAL_*` entry with the output of `kubeseal` for the target
  cluster.

Do not reuse credentials from the archived IUMBIT compose files.

## Validation

```bash
helm lint chart
helm template iumbit chart -n apps-iumbit-dev -f environments/dev/values.yaml
helm template iumbit chart -n apps-iumbit-qa -f environments/qa/values.yaml
helm template iumbit chart -n apps-iumbit-prod -f environments/prod/values.yaml
```

The CI workflow renders all three environments on every pull request and on
pushes to `dev`, `qa` and `main`.

## Legacy

The pre-refactor monolithic chart is preserved at tag
`legacy-monolith-2026-12-12`. The multi-tenant ApplicationSet is archived under
`legacy/multi-tenant/` and is not part of the active GitOps flow. Tenant
provisioning and TPS are out of scope for this migration.

The old Postgres StatefulSet PVC and the old Kafka/Checkit volumes are not
adopted by the new chart. Remove them manually after validating the new stack if
they are no longer needed.

## Onboarding

From the platform repository:

```bash
bash automation/app/run-app.sh onboard --app iumbit \
  --repo https://github.com/JFranOFigueroa/enterprise-platform-iumbit.git \
  --apply
bash automation/app/run-app.sh deploy --app iumbit
bash automation/app/run-app.sh verify --app iumbit
```
