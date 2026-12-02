# Central log collection: Loki + Alloy

All container logs in the cluster are shipped to **Grafana Loki** and are queryable in
Grafana (datasource **Loki**, uid `loki`).

```
every pod's logs → containerd writes /var/log/pods/<ns>_<pod>_<uid>/<container>/*.log
  → alloy DaemonSet (one pod per node) tails them (loki.source.kubernetes + stage.cri)
    and pushes to Loki
  → Loki SingleBinary pod (in-process ingester/querier, tsdb index, chunks on a longhorn
    volume in the monitoring namespace)
  → Grafana (provisioned "loki" datasource, http://loki.monitoring.svc.cluster.local:3100)
```

## Components (all under `apps/01-monitoring/app/`, flux Kustomization `monitoring--monitoring`)

| Piece | File | Notes |
|---|---|---|
| HelmRepository `grafana-repo` | `helmrepo-grafana.yaml` | https://grafana.github.io/helm-charts |
| Loki HelmRelease `loki` | `loki-helmrelease.yaml` + `loki-values.yaml` | chart `loki` 7.7.0, `deploymentMode: SingleBinary`, filesystem storage, 20Gi longhorn PVC, 30d retention |
| Alloy HelmRelease `alloy` | `alloy-helmrelease.yaml` + `alloy-values.yaml` | chart `alloy` 1.16.0, DaemonSet, mounts host `/var/log`, cluster RBAC for pod discovery |
| Grafana datasource | `my-values.yaml` → `grafana.additionalDataSources` | uid `loki`, url `http://loki.monitoring.svc.cluster.local:3100` |

## Alloy config highlights (`alloy-values.yaml` → `alloy.configMap.content`)

- `discovery.kubernetes` (role `pod`) + `discovery.relabel` drops non-running pods, maps
  `__meta_kubernetes_*` to stream labels `namespace`, `pod`, `container`, `app`, `node`,
  and sets `__path__` to `/var/log/pods/*<uid>/<container>/*.log` (k3s/containerd layout).
- `loki.source.kubernetes` → `loki.process` with `stage.cri {}` (parses the CRI log format)
  → `loki.write` to `http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push`.
- The alloy container runs as root because `/var/log/pods` is root-owned.

## Dashboards

- `apps/01-monitoring/config/logs-dashboard.yaml` — "Kubernetes logs" (uid `k8s-logs`):
  log volume per namespace over time + a raw logs panel, with a multi-select `namespace`
  variable (`label_values(namespace)`).
- `apps/01-monitoring/config/spamd-dashboard.yaml` — the spamd dashboard, now pure LogQL
  over the spamd streams (see [spamd-dashboard.md](spamd-dashboard.md)).
- Both ConfigMaps carry `grafana_dashboard: "1"` and are picked up by the
  grafana-sc-dashboard sidecar.

## Operating notes

- Loki runs as a single binary with filesystem storage — fine for a small cluster, but it
  is a single point of failure and not horizontally scalable; if the cluster grows,
  switch `deploymentMode` to `SimpleScalable` (needs object storage) in `loki-values.yaml`.
- Retention: `retention_period: 720h` (30d) with `reject_old_samples_max_age: 168h`.
- To debug collection on a node: `kubectl -n monitoring logs ds/alloy` and check Loki:
  `kubectl -n monitoring exec deploy/loki -- wget -qO- http://localhost:3100/ready`.
- This replaces the old per-app spamd-exporter (Prometheus metrics parsed from the pod log
  API), which was removed from `apps/07-mail`.
