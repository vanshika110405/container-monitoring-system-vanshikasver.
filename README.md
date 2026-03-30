# Container Monitoring System using Prometheus & Grafana

## Overview
This project implements a real-time container monitoring system using Docker-based tools. It tracks CPU usage, memory consumption, network activity, and container status using a complete monitoring pipeline.

---

## Tech Stack
- Docker  
- Prometheus  
- Grafana  
- cAdvisor  

---

## Architecture

Docker Containers  
⬇  
cAdvisor (collects metrics)  
⬇  
Prometheus (scrapes & stores metrics)  
⬇  
Grafana (visualizes data)  

---

## Features

- Real-time CPU usage monitoring  
- Memory usage tracking  
- Network traffic analysis  
- Active container monitoring  
- Interactive dashboards  

---

## Setup Instructions

### 1. Run sample containers
```bash
docker run -d --name nginx-test -p 8085:80 nginx
docker run -d --name redis-test redis
```

### 2. Run cAdvisor
```bash
docker run -d \
--name cadvisor \
-p 8086:8080 \
--privileged \
-v /:/rootfs:ro \
-v /var/run:/var/run:rw \
-v /sys:/sys:ro \
-v /var/lib/docker/:/var/lib/docker:ro \
gcr.io/cadvisor/cadvisor:latest
```

### 3. Run Prometheus
```bash
docker run -d \
--name prometheus \
-p 9097:9090 \
-v "<path-to-prometheus.yml>:/etc/prometheus/prometheus.yml" \
prom/prometheus
```

### 4. Run Grafana
```bash
docker run -d --name grafana -p 3000:3000 grafana/grafana
```

---

## Key Learnings
- Docker container monitoring architecture
- Prometheus metric scraping and querying
- Grafana dashboard customization
- Debugging real-world issues (ports, networking, labels)

---

## Future Enhancements
- Alert system (CPU threshold alerts)
- Kubernetes integration
- Cloud deployment (AWS/GCP)

---

## 👩‍💻 Author
Vanshika M