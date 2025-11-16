# Grafana Monitoring Stack

This repository contains a ready-to-run monitoring stack for containerized environments using Docker Compose. The stack collects metrics and logs from Docker containers and exposes them in Grafana.

**Stack components**

* **Grafana** — dashboarding and visualization
* **InfluxDB** — time-series database for metrics
* **Telegraf** — metric collector (Docker input) writing to InfluxDB
* **Loki** — logs indexing storage
* **Alloy** — log collector / shipper (reads docker container logs and pushes to Loki)

## Repository layout (recommended)

```bash
monitoring-stack/
├── alloy/
│   └── config.alloy              # alloy configuration file
├── dashboards/
│   └── docker_monitoring.json    # dashboard layout file
├── loki/
│   └── loki_config.yaml          # loki configuration file
├── telegraf/
│   └── telegraf.conf             # telegraf configuration file
├── influxdb/
│   └── influxdb.conf             # influxdb configuration file
├── grafana/
│   └── provisioning/             # datasources & dashboards provisioning
├── docker-compose.yml
└── README.md
```

---

## Quick start (Docker Compose)

1. Clone this repository to your host machine.

```bash
git clone https://github.com/rizaalifwildani/grafana-monitoring.git
```

2. Ensure Docker and Docker Compose are installed.

3. Start the stack:

```bash
docker-compose up -d
```

4. Access services in your browser:

* Grafana: `http://localhost:3352` (default `admin` / `admin`)

---

## Verify data is being collected

* Check Telegraf logs:

  ```bash
  docker logs -f telegraf
  ```

  Look for successful writes to InfluxDB.

* Check InfluxDB data (InfluxDB 1.x):

  ```bash
  docker exec -it influxdb influx -database telegraf -execute "SHOW MEASUREMENTS"
  ```

* Check Alloy logs:

  ```bash
  docker logs -f alloy
  ```

  It should show files being tailed and pushed to Loki.

* Check Loki ingestion (query the API or use Grafana Explore -> Loki):
  Grafana → Explore → choose Loki datasource → run a query like:

  ```
  {job="docker-logs"} |~ ".*"
  ```

---

## Example Flux queries (InfluxDB) — useful in Grafana panels

* Latest value of `n_containers_running`:

```flux
from(bucket: "telegraf")
  |> range(start: -10m)
  |> filter(fn: (r) => r._measurement == "docker")
  |> filter(fn: (r) => r._field == "n_containers_running")
  |> last()
```

* Count running containers (if you store `docker_container_status` with `running = 1/0`):

```flux
from(bucket: "telegraf")
  |> range(start: -5m)
  |> filter(fn: (r) => r._measurement == "docker_container_status" and r._field == "running")
  |> last()
  |> filter(fn: (r) => r._value == 1)
  |> count()
```

---

## Troubleshooting

* **No metrics in Grafana**: confirm Telegraf can reach InfluxDB and that InfluxDB has the `telegraf` database (for InfluxDB 1.x). Check `docker logs telegraf` and `docker logs influxdb`.

* **No logs in Grafana Explore (Loki)**: check `alloy` container logs and ensure it can reach `http://loki:3100`. Use `curl` from `alloy` container to touch the Loki endpoint if needed.

* **Permissions**: when reading host paths such as `/var/lib/docker/containers` and `/var/run/docker.sock`, containers need appropriate read permissions. Run the stack as a user that can access those paths or run docker with correct permissions.

---

## Security & production notes

* Replace default Grafana & InfluxDB credentials (`admin` / `admin`) immediately in production.
* Lock down access to InfluxDB and Loki with network rules or auth where necessary.
* Configure retention policies for InfluxDB and Loki to avoid filling disk space.
* Consider using Prometheus for metrics in larger environments; Telegraf is fine for many use-cases.
