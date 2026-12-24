# Porting notes

What this port is based on, what it covers, and what was left out on purpose.

## Upstream source

| | |
| --- | --- |
| Project | [robusta-dev/krr](https://github.com/robusta-dev/krr) (MIT) |
| Ported from commit | `d1ccf018da611590be8c620f1a9a6bcb0a9effd3` |
| Commit date | 2026-09-01 |
| Version at that commit | `1.8.2-dev` |
| Reviewed up to | `f63fbdfcce159255c654a7e2da4c1d83c7a95abb` (2026-11-11, after `v1.31.3`) |

Only the `robusta_krr/` package is in scope. The `enforcer/` directory is a separate
in-cluster component, not part of the CLI. The `prometrix` pin in `pyproject.toml` is in scope
too: it is the Prometheus client that `prometheus::client` replaces.

### Checking for upstream changes

```sh
git clone --filter=blob:none https://github.com/robusta-dev/krr upstream
git -C upstream log --oneline f63fbdfcce159255c654a7e2da4c1d83c7a95abb..HEAD -- robusta_krr pyproject.toml
git -C upstream diff f63fbdfcce159255c654a7e2da4c1d83c7a95abb..HEAD -- robusta_krr pyproject.toml
```

After each review, move "Reviewed up to" to the commit compared against, whether or not
anything was ported; after porting a change, also note it in the sections below.

## Module map

| Here | Upstream |
| --- | --- |
| `src/units.rs` | `utils/resource_units.py` |
| `src/model.rs` | `core/models/allocations.py`, `core/models/objects.py` |
| `src/severity.rs` | `core/models/severity.py` |
| `src/result.rs` | `core/models/result.py` |
| `src/config.rs` | `core/models/config.py` |
| `src/format/` | `core/abstract/formatters.py`, `formatters/*` |
| `src/strategy/` | `core/abstract/strategies.py`, `strategies/*` |
| `src/prometheus/metrics.rs` | `core/integrations/prometheus/metrics/*` |
| `src/prometheus/client.rs` | the `prometrix` / `prometheus_api_client` dependency |
| `src/prometheus/loader.rs` | `core/integrations/prometheus/loader.py`, `metrics_service/*` |
| `src/prometheus/discovery.rs` | `utils/service_discovery.py`, the `*_metrics_service` classes |
| `src/k8s.rs` | `core/integrations/kubernetes/__init__.py` |
| `src/runner.rs` | `core/runner.py` |
| `src/cli.rs` | `main.py` |

## What is implemented

**Workload kinds** — all nine: Deployment, StatefulSet, DaemonSet, Job, CronJob, plus
Argo Rollout, OpenShift DeploymentConfig and Strimzi PodSet when their CRDs are installed,
and GroupedJob (jobs sharing a label value, behind `--job-grouping-labels`).

**Metric stores** — Victoria Metrics, Thanos, Mimir and Prometheus, probed in that order by
label selector, reachable directly or through the Kubernetes API server's service proxy.
`--prometheus-url` skips discovery. Extra headers, an explicit `Authorization` header, the
OpenShift service-account token and self-signed certificates are supported.

**Strategies** — `simple` and `simple_limit`, with the same defaults, settings and guards as
upstream: percentile CPU, peak memory plus a buffer, minimum data points, the HPA gate that
returns `?`, and the optional OOMKill bump.

**Formatters** — `table`, `json`, `yaml`, `csv`, `csv-raw`, `html`, `pprint`. JSON and YAML
keep upstream's report shape.

**Discovery behaviour** — namespace values are treated as regular expressions and expanded
against the API; `kube-system` is skipped when no namespace filter is given; workload kinds and
label selectors filter the scan; jobs are listed page by page (`--discovery-job-batch-size`,
`--discovery-job-max-batches`); HPAs are read from `autoscaling/v2` with a fallback to `v1`;
one failing kind is logged and skipped rather than aborting the scan.

**History** — pods are found through kube-state-metrics, so pods deleted during the period are
still counted; long pod lists are split into batches of 50 per query; when several jobs export
the same series the `kubelet` one wins; when Prometheus knows no pods, the Kubernetes API is
used instead and the workload is flagged.

**Recommendations** — values are rounded up to whole millicores and mebibytes, floored at
`--cpu-min` and `--mem-min`, scored per workload and summed into the report's letter grade.

## Deliberately not ported

| Area | Upstream | Why |
| --- | --- | --- |
| Delivering the report to Slack, Azure Blob Storage, Teams or a Robusta runner | `--slackoutput`, `--slacktitle`, `--azurebloboutput`, `--teams-webhook`, `--azure-*`, `--publish_scan_url`, `--scan_id`, `--start_time`, `--named_sinks` | Out of scope for a local CLI: the report goes to stdout, or to a file with `--fileoutput` |
| AWS-signed access to EKS / Amazon Managed Prometheus | `--eks-*` (8 flags) | Needs request signing and an AWS credential chain; nothing else depends on it. Add it if you point KRR at AMP |
| Coralogix-hosted Prometheus | `--coralogix-token` | Same reason |
| Step-limit workaround for managed Prometheus | `core/runner.py` | Only reachable through the EKS flags above |
| Startup banner and update check | `utils/intro.py`, `utils/version.py` | Network calls on every run for an ASCII banner |
| Python client workarounds | `utils/patch.py`, `integrations/kubernetes/config_patch.py` | Patches for the python Kubernetes client with no equivalent here |
| In-cluster enforcement component | `enforcer/` | A separate deployment, not part of the CLI |

Flags for the dropped features are absent rather than silently ignored, so a command line
written for upstream fails loudly instead of quietly doing less.

## Added on top of upstream

- **Totals**: the table and HTML reports end with the summed requests of the whole scan, now
  and after the change, weighted by running pods. It is the sum of the per-row diff columns,
  so resources the strategy could not recommend for are left out of it. Upstream has no such
  summary. The CSV and JSON reports are untouched, so machine consumers keep upstream's shape.
- **`--show-usage`**: the measured usage, its data points and whether the minimum replaced the
  request. Upstream's report does not tell a floored recommendation from a computed one. Without
  the flag the report keeps upstream's shape.

## Deviations in behaviour

- **Prometheus client**: a thin client over `reqwest` replaces `prometrix`. Failed requests are
  retried with exponential backoff instead of a random 2-10 second wait.
  `prometheus-http-query` is the one Rust crate for the query API and covers the endpoints KRR
  needs, but it always sends through its own `reqwest::Client`. Auto-discovery from outside the
  cluster reaches the store through the Kubernetes API server's service proxy, which has to go
  through the kube client to reuse its TLS and credentials, so the transport is ours.
- **Logging**: logs always go to stderr, so a report piped or redirected from stdout stays
  parseable. Upstream logs to stdout unless `--logtostderr` is passed; the flag is still
  accepted here for compatibility.
- **Report order**: rows are sorted by cluster, namespace, workload and container; upstream
  prints them in discovery order, grouped by kind.
- **`simple_limit` asks Prometheus for both percentiles** instead of downloading the raw
  series and computing them locally. Upstream pulls two weeks of samples through a range
  query, which asks for 16k points where Prometheus returns at most 11k, so upstream's
  `simple_limit` fails against a default Prometheus (it patches the step only behind
  `--eks-managed-prom`). Two `quantile_over_time` queries return one value per pod each, which
  keeps the full resolution and moves two numbers instead of tens of thousands.
  It also changes the result for a workload with several pods: upstream pools the samples of
  every pod and takes one percentile of the pool, while a per-pod percentile followed by the
  maximum sizes a replica after its busiest pod, exactly as the `simple` strategy already
  does. On a three-pod workload the pooled 66th percentile read 20m where the per-pod maximum
  reads 24m.
- **Range queries keep their step inside Prometheus's point budget**: a range query for the
  whole history would ask for more points than Prometheus returns, so its step is widened and
  a warning explains the lost resolution. No strategy reads a raw series any more, so this now
  only guards the ported `CPULoader`.
- **Retries** stop at a 4xx: a query the store rejected fails the same way however often it is
  sent. Upstream retries every failure five times.
- **`--prometheus-cluster-label` requires `--prometheus-label`**, which names the label to
  match on. Upstream accepts the value alone and builds a selector from an unset label name.
- **Jobs carrying a grouping label** stay in the `Job` list when `GroupedJob` is not among the
  scanned kinds. Upstream removes them from the Job list regardless, so `-r Job` together with
  `--job-grouping-labels` hides them from the report entirely.
- **Job paging** gives every namespace its own page budget; upstream shares one budget across
  namespaces, so a job-heavy namespace can starve the ones listed after it.
- **The strategy name in the report description** reads `Simple Limit`; upstream's `str.title()`
  keeps the underscore and writes `Simple_Limit`.
- **HTML output** is a standalone document built directly, not an export of the terminal table.
- **`ResourceAllocations.info`** always serializes both resource keys; upstream emits `{}` when
  the map is empty. The rest of the JSON report matches.
- **Expired job page tokens**: pagination for that namespace stops and keeps what was read;
  upstream retries with the token returned in the error body, which the Rust client does not
  expose.

## How parity is checked

- Resource formatting is pinned to values produced by upstream's `resource_units.py`, including
  its quirks (a value is only scaled up once the next unit reaches ten).
- The CSV formatter reproduces the golden rows of upstream's
  `tests/formatters/test_csv_formatter.py`.
- Percentiles use linear interpolation between samples, the method both `numpy.percentile` and
  Prometheus's `quantile_over_time` apply by default.
- The Prometheus client and loader run against a mock HTTP server: retries, pod batching, job
  de-duplication, pod discovery, history range and cluster summary.
- The Kubernetes layer runs against a mock API server: every workload kind, filters, the HPA
  fallback, job pagination and grouping, custom resources, and pod lookups.
