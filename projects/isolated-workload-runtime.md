# Go/Linux Sandbox Runtime with Snapshot & Recovery

## Objective
Implement a small workload runner that launches isolated jobs, enforces resource limits, detects crashes and restores recoverable application state.

## Source coverage
- projects.docx, p. 7: sandbox runtime, snapshot/recovery, eBPF, namespaces/cgroups, custom workload scheduler
- projects.docx, pp. 13–15: process supervisor, shared memory and semaphores
- LINUX KERNEL LEARNING OUTLINE.docx, phases 1–4: processes, signals and Linux subsystems

## Prerequisites
xv6/OS fundamentals and Linux process administration.

## Technology stack
- Go, Linux process APIs, namespaces, cgroups v2, signals
- OCI concepts, optional rootless runtime primitives, eBPF/perf
- SQLite or local state files; optional CRIU as an isolated experiment

## Proposed architecture
CLI/API -> bounded scheduler -> isolated process supervisor -> per-job cgroup and logs. Checkpoints contain application-defined state; filesystem/state snapshots are separate from optional process checkpoint/restore.

## Implementation checklist
- [ ] Design job spec, lifecycle states, job ID, timeout and resource policies.
- [ ] Launch test processes with controlled namespaces, filesystem access, credentials, and cgroup CPU/memory limits.
- [ ] Implement signal handling, cancellation, child reaping and bounded crash restart with backoff.
- [ ] Add a priority queue and fair scheduling among jobs; record queue and execution latency.
- [ ] Implement atomic application checkpoints and restore them after restart.
- [ ] Add a separate C/POSIX example using shared memory and semaphores to study IPC.
- [ ] Expose runtime metrics and use perf/eBPF to investigate startup or scheduling hotspots.
- [ ] Optional: evaluate CRIU on supported workloads; explicitly distinguish application checkpointing from full process restoration.

## Performance, reliability and validation
- [ ] Measure cold/warm launch latency, throughput and peak resource use; test the source document's <20 ms target only as a stretch benchmark.
- [ ] Kill a controlled workload and demonstrate state restoration; test corrupt checkpoint handling.
- [ ] Verify orphan cleanup, timeout behavior, resource enforcement and queue fairness.
- [ ] Run concurrent jobs; record where bottlenecks move as job count grows.

## Learning outcomes
- Linux process management, namespaces, cgroups, resource isolation and IPC.
- Go concurrency, scheduling and failure recovery.
- Profiling and state consistency under crashes.

## Deliverables
- [ ] Runtime source, CLI/API examples, test workloads and lifecycle diagram.
- [ ] Startup/recovery benchmark report and failure runbook.

## Scope and constraints
This is a learning runtime, not a hardened security sandbox. Run trusted test workloads in a disposable VM. Use established sandboxing for any untrusted code. The <20 ms target is not a promised measurement.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
