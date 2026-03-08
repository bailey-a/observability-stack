# Observability Stack

Example observability stack using Prometheus, Grafana and Loki.

This repository demonstrates a simple monitoring and logging architecture commonly used in cloud-native environments and Kubernetes platforms.

---

## Stack Components

Prometheus – metrics collection and monitoring  
Grafana – visualization and dashboards  
Loki – log aggregation  
Promtail – log shipping agent  

---

## Architecture

Applications
     |
Logs / Metrics
     |
Promtail -> Loki
Prometheus -> Grafana

This architecture allows engineers to monitor system performance and analyze logs in a centralized environment.

---

## Repository Structure

observability-stack

docker-compose.yml  
Defines the monitoring stack services.

prometheus/  
Prometheus configuration for metric scraping.

loki/  
Loki configuration for log storage.

promtail/  
Promtail configuration for collecting system logs.

---

## Running the Stack

Start the stack using Docker Compose:

docker-compose up

---

## Accessing Services

Grafana  
http://localhost:3000

Prometheus  
http://localhost:9090

Loki  
http://localhost:3100

---

## Use Cases

• Monitoring containerized applications  
• Collecting infrastructure metrics  
• Centralizing application logs  
• Building dashboards for system visibility  

---

## Purpose

This project demonstrates a typical observability setup used in modern DevOps and platform engineering environments.

It can serve as a foundation for integrating monitoring and logging into Kubernetes platforms or cloud infrastructure.

---