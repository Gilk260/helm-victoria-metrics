# victoria-metrics

![Version: 0.2.0](https://img.shields.io/badge/Version-0.2.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

victoria-metrics-k8s-stack plus scrapes, alert rules and the Grafana IngressRoute

**Homepage:** <https://github.com/Gilk260/helm-victoria-metrics>

## Usage

Consumed from git by tag (no Helm repository). Argo CD source:

```yaml
repoURL: https://github.com/Gilk260/helm-victoria-metrics
path: .
targetRevision: v0.2.0
```

Stack values go under `victoria-metrics-k8s-stack:`.

## What the wrapper adds

| Path | What |
|---|---|
| `templates/scrapes/` | VMServiceScrape / VMPodScrape for kyverno, cert-manager, trivy-operator, argocd |
| `rules/*.yaml` | One VMRule per file, loaded verbatim so `{{ $labels.x }}` needs no escaping |
| `templates/ingressroute-grafana.yaml` | Traefik IngressRoute for `grafana.<cluster>.<baseDomain>` |

Severity convention: `critical` = act now, `warning` = look today, `info` = dashboards only.
Route `severity="info"` to a null receiver in the Alertmanager config.

Validate rules with `vmalert -dryRun '-rule=rules/*.yaml'` (vmutils matching the stack's VictoriaMetrics version).

## Bumping the stack

Change the dependency version in `Chart.yaml`, run `helm dependency update .`, commit `Chart.lock`,
bump the chart `version`, and tag `v<version>` after merge.

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Gilk | <Gilk260@gmail.com> |  |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://victoriametrics.github.io/helm-charts | victoria-metrics-k8s-stack | 0.28.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| baseDomain | string | `""` | Base domain for the Grafana hostname. |
| cluster | string | `""` | Cluster name, used in the Grafana hostname `grafana.<cluster>.<baseDomain>`. |
| grafanaIngress.enabled | bool | `false` | Create a Traefik IngressRoute for Grafana (requires cluster and baseDomain). |
| grafanaIngress.ingressClassName | string | `"traefik-internal"` | IngressClass of the Traefik instance serving the IngressRoute (Traefik v3 ignores routes of another class). Empty omits the field. |
| grafanaIngress.servicePort | int | `80` | Port of the `<release>-grafana` Service created by the stack. |
| victoria-metrics-k8s-stack | object | `{}` | Values passed to the victoria-metrics-k8s-stack dependency. See the upstream chart. |

## License

Apache License 2.0. See [LICENSE](LICENSE).
