# enterprise-platform-atom

ATOM application repository for the Enterprise Platform.

This repository owns the ATOM Helm chart, per-environment values, and its
ArgoCD GitOps manifests. The platform repository only registers it.

## Layout

```text
chart/                  Helm chart
environments/dev/       dev values (namespace apps-atom-dev)
environments/qa/        qa values (namespace apps-atom-qa)
environments/prod/      production values (namespace apps-atom-prod)
gitops/                 ArgoCD ApplicationSet
```

The chart creates the namespace and baseline ResourceQuota/LimitRange when
`namespace.create` and `quota.enabled` are true. Production secrets are expected
to be SealedSecrets (`secrets.sealed: true`); replace the
`REPLACE_WITH_KUBESEAL_*` placeholders for the target cluster.

## Validation

```bash
helm lint chart
for env in dev qa prod; do
  helm template atom chart -n "apps-atom-${env}" -f "environments/${env}/values.yaml"
done
```

## Onboarding

```bash
bash automation/app/run-app.sh onboard --app atom \
  --repo https://github.com/JFranOFigueroa/enterprise-platform-atom.git \
  --apply
bash automation/app/run-app.sh deploy --app atom
bash automation/app/run-app.sh verify --app atom
```
