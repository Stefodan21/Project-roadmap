# MicroVM Isolation for Multi-Tenant Workloads

## Objective
Build a controlled microVM lifecycle API that starts and stops trusted agent workloads with distinct resource policies and network boundaries, then compare it with ordinary container isolation.

## Source coverage
- projects.docx, pp. 3, 8–9: KVM/ESXi/Hyper-V and multi-tenant agent isolation
- goasl.docx, pp. 1–3: Linux infrastructure and virtualization integration

## Prerequisites
Linux sandbox runtime is useful but not mandatory.

## Technology stack
- Go or Python control API, Linux KVM/QEMU; Firecracker if hardware supports it
- cgroups, TAP/network namespaces, virtual disk images, cloud-init
- Docker as comparison; Prometheus/Grafana, perf, iperf3
- Optional VMware ESXi or Hyper-V comparison where licensed/available

## Proposed architecture
A host-side controller maintains workload metadata and creates isolated microVMs with dedicated disk/state, CPU/memory settings and private networking. A guest agent reports job status and health. The host enforces quotas and cleanup.

## Implementation checklist
- [ ] Verify KVM/nested virtualization availability and create a known-good VM image.
- [ ] Write an API to create, start, stop, list and delete microVMs; implement safe lifecycle transitions.
- [ ] Assign vCPU, RAM, storage and network policies per workload; build a private bridge/namespace lab.
- [ ] Send a trusted job through a guest agent API; return logs and status.
- [ ] Implement cleanup after failed launch, guest timeout and controller restart.
- [ ] Add resource and VM health metrics and benchmark against a container running the same workload.
- [ ] Study an alternative hypervisor and document its VM, storage and networking model.

## Performance, reliability and validation
- [ ] Measure boot-to-ready, memory overhead, CPU throughput and network RTT for VM versus container.
- [ ] Test workload timeout, guest crash and host resource exhaustion using bounded load.
- [ ] Confirm one lab guest cannot reach a prohibited test network or another tenant's storage through intended controls.
- [ ] Verify cleanup of disks/processes/tap interfaces; document limitations rather than claiming production isolation.

## Learning outcomes
- Hypervisor/KVM internals, virtual networking/storage and microVM lifecycle.
- Isolation trade-offs, resource quotas, state reconciliation and failure recovery.

## Deliverables
- [ ] VM images/configuration recipes, controller/agent source, test fixtures and architecture diagram.
- [ ] MicroVM versus container benchmark and security/operational limitations.

## Scope and constraints
Hardware virtualization is required for meaningful KVM performance. Use emulation as a functional fallback and label results. Do not expose the API publicly or run arbitrary untrusted code.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
