# Sterling Network Observability — Deployment Source (`/opt/netobs`)

This directory is the version-controlled source of truth for the single-collector
observability stack on **`hq-netobs-prod` (`172.20.250.100`)**, implementing
`docs/10-observability/Network-Observability-Design.md` (ADR-137).

## Directory Layout

| Path | Purpose |
| :--- | :--- |
| `docker-compose.yml` | Core stack (`grafana`, `prometheus`, `alertmanager`, `telegraf`, `blackbox`, `loki`, `vector`) + optional `gnmi` profile (`gnmic`) |
| `nginx/grafana.conf` | Ubuntu Nginx reverse proxy on port 80 with full WebSocket + Loki Live tailing support |
| `telegraf/telegraf.conf` | Cisco IOS-XE gRPC MDT dial-out (`:57000`), cardinality filters, `iosxe_*` aliases, and `_NEW` → `device_id` normalisation |
| `gnmic/gnmic.yml` | Cisco NX-OS 10.5(6)M gNMI dial-in collector (`:50051` → Prometheus `:9804`) |
| `vector/vector.yaml` | Cisco IOS-XE & NX-OS syslog receiver (`:1514` UDP/TCP), PRI/severity parsing, and Mgmt IP → `device_id`/`site`/`role` enrichment |
| `prometheus/prometheus.yml` | Scrape config (10s critical telemetry, 5s rule eval) wired to Alertmanager and `rules/*.yml` |
| `prometheus/rules/` | Normalised `netobs_*` recording rules, critical-link/BGP/platform alerts, and 1m dead-man Watchdog |
| `alertmanager/alertmanager.yml` | Grouping, 5s `group_wait`, 15m repeat, parent-child inhibition, and Watchdog routing |
| `blackbox/blackbox.yml` | Collector-sourced ICMP/TCP/HTTP(S) probes |
| `loki/loki-config.yaml` | Loki 3 TSDB v13 with 30-day provisional retention |
| `inventory/` | Declarative `devices.yml` and `critical-links.yml` registers |
| `device-configs/` | Ready-to-apply IOS-XE (`Mgmt-intf` for C8K / `Mgmt-vrf` for C9500) and NX-OS (`management`) telemetry + syslog templates |
| `grafana/provisioning/` | Datasources (`prometheus`, `loki`, `alertmanager`) and 3 auto-provisioned dashboards |

## Sync & Deploy to `hq-netobs-prod`

1. Sync `src/` to `/opt/netobs` on `hq-netobs-prod` (excluding local `.env`):
   ```bash
   rsync -av --exclude='.env' --exclude='README.md' \
     docs/10-observability/src/ ogbeinep@172.20.250.100:/opt/netobs/
   ```

2. On `hq-netobs-prod`, create `/opt/netobs/.env` from `.env.example` (if not present) and start the stack:
   ```bash
   cd /opt/netobs
   cp -n .env.example .env
   docker compose up -d --remove-orphans
   ```

3. When Nexus NX-OS gNMI (`feature grpc`) and `GNMIC_USERNAME`/`GNMIC_PASSWORD` in `.env` are ready, enable `gnmic`:
   ```bash
   docker compose --profile gnmi up -d
   ```

## Quick Verification

```bash
cd /opt/netobs
docker compose ps
curl -s http://127.0.0.1:9090/api/v1/targets | grep -o '"job":"[^"]*"\|"health":"[^"]*"'
curl -s http://127.0.0.1:9090/api/v1/rules | grep -o '"name":"[^"]*"' | head -n 20
```

Open Grafana at `http://172.20.250.100` → **Dashboards → Sterling Network**:
- `01 — Sterling Network Overview`
- `02 — Cisco IOS-XE Device Detail (MDT + Syslog)`
- `03 — Observability Platform Health`
