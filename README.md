# krr-rs

A Rust port of [robusta-dev/krr](https://github.com/robusta-dev/krr), the Kubernetes Resource
Recommender: it reads CPU and memory usage from Prometheus and tells you which requests and
limits your workloads actually need.

```sh
krr simple -p http://localhost:9090
```

Single static binary, no Python runtime, no cluster agent - KRR only reads.

## Install

```sh
cargo build --release      # target/release/krr
```

Each [release](https://github.com/SvarogLab/krr/releases) carries static musl builds for Linux,
`krr-linux-amd64` and `krr-linux-arm64`, with their checksums in `SHA256SUMS`. Install one as `krr`
on `PATH`.

### Releasing

Run the **Release PR** workflow from the Actions tab. It opens `chore: release vX.Y.Z` with the
version git-cliff computes from the commits since the last tag and a regenerated `CHANGELOG.md`;
merging it tags the commit and publishes the release.

## Usage

```sh
krr simple                              # current kube context, auto-discovered Prometheus
krr simple -p http://localhost:9090     # explicit Prometheus (e.g. via kubectl port-forward)
krr simple -n prod -n 'staging-.*'      # namespaces, regular expressions allowed
krr simple -r Deployment -r StatefulSet # only these workload kinds
krr simple -f json --fileoutput out.json
krr simple --show-usage                 # measured usage beside each recommendation
krr simple_limit --cpu-request 66 --cpu-limit 96
krr simple --help                       # every flag
```

Run `krr simple --help` for the full list; flag names follow upstream (`-p`, `-n`, `-r`, `-s`,
`-f`, `-c/--context`, `--all-clusters`, `-H`, `-l`, `--cpu-min`, `--mem-min`, ...).

### Strategies

| Strategy | CPU request | CPU limit | Memory request/limit |
| --- | --- | --- | --- |
| `simple` (default) | 95th percentile of usage | unset | peak + 15 % |
| `simple_limit` | 66th percentile | 96th percentile | peak + 15 % |

Both look at 14 days of history at a 1.25 minute resolution by default, need 100 data points
before recommending anything, and return `?` for resources driven by an HPA (unless
`--allow-hpa`). `--use-oomkill-data` raises the memory recommendation above any limit that was
OOMKilled, plus `--oom-memory-buffer-percentage`.

### Output formats

`table` (default), `json`, `yaml`, `csv`, `csv-raw`, `html`, `pprint`. The JSON and YAML reports
have the same shape as upstream's, so existing consumers keep working.

### Small containers

No recommendation goes below `--cpu-min` (10 millicores) and `--mem-min` (100 MiB), so containers
using 5 MiB and 60 MiB both read `100Mi`. `--show-usage` tells them apart. It adds the measured
usage, before any buffer or minimum, and marks the requests that were raised to the minimum. It also
shows the usage of containers left at `?` for having too few data points, with the number of points.

In JSON and YAML each scan gains a `usage` object per resource: `measured` in cores or bytes (`null`
without data), `points` and `raised_to_minimum`. The table and HTML reports show the same as notes
under the requests. The CSV formats have no columns for it and refuse the flag. To get
recommendations below the default minimum, lower it, for example with `--mem-min 10`.

## What it does

1. Reads the kubeconfig (or the in-cluster service account) and picks the contexts to scan.
2. Finds a metrics store: the `-p` URL, or a service in the cluster labelled like Victoria
   Metrics, Thanos, Mimir or Prometheus  -  reached directly from inside the cluster, or through
   the Kubernetes API server's service proxy from outside it.
3. Lists Deployments, StatefulSets, DaemonSets, Jobs, CronJobs and, when their CRDs are
   installed, Argo Rollouts, OpenShift DeploymentConfigs and Strimzi PodSets  -  one scannable
   object per container, together with the HPA that scales it.
4. Finds the pods each workload had during the period through kube-state-metrics, so pods that
   are already gone still count.
5. Loads the usage history per metric, batching large pod lists and preferring the `kubelet`
   job when several jobs export the same series.
6. Runs the strategy, rounds up to whole millicores / mebibytes, applies `--cpu-min` and
   `--mem-min`, scores every workload, and prints the report with the totals of what the
   whole scan asks for now and after the change.

## Architecture

| Module | Responsibility | Upstream counterpart |
| --- | --- | --- |
| `units` | resource quantities (`50m`, `2Gi`) | `utils/resource_units.py` |
| `model` | resources, allocations, workloads | `core/models/{allocations,objects}.py` |
| `severity` | how far off a recommendation is | `core/models/severity.py` |
| `result` | scans, score, diff rendering | `core/models/result.py` |
| `config` | settings shared by every layer | `core/models/config.py` |
| `format` | table/json/yaml/csv/html over one shared cell layer | `formatters/*` |
| `strategy` | `simple`, `simple_limit` and their shared math | `strategies/*` |
| `prometheus` | HTTP client, PromQL builders, loader, discovery | `integrations/prometheus/*` |
| `k8s` | workload, HPA and pod discovery | `integrations/kubernetes/*` |
| `runner` | orchestration, rounding, reporting | `core/runner.py` |
| `cli` | argument parsing and validation | `main.py` |

## Testing

```sh
cargo test
```

Formatting, lints, layout and error handling follow [`docs/CODESTYLE.md`](docs/CODESTYLE.md).

The port was written test-first. Where behaviour is observable, the tests pin it to upstream's:

- unit formatting is checked against values produced by upstream's own
  `resource_units.py` (including its quirks, such as `1024` printing unscaled);
- the CSV formatter reproduces the golden rows of upstream's
  `tests/formatters/test_csv_formatter.py`;
- the YAML report is byte-for-byte what upstream's PyYAML formatter prints for the same scan;
- percentiles interpolate exactly like `numpy.percentile`, which is also what
  Prometheus's `quantile_over_time` does;
- the Prometheus client and loader are tested against a mock server (`wiremock`), including
  retries, pod batching, job de-duplication and pod discovery;
- the Kubernetes layer is tested against a mock API server: every workload kind, the filters,
  the HPA fallback, job pagination and grouping, custom resources and pod lookups.

## Differences from upstream

Everything the CLI does is ported, including all nine workload kinds and all four metric
stores. Left out on purpose: delivering the report to Slack, Azure Blob Storage, Teams or a
Robusta runner; AWS-signed access to EKS/Amazon Managed Prometheus and Coralogix; the startup
banner and update check; and the separate in-cluster enforcement component.

[`docs/PORTING.md`](docs/PORTING.md) records the upstream commit this port is based on, the
module map, the full list of what was dropped and why, and the behavioural deviations.

## License

MIT, see [LICENSE](LICENSE). This is a port of [robusta-dev/krr](https://github.com/robusta-dev/krr),
which is MIT licensed, so its copyright notice is kept alongside this one.

Every dependency is permissive too: MIT, Apache-2.0, ISC, BSD-3-Clause, Unicode-3.0 or
CDLA-Permissive-2.0. There is no copyleft in the tree; `cargo deny check` enforces that list from
`deny.toml`.
