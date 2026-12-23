# Parallel Storage, Filesystem & NAS Benchmark Lab

## Objective
Explore the performance and resilience of local and distributed storage under controlled workloads, from RAID and filesystems through a small parallel-storage cluster.

## Source coverage
- projects.docx, pp. 1–3, 8–9, 12: direct I/O, RAID, NAS, Ceph/GlusterFS/BeeGFS and fabric benchmarking
- goasl.docx, pp. 1–3: NFS, filesystem tuning and performance

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- Linux VMs/disposable disks, mdadm, ZFS, XFS, ext4
- OpenMediaVault or Rockstor (NAS); NFS
- Ceph, GlusterFS or BeeGFS (choose one primary); fio, iostat, blktrace
- iperf3, netperf/qperf, Prometheus/Grafana, optional SoftRoCE/RDMA

## Proposed architecture
Start with a single node and test disks for filesystem/RAID experiments; add three virtual storage nodes or dedicated hardware with a separate client and isolated storage network.

## Implementation checklist
- [ ] Create dedicated loopback/virtual disks and record storage media, kernel and filesystem versions.
- [ ] Compare ext4/XFS/ZFS under equivalent sequential/random and small-file/metadata workloads.
- [ ] Compare RAID 0/1/5/10 where safe and feasible; model usable capacity and fault tolerance.
- [ ] Benchmark direct I/O versus buffered I/O and alignment; separately investigate hugepage effects on an application buffer.
- [ ] Deploy a small NAS and configure a private NFS share; document access/permissions.
- [ ] Deploy one distributed storage backend with replication; configure client access.
- [ ] Run parallel read/write and metadata benchmarks; compare scaling with clients.
- [ ] Model fast-fabric topology (10/25/40/100GbE) and optionally compare SoftRoCE or actual RDMA where supported.
- [ ] Document replication, failure detection, rebalancing and recovery behavior.

## Performance, reliability and validation
- [ ] Use fio with recorded block sizes, access patterns, queue depths and repeat counts; report IOPS, bandwidth and p95/p99 latency.
- [ ] Compare degraded/rebuild performance after safe removal of a virtual test disk or node.
- [ ] Measure sequential/random and metadata workloads without conflating cache effects, network bottlenecks or replication settings.
- [ ] Capture network throughput and storage CPU usage; test one optimization and compare with baseline.

## Learning outcomes
- Filesystem internals, RAID, caching and direct I/O.
- Distributed storage, durability/availability, high-speed fabrics and performance methodology.

## Deliverables
- [ ] Storage topology, deployment scripts, fio job files, raw measurements and benchmark report.
- [ ] Documented failure/rebuild demonstration and storage-selection trade-offs.

## Scope and constraints
Never format or detach production/host disks. Synthetic scale models do not demonstrate real petabyte capacity. ZFS and some storage platforms require compatible resources; compare alternatives selectively.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
