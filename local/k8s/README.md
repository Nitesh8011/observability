# Local stack on minikube

The whole production stack on one laptop cluster: one collector, one pod per backend, and one MinIO
holding every backend's data.

```text
 apps / telemetrygen ──OTLP──┐
 pod logs (file_log) ────────┤
 host + kubelet metrics ─────┤
                             ▼
                    ┌─────────────────┐
                    │ otel-collector  │  DaemonSet (1 pod on minikube)
                    └─┬─────┬─────┬───┬┘
               logs   │     │     │   │ profiles
                      ▼     ▼     ▼   ▼
                   Loki  Mimir  Tempo  Pyroscope      single-binary, 1 pod each
                      │     │  ▲  │   │
                      │     │  └──┘ span metrics / service graph (remote-write)
                      ▼     ▼     ▼   ▼
                  ┌──────────────────────┐
                  │        MinIO         │  buckets: loki, mimir-*, tempo, pyroscope
                  └──────────────────────┘
                          Grafana ── queries all four, cross-linked
```

Namespace: `observability`. 7 pods in total.

## Run it

```bash
cd local/k8s
make cluster   # minikube: 4 CPU, 8 GB, profile "observability"
make up        # kubectl apply -k . and wait for rollouts
make test      # push sample traces/logs/metrics through the collector
make ui        # Grafana :3000, MinIO console :9001, OTLP :4317/:4318
```

Without make: `kubectl apply -k local/k8s`.

In Grafana, open **Explore** and filter on `service_name = telemetrygen` (Loki),
`{resource.service.name="telemetrygen"}` (Tempo) or the `telemetrygen` metrics (Mimir).
Pod logs from every namespace show up in Loki as well.

Other targets: `make status`, `make logs` (collector), `make render`, `make stop` (pause minikube
and keep data), `make clean` (delete the stack **and its data**).

## Sending your own telemetry

| From | Endpoint |
|---|---|
| Pod in the cluster | `otel-collector.observability.svc.cluster.local:4317` (gRPC) / `:4318` (HTTP) |
| App on your laptop | `localhost:4317` / `localhost:4318` while `make ui` is running |
| Prometheus `/metrics` | annotate the pod with `prometheus.io/scrape: "true"` (plus `prometheus.io/port`, `prometheus.io/path` if needed) |

## How it maps to production

| Production | Local |
|---|---|
| `spoke/otel-agent` DaemonSet + `hub/otel-gateway`, mTLS + bearer token | one collector, plain in-cluster OTLP, same processors |
| Target Allocator + ServiceMonitors | `prometheus` receiver: kubelet cAdvisor + annotated pods |
| `hub/loki/values-s3.yml` (SimpleScalable) | Loki single binary |
| `hub/mimir/values-minio.yml` (distributed + Kafka) | Mimir monolithic, classic architecture (no Kafka) |
| `hub/tempo/values-minio.yml` (distributed) | Tempo single binary, metrics-generator enabled |
| `hub/pyroscope/values-minio.yml` (microservices) | Pyroscope single binary |
| Grafana Operator + Azure AD | plain Grafana, anonymous admin, datasources provisioned |
| MinIO per backend (600Gi each) | one shared MinIO (10Gi), one bucket per backend |
| Retention 30–90 days | 7 days |

Collector differences from production:
- `file_log` tails every namespace except the collector's own pod, not only `load-testing*`.
- The logs pipeline also accepts OTLP, so SDKs (and Faro, later) can push logs.
- The config uses the 0.149 component names (`otlp_http`, `otlp_grpc`, `file_log`,
  `k8s_attributes`). Production still uses the old names (`otlphttp`, `otlp`, `filelog`,
  `k8sattributes`), which keep working as deprecated aliases.

Not included: Prometheus (the collector already scrapes), the YACE and Azure exporters
(they need real cloud accounts), and the OTel Operator. For Java auto-instrumentation, install
cert-manager and the operator as in the root README, then apply `spoke/otel-agent/instrumentation.yml`
with its endpoint changed to `http://otel-collector.observability:4318`.

## Resources

| Pod | CPU req / limit | Memory req / limit | PVC |
|---|---|---|---|
| minio | 50m / 1 | 256Mi / 1Gi | 10Gi |
| loki | 100m / 1 | 256Mi / 1Gi | 2Gi |
| mimir | 100m / 1 | 512Mi / 2Gi | 2Gi |
| tempo | 100m / 1 | 256Mi / 1Gi | 2Gi |
| pyroscope | 100m / 1 | 256Mi / 1Gi | 2Gi |
| grafana | 50m / 500m | 128Mi / 512Mi | 1Gi |
| otel-collector | 100m / 500m | 128Mi / 512Mi | – |
| **Total** | **600m** | **~1.8Gi requested** | **19Gi** |

## Layout

```text
local/k8s/
├── kustomization.yaml     # namespace, image versions, config → ConfigMap, MinIO secret
├── Makefile
├── minio/minio.yaml
├── loki/{loki.yaml,config.yaml}
├── mimir/{mimir.yaml,config.yaml}
├── tempo/{tempo.yaml,config.yaml}
├── pyroscope/{pyroscope.yaml,config.yaml}
├── grafana/{grafana.yaml,datasources.yaml}
├── otel-collector/{collector.yaml,config.yaml,rbac.yaml}
└── test/telemetrygen.yaml # not part of the kustomization; used by `make test`
```

Each `config.yaml` is the tool's own config file. Kustomize turns it into a ConfigMap with a hash
suffix, so editing a config and running `make up` restarts only that pod.

## Notes

- **Buckets**: each backend has a `create-bucket` init container (`mc mb --ignore-existing`), so a
  backend starts only once its bucket exists. It retries until MinIO is up.
- **MinIO image**: MinIO Inc. no longer publishes community images (`minio/minio` and `quay.io/minio/*`
  no longer pull anonymously). The stack uses `pgsty/minio` / `pgsty/mc`, a maintained AGPL fork of the
  last upstream release. To swap it, change the `minio` / `mc` entries under `images:` in `kustomization.yaml`.
- **Profiles**: the `profiles` pipeline is wired to Pyroscope. The eBPF profiler doesn't run on macOS
  Docker Desktop; see `local/docker-profiling` for testing it on a Linux host.
