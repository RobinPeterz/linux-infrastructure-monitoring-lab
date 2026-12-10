# linux-infrastructure-monitoring-lab
Hands-on Linux administration and monitoring using Nagios, Prometheus, Node Exporter and Grafana.
## 7. Monitoring Dashboard Screenshots

### Grafana Dashboard
![Grafana Dashboard](screenshots/grafana/Grafana-dashboard.png)

### Prometheus Data Source
![Prometheus Data Source](screenshots/grafana/Prometheus-Datasource.png)

### Node Exporter Metrics
![Node Exporter Metrics](screenshots/grafana/Node-exporter-metrics.png)


## 8. Infrastructure Architecture

The project uses an integrated monitoring environment
running on Oracle Linux 10.

### Monitoring Workflow

1. Node Exporter exposes Linux system metrics.
2. Prometheus scrapes and stores the metrics.
3. Grafana connects to Prometheus to visualise the metrics.
4. Nagios Core provides additional host and service monitoring.

### Monitoring Architecture

```mermaid
flowchart TD
    A[Oracle Linux 10 VM]
    A --> B[Node Exporter]
    B -->|Metrics :9100| C[Prometheus]
    C -->|PromQL Queries| D[Grafana]
    A --> E[Nagios Core]
    A --> F[Nginx]
    A --> G[Apache]





  
