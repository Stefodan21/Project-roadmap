# Kubernetes Operator for Long-Running Scientific Jobs

## Objective
Implement a Go Kubernetes controller that reconciles a custom workload resource into long-running jobs, integrates status/monitoring, and restores supported application checkpoints after failure.

## Source coverage
- projects.docx, pp. 11–12: operator, topology-aware GPU scheduling, checkpoint and restart
- projects.docx, pp. 7, 9: task scheduling and monitoring
- goasl.docx, pp. 2–3: GPU Kubernetes integration

## Prerequisites
Cloud-Native Service Reliability Lab; prior Go/Kubernetes knowledge.

## Technology stack
- Go, Kubernetes API, controller-runtime/Kubebuilder
- CustomResourceDefinition, RBAC, Jobs, PVC or object storage, Helm
- Prometheus/Grafana; optional GPU device plugin and topology labels

## Proposed architecture
A ScientificWorkload CRD declares job parameters, resource needs, checkpoint policy and retry rules. A reconciliation loop creates Jobs, updates status conditions and references persistent checkpoint storage. Kubernetes scheduler uses explicit resource requests and node affinity rather than a bespoke scheduler at first.

## Implementation checklist
- [ ] Install a local Kubernetes cluster and review Jobs, ownership, status conditions, RBAC and persistent volumes.
- [ ] Design a CRD schema and a minimal controller; validate invalid inputs.
- [ ] Implement idempotent reconciliation, ownership references and status transitions.
- [ ] Create Jobs with CPU/memory resource requests, optional GPU resources and topology/affinity rules.
- [ ] Implement application-defined checkpoints persisted outside the pod and restart from the last valid checkpoint.
- [ ] Handle failed Jobs, retry limits, cancellation and cleanup; add finalizer only where external cleanup is required.
- [ ] Expose reconciliation/job duration, errors, retry counts and checkpoint age through metrics.
- [ ] Package the operator with Helm and test controller permissions and upgrade behavior.
- [ ] Optional: evaluate an actual topology-aware placement policy on multi-node GPU hardware.

## Performance, reliability and validation
- [ ] Test creation, update, deletion, controller restart, job failure and checkpoint recovery.
- [ ] Verify repeated reconciliation does not create duplicate jobs.
- [ ] Demonstrate resource placement with labeled nodes and record limitations without GPUs.
- [ ] Measure completion time and recovery/checkpoint overhead; validate CRD status and alert behavior.

## Learning outcomes
- Kubernetes API internals, declarative control loops, Go controller design, RBAC and scheduling.
- Persistent job state, idempotence, failure recovery and scientific workload orchestration.

## Deliverables
- [ ] Operator source, CRD/RBAC/Helm manifests, integration tests, sample workloads and dashboard.
- [ ] Reconciliation/state diagram and reliability report.

## Scope and constraints
Start CPU-only with one job type. GPU placement and custom scheduler features are extensions, not prerequisites. Operator-managed checkpointing requires support from each workload.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
