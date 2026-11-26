# Infra Contract

Source audit: 2026-11-24. This describes the current infra repository, not a
fully shared API/infra deployment controller. No live VPS operations were run.

| Item | Current contract |
|---|---|
| VPS root | `/opt/infra` |
| Network | External Docker bridge `api_network` |
| Required services | `nginx`, `redis`; API repo owns `api-blue` / `api-green` |
| Redis target | `redis:6379`, plain TCP/private bridge; AOF enabled |
| Active template | `nginx/api.conf` |
| Maintenance template | `nginx/api.maintenance.conf` |
| Rendered config | `nginx/live/api.conf`; backups in `nginx/backup/` |
| Hostname | Export `API_HOSTNAME` or load infra `.env.monitoring`; no API `.env` dependency |

## Backend selection and health

`nginx-sync.sh` chooses a valid `API_BACKEND_CONTAINER` override, then the
container already referenced by live config if it still exists, then green/blue
auto-discovery. It probes the selected backend for health; no healthy selected
backend means maintenance. It does not consume the API's active-slot state file
or reliably search the alternate slot when the selected one is unhealthy.

- `/infra/health`: nginx-owned 200 even in maintenance.
- HTTPS `/health`: proxies API liveness in active mode, returns 503 in maintenance.
- `/ready`: non-gating API JSON readiness; current nginx allowlist is fixed to
  loopback/172.17.0.0/16 and may not match the custom network subnet.

The API deploy script writes slot state separately, renders the same live file
and reloads nginx. The watchdog skips recreation for unchanged, healthy routing.
Explicit infra sync can recreate nginx. API and infra still use independent locks.

## Monitoring and verification

Monitoring compose declares Loki, blackbox, Promtail, Alertmanager, Prometheus,
Grafana, node-exporter and redis-exporter. Tempo is config-only, not provisioned.
Grafana's configured `/monitor/` URL has no nginx proxy in the active template.
Blackbox probes internal `/ready` responses on both API slots. The admin UI
checks snapshot freshness using the organization's authenticated endpoint.
The private bridge Redis service uses `noeviction` with a 200 MB memory budget.
The exporter alerts when Redis approaches the limit.

Compose `config --quiet --no-interpolate` validation passed for all three files.
Prometheus rules and blackbox configuration passed checks with their pinned
binary versions. Runtime nginx, image scan, host resource limits, certificates,
and live failover still require deployment validation.
See the existing [README](../README.md) for setup/operations.
