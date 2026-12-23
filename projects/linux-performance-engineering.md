# Linux Bare-Metal Performance Engineering Lab

## Objective
Investigate Linux latency and throughput bottlenecks using repeatable experiments, then apply targeted tuning and quantify the trade-offs instead of relying on tuning folklore.

## Source coverage
- projects.docx, pp. 1–4, 8–10: NUMA, PREEMPT_RT, IRQ, CPU tuning
- goasl.docx, pp. 1–4: performance, sysctl, tracing and low-latency fundamentals
- LINUX KERNEL LEARNING OUTLINE.docx, phases 3–4: scheduler, eBPF and perf

## Prerequisites
Linux Kernel Build, Drivers & Debugging (or Linux administration and basic tracing).

## Technology stack
- Linux (RHEL-family or Ubuntu/Debian), custom/PREEMPT_RT kernel
- numactl, taskset, chrt, cyclictest, stress-ng, sysctl, hugepages
- perf, sar, htop, strace, lsof, ftrace, bpftrace/eBPF, journalctl
- Prometheus/node_exporter, Grafana, Ansible, Python/Bash

## Proposed architecture
A dedicated test host or VM runs CPU, scheduling, memory and I/O workloads while a second node collects metrics. Versioned Ansible profiles apply one tuning change at a time and restore the baseline.

## Implementation checklist
- [ ] Capture baseline kernel, CPU topology, firmware, interrupts, power governor and memory information.
- [ ] Measure syscall latency, CPU use, scheduler latency, memory locality and I/O throughput.
- [ ] Compare pinned versus unpinned tasks; test NUMA-local versus remote memory on available hardware.
- [ ] Compare standard and PREEMPT_RT kernels using cyclictest while applying controlled background load.
- [ ] Experiment with CPU isolation (isolcpus/nohz_full/rcu_nocbs), IRQ affinity and hugepages.
- [ ] Compare governor and power-state settings; review SMT/BIOS settings only on authorized hardware with rollback.
- [ ] Use journalctl, strace, lsof, perf, ftrace and eBPF to attribute a real bottleneck.
- [ ] Automate configuration and rollback with Ansible; publish Grafana panels and raw results.
- [ ] Optional: investigate a kernel scheduler change in a separate test kernel or a user-space FIFO/CFS-inspired comparison.

## Performance, reliability and validation
- [ ] Capture p50/p95/p99 and maximum latency, throughput, CPU utilization and context switches across repeated trials.
- [ ] Control workload, warm-up, duration, CPU placement and thermal conditions; report variance.
- [ ] Compare each tuning change against baseline; include effects on fairness, throughput and power.
- [ ] Create an incident from a deliberately CPU-constrained lab process and diagnose it from logs/traces.
- [ ] If NUMA/SMT/firmware control is unavailable in VMs, mark those measurements unavailable; do not extrapolate bare-metal results.

## Learning outcomes
- Scheduling, interrupt handling, NUMA, hugepages and CPU isolation.
- Real-time versus throughput-oriented kernel trade-offs.
- Evidence-based kernel tuning, production-style debugging and automation.

## Deliverables
- [ ] Ansible tuning profiles, rollback playbook, workload scripts and Grafana dashboard.
- [ ] Baseline versus tuned benchmark report, hardware configuration and troubleshooting case study.

## Scope and constraints
Start with a Linux VM. Bare-metal timing results require suitable hardware; a 30% latency reduction is only a hypothesis to test, never a preclaimed result.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
