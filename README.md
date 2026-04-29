# Docker Monitoring Stack

A local observability lab built with Prometheus, Grafana, cAdvisor, Node Exporter, and Docker Compose. It demonstrates SRE fundamentals: metric collection, dashboards, alert rules, and reproducible infrastructure.

## What It Runs

| Service | URL | Purpose |
| --- | --- | --- |
| Prometheus | http://localhost:9090 | Scrapes and stores metrics |
| Grafana | http://localhost:3000 | Visualizes metrics and alerts |
| cAdvisor | http://localhost:8080 | Exposes container metrics |
| Node Exporter | http://localhost:9100 | Exposes host metrics |

Grafana login:

- Username: `admin`
- Password: `admin`

## Project Structure

```text
.
|-- docker-compose.yml
|-- prometheus.yml
|-- alert-rules.yml
|-- grafana/
|   |-- dashboards/
|   |   `-- system-dashboard.json
|   `-- provisioning/
|       |-- dashboards/
|       |   `-- dashboard-provider.yaml
|       `-- datasources/
|           `-- prometheus-datasource.yaml
`-- README.md
```

## Quick Start

```powershell
docker compose up -d
docker compose ps
```

Then open:

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- cAdvisor: http://localhost:8080

In Prometheus, go to **Status > Targets** and confirm the `prometheus`, `cadvisor`, and `node` jobs are up.

## Alerts Included

Prometheus loads these alert rules from `alert-rules.yml`:

- `HighCPUUsage`: CPU usage over 80% for 5 minutes.
- `HighMemoryUsage`: memory usage over 80% for 5 minutes.
- `DiskSpaceLow`: root filesystem free space below 15% for 10 minutes.
- `ContainerMonitorDown`: cAdvisor target down for 2 minutes.
- `NodeExporterDown`: Node Exporter target down for 2 minutes.
- `PrometheusScrapeFailing`: Prometheus self-scrape failing for 5 minutes.

## Useful Commands

```powershell
docker compose config
docker compose up -d
docker compose ps
docker compose logs prometheus
docker compose logs grafana
docker compose down
```

## Notes

- The stack keeps Prometheus metrics for 15 days using the `prometheus_data` Docker volume.
- Grafana dashboards and the Prometheus data source are provisioned automatically on startup.
- This project is intended to be run from Docker Desktop with WSL2 integration on Windows, or directly on Linux/macOS.
