# SRE Project: Go Uptime & Performance Monitor

## Goal
Prepare for the IBM Austin SRE internship by building a small, containerized monitoring service that combines Go, Docker, Kubernetes, Helm, observability, networking, and performance engineering.

## Core service
Build a Go service that periodically checks configured HTTP endpoints and records availability, response latency (p50, p95, p99), HTTP error rates, and probe throughput. Expose a health endpoint and Prometheus metrics. Track the monitoring workload's own CPU and memory usage.

## Technology stack
- Go: HTTP probing, concurrent workers, metrics endpoint and configuration.
- Docker: build and package the service as a container image.
- Kubernetes: deploy replicas, configure resource requests/limits, readiness and liveness probes, Services, and horizontal autoscaling.
- Helm: package and parameterize the Kubernetes deployment.
- Prometheus and Grafana: scrape metrics, visualize performance and alert on failures.
- k6: generate controlled traffic against a test endpoint or the service API.

## Implementation checklist
- [ ] Build the Go probe service and a small test HTTP service.
- [ ] Containerize both services.
- [ ] Deploy to a local Kubernetes cluster.
- [ ] Create a reusable Helm chart.
- [ ] Integrate Prometheus and build Grafana dashboards.
- [ ] Run baseline and high-load performance tests.
- [ ] Test pod loss, injected network latency, and traffic spikes.
- [ ] Compare latency, error rates, throughput, CPU/memory, and recovery time before and after improvements.
- [ ] Document architecture, experiments, results and lessons learned.

## Design notes
Start with one monitor and a small set of test endpoints. For multiple monitoring replicas, avoid duplicate probes by sharding targets or electing a leader; scale the test workload separately to study Kubernetes autoscaling. Keep all failure experiments within your own lab.

## Deliverables
Source code, Dockerfiles, Helm chart, Grafana dashboards, k6 scripts, and a short performance report with measured results. The project should demonstrate production-oriented troubleshooting and reliability skills, not just a running application.
