# GPU Compute Infrastructure & Performance Lab

## Objective
Provision a GPU-capable Linux environment, understand host-to-device transfer and workload placement, and run a repeatable monitored CPU/GPU comparison.

## Source coverage
- goasl.docx, pp. 2–3: GPU administration, CUDA/ROCm, Kubernetes, GPU monitoring
- projects.docx, pp. 10–13, 16–17: CUDA, GPU throughput and scientific/ML workloads

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- Linux, NVIDIA drivers/CUDA or AMD ROCm on supported hardware
- C/C++ CUDA or supported ROCm/HIP equivalent, Python/PyTorch or TensorFlow
- Docker, Kubernetes device plugin/operator appropriate to hardware, Helm
- nvidia-smi/DCGM exporter or supported AMD tools, Prometheus/Grafana
- Terraform/Ansible for optional cloud provisioning

## Proposed architecture
Host inventory detects and configures accelerators; a containerized benchmark and ML inference workload run directly and in Kubernetes. Prometheus collects device/utilization metrics, and the host-side harness measures total execution and transfer time.

## Implementation checklist
- [ ] Inventory actual hardware/driver support; build a reproducible driver/toolkit installation with rollback.
- [ ] Implement GPU matrix multiplication, convolution or small scientific workload; create CPU reference with correctness checks.
- [ ] Measure host/device memory transfer and kernel runtime independently; study blocks/threads and memory access.
- [ ] Run a small GPU-accelerated ML inference workload using PyTorch/TensorFlow.
- [ ] Containerize the workload and verify device visibility in a supported Docker runtime.
- [ ] Integrate GPU resources into Kubernetes using the appropriate device plugin; request GPUs and inspect workload placement.
- [ ] Build dashboards for utilization, memory use, temperature and errors where exposed.
- [ ] Automate provisioning and validate environment dependencies; optionally compare AWS/Azure GPU VM cost.
- [ ] Study NUMA/PCIe locality and GPU scheduling; optionally implement a small job-dispatch runtime.

## Performance, reliability and validation
- [ ] Check numerical correctness against CPU results.
- [ ] Measure end-to-end latency, computation throughput, transfer cost and peak memory over multiple input sizes.
- [ ] Compare CPU/GPU across identical tasks; include warm-up, transfer and compilation overhead.
- [ ] Test resource requests, unavailable GPU scheduling and recovery after controlled job termination.
- [ ] Run GPU tests only on compatible hardware and report limitations.

## Learning outcomes
- GPU administration, device/runtime setup, CUDA/ROCm architecture and acceleration trade-offs.
- Container passthrough, GPU-aware orchestration, monitoring and throughput tuning.

## Deliverables
- [ ] Provisioning checklist, workload code and Docker/Kubernetes configs.
- [ ] Dashboard, correctness tests and CPU/GPU comparison report.

## Scope and constraints
Use a supported AMD or NVIDIA device if available. Otherwise use CPU-only development and defer hardware benchmarks; optional cloud GPU time can be expensive. No claim that AMD hardware can run CUDA directly.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
