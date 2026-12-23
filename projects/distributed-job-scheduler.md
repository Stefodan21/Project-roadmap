# Distributed Job Scheduler & Compute Framework

## Objective
Create a durable scheduler and worker framework that handles long-running synthetic compute jobs, resource constraints, priorities, retries and worker loss.

## Source coverage
- projects.docx, pp. 7, 9, 11, 19: task scheduler, Python distributed compute, parallel test scheduling
- projects.docx, pp. 14–17: concurrency and distributed fundamentals

## Prerequisites
Basic Python/Go, networking and databases.

## Technology stack
- Python, ZeroMQ or gRPC, PostgreSQL or SQLite for initial durable queue
- Go or Python workers, priority queue, heartbeat/lease protocol, idempotency
- Prometheus/Grafana, structured logs; GitHub Actions

## Proposed architecture
Client submits jobs to a coordinator; a persistent queue stores state. Workers advertise capacity and acquire leases. Heartbeats extend leases, expired leases trigger bounded retries, and completion results are recorded by stable job ID.

## Implementation checklist
- [ ] Define job schema, priority/fairness requirements, resources and state machine.
- [ ] Implement API for submit, status, cancel and result retrieval.
- [ ] Build queue with bounded concurrency, priorities, worker capacity and backpressure.
- [ ] Implement worker heartbeats, lease expiration, retry/backoff and duplicate-safe completion.
- [ ] Run sample data-parallel workloads such as image processing or Monte Carlo simulation.
- [ ] Add durable coordinator recovery and structured logs containing job/worker IDs.
- [ ] Expose queue depth, age, duration, throughput, failures and worker utilization.
- [ ] Document ordering/consistency semantics; optionally add coordinator failover after single-coordinator behavior is reliable.

## Performance, reliability and validation
- [ ] Run identical workloads across 1, 2 and 4 workers; measure throughput and scaling efficiency.
- [ ] Test worker loss, partition/timeout, coordinator restart and duplicate delivery; show no silently lost jobs.
- [ ] Simulate thousands of queued jobs with bounded resource use.
- [ ] Check fairness under mixed priorities, and compare optimization against a measured baseline (40% throughput gain is a stretch target, not an assumption).

## Learning outcomes
- Distributed coordination, scheduling, concurrency, queues, leases, retries and idempotency.
- Data-parallel computation, observability and system-design trade-offs.

## Deliverables
- [ ] Coordinator/worker source, workload generator, schema and state-machine diagram.
- [ ] Failure-test suite, dashboard and scaling report.

## Scope and constraints
Start locally with three processes or containers. At-least-once execution is acceptable if tasks are idempotent; do not promise exactly-once side effects.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
