# enterprise-platform-iumbit

IUMBIT application repository for the Enterprise Platform.

This repository owns the IUMBIT Helm chart, per-environment values, and the
ArgoCD GitOps manifests. The platform repository only registers this repository;
it does not own the IUMBIT chart or its namespaces.

## Layout

```text
chart/                  Helm chart
environments/dev/       dev values (namespace apps-iumbit-dev)
environments/qa/        qa values (namespace apps-iumbit-qa)
environments/prod/      production values (namespace apps-iumbit-prod)
gitops/                 ArgoCD ApplicationSets
```

## Environments

| Environment | Namespace | ArgoCD Application |
| --- | --- | --- |
| dev | `apps-iumbit-dev` | `iumbit-dev` |
| qa | `apps-iumbit-qa` | `iumbit-qa` |
| prod | `apps-iumbit-prod` | `iumbit-prod` |

The chart creates the namespace and baseline ResourceQuota/LimitRange when
`namespace.create` and `quota.enabled` are true. Production secrets are expected
to be SealedSecrets (`secrets.sealed: true`); replace the `REPLACE_WITH_KUBESEAL_*`
placeholders with values produced by `kubeseal` for the target cluster.

## Validation

```bash
helm lint chart
helm template iumbit chart -n apps-iumbit-dev -f environments/dev/values.yaml
helm template iumbit chart -n apps-iumbit-qa -f environments/qa/values.yaml
helm template iumbit chart -n apps-iumbit-prod -f environments/prod/values.yaml
```

## Onboarding

From the platform repository:

```bash
bash automation/app/run-app.sh onboard --app iumbit \
  --repo https://github.com/JFranOFigueroa/enterprise-platform-iumbit.git \
  --apply
bash automation/app/run-app.sh deploy --app iumbit
bash automation/app/run-app.sh verify --app iumbit
```
