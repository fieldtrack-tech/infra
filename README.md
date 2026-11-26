# FieldTrack Infra

Infrastructure layer for FieldTrack — manages the reverse proxy, cache, and observability stack on the production VPS. Fully independent of the API repository.

Source audit: 2026-11-24. Infrastructure ownership is separate, but API and
infra deployment tools both write the same nginx live config; runtime behavior
is not fully independent. No VPS operations were performed during this audit.

---

## Overview

This repository owns everything the API needs to run, but does not own itself:

| Component | Purpose | Required |
|-----------|---------|:--------:|
| **nginx** | Reverse proxy, TLS termination, blue-green routing | ✅ |
| **Redis** | Queue backend + session cache for the API | ✅ |
| **Prometheus** | Metrics scraping from API + host | ❌ |
| **Grafana** | Dashboards and visualization | ❌ |
| **Alertmanager** | Slack alert routing | ❌ |
| **Loki** | Log aggregation | ❌ |
| **Promtail** | Log shipping agent | ❌ |
| **node-exporter** | Host-level metrics | ❌ |

Monitoring is operationally optional and its sync script does not manage API
containers. The services share the host/network, so resource pressure and an
infra workflow that also recreates nginx can still affect traffic.

---

## Architecture

### Canonical Path

The infra repository MUST be cloned to `/opt/infra` on production VPS. This is the canonical path that:
- All scripts expect and validate
- The CI deployment workflow uses
- The API repository's deployment scripts reference
- Cron jobs and watchdogs are configured with

Running from a different path will trigger warnings in scripts. For local development and CI testing, scripts will work from any path but will log warnings.

### Network Architecture

```
Internet
    │
    ▼
 nginx (80/443)          ← this repo manages
    │
    ├── api-blue:3000    ← managed by API repo (blue-green slot)
    └── api-green:3000   ← managed by API repo (blue-green slot)

 Redis (redis:6379)      ← this repo manages

 Prometheus              ← optional, this repo manages
 Grafana                 ← optional, this repo manages
 Alertmanager            ← optional, this repo manages
 Loki / Promtail         ← optional, this repo manages

All services share:  api_network (Docker bridge, external)
```

### Network contract

All containers — nginx, Redis, monitoring, and the API's `api-blue`/`api-green` containers — join the `api_network` Docker bridge network. This network is created once by `scripts/bootstrap.sh` and is never removed. The API repo's `deploy.sh` assumes this network already exists.

### Blue-green routing

nginx uses a variable-based proxy (`$api_backend`) and Docker DNS (`127.0.0.11`).
Infra sync does **not** read/write the API active-slot file: selection order is
`API_BACKEND_CONTAINER`, existing live-config container, then green/blue
auto-discovery. An unhealthy selected backend falls back to maintenance, not a
guaranteed search for the alternate healthy slot. API deploy records slot state
separately and renders the same live config. See `docs/CONTRACT.md` for the boundary.

---

## Fresh VPS Setup

### Prerequisites

- Docker CE and Docker Compose v2 installed
- SSL certificate and key at `/etc/ssl/api/origin.crt` and `/etc/ssl/api/origin.key`
- `.env.monitoring` created from `.env.monitoring.example` (only needed for monitoring)
- Infra repository cloned to `/opt/infra` (canonical path)

### Steps

```bash
# Clone to canonical path
sudo mkdir -p /opt
sudo chown $USER:$USER /opt
git clone <infra-repo-url> /opt/infra
cd /opt/infra

# Required: set your API hostname
export API_HOSTNAME=api.example.com

# Start core services (Redis + nginx) only:
bash scripts/bootstrap.sh

# Or start core services AND the monitoring stack:
bash scripts/bootstrap.sh --with-monitoring
```

After bootstrap completes, nginx may be serving a maintenance response until the first healthy API slot is deployed. The API repo's first deployment can then run:

```bash
# From the API repo on the VPS (or via CI):
./scripts/deploy.sh <image-sha>
```

### Fresh VPS Validation

After bootstrap on a brand-new VPS, validate the core path explicitly:

```bash
# Redis must be ready inside its own container
docker exec redis redis-cli ping

# Redis must be reachable on the shared Docker network
docker run --rm --network api_network redis:7-alpine redis-cli -h redis ping

# nginx must be alive even before the API exists
curl -kfsS --resolve "${API_HOSTNAME}:443:127.0.0.1" "https://${API_HOSTNAME}/infra/health"

# Before the first API deploy, maintenance mode is expected
curl -ksS --resolve "${API_HOSTNAME}:443:127.0.0.1" -o /dev/null -w "%{http_code}\n" "https://${API_HOSTNAME}/"

# After the first healthy API deploy, routed liveness should succeed
curl -kfsS --resolve "${API_HOSTNAME}:443:127.0.0.1" "https://${API_HOSTNAME}/health"
# /ready is informational; check network allowlist if this returns 403
curl -ksS --resolve "${API_HOSTNAME}:443:127.0.0.1" "https://${API_HOSTNAME}/ready"
```

---

## Services

### Health Endpoints

The system has two distinct health endpoints:

- **`/infra/health`** - Nginx infrastructure liveness
  - Always returns 200 if nginx is alive
  - Never depends on backend
  - Used for container liveness probes and nginx validation

- **`/health`** - API application health
  - **Active mode**: Proxies to API backend (reflects actual API health)
  - **Maintenance mode**: Returns 503 (no healthy backend available)
  - Used for monitoring, CI/CD, and load balancer health checks

See [Infra Contract](docs/CONTRACT.md) for health/routing details. The former
`docs/HEALTH_ENDPOINTS.md` document is not present in this repository.

### nginx

```bash
# Start / restart
docker compose -f docker-compose.nginx.yml up -d

# Reload config after a slot change
export API_HOSTNAME=api.example.com
bash scripts/nginx-sync.sh
```

nginx reads its runtime config from `nginx/live/api.conf` (rendered by `nginx-sync.sh` from the `nginx/api.conf` template). The `nginx/live/` and `nginx/backup/` directories are not committed — they are runtime artifacts managed by the script.

Current options: `API_BACKEND_CONTAINER=<name>` selects the backend;
`EXPECTED_DEPLOY_SHA=<sha>` checks image labels. Sync validates and applies a
candidate configuration by recreating nginx. The periodic watchdog sets
`NGINX_WATCHDOG=true` and skips recreation and backup when the rendered config
matches the current config and the routed and nginx health checks pass.

### Redis

```bash
# Start / restart
docker compose -f docker-compose.redis.yml up -d
```

Data is persisted to the `redis_data` Docker volume. The API connects to `redis:6379` via `api_network`.

Redis uses a 200 MB maxmemory budget with `noeviction` to preserve BullMQ keys,
and a 512 MB container limit to leave memory for AOF rewrites. The optional
monitoring stack raises `RedisQueueMemoryHigh` after 5 minutes above 80% of the
Redis budget. Redis rejects new writes at maxmemory. Check queue throughput and
cache pressure when the alert fires.

### Monitoring (optional)

```bash
# First: copy and fill the env file
cp .env.monitoring.example .env.monitoring
$EDITOR .env.monitoring

# Start / update
bash scripts/monitoring-sync.sh
```

Grafana is configured with root URL `https://<API_HOSTNAME>/monitor/`, but the
current nginx template has no Grafana proxy location, so this URL is not wired
up. Only its Prometheus datasource is provisioned. Tempo configuration exists
without a compose service; the API's default OTLP destination needs separate
provisioning. The Alertmanager template is rendered before monitoring startup.

The `api-ready` job uses blackbox to check the HTTP status of each slot's JSON
`/ready` response on the Docker network. `probe_success` measures readiness.
Deployment and readiness alerts tolerate an idle slot and fire when both slots
fail or their series are absent. Per-organization snapshot freshness is shown
in the authenticated admin dashboard.

---

## Environment

Monitoring stack variables live in `.env.monitoring`. **This file is never committed.** Use `.env.monitoring.example` as the template.

| Variable | Purpose |
|----------|---------|
| `API_HOSTNAME` | Domain nginx is serving (e.g. `api.example.com`) |
| `GRAFANA_ADMIN_PASSWORD` | Grafana admin password |
| `METRICS_SCRAPE_TOKEN` | Bearer token matching `METRICS_SCRAPE_TOKEN` in the API's `.env` |
| `ALERTMANAGER_SLACK_WEBHOOK` | Slack Incoming Webhook URL for alert notifications |

The API's `.env` file is **not used** by this repository.

---

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/bootstrap.sh` | First-time VPS setup — creates `api_network`, starts Redis + nginx. **Self-healing**: validates infra completeness, initializes state files, ensures directories exist |
| `scripts/nginx-sync.sh` | Renders nginx config from template and reloads nginx. **Self-healing**: validates config matches mode, prevents 502 errors, auto-rolls back on failure |
| `scripts/monitoring-sync.sh` | Starts / updates the monitoring stack; never touches API containers |
| `scripts/render-prometheus.sh` | Renders `prometheus.yml` template into `prometheus.rendered.yml` |
| `scripts/render-alertmanager.sh` | Renders `alertmanager.yml` template into `alertmanager.rendered.yml` |
| `scripts/verify-alertmanager.sh` | Smoke-tests Alertmanager health and routing after a config change |
| `scripts/validate-docker-cli.sh` | Validates Docker CLI commands use correct --entrypoint flags |
| `scripts/validate-secrets.sh` | Validates environment variables and secrets configuration |
| `scripts/validate-paths.sh` | Validates infra repository path setup and required directories |
| `scripts/validate-nginx-configs.sh` | Validates nginx configs (ensures maintenance mode has no proxy directives) |
| `scripts/validate-system.sh` | Comprehensive system validation - runs all validation scripts |

All scripts validate they're running from `/opt/infra` on production and log warnings if not.

### Self-Healing Features

The scripts implement recovery attempts, not a fully verified self-healing guarantee:

- **Idempotent operations**: All scripts can be run multiple times safely
- **State initialization**: Missing state files are automatically created
- **Directory management**: Required directories are created with correct permissions
- **Config validation**: Invalid configs are rejected before application
- **Automatic rollback**: Failed nginx reloads trigger automatic rollback
- **502 prevention**: Maintenance mode is validated to never proxy to backends
- **Bootstrap on deploy**: CI runs bootstrap before every deployment to ensure system state

The deployed watchdog runs sync once per minute. Changed or unhealthy routing
still follows the normal apply and rollback path. API and infra concurrency
groups and locks are independent.

---

## CI/CD

The `.github/workflows/infra-deploy.yml` workflow runs on every push to `main`:

1. **validate** — yamllint, compose config validation, shellcheck
2. **smoke-core** — exercises Redis/network and nginx maintenance/active transitions
3. **deploy** — on push to main, syncs VPS checkout, bootstraps core, installs a
   once-per-minute nginx watchdog, attempts monitoring sync and applies nginx;
   monitoring failure warns and continues with core convergence

**What the workflow does NOT do:**
- No API deployment
- No API image rollback; nginx sync does restore its previous config on failure
- No API checkout dependency, but shared network/names/live config remain an operational contract

Required GitHub Actions secrets:

| Secret | Value |
|--------|-------|
| `VPS_HOST` | VPS IP or hostname |
| `VPS_USER` | SSH username |
| `VPS_SSH_KEY` | Private SSH key (PEM format) |
| `VPS_SSH_PORT` | SSH port (optional, defaults to 22) |

CI mirrors the core production lifecycle closely, but it is not a substitute for host-level smoke checks on the VPS. It cannot fully simulate disk pressure, Docker daemon instability, or real network jitter, so run the Fresh VPS Validation steps after bootstrap and after significant infra changes.

---

## Network Isolation

The monitoring-only sync does not restart API/nginx/Redis containers. The full
infra deployment also runs nginx sync, which recreates the proxy. Shared host
resources and network mean monitoring is not an absolute failure-isolation boundary.
nginx and Redis use separate compose files; verify actual traffic/resource state.

To verify isolation:

```bash
# Stop monitoring — nginx and Redis remain up
docker compose -f docker-compose.monitoring.yml down

# Confirm nginx is still serving traffic
curl -sf https://<API_HOSTNAME>/health
```

## Audit validation boundaries

`docker compose config --quiet --no-interpolate` passed for nginx, Redis and
monitoring compose files. Docker daemon was unavailable in the local Windows
environment; nginx runtime, promtool/amtool, shellcheck-on-Linux, image
vulnerabilities, host failover and live certificates were not verified. Do not
run deployment/bootstrap scripts as read-only checks: they can recreate services
or reset the VPS checkout. Keep generated secret-bearing configs uncommitted.
