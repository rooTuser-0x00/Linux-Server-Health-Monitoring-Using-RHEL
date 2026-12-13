# Linux-Server-Health-Monitoring-Using-RHEL
--------------------------------------------------------------------------------------------------------------------------------
<img width="1464" height="873" alt="Screenshot 2026-12-10 at 8 00 04 am" src="https://github.com/user-attachments/assets/6c1ddc10-3222-4c10-92df-7a0f75b2c158" />

A self-hosted Linux server monitoring solution built on Red Hat Enterprise Linux 9 (RHEL 9) using Prometheus, Node Exporter, and Grafana. The project monitors server health, tracks system performance, identifies service issues, and supports proactive troubleshooting.

## Project Overview

**Project Name:** Linux Server Health Monitoring Using RHEL

**Project Type:** Linux System Administration & Infrastructure Monitoring

**Project Nature:** A self-hosted RHEL monitoring solution designed to observe server health, collect system performance metrics, visualize resource utilization, and support proactive troubleshooting.

## Technologies Used

| Technology | Purpose |
|---|---|
| Red Hat Enterprise Linux 9 | Server operating system |
| Prometheus | Monitoring backend and metrics collection |
| Node Exporter | Collects Linux system metrics |
| Grafana | Monitoring dashboards and visualization |
| Bash | System administration and automation scripts |
| systemd | Linux service management |
| journalctl | System log monitoring and troubleshooting |
| cron | Scheduled monitoring tasks |
| firewalld | Network security and firewall management |

## Project Architecture

<img width="225" height="229" alt="Screenshot 2026-12-07 at 3 07 28 am" src="https://github.com/user-attachments/assets/99ef3b08-c1b1-4bcd-86d8-8f1d180bf8c4" />

```text
             RHEL SERVER
                   |
                   |
             Node Exporter
                   |
             System Metrics
          (CPU, RAM, Disk, Network)
                   |
                   v
              Prometheus
          Metrics Collection
             and Storage
                   |
                   v
                Grafana
          Monitoring Dashboard
                   |
                   v
          Server Health Analysis
          Performance Monitoring
          Troubleshooting
```

## Key Features

### 1. CPU Monitoring
- Monitor CPU utilization.
- Track CPU activity and load.
- Identify high CPU usage.

### 2. Memory Monitoring
- Monitor total and available memory.
- Track memory utilization.
- Identify potential memory pressure.

### 3. Disk Monitoring
- Monitor filesystem utilization.
- Track root filesystem usage.
- Identify low disk space conditions.

### 4. Network Monitoring
- Monitor incoming and outgoing network traffic.
- Track network interface activity.
- Observe network traffic trends.

### 5. System Uptime Monitoring
- Monitor server uptime.
- Track system availability.
- Identify server restarts.

### 6. Service Monitoring
- Monitor systemd service states.
- Count active systemd units.
- Check important services such as SSH, Apache and PostgreSQL.

### 7. User Session Monitoring
- Monitor logged-in user counts where supported.
- Check active terminal sessions.
- Investigate SSH login activity through system logs.

### 8. Log Monitoring and Troubleshooting
- Analyze system logs using journalctl.
- Investigate service failures.
- Identify warnings and errors.

### 9. Automation
- Automate monitoring tasks using Bash.
- Schedule recurring tasks using cron.
- Manage services using systemd.

## Grafana Dashboard

**Dashboard Name:** RHEL Server Health Monitoring

The dashboard includes the following monitoring panels:

| Dashboard Panel | Visualization |
|---|---|
| CPU Usage | Gauge |
| Memory Usage | Gauge |
| Disk Usage | Gauge |
| Network Traffic | Time Series |
| System Uptime | Stat |
| System Load (5m) | Stat |
| System Load (15m) | Stat |
| CPU Basic | Time Series |
| Memory Basic | Time Series |
| Active User Sessions | Stat |
| Total Running Services | Stat |
| Incoming TCP Attempts | Stat |
| Established TCP Connections | Stat |

## Sample Prometheus Queries

**CPU Usage**
```promql
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

**Memory Usage**
```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

**Disk Usage**
```promql
100 * (1 -
  node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"}
)
```

**Network Received Traffic**
```promql
rate(node_network_receive_bytes_total{device!="lo"}[5m])
```

**Network Transmitted Traffic**
```promql
rate(node_network_transmit_bytes_total{device!="lo"}[5m])
```

**System Uptime**
```promql
time() - node_boot_time_seconds
```

**System Load (5 minutes)**
```promql
node_load5
```

**Active Systemd Services**
```promql
count(node_systemd_unit_state{name=~".*\\.service",state="active"} == 1)
```

*Note: Service-state queries require the Node Exporter systemd collector. The TCP connection metrics also depend on the relevant Node Exporter collectors being enabled.*

## Installation and Configuration

The project is deployed on a RHEL 9 virtual machine.

Main implementation stages:

1. Install and configure RHEL 9.
2. Configure network connectivity and firewall rules.
3. Install Node Exporter.
4. Configure Prometheus to scrape Node Exporter metrics.
5. Install and configure Grafana.
6. Connect Grafana to Prometheus.
7. Create the RHEL Server Health Monitoring dashboard.
8. Configure system monitoring and troubleshooting tools.
9. Test monitoring functionality and verify collected metrics.

## Testing and Validation

The following checks are used to validate the monitoring environment:

```bash
# Check RHEL version
cat /etc/redhat-release

# Check system resources
free -h
df -h
uptime

# Check failed services
systemctl --failed

# Check Node Exporter
systemctl status node_exporter

# Check Prometheus
systemctl status prometheus

# Check Grafana
systemctl status grafana-server

# Check system logs
sudo journalctl -p warning -b
```

## Project Environment

| Component | Configuration |
|---|---|
| Operating System | Red Hat Enterprise Linux 9 |
| Architecture | ARM64 / AArch64 |
| Virtualization | UTM |
| Host Machine | macOS – Apple Silicon |
| Monitoring Backend | Prometheus |
| Metrics Exporter | Node Exporter |
| Visualization | Grafana |
| Deployment | Self-hosted virtual machine |

## Future Enhancements

- Integrate PostgreSQL for storing selected monitoring records.
- Monitor PostgreSQL database availability and performance.
- Implement automated database backup and recovery.
- Configure Grafana alerting for critical server conditions.
- Develop custom Prometheus metrics for SSH-specific login activity.
- Improve monitoring automation and incident reporting.

## Learning Outcomes

Through this project, I gained practical experience in:

- Linux server administration using RHEL 9.
- Prometheus-based infrastructure monitoring.
- Node Exporter configuration and system metrics collection.
- Grafana dashboard development.
- Linux service management and troubleshooting.
- Bash scripting and task automation.
- Network and system log analysis.
- Server health monitoring and performance analysis.

## Project Status

**Current Stage:** Monitoring implementation.

**Next Stage:** PostgreSQL integration and advanced monitoring enhancements.

---

**Author:** Amar Dagaura

**Project:** Linux Server Health Monitoring Using RHEL 

**Technologies:** RHEL| Prometheus | Node Exporter | Grafana | Bash | systemd | journalctl | cron | firewalld 
