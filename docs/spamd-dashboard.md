# spamd Grafana dashboard

Grafana dashboard **"spamd — Spam vs Ham"** (uid `spamd-overview`, General folder) fed by
spamd's pod logs in **Grafana Loki** (collected by Grafana Alloy). See
[loki-logs.md](loki-logs.md) for the logging pipeline itself.

```
spamd pods (--syslog=stderr) → containerd /var/log/pods
  → alloy DaemonSet (apps/01-monitoring/app/alloy-helmrelease.yaml, loki.source.kubernetes + stage.cri)
  → Loki (apps/01-monitoring/app/loki-helmrelease.yaml, SingleBinary, filesystem on longhorn)
  → Grafana datasource uid "loki" (provisioned in apps/01-monitoring/app/my-values.yaml)
  → dashboard (apps/01-monitoring/config/spamd-dashboard.yaml,
    ConfigMap grafana-dashboard-spamd, label grafana_dashboard="1", picked up by the
    grafana-sc-dashboard sidecar into /tmp/dashboards)
```

The old spamd-exporter (Prometheus metrics parsed out of the pod log API) was removed once
Loki shipped the raw logs; the dashboard now queries the logs directly with LogQL.

## What the queries parse

spamd logs one line per scanned message, e.g.:

```
Nov 23 10:42:53.946 [11] info: spamd: result: Y  7 - BAYES_60,... scantime=0.9,size=139714,user=hhj,uid=2022,required_score=3.0,...,mid=<332146044432314166325010845424033286155160285137@zoo-friends.help>,bayes=0.755469,...
```

The verdict char after `result:` is `Y` = spam, `.`/`N` = ham (the dashboard filters spam
with `|= "spamd: result: Y"` and ham with `|= "spamd: result:" != "result: Y"`). Note that
spamd does **not** log the envelope sender or the From header — only the Message-ID — so in
the dashboard "sender" = full Message-ID and "domain" = its domain part. Spammers rotate
the Message-ID local part, so the *domain* panels are usually the useful ones.

The stream selector is `{namespace="mail", app="spamd"}`; Alloy adds `namespace`, `pod`,
`container`, `app` and `node` labels to every log stream.

## Dashboard panels

All panels follow the dashboard time picker. Range panels use
`count_over_time(... [$__range])` / `sum_over_time(... | unwrap x [$__range])` on the raw
logs; trend panels use `[$__interval]` (msgs/min multiplies by `60000 / $__interval_ms`).

- Pie chart: spam vs ham share over the dashboard time range
- Stats: spam %, message counts, avg spam score (required_score is 3.0), avg scan time
  (both via `| regexp ... | unwrap <field>` over `[$__range]`)
- Time series: spam/ham % over time, messages/min by verdict (`| regexp` extracts the
  verdict char into a `verdict` label), bytes/s scanned by verdict
- Bar gauges: top 10 spamming domains and top 10 spamming senders (Message-ID) over the
  dashboard time range (`topk(10, sum by (domain|sender) (count_over_time(... [$__range])))`)
- Logs panel: recent spam result lines, straight from Loki

## Operating notes

- Loki retention is 30d (`retention_period: 720h` in `apps/01-monitoring/app/loki-values.yaml`),
  so the dashboard's longest useful range is ~30d.
- Dashboard edits: change the JSON in `apps/01-monitoring/config/spamd-dashboard.yaml`
  (the `spamd.json` block) — the sidecar reloads it within ~30s.
- LogQL gotchas: a range vector like `[$__range]` renders 24h as `1d` (valid LogQL duration);
  `count_over_time` needs the pipeline *before* the range, e.g.
  `count_over_time({...} |= "x" | regexp "..." [5m])`.
