
# Linux Infrastructure Monitoring Lab

## 1. Project Overview

This project documents my hands-on journey into Linux system administration, web server management and infrastructure monitoring using Oracle Linux 10.

The objective is to deploy and monitor Linux infrastructure using open-source tools.

## 2. Infrastructure Environment

- Operating System: Oracle Linux 10
- Environment: Virtual Machine
- Architecture: ARM64
- Access: Root terminal

## 3. Technologies Implemented

### Nginx
Installed and explored Nginx web server administration.

### Apache HTTP Server
Installed Apache and verified its service using systemd.
Configured Apache to listen on port 8080.

### Nagios Core
Installed and configured Nagios Core 4.5.14 for infrastructure monitoring.

### Node Exporter
Installed Node Exporter to expose Linux system metrics on port 9100.

### Prometheus
Configured Prometheus to scrape and collect metrics from Node Exporter.

### Grafana
Connected Grafana to Prometheus and imported the Node Exporter Full dashboard.

## 4. Key Learning Areas

- Linux service management using systemctl
- Web server administration
- Infrastructure monitoring
- Metrics collection and visualization
- Prometheus data sources
- Dashboard configuration
- Git and GitHub version control

## 5. Project Outcome

Successfully connected Prometheus to Grafana and visualized Linux system metrics through a monitoring dashboard.

## 6. Future Improvements

- Configure monitoring alerts
- Monitor additional Linux services
- Build custom Grafana dashboards
- Explore container monitoring with Podman
- Document troubleshooting procedures

