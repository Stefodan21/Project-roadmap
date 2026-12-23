# Cloud-Native Service Reliability & Observability Lab

## Objective
Deploy an API and worker service together with a Go probe/monitor and use the environment to practice the stack your IBM hiring manager identified: Go, Kubernetes and Helm.

## Source coverage
- projects.docx, pp. 2–6, 9: Docker/FastAPI, Kubernetes, CI/CD and observability
- goasl.docx, pp. 1, 3–4: containers, monitoring, CI/CD and Linux troubleshooting
- Complements the previously discussed Go uptime monitor without requiring changes to that note.

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- Go, Python/FastAPI, Docker, Kubernetes (local K3s/kind or kubeadm)
- Helm, GitHub Actions, Prometheus, Grafana, k6
- Structured logs, ELK or a lightweight local equivalent, tc netem

## Proposed architecture
Client/load generator -> API service -> asynchronous worker. Go monitor probes the API and exports availability/latency metrics; Prometheus also scrapes application and node metrics. Grafana displays service-level and resource signals.

## Implementation checklist
- [ ] Implement a minimal FastAPI endpoint and worker workload plus a concurrent Go HTTP monitor.
- [ ] Containerize components using reproducible builds; use non-root processes where feasible.
- [ ] Deploy Kubernetes Deployments/Services, config and secrets, resource requests/limits, readiness and liveness probes.
- [ ] Build a reusable Helm chart with environment values and upgrade/rollback instructions.
- [ ] Add Prometheus instrumentation (request count, error count, duration histograms and probe health); collect CPU/memory and structured logs.
- [ ] Create Grafana dashboards, alerts and a simple service-level objective/error-budget view.
- [ ] Add CI to test Go/Python, build images and validate/render the chart.
- [ ] Run HPA experiments with a scalable test workload; avoid duplicate monitoring probes by sharding or electing a monitor leader if scaling the monitor.
- [ ] Simulate pod loss, bad config, latency and traffic bursts in the lab; write a short incident report.

## Performance, reliability and validation
- [ ] Measure request rate, error rate, p50/p95/p99 latency, probe availability and CPU/RAM before and after load.
- [ ] Test pod restart, rollout, failed readiness, resource limits and service routing.
- [ ] Show autoscaling timeline and recovery to baseline; compare Docker-only baseline with Kubernetes while acknowledging orchestration overhead and environment differences.
- [ ] Verify alerts fire on intended incidents and avoid reporting fabricated improvement percentages.

## Learning outcomes
- Go engineering, containerization, Kubernetes resource/lifecycle behavior, Helm and CI/CD.
- Metrics, logs, alerting, SLOs, performance testing and incident response.

## Deliverables
- [ ] Go/Python source, Dockerfiles, Helm chart, workflow, dashboards, k6 scripts and architecture diagram.
- [ ] Benchmark report with graphs and incident retrospective.

## Scope and constraints
High-priority IBM preparation project. Begin with one node and direct deployments; scale complexity after basic behavior works. This is a new expanded outline, not a replacement of the existing uptime-monitor note.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
