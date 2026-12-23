# PCIe, SmartNIC & FPGA Acceleration Study

## Objective
Study how hardware-adjacent data movement and offload can reduce CPU work and affect latency, using software simulation first and real devices only when available.

## Source coverage
- projects.docx, pp. 1–2: PCIe latency, FPGA/SmartNIC SDK simulation and packet offload
- goasl.docx, pp. 1–3, 5: FPGA, SmartNICs, offloading, GPU locality and low-latency environments

## Prerequisites
Low-Latency Market Data Lab and Linux Performance Engineering Lab.

## Technology stack
- Linux, C/C++ or Go boundary harness, perf, lspci/sysfs, ethtool
- Packet-processing test workload and software reference model
- Vendor SDK/sample simulations (e.g. supported NVIDIA/Mellanox or AMD/Xilinx toolchains)
- Optional PCIe-capable GPU/NIC and supported accelerator development environment

## Proposed architecture
Synthetic packet stream -> CPU reference parser/filter -> simulated or supported offload pipeline -> result verifier. Separate PCIe transfer/host-device benchmark measures data movement using a supported device when actually present.

## Implementation checklist
- [ ] Inspect PCIe device topology, link speed/width, NUMA locality and driver details on available hardware.
- [ ] Build a deterministic CPU packet parser/filter and create synthetic test vectors.
- [ ] Implement a software model of a simple offloaded operation; verify outputs equal the CPU reference.
- [ ] Study queue descriptors, DMA, batching and interrupt versus polling behavior at a conceptual level.
- [ ] Run an appropriate vendor-supported simulator/sample if available; document exactly which behaviors it models.
- [ ] Benchmark host-device transfer using a supported NIC/GPU/accelerator; vary payload size and placement.
- [ ] Evaluate NIC offload features and CPU cost on a lab device; optionally validate equivalent FPGA/SmartNIC workflow if hardware is available.
- [ ] Produce a design trade-off note on when hardware acceleration is worth complexity.

## Performance, reliability and validation
- [ ] Verify correctness against reference vectors before discussing performance.
- [ ] Measure observed CPU cost, throughput and latency for CPU versus available offload paths.
- [ ] Record actual device, link topology and test method; identify time spent in transfers versus computation.
- [ ] If only software simulation is possible, report functional correctness and simulation timing separately and do not claim actual PCIe/FPGA latency or CPU savings.

## Learning outcomes
- PCIe/NUMA topology, DMA concepts, device queues, batching and hardware offload.
- Hardware/software performance boundaries and disciplined evidence reporting.

## Deliverables
- [ ] Topology diagram, reference model, test vectors, optional vendor sample notes and measured results.
- [ ] Acceleration suitability/limitations report.

## Scope and constraints
This is a hardware-awareness extension, not a hardware purchase requirement. Vendor SDK compatibility and physical availability determine what can actually be measured.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
