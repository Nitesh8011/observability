# Local stack on minikube

The whole production stack on one laptop cluster: one collector, one pod per backend, and one MinIO
holding every backend's data.

```text
 browser (Faro SDK) ──Faro───┐  :12347
 apps / telemetrygen ──OTLP──┤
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

Namespace: `observability`. 8 pods in total (7 for the stack + the RUM demo app).

## Run it

```bash
cd local/k8s
make cluster   # minikube: 4 CPU, 8 GB, profile "observability"
make up        # kubectl apply -k . and wait for rollouts
make test      # push sample traces/logs/metrics through the collector
make test-rum  # push a sample Faro (frontend) payload, no browser needed
make ui        # Grafana :3000, demo app :8080, MinIO :9001, OTLP :4317/:4318, Faro :12347
```

Without make: `kubectl apply -k local/k8s`.

In Grafana, open **Explore** and filter on `service_name = telemetrygen` (Loki),
`{resource.service.name="telemetrygen"}` (Tempo) or the `telemetrygen` metrics (Mimir).
Pod logs from every namespace show up in Loki as well.

Other targets: `make status`, `make logs` (collector), `make render`, `make stop` (pause minikube
and keep data), `make clean` (delete the stack **and its data**).

## Frontend monitoring (RUM) with Faro

The collector runs the `faro` receiver on port 12347. The browser telemetry has its own
`logs/faro` and `traces/faro` pipelines, so stack traces aren't cut by the 500-character log filter.

**Try it in a browser**

1. `make ui`, then open http://localhost:8080 (the demo app).
2. Click the buttons: errors, traced `fetch` calls, logs, events, custom measurements, user/view/session changes.
3. Switch to another tab and back. Faro sends CLS and INP when the page is hidden, LCP after the first interaction.
4. In Grafana, open **Dashboards → Local stack → Frontend (Faro)**.

| Signal | Where | Query |
|---|---|---|
| Errors, logs, events, Web Vitals | Loki | `{service_name="faro-demo"} \| kind="exception"` (or `log`, `event`, `measurement`) |
| Browser spans | Tempo | `{resource.service.name="faro-demo"}` |
| Same trace on the server | Tempo | `{resource.service.name="faro-demo-api"}` (nginx with OpenTelemetry) |

The "GET /api/hello" button produces one trace: the browser `fetch` span plus the nginx server span.
Faro adds the `traceparent` header, and nginx joins the trace. The nginx access log line has `trace_id=`,
and any Faro line has `traceID=`; both link to Tempo from Loki.

**Without a browser:** `make test-rum` posts one Faro payload (log, exception, 5 Web Vitals, events)
from inside the cluster and expects `HTTP 202`.

**Your own app:** add the SDK, point it at `http://localhost:12347/collect`, and serve the app from
`http://localhost:*` (CORS allows only localhost):

```js
import { initializeFaro, getWebInstrumentations } from '@grafana/faro-web-sdk';
import { TracingInstrumentation } from '@grafana/faro-web-tracing';

initializeFaro({
  url: 'http://localhost:12347/collect',
  app: { name: 'my-app', version: '1.0.0', environment: 'local' },
  instrumentations: [...getWebInstrumentations(), new TracingInstrumentation()],
});
```

Then set the dashboard's **App** box to `my-app`. To trace calls to a backend on another origin, add
`instrumentationOptions: { propagateTraceHeaderCorsUrls: [/api\.example\.com/] }` to `TracingInstrumentation`.

Note: in this Loki version, `| logfmt a, b` in a metric query only extracts the first field. The
dashboard uses plain `| logfmt` for multi-field queries.

## Sending your own telemetry

| From | Endpoint |
|---|---|
| Pod in the cluster | `otel-collector.observability.svc.cluster.local:4317` (gRPC) / `:4318` (HTTP) |
| App on your laptop | `localhost:4317` / `localhost:4318` while `make ui` is running |
| Browser (Faro SDK) | `http://localhost:12347/collect` while `make ui` is running |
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
| frontend-demo (nginx) | 10m / 200m | 16Mi / 64Mi | – |
| **Total** | **610m** | **~1.8Gi requested** | **19Gi** |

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
├── frontend-demo/{frontend-demo.yaml,nginx.conf,index.html}   # RUM demo app
├── grafana/dashboards/{provider.yaml,faro-frontend.json}      # Frontend (Faro) dashboard
└── test/                  # not part of the kustomization
    ├── telemetrygen.yaml  # make test
    └── faro-smoke.yaml    # make test-rum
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
