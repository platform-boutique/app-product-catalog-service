# product-catalog-service

A gRPC service that exposes the product catalog for the platform-demo e-commerce platform. It loads all products from PostgreSQL (`product-catalog-db`) into memory at startup and serves reads from that in-memory copy. It is the most widely used read service in the system — `frontend`, `checkout-service` and `recommendation-service` all call it.

Part of the [platform-demo](https://github.com/platform-boutique) platform — microservices, observability (LGTM stack), GitOps (Argo CD), policy enforcement (Kyverno), infrastructure provisioning (Terraform) and an internal developer portal (Backstage). See the master `README.md` in the platform-demo root for the whole-system view.

## At a glance

| | |
|---|---|
| **Language / runtime** | Go (static binary, `CGO_ENABLED=0`), `pgx/v5`, `pressly/goose/v3` |
| **Image** | `mladenovskistefan/product-catalog-service` |
| **Protocol / port** | gRPC (HTTP/2, plaintext) on `3550` |
| **Metrics** | Prometheus `/metrics` on `9090` (`METRICS_PORT`), scraped by Alloy; the same registry is also pushed over OTLP/gRPC when an endpoint is set |
| **Health** | Standard `grpc.health.v1.Health/Check` on `3550` — static `SERVING`, does **not** reflect DB health |
| **State** | In-memory copy of the `products` and `departments` tables; source of truth is Postgres, schema and seed are owned by this service (migrations at start-up) |
| **Depends on** | `product-catalog-db` (PostgreSQL) — **hard dependency at startup** |
| **Called by** | `frontend`, `checkout-service`, `recommendation-service` |
| **gRPC reflection** | Enabled — `grpcurl` works without `-proto` |

## API

Package `hipstershop`, service `ProductCatalogService` ([`proto/productcatalog.proto`](proto/productcatalog.proto)). All changes since the Online Boutique version are additive (new fields and RPCs; existing field numbers and RPCs unchanged), so callers built from the old proto keep working.

| Method | Request | Response | Behaviour |
|---|---|---|---|
| `ListProducts` | `Empty` | `ListProductsResponse { products }` | All products, ordered by id; `total`/`page`/`page_size` stay 0 |
| `GetProduct` | `{ id }` | `Product` | Exact ID match; gRPC `NOT_FOUND` ("no product with ID …") otherwise |
| `SearchProducts` | `{ query }` | `{ repeated Product results }` | Case-insensitive substring match on **name or description** (unchanged) |
| `ListProductsFiltered` | `ListProductsRequest { department, query, sort, page, page_size }` | `ListProductsResponse { products, total, page, page_size }` | Filter, sort and page (details below) |
| `ListCategories` | `Empty` | `ListCategoriesResponse { repeated Category categories }` | Departments in display order, `Category = { id, name, description, product_count }` |

`Product` = `{ id, name, description, picture, Money price_usd, repeated string categories, brand, double rating, int32 review_count, int32 stock, int32 weight_grams, repeated string tags, repeated string images, thumbnail, department }` (fields 7-15 are new). All prices are USD (`units` + `nanos`). `picture`, `images` and `thumbnail` are relative paths such as `/static/img/products/blue-frock-162-1.webp` that are **served by `frontend`**, not by this service. `picture` is the first of `images` (the thumbnail if there are none). `department` is the `Category.id`. `review_count` is always 0 here (reviews will live in their own service); `weight_grams` is a rough assumption of the dataset (see `data/seed/SOURCES.md`).

`ListProductsFiltered` rules:

- `department`: exact, case-insensitive match on `Product.department`; empty = all.
- `query`: trimmed, case-insensitive substring over name, description, brand and each tag; empty = no filter.
- `sort` (enum `ProductSort`): `PRODUCT_SORT_UNSPECIFIED` (= name), `PRODUCT_SORT_NAME_ASC`, `PRODUCT_SORT_PRICE_ASC`, `PRODUCT_SORT_PRICE_DESC`, `PRODUCT_SORT_RATING_DESC`. Ties are broken by name, then id, so pages are stable. An unknown enum value is `INVALID_ARGUMENT`.
- `page` is 1-based (0 = 1); `page_size` 0 = 24, values above 100 are capped at 100; a negative `page` or `page_size` is `INVALID_ARGUMENT`. A page past the end returns no products but the correct `total`. The response carries the effective `page` and `page_size`.

### Data source, schema and seed

The service owns its schema and data:

1. **Migrations** (`internal/catalog/migrations/*.sql`, embedded in the binary) are applied at start-up with [`pressly/goose`](https://github.com/pressly/goose) v3; applied versions are recorded in `goose_db_version`.
   - `00001_products.sql`: the `products` table exactly as the `product-catalog-db` image creates it (`CREATE TABLE IF NOT EXISTS`, so a no-op on a database initialised by that image).
   - `00002_store_schema.sql`: table `departments (id, name, description, sort_order)`; new `products` columns `brand`, `department` (FK to `departments`, NULL allowed), `source_category`, `tags TEXT[]`, `images TEXT[]`, `thumbnail`, `rating`, `review_count`, `stock`, `weight_grams` (all with defaults and range checks); table `catalog_seed` (checksum of the last applied seed). `tags`/`images` are `TEXT[]` rather than JSONB: they are ordered lists of plain strings and pgx scans them straight into `[]string`.
2. **Seed**: `data/seed/products.json` and `data/seed/categories.json` (embedded via the small `data` package) are validated, then upserted (`INSERT … ON CONFLICT (id) DO UPDATE`) in one transaction. Department order = order in `categories.json`. The 9 old Online Boutique rows (`OLJCESPC7Z`, …) are deleted in the same transaction; other rows that are not in the seed are kept. The SHA-256 of both files is stored in `catalog_seed`; when it is unchanged the seed step writes nothing. `reviews` and `source_id` in the JSON are ignored.
3. **Locking**: migrations run under a Postgres session advisory lock (goose `lock.NewPostgresSessionLocker`, retried every 1 s for up to 5 min) and the seed transaction takes `pg_advisory_xact_lock` on the same key, so replicas that start together apply each migration and the seed exactly once; the others wait and then find nothing to do.

This works on a plain `postgres:17` (empty database) and on the existing `product-catalog-db` image (its init script's 9-row table is evolved in place). Both were run, see "Running locally". A seed or migration error makes start-up fail (non-zero exit), like an unreachable database.

On load the service reads every product (`SELECT … FROM products ORDER BY id`) and the departments. `categories` is still a comma-separated text column (the seed writes the `categories` array joined with `,`); the service lowercases and splits it.

### Caching & reload

- The catalog is loaded once at startup and cached in memory (per pod).
- **SIGUSR1** arms a one-shot reload: the *next* request re-reads Postgres, then the flag clears. **SIGUSR2** disarms it. In Kubernetes: `kubectl exec deploy/product-catalog-service -- kill -USR1 1`.
- If the cache is ever empty, every request re-queries Postgres.
- Database changes are therefore **not** visible until a reload or a pod restart. A reload re-reads products and departments; it does not re-run migrations or the seed (that happens only at start-up).
- `ListProductsFiltered` and `ListCategories` work on the cached copy (no SQL per request); `product_count` is computed from the cached products.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | **Yes** | — | Postgres connection string, e.g. `postgres://catalog:catalog@product-catalog-db:5432/productcatalog` (add `?sslmode=disable` if the server has no TLS and you want to skip negotiation). **Contains the password → treat as a Secret.** If unset the process logs fatal and exits |
| `PORT` | No | `3550` | gRPC listen port |
| `EXTRA_LATENCY` | No | none | Go duration (e.g. `200ms`) added to every RPC of `ProductCatalogService` — for chaos/latency testing. Invalid value → fatal at startup |
| `METRICS_PORT` | No | `9090` | Port of the Prometheus `/metrics` endpoint (scraped by Alloy). A value that is not a port falls back to `9090` with a warning |
| `PPROF_ADDR` | No | unset (no pprof) | `host:port` of a separate pprof listener, e.g. `127.0.0.1:6060`. Off unless set; never expose it. pprof is never served on the metrics port |
| `LOG_LEVEL` | No | `info` | `debug`, `info`, `warn` or `error`; anything else falls back to `info` with a warning |
| `SERVICE_VERSION` | No | build info, else `dev` | `service.version`, the `version` log field and the `build_info` label. Fallbacks in order: ldflags `-X <module>/internal/obs.Version=...` (and `.Commit=`, `.BuildTime=`), the VCS revision Go embeds in the binary (12 characters, `-dirty` if modified), `dev` |
| `DEPLOYMENT_ENVIRONMENT` | No | `local` | `deployment.environment` on every signal and the Pyroscope tag `environment` |
| `HOSTNAME` | No | OS hostname | `service.instance.id` (the pod name in Kubernetes); falls back to `os.Hostname()` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | unset (telemetry off) | OTLP/**gRPC** endpoint for **traces, metrics and logs** (logs: see `OTEL_LOGS_EXPORTER`), e.g. `http://alloy:4317`. Telemetry is on only if this is a valid absolute http(s) URL; empty or malformed means off (one warning, never a crash). The legacy `COLLECTOR_SERVICE_ADDR` and `ENABLE_TRACING` are no longer read |
| `OTEL_LOGS_EXPORTER` | No | unset (`otlp`) | `none` (trimmed, any case): the logs are not pushed over OTLP, they are on stdout only; traces, metrics and profiles are not affected. In the cluster `none`, where a collector reads stdout. Unset or `otlp`: pushed; another value gives a warning and pushes |
| `OTEL_SDK_DISABLED` | No | unset | `true` (trimmed, case-insensitive) forces everything off: OTLP export and profiling, even if an endpoint or `PYROSCOPE_ADDR` is set |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | No | `grpc` | Documented knob; only gRPC is implemented, the value is not read |
| `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` | No | SDK default (`parentbased_always_on`) | Standard OpenTelemetry sampler variables, read by the SDK (tested for `always_on` and `always_off`) |
| `OTEL_RESOURCE_ATTRIBUTES` | No | unset | Extra resource attributes (`k=v,...`); applied after the defaults, so they can override them |
| `OTEL_SERVICE_NAME` | No | `product-catalog-service` | `service.name`; keep the default, dashboards depend on it |
| `OTEL_METRIC_EXPORT_INTERVAL` | No | `15000` | Milliseconds between metric pushes (also accepts durations such as `15s`) |
| `PYROSCOPE_ADDR` | No | unset (profiling off) | Pyroscope URL (SDK push protocol, not OTLP). The only switch: no default address, `ENABLE_PROFILING=1` alone starts nothing |
| `ENABLE_PROFILING` | No | unset | `0` forces profiling off even with `PYROSCOPE_ADDR`; any other value changes nothing |

Notes:

- **The database user needs DDL rights** on its database (CREATE TABLE / ALTER TABLE), because the service applies its own migrations at start-up. There is no switch to turn migrations off.
- **Startup requires a reachable database.** `InitDB` opens a pgx pool and pings it; on failure the process exits non-zero (no retry). In Kubernetes this shows up as `CrashLoopBackOff` until Postgres is ready (with exponential back-off up to 5 min). Use an init container that waits for Postgres, or accept the restarts.
- The Pyroscope application name is hard-coded to `product-catalog-service`.
- pgx pool uses library defaults (no tuning knobs exposed).
- **Database calls have a deadline.** Every catalog query runs on the context of the RPC that triggered it (the start-up context at start) and is bounded at 10 s (`queryTimeout`); a connect without a timeout in the DSN gets 5 s. A reload that fails, times out or is cancelled with its request keeps the old cache, re-arms the `SIGUSR1` flag, and the caller gets a generic `INTERNAL` (`failed to load catalog`), `DEADLINE_EXCEEDED` or `CANCELED`; the database error (host, user, database) goes to the log only. A panic in a handler becomes a generic `INTERNAL` (recovery interceptor), not a crash.
- Traces, metrics and logs share one OTLP/gRPC endpoint (Alloy); profiles go to Pyroscope (via Alloy). `service.instance.id` is the pod hostname, so replicas stay distinct in Mimir.
- `/metrics` is served on `METRICS_PORT` (default `9090`); the same registry is bridged into OTLP, so a scrape and a push carry the same names. pprof only on `PPROF_ADDR`, never on the metrics port (before, `ENABLE_PROFILING`/`PYROSCOPE_ADDR` exposed `/debug/pprof/*` there).
- Logs: the `logrus` loggers write the shared JSON shape to stdout (level from `LOG_LEVEL`) and mirror every record over OTLP unless `OTEL_LOGS_EXPORTER=none`; see Observability for the fields.

## Container image

Multi-stage [`Dockerfile`](Dockerfile):

| Stage | Base | What happens |
|---|---|---|
| builder | `golang:1.26-alpine` (pinned by tag and digest) | `go mod download`, then `CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -ldflags="-s -w -X …/internal/obs.Version=… -X …/internal/obs.Commit=… -X …/internal/obs.BuildTime=…" ./cmd/server` (BuildKit sets the target) |
| runtime | `alpine:3.24` (pinned by tag and digest) | `apk upgrade --no-cache` (the pinned image has HIGH findings; remove once Alpine publishes a fixed image), then the single binary at `/app/product-catalog-service` (Alpine rather than `scratch` so pprof/Pyroscope have a normal userland) |

- **Entrypoint:** `/app/product-catalog-service`. `GOTRACEBACK=single`.
- **User:** numeric `USER 10001:10001` (no `/etc/passwd` entry needed; the process writes nothing to disk, so a read-only root filesystem works).
- **Build identity:** build args `SERVICE_VERSION` (default `dev`), `SERVICE_COMMIT` (default `unknown`) and `BUILD_TIME` (default empty) are linked into `internal/obs`; the first two also set the OCI labels `version`/`revision` (plus `source`, `licenses=Apache-2.0`) and the ENV of the same names. Checked on 2026-11-22 with `--build-arg SERVICE_VERSION=final-test --build-arg SERVICE_COMMIT=<sha> --build-arg BUILD_TIME=...`: the `starting` log line carries `version`, `commit` and `build_time`, `build_info{version="final-test",commit="<sha>"}` is on `:9090/metrics`.
- **Architecture:** `linux/amd64` only (owner decision 2026-11-14); the Dockerfile itself takes the target from BuildKit, an arm64 build is **not run**.
- **EXPOSE:** `3550`, `9090`. **`HEALTHCHECK`:** exec form `["/app/product-catalog-service", "healthcheck"]` (no shell, no `nc`/`wget`): the subcommand calls `grpc.health.v1.Health/Check` on `127.0.0.1:${PORT:-3550}` with a 3 s deadline and exits 0 only for `SERVING`. Run locally: `product-catalog-service healthcheck` (prints the status, exit code 0 or 1).
- **Image size:** 55.1 MB in `docker images`, 15.4 MB compressed content (built 2026-12-22 with `apk upgrade`; 44.1 MB before it, `--platform linux/amd64`; the seed dataset is embedded). `.dockerignore` keeps `.git`, docs, tests, tools and CI files out of the build context.

## Kubernetes deployment notes

**Workload:** stateless `Deployment` (state is in Postgres). Multiple replicas are safe; each keeps its own cache, so a reload signal must be sent to every pod. Caller connections are long-lived HTTP/2 — see "gRPC load balancing" in the master README.

**Ports to declare**

| Name | Port | Protocol | Expose via Service? |
|---|---|---|---|
| `grpc` | `3550` | TCP (HTTP/2) | Yes — callers dial `product-catalog-service:3550` |
| `metrics` | `9090` | TCP (HTTP/1.1) | Prometheus `/metrics` (scraped by Alloy locally; also pushed over OTLP). pprof is not served here |

**Service DNS name expected by callers:** `product-catalog-service` (`frontend`, `checkout-service` and `recommendation-service` all use `product-catalog-service:3550`).

**Init container (recommended)** — avoids a crash loop while Postgres comes up:

```yaml
initContainers:
  - name: wait-for-db
    image: mladenovskistefan/product-catalog-db:latest   # any image with pg_isready, e.g. postgres:17
    command: ["sh", "-c", "until pg_isready -h product-catalog-db -p 5432 -U catalog -d productcatalog; do echo waiting; sleep 2; done"]
```

**Probes** — the health endpoint is static, so these only prove the process is up (the process only starts serving once the DB load succeeded, so "up" implies "has data"):

```yaml
readinessProbe:
  grpc: { port: 3550 }
  periodSeconds: 5
livenessProbe:
  grpc: { port: 3550 }
  periodSeconds: 10
  failureThreshold: 3
```

**Security context**

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001        # same as the image USER
  runAsGroup: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities: { drop: ["ALL"] }
```

**Resources** — requests sized from measured idle usage in the test stack (see the chart's `values.yaml` for limits):

```yaml
resources:
  requests: { cpu: 50m, memory: 48Mi }
  limits:   { cpu: "500m", memory: 128Mi }
```

**Config / secrets**

- Put the **entire `DATABASE_URL`** in a `Secret` and inject with `secretKeyRef` (it embeds the Postgres password). Either template it from the same credentials secret the DB uses (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`) or store it directly.
- Everything else is plain env.

**Telemetry:** pushed, not scraped — OTLP/gRPC to Alloy (`global.monitoring.otlpEndpoint`), profiles to Alloy `:4040`. Metrics carry `job="product-catalog-service"` and `instance=<pod>`; no scrape annotations or `ServiceMonitor` are needed.

**Helm chart:** [`platform-demo-helm/product-catalog-service`](https://github.com/platform-boutique/platform-demo-helm/tree/main/product-catalog-service) (built on the shared `platform-common` library chart). It ships with HA defaults — 2 replicas,
HPA, PodDisruptionBudget, topology spread, NetworkPolicy, restricted pod security context, probes and the full env contract (see Configuration) —
and was verified in the earlier local phase on a 3-node kind cluster (since deleted) under the `restricted` Pod Security Standard; it has not been verified on EKS yet.

**Deployment and admission policies:** Argo CD deploys the chart from `platform-demo-helm` (`envs/<env>/values/product-catalog-service.yaml` pins the image digest; promotion is a pull request). In the cluster Kyverno enforces, for this service: pods named `app.kubernetes.io/name: product-catalog-service` that run under the ServiceAccount of the same name (Cilium derives the network identity from that label), an image from this repository pinned by digest and signed by our release pipeline, a read-only root filesystem, resource requests and a memory limit, readiness and liveness probes and no API token. The Helm CI evaluates the rendered chart against these policies before merge; see [`platform-demo-helm/policies`](https://github.com/platform-boutique/platform-demo-helm/tree/main/policies).

## Observability

| Signal | Implementation | Destination |
|---|---|---|
| **Traces** | OpenTelemetry (`otelgrpc` handlers; `otelpgx` for the database: every query and connect is a CLIENT span named by the SQL operation, e.g. `SELECT`, a child of the RPC span; the statement text carries placeholders only, never parameter values), OTLP/gRPC exporter (batch processor, queue bounded at 2048), W3C TraceContext + Baggage propagated to every downstream call. Sampler from `OTEL_TRACES_SAMPLER` (SDK default `parentbased_always_on`) | Alloy `:4317` -> Tempo |
| **Metrics** | The Prometheus default registry: `grpc_server_handled_total`, `grpc_server_handling_seconds_*`, `grpc_server_started_total`, `grpc_server_msg_*`, Go runtime/process. Served as Prometheus text on `:9090/metrics` (`METRICS_PORT`) and, because the same registry is bridged into OpenTelemetry, also pushed over OTLP every 15 s (metric names identical). Plus `build_info{service,version,commit} 1` and the database pool: `db_pool_connections{state=acquired|idle|constructing}`, `db_pool_connections_max`, `db_pool_acquires_total`, `db_pool_empty_acquires_total` (pool pressure), `db_pool_canceled_acquires_total`, `db_pool_acquire_seconds_total`, `db_pool_new_connections_total`, `db_pool_destroyed_connections_total{reason}` | Alloy scrapes `:9090` -> Mimir |
| **Logs** | `logrus`, one JSON object per line on stdout, plus an OTLP/gRPC hook (`otellogrus`) unless `OTEL_LOGS_EXPORTER=none`; library output (OpenTelemetry SDK errors, Go's standard `log`) goes through the same logger. The process logger and the `internal/catalog` logger (migrations, seed, loader) are both configured by `obs.Start`, so start-up lines have the same fields as everyone else's (before, the catalog package wrote logrus' default keys `time`/`level`/`msg`). Every unary RPC writes one line after the handler returns (`cmd/server/rpclog.go`, an interceptor after `obs.UnaryServerInterceptor`): message `rpc`, fields `method` (full RPC method), `code` (gRPC status code string) and `duration_ms`, logged with `log.WithContext(ctx)` so the line carries `trace_id`/`span_id` of the server span and the `request_id` (the `x-request-id` of a caller is put into the context by the gRPC interceptor). Level `info` for OK and client codes (NotFound, InvalidArgument, ...), `error` with the error text for Internal, Unavailable, Unknown and DataLoss. The gRPC health and reflection methods are not logged, request and response messages never are. Nothing personal is logged (the catalog holds products only; the database URL is never logged) | stdout -> Alloy -> Loki; OTLP -> Alloy -> Loki |
| **Profiles** | Pyroscope Go SDK (CPU, alloc/in-use objects and space, goroutines, mutex, block), only with `PYROSCOPE_ADDR`; tags `service_name`, `version`, `environment` | Pyroscope |

**Telemetry contract** (the code is `internal/obs`, the same package in every Go service): telemetry is on only if `OTEL_EXPORTER_OTLP_ENDPOINT` is a valid absolute http(s) URL; `OTEL_SDK_DISABLED=true` forces everything off (profiling too); `OTEL_LOGS_EXPORTER=none` stops only the log push; profiling only with `PYROSCOPE_ADDR`. Start never waits for the collector (the exporters connect in the background) and on SIGTERM the flush is cut off after 4 s, so a blackholed collector cannot hold the process (unit-tested with a listener that never answers: start and shutdown both return within the bound).

**Resource attributes** on every signal: `service.name` (`OTEL_SERVICE_NAME`, default `product-catalog-service`), `service.version` (`SERVICE_VERSION`, else build info, else `dev`), `service.namespace=everly`, `deployment.environment` (`DEPLOYMENT_ENVIRONMENT`, default `local`), `service.instance.id` (hostname). `OTEL_RESOURCE_ATTRIBUTES` is applied last.

**Log shape** (one shape for all services): `timestamp` (RFC 3339, UTC, milliseconds), `severity` (`debug`, `info`, `warning`, `error`), `message`, `service`, `version`, `trace_id` and `span_id` (hex, only while a valid span is active, never empty or all zeros), `request_id` (when the caller sent one), `error` (string, on errors), plus the call's own fields (for example `order_id`). Level from `LOG_LEVEL`. `trace_id`/`span_id` come from the context of the log call: handlers and clients log with `log.WithContext(ctx)`, the formatter reads the span from it. Calls without a context (startup, background work) have no ids. No card data, tokens or e-mail addresses are logged.

**Startup and version**: the first line is `message: "starting"` with `version`, `commit` and `environment`; `version`/`commit` come from `SERVICE_VERSION`, ldflags `-X <module>/internal/obs.Version=` / `.Commit=`, or the VCS data Go embeds (the Dockerfile links the build args `SERVICE_VERSION`, `SERVICE_COMMIT` and `BUILD_TIME` into `internal/obs` with `-ldflags -X`, and sets `SERVICE_VERSION`/`SERVICE_COMMIT` as ENV; a binary built without them falls back to the VCS data or `dev`/`unknown`). `build_time` is added to the `starting` line when `BUILD_TIME` was passed; the `build_info` metric carries `service`, `version` and `commit`. An uncaught panic in `main` or in the service's own goroutines is one JSON line (`message: "panic"`, `error`, `stack`) and exit code 2, without the runtime's dump; a handler panic is answered `INTERNAL` and logged as `recovered from handler panic` with `panic` and `stack`; a startup error is one JSON error line, exit 1. While the collector is away the SDK's export errors are `message: "opentelemetry error"` warnings, one per kind and minute (`suppressed` counts the others).

**Shutdown**: SIGTERM/SIGINT marks every health service `NOT_SERVING`, drains in-flight RPCs for at most 5 s (was 10 s), then flushes telemetry (cut off after 4 s), so the process exits 0 inside 10 s even with an unreachable collector (integration-tested with a listener that never answers: 4.0 s). **pprof** is off. `PPROF_ADDR=127.0.0.1:6060` starts a separate listener; it is never on the metrics port.

Every series carries `job="product-catalog-service"` (from `service.name`) and `instance=<pod name>` (`service.instance.id`), which is what the Grafana dashboards select on. Logs land in Loki with `service_name="product-catalog-service"` and trace/span ids, so a log line links to its trace.

**Verification status** (observability step 3): unit-tested (`go test ./cmd/... ./internal/...`) and, against a throwaway Postgres, `go test -tags integration ./tests/integration/` (goose migrations, seed, SIGTERM exit 0, `OTEL_SDK_DISABLED`, blackholed collector). The per-RPC log interceptor is covered by unit tests (`cmd/server/rpclog_test.go`: trace ids inside a span, levels by code, health/reflection not logged). Since then (2026-11-22): the e2e suite (`tests/e2e`) and the compose stack smoke (3 x 87 PASS) ran against the final image. Not run: a live collector or Pyroscope.

## Running locally

Requirements: Go (the toolchain named in `go.mod`; with an older local Go set `GOTOOLCHAIN=auto`), Docker, [`grpcurl`](https://github.com/fullstorydev/grpcurl).

```bash
# 1. database: a plain postgres is enough (the service creates the schema and loads the seed)
docker run -d --name catalog-postgres -p 5432:5432 \
  -e POSTGRES_DB=productcatalog -e POSTGRES_USER=catalog -e POSTGRES_PASSWORD=catalog \
  postgres:17
#    ... or the existing image (its 9 old rows are migrated away on first start):
#    mladenovskistefan/product-catalog-db:latest

# 2. service
export DATABASE_URL="postgres://catalog:catalog@localhost:5432/productcatalog?sslmode=disable"
go run ./cmd/server

# or via Docker
docker build -t product-catalog-service .
docker run --rm --network host -e DATABASE_URL="$DATABASE_URL" product-catalog-service
```

Start-up log on an empty database (first start, then a restart):

```
applied migration 00001_products.sql ...
applied migration 00002_store_schema.sql ...
database schema at version 2 (2 migration(s) applied now)
seed applied: 7 departments, 117 products (sha256 a86ccdc1f9f9)
loaded 117 products from postgres
---
database schema at version 2 (0 migration(s) applied now)
seed unchanged (sha256 a86ccdc1f9f9), nothing written
loaded 117 products from postgres
```

This was run with the binary (`go build ./cmd/server`) against `postgres:17` and against the `product-catalog-db` image (`platform-demo/product-catalog-db:local`), twice each, and with three replicas started at the same moment on an empty database (one applied, two found nothing to do). The Docker image was built and run against a throwaway `postgres:17` on 2026-11-22 (see Develop).

### Tests

```bash
go test ./...          # unit tests: filters, sort, paging, bad arguments, categories, seed parsing; embedded seed validates
go vet ./...

# migrations + seed against a real Postgres (each test creates and drops its own database)
docker run -d --rm --name pcs-test-pg --memory 256m -p 127.0.0.1:55871:5432 -e POSTGRES_PASSWORD=postgres postgres:17
U='postgres://postgres:postgres@127.0.0.1:55871/postgres?sslmode=disable'
# DATABASE_URL also enables the two tests that use the service's own pool (without it they skip)
PG_ADMIN_URL=$U DATABASE_URL=$U go test -tags integration ./tests/integration/
docker rm -f pcs-test-pg

# against a running service (default localhost:3550)
GRPC_HOST=localhost:3550 go test -tags e2e ./tests/e2e/
```

The integration tests cover: a fresh database, a database initialised by the `product-catalog-db` dump (`tests/integration/testdata/legacy_dump.sql`, a copy), a second run that changes nothing (row versions compared), a changed seed that is re-applied, and four concurrent starts. Unit tests before the real dataset use the 3-product fixture in `internal/catalog/testdata/seed`.

### Manual gRPC testing (reflection is on)

```bash
grpcurl -plaintext localhost:3550 hipstershop.ProductCatalogService/ListProducts
grpcurl -plaintext -d '{"id": "blue-frock-162"}' localhost:3550 hipstershop.ProductCatalogService/GetProduct
grpcurl -plaintext -d '{"query": "kitchen"}'  localhost:3550 hipstershop.ProductCatalogService/SearchProducts
grpcurl -plaintext localhost:3550 hipstershop.ProductCatalogService/ListCategories
grpcurl -plaintext -d '{"department": "kitchen", "sort": "PRODUCT_SORT_PRICE_DESC", "page": 2, "page_size": 5}' \
  localhost:3550 hipstershop.ProductCatalogService/ListProductsFiltered
grpcurl -plaintext -d '{"query": "lipstick", "sort": "PRODUCT_SORT_RATING_DESC"}' \
  localhost:3550 hipstershop.ProductCatalogService/ListProductsFiltered
grpcurl -plaintext localhost:3550 grpc.health.v1.Health/Check
curl -s localhost:9090/metrics | grep grpc_server
```

Product ids are slugs from the seed (`<name>-<source id>`, e.g. `blue-frock-162`); department ids: `women`, `men`, `accessories`, `beauty`, `home`, `kitchen`, `sports`. The old ids (`OLJCESPC7Z`, …) no longer exist after the first start.

## Dataset

The new store catalog (117 products in 7 departments) is committed as data, embedded in the binary and loaded into Postgres at start-up (see "Data source, schema and seed").

| File | What it is |
|---|---|
| `data/seed/products.json` | Products: `id`, `name`, `description`, `brand`, `category` (department id), `source_category`, `categories` (lower-case values for the comma-separated column), `tags`, `price_usd` (`units`/`nanos`), `rating` and `review_count` (derived from the review-service seed, see below), `stock`, `weight_grams`, `images`, `thumbnail`, `reviews` (DummyJSON source data, ignored by the service), `source_id` |
| `data/seed/categories.json` | Departments (`id`, `name`, `description`, `source_categories`) |
| `data/seed/SOURCES.md` | Source, retrieval date, licence as found, what was changed, assumptions |
| `tools/fetch_dataset.py` | One-off builder: downloads DummyJSON + images, converts, writes the files above (Python 3 + Pillow) |
| `tools/validate_dataset.py` | Checks the files and the referenced images (Python 3 standard library only); exit code 1 on any error. `--reviews <file>` also checks rating/review_count against the review-service seed |
| `tools/sync_reviews.py` | Writes `rating` (1 decimal, like review-service) and `review_count` into products.json from `apps/review-service/data/reviews.json`; deterministic, idempotent, `--check` for CI |
| `data/seed/ATTRIBUTION.md` | Short attribution / licence-status note (UNVERIFIED) |
| `NOTICE` | The DummyJSON MIT notice for the derived data, and the unverified licence status of the data and images |

The images live in the **frontend** repo under `static/img/products/<id>-1.webp`, `<id>-2.webp` and `<id>-thumb.webp`; the paths in the JSON (`/static/img/products/...`) are served by `frontend`. Nothing calls an external API at run time.

Regenerate (only when the dataset should change; it downloads from dummyjson.com):

```bash
python3 -m venv /tmp/dataset-venv && /tmp/dataset-venv/bin/pip install pillow==13.0.0
/tmp/dataset-venv/bin/python tools/fetch_dataset.py \
  --images-dir ../frontend/static/img/products --cache-dir /tmp/dataset-cache
```

Validate (paths assume the frontend repo is checked out next to this one):

```bash
python3 tools/validate_dataset.py --images-dir ../frontend/static/img/products \
  --reviews ../review-service/data/reviews.json
```

Ratings: `rating` / `review_count` follow the review-service seed (the shop UI shows its averages). After the review seed changes run `python3 tools/sync_reviews.py --reviews ../review-service/data/reviews.json` and commit products.json. `go test ./data/` fails on drift when the review file is found (`REVIEWS_JSON` or `../../review-service/data/reviews.json`) and skips, loudly, when it is not. A re-seed updates existing rows by id (checksum row changes), including `rating` and `review_count`.

## Develop

Requirements: Go 1.26 (`GOTOOLCHAIN=auto` fetches the `go.mod` version; the host has Go 1.22), Docker for the image, Python 3.12 for the docs check. The commands below are the ones the shared pipeline (`platform-demo-workflows`) runs, so a failure can be reproduced without pushing.

| Step | Command | Result on 2026-11-22 (secret scan and workflow lint: 2026-11-21) |
|---|---|---|
| Format | `gofmt -l .` | run, no files listed |
| Vet and unit tests | `go vet ./... && go test -race -count=1 -cover ./...` | run, passed; coverage cmd/server 34.6%, data 75.0%, internal/catalog 58.6%, internal/healthcheck 87.5%, internal/obs 89.2%; `go vet -tags integration ./...` also clean; the flaky-test fix was run `-race -count=50`: pass |
| Lint | `golangci-lint run ./...` (CI pins golangci-lint v2.14.0; run as `docker run --rm -v "$PWD":/app -w /app golangci/golangci-lint:v2.14.0 golangci-lint run [--build-tags integration] ./...`) | run with v2.14.0, with and without the integration tag: 0 issues (after two unchecked `Close` errors in `tests/integration` were fixed) |
| Vulnerabilities and security | `govulncheck ./...`, `gosec -exclude-generated ./...` | run: govulncheck `No vulnerabilities found`; gosec 0 issues (20 files, 2192 lines) |
| Integration tests (Postgres) | `PG_ADMIN_URL=postgres://postgres:postgres@127.0.0.1:55872/postgres?sslmode=disable DATABASE_URL=postgres://postgres:postgres@127.0.0.1:55872/postgres?sslmode=disable go test -tags integration -race -count=1 ./tests/integration/` against a throwaway `postgres:17` (`docker run -d --rm --name <unique name> --memory 256m -p 127.0.0.1:55872:5432 -e POSTGRES_PASSWORD=postgres postgres:17`, remove it afterwards); see Tests. Without `DATABASE_URL` two tests skip | run on 2026-11-22 with `-race`: all 12 tests pass (also `-count=3`), nothing skipped; the container was removed afterwards |
| End-to-end tests | `GRPC_HOST=localhost:3550 go test -tags e2e ./tests/e2e/` against a running service | run on 2026-11-22 against the final image (started on a throwaway Postgres): passed |
| Dataset check | `python3 tools/validate_dataset.py --images-dir ../frontend/static/img/products --reviews ../review-service/data/reviews.json` (needs the frontend and review-service repos next to this one) | run on 2026-11-22 (frontend checkout on branch `feat/browse`, review-service on `main`): `OK: dataset is valid` (304 image files) |
| Proto | the `protoc` command is in `docs/development.md` (Regenerating the Go stubs); protoc 3.21.12, protoc-gen-go 1.36.11, protoc-gen-go-grpc 1.6.1 | not run (no proto change; the CI Proto job runs `buf lint` and `buf breaking`). Changes are additive only, server first |
| Image | `docker build --platform linux/amd64 --build-arg SERVICE_VERSION=final-test --build-arg SERVICE_COMMIT=<sha> -t platform-demo/product-catalog-service:local .` | run: 44.1 MB; user 10001:10001; container healthy (exec-form HEALTHCHECK) against Postgres, 117 products loaded, `docker stop` exits 0 in under 1 s; `starting` log has `version`, `commit`, `build_time`, `build_info` has version and commit, `db_pool_*` metrics present |
| Image scan | `trivy image --severity CRITICAL,HIGH --exit-code 1 platform-demo/product-catalog-service:local` | run (aquasec/trivy 0.76.1): exit 0, 0 findings (alpine 3.24.4 and the Go binary) |
| Whole shop | `local/up.sh` then `local/smoke.sh` (compose stack with the final image of this service) | run on 2026-11-22 with the final image: `SMOKE PASSED` three times in a row, 87 PASS each; 0 error-level log lines in this service |
| Secret scan | `pre-commit run --all-files` (`.pre-commit-config.yaml`, gitleaks) or `gitleaks git --redact` | run with the gitleaks binary of the pre-commit cache (`gitleaks git --redact --no-banner`, full history): no leaks found on 2026-11-21 and again on 2026-11-22 (95 commits, before the final docs commit) |
| Workflow lint | `actionlint` | run (actionlint 1.7.12), no findings |
| Docs | `mkdocs build --strict` (mkdocs 1.6.1 + mkdocs-techdocs-core 1.7.1, Python 3.12 venv) and the link check `python3 -I tools/check-md-links.py .` from `platform-demo-workflows` (relative links in `README.md` and `docs/`) | run, both passed |

Re-run on 2026-12-22 (branch `final/product-catalog-service`: log push switch, library logs as JSON, `apk upgrade`; `GOTOOLCHAIN=auto`, Go 1.26.11):

| Command | Result |
|---|---|
| `go vet ./...` (also `-tags integration`), `go test -race -count=1 -cover ./...` | passed; coverage cmd/server 35.7%, data 75.0%, internal/catalog 58.6%, internal/healthcheck 87.5%, internal/obs 88.0%; 70 tests and 97 sub-tests, 0 failed; `internal/obs` also run 20 times with `-race`: passed |
| `golangci-lint run ./...` and `--build-tags integration` (v2.14.0) | 0 issues |
| `gofmt -l .`, `go mod tidy -diff` | no findings |
| `gosec -exclude-generated ./...` | 0 issues |
| `govulncheck ./...` (run with Go 1.26.11) | **5 vulnerabilities in the Go standard library** (`net/http`, `mime/multipart`; fixed in Go 1.26.12) and in `golang.org/x/net` v0.62.0 (fixed in v0.64.0), published after the 2026-11-22 run; the same on `main`, not changed here (no dependency upgrade in this change) |
| `docker build --platform linux/amd64`, Trivy 0.76.1 (HIGH, CRITICAL, local database, no update) | `main`: 7 HIGH in Alpine packages (busybox, openssl); this branch: 0 findings |
| `go test -race -count=1 -tags integration ./tests/integration/` (throwaway `postgres:17-alpine`) | `ok`, 23.5 s |
| `mkdocs build --strict`, the link check `tools/check-md-links.py` | both passed |
| `gitleaks git --redact` (full history) | no leaks found |
| Image with a scratch Alloy and Loki (OTLP to Alloy, Alloy to Loki), same image twice, traffic through grpcurl, then a LogQL count of the service's records | `OTEL_LOGS_EXPORTER=none`: 0 records in Loki; unset: 16 records for 17 console lines; traces and metrics of both reached Alloy; with `none` every console line is JSON |

## Project structure

```
├── cmd/server/main.go            # entrypoint: tracing, profiling, signals (SIGUSR1/2), gRPC server, metrics server
├── internal/healthcheck/healthcheck.go     # `healthcheck` subcommand (container HEALTHCHECK): grpc.health.v1 Check on the own port
├── cmd/server/rpclog.go          # per-RPC log line interceptor (method, code, duration_ms; health/reflection skipped)
├── data/
│   ├── embed.go                  # embeds seed/*.json (go:embed cannot reach outside a package dir)
│   └── seed/                     # products.json, categories.json, SOURCES.md
├── internal/catalog/
│   ├── loader.go                 # pgx pool (InitDB), LoadCatalog, LoadDepartments
│   ├── migrate.go                # goose provider + advisory lock
│   ├── migrations/               # 00001_products.sql, 00002_store_schema.sql (embedded)
│   ├── seed.go                   # read/validate/upsert the seed, delete the legacy rows
│   ├── filter.go                 # ListProductsFiltered: filter, sort, page
│   └── service.go                # gRPC handlers, in-memory cache, reload logic
├── proto/                        # productcatalog.proto + generated Go
├── tests/integration/            # migrations/seed against Postgres (build tag integration)
├── tests/e2e/                    # against a running service (build tag e2e)
├── tools/                        # dataset builder and validator (Python)
├── Dockerfile
├── go.mod / go.sum
└── docs/                         # TechDocs pages
```

Regenerating the Go stubs after a proto change (protoc 3.21.12, protoc-gen-go v1.36.11, protoc-gen-go-grpc 1.6.1, the versions in the generated headers):

```bash
protoc --go_out=. --go_opt=paths=source_relative \
       --go-grpc_out=. --go-grpc_opt=paths=source_relative proto/productcatalog.proto
```

## Shutdown

`SIGTERM` or `SIGINT`: all health services go `NOT_SERVING`, the gRPC server stops accepting RPCs and waits up to 5 s for in-flight ones (`GracefulStop`), then closes what is left; telemetry is flushed (cut off after 4 s) and the process **exits 0**. A signal during start-up (before the database is ready) also exits 0. Run: `TestServer_SIGTERMExitsZero` and `TestServer_BlackholedCollectorDoesNotBlockExit` (real binary, throwaway Postgres) and the `serve` unit tests.

## Known limitations

- Exits if Postgres is unreachable at startup (no retry/back-off in-process).
- Health is static; it doesn't reflect DB availability.
- Cache is per-pod and only refreshed by `SIGUSR1`/restart; the seed and migrations run only at start-up.
- Products removed from `products.json` stay in the table (only the 9 legacy ids are deleted); delete them by hand or with a new migration.
- A changed seed overwrites every seeded column, including `stock` (fine while no other component writes stock).
- `SearchProducts` still matches only name and description; brand/tag search is in `ListProductsFiltered`.
- Migrations need DDL rights for the service's database user; there is no "migrations off" switch.
- No down-migration is run by the service (the `-- +goose Down` sections exist but were not tested).
- The `HEALTHCHECK` reports `SERVING` of the gRPC health service, which is static for the service itself (it does not reflect downstream or database health).
