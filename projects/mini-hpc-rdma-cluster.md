# Mini-HPC Cluster with RDMA & MPI

## Objective
Build a small scientific-computing cluster and measure how scheduling, network communication and parallel execution affect workload completion.

## Source coverage
- projects.docx, pp. 10–13: HPC, SoftRoCE/InfiniBand, Slurm/PBS, MPI, hybrid cloud HPC
- goasl.docx, pp. 2–3: GPU and HPC infrastructure

## Prerequisites
Linux fleet/network fundamentals; Parallel Storage Lab helpful.

## Technology stack
- Linux 2–3 nodes, Slurm (or PBS), OpenMPI or MVAPICH
- SoftRoCE (RXE) where supported, or physical InfiniBand/RDMA; TCP baseline
- C/Python MPI workloads, iperf3, RDMA test tools, Prometheus/Grafana
- Optional Terraform/Ansible and AWS/Azure hybrid extension

## Proposed architecture
Head/controller node -> compute nodes via a private network. Shared workload inputs and results use a small NFS or storage service. Slurm allocates jobs, MPI workers exchange messages, and monitoring records CPU/network/scheduler behavior.

## Implementation checklist
- [ ] Provision Linux nodes, hostname/IP configuration, synchronized clocks and shared storage.
- [ ] Install and configure Slurm scheduler and worker daemon; define partitions and resource rules.
- [ ] Implement or adapt a small MPI workload (matrix operation or simulation).
- [ ] Run TCP-based MPI tests and record single-node/multi-node scaling.
- [ ] Configure SoftRoCE on compatible virtual/physical interfaces; verify connectivity and measure RDMA-style communication.
- [ ] Compare standard TCP and supported RDMA paths while explaining emulation versus physical offload.
- [ ] Add job queue and node resource monitoring; simulate worker failure and document restart behavior.
- [ ] Optional: use Terraform/Ansible for CPU/GPU nodes across AWS and Azure, manage supported nodes with Azure Arc, compare independent versus cross-cloud execution.

## Performance, reliability and validation
- [ ] Measure message latency/bandwidth, job wait/run time, speedup and parallel efficiency across node counts.
- [ ] Compare RDMA/TCP using equivalent payload sizes and clearly identify software versus hardware.
- [ ] Record placement, CPU affinity and storage/network bottlenecks.
- [ ] For a funded cloud extension, compare cost per completed job, inter-region/cross-cloud latency and scaling.

## Learning outcomes
- HPC scheduling, MPI, RDMA, distributed-memory workloads and scaling methods.
- Network and storage bottlenecks, compute topology and cost trade-offs.

## Deliverables
- [ ] Cluster configs, workload source, benchmarking scripts, topology and scaling report.

## Scope and constraints
SoftRoCE is a functional learning substitute, not proof of InfiniBand or SR-IOV performance. Use small CPU-only workloads first; real GPU/RDMA nodes are optional and paid.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
