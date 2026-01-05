# How to Monitor Docker Containers in Grafana Using cAdvisor

A complete guide to setting up container monitoring with CPU, Memory, and Network metrics using container names.

---

## Overview

This guide covers:
- Setting up cAdvisor for Docker container metrics
- Configuring Prometheus to scrape cAdvisor
- Creating Grafana dashboards with readable container names

---

## Prerequisites

- Docker and Docker Compose installed
- Basic understanding of Docker containers

---

## Step 1: Project Structure

Create a project directory with the following structure:

```
monitoring/
├── docker-compose.yml
└── prometheus.yml
```

---

## Step 2: Create docker-compose.yml

```yaml
version: '3.8'

services:
  # Your PostgreSQL Database
  postgres:
    image: postgres:16
    container_name: postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # PostgreSQL Metrics Exporter
  postgres-exporter:
    image: prometheuscommunity/postgres-exporter
    container_name: postgres_exporter
    environment:
      DATA_SOURCE_NAME: "postgresql://admin:secret@postgres:5432/appdb?sslmode=disable"
    ports:
      - "9187:9187"
    depends_on:
      - postgres

  # cAdvisor - Container Metrics
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.47.0
    container_name: cadvisor
    privileged: true
    command:
      - '--docker_only=true'
      - '--housekeeping_interval=10s'
      - '--disable_metrics=percpu,sched,tcp,udp,disk,diskIO,hugetlb,referenced_memory,cpu_topology,resctrl'
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro

  # Prometheus - Metrics Storage
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'

  # Grafana - Visualization
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana

volumes:
  pgdata:
  grafana_data:
```

### Key cAdvisor Configuration Explained

| Setting | Purpose |
|---------|---------|
| `--docker_only=true` | Shows only Docker containers, excludes system metrics |
| `--housekeeping_interval=10s` | How often to collect metrics |
| `/var/run/docker.sock:/var/run/docker.sock:ro` | **Critical** - Allows cAdvisor to read container names |
| `privileged: true` | Required for cAdvisor to access system metrics |

---

## Step 3: Create prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

---

## Step 4: Start the Stack

```bash
# Navigate to your project directory
cd monitoring

# Start all services
docker-compose up -d

# Verify all containers are running
docker ps
```

---

## Step 5: Verify cAdvisor is Working

1. Open cAdvisor UI: `http://localhost:8080`
2. You should see container statistics
3. Check raw metrics: `http://localhost:8080/metrics`

---

## Step 6: Verify Prometheus Targets

1. Open Prometheus: `http://localhost:9090`
2. Go to **Status** → **Targets**
3. Both `cadvisor` and `postgres` should show **UP**

---

## Step 7: Configure Grafana

### 7.1 Login to Grafana

1. Open: `http://localhost:3000`
2. Login: `admin` / `admin`
3. Skip or set new password

### 7.2 Add Prometheus Data Source

1. Click **☰** (hamburger menu) → **Connections** → **Data sources**
2. Click **Add data source**
3. Select **Prometheus**
4. Set URL: `http://prometheus:9090`
5. Click **Save & Test**
6. Should show: ✅ "Successfully queried the Prometheus API"

---

## Step 8: Verify Container Name Label

1. Go to **Explore** (compass icon)
2. Select **prometheus** datasource
3. Run this query:

```promql
container_memory_usage_bytes{container_label_com_docker_compose_service!=""}
```

4. You should see results with container service names

---

## Step 9: Create cAdvisor Dashboard

### 9.1 Create New Dashboard

1. Click **Dashboards** → **New** → **New Dashboard**
2. Click **Save dashboard**
3. Name: `Container Metrics - cAdvisor`
4. Click **Save**

### 9.2 Add CPU Usage Panel

1. Click **Add** → **Visualization**
2. Select **prometheus** datasource
3. Enter query:

```promql
sum(rate(container_cpu_usage_seconds_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) * 100
```

4. Configure:
   - **Legend:** `{{container_label_com_docker_compose_service}}`
   - **Title:** `Container CPU Usage %`
   - **Unit:** `Misc → Percent (0-100)`

5. Click **Apply**

### 9.3 Add Memory Usage Panel

1. Click **Add** → **Visualization**
2. Enter query:

```promql
sum(container_memory_usage_bytes{container_label_com_docker_compose_service!=""}) by (container_label_com_docker_compose_service) / 1024 / 1024
```

3. Configure:
   - **Legend:** `{{container_label_com_docker_compose_service}}`
   - **Title:** `Container Memory Usage (MB)`
   - **Unit:** `Data → megabytes`

4. Click **Apply**

### 9.4 Add Network Received Panel

1. Click **Add** → **Visualization**
2. Enter query:

```promql
sum(rate(container_network_receive_bytes_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) / 1024
```

3. Configure:
   - **Legend:** `{{container_label_com_docker_compose_service}}`
   - **Title:** `Network Received (KB/s)`
   - **Unit:** `Data rate → kilobytes/sec`

4. Click **Apply**

### 9.5 Add Network Transmitted Panel

1. Click **Add** → **Visualization**
2. Enter query:

```promql
sum(rate(container_network_transmit_bytes_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) / 1024
```

3. Configure:
   - **Legend:** `{{container_label_com_docker_compose_service}}`
   - **Title:** `Network Transmitted (KB/s)`
   - **Unit:** `Data rate → kilobytes/sec`

4. Click **Apply**

### 9.6 Save Dashboard

Click **Save dashboard** (top right)

---

## Quick Reference: All Working Queries

| Metric | Query |
|--------|-------|
| **CPU %** | `sum(rate(container_cpu_usage_seconds_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) * 100` |
| **Memory (MB)** | `sum(container_memory_usage_bytes{container_label_com_docker_compose_service!=""}) by (container_label_com_docker_compose_service) / 1024 / 1024` |
| **Network RX (KB/s)** | `sum(rate(container_network_receive_bytes_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) / 1024` |
| **Network TX (KB/s)** | `sum(rate(container_network_transmit_bytes_total{container_label_com_docker_compose_service!=""}[1m])) by (container_label_com_docker_compose_service) / 1024` |

**Legend for all panels:** `{{container_label_com_docker_compose_service}}`

---

## Filter Specific Container (e.g., PostgreSQL Only)

To show metrics for a specific container:

**CPU:**
```promql
sum(rate(container_cpu_usage_seconds_total{container_label_com_docker_compose_service="postgres"}[1m])) * 100
```

**Memory:**
```promql
container_memory_usage_bytes{container_label_com_docker_compose_service="postgres"} / 1024 / 1024
```

---

## Troubleshooting

### No Data in Dashboard

1. Check Prometheus targets: `http://localhost:9090/targets`
2. Verify cAdvisor is running: `docker logs cadvisor`
3. Test query in Grafana Explore first

### Container Names Not Showing

Ensure docker-compose.yml has:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock:ro
```

Then restart:
```bash
docker-compose down
docker-compose up -d
```

### cAdvisor Not Starting

On newer Linux with cgroup v2:
```yaml
cadvisor:
  image: gcr.io/cadvisor/cadvisor:v0.47.0
  command:
    - '--docker_only=true'
```

---

## Access Points Summary

| Service | URL |
|---------|-----|
| Grafana | http://localhost:3000 (admin/admin) |
| Prometheus | http://localhost:9090 |
| cAdvisor | http://localhost:8080 |
| PostgreSQL | localhost:5432 |

---

## Additional Resources

- [cAdvisor GitHub](https://github.com/google/cadvisor)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)

---

*Guide created for Docker container monitoring with readable container names in Grafana.*