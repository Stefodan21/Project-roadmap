# Low-Latency Market Data & Network Performance Lab

## Objective
Build a synthetic market-data feed, subscriber and replay harness to study packet delivery, loss, latency, NIC behavior and kernel-bypass trade-offs on your own network.

## Source coverage
- projects.docx, pp. 1, 8–9, 12–16: packet replay, TCP/UDP, FIX, NIC tuning and sockets
- goasl.docx, pp. 1, 3, 5: IGMP, DHCP, NFS, kernel bypass, PTP, Onload/VMA

## Prerequisites
Linux Performance Engineering Lab and basic C/Go networking.

## Technology stack
- C/C++ or Go, Linux sockets, TCP/UDP, multicast/IGMP; synthetic FIX messages
- tcpdump, Wireshark, iperf3, netperf/qperf, tc netem, ethtool
- DPDK with a virtual/test interface; Onload/VMA hardware-dependent extensions
- PTP tools, Prometheus/Grafana, Python analysis

## Proposed architecture
Publisher -> isolated switch/virtual network -> subscriber -> metrics. A capture/replay harness uses synthetic traffic or your own captures. Separate TCP control and UDP feed paths; private lab namespaces/VMs prevent experiments from reaching external systems.

## Implementation checklist
- [ ] Build a TCP control service (or chat/HTTP endpoint) and UDP publisher/subscriber using sockets; define sequence numbers and packet formats.
- [ ] Add multicast membership and compare unicast/multicast delivery; configure lab DHCP, DNS, routing, firewall and an NFS share to practice foundational protocols.
- [ ] Implement a simple synthetic FIX parser and validation tests.
- [ ] Capture only authorized lab traffic; build a bounded replay tool with adjustable rates and report system response.
- [ ] Introduce controlled loss, delay, jitter and reordering using tc netem; detect sequence gaps and reconnect/recovery behavior.
- [ ] Inspect TCP slow start, UDP loss, socket buffers, and packet traces.
- [ ] Compare NIC ring sizes, interrupt coalescing, RSS/RPS/RFS, offloads, busy polling and IRQ affinity when supported.
- [ ] Run a DPDK virtual/test-interface sample and compare against normal sockets; study Onload/VMA architecture and test only when compatible hardware/software is available.
- [ ] Study PTP synchronization; use measured clock offsets for cross-host latency, or clearly label RTT instead.

## Performance, reliability and validation
- [ ] Measure messages/sec, payload throughput, p50/p95/p99 RTT or synchronized one-way latency, loss and CPU cost.
- [ ] Replay an identical synthetic trace with different rates; verify packet counts and detect drops.
- [ ] Repeat tuning experiments with hardware/driver configuration recorded; avoid conflicting changes.
- [ ] Compare DPDK and socket paths fairly with equal packet sizes and workloads; document emulation limits.
- [ ] Show alert detection and recovery for a controlled loss/jitter incident.

## Learning outcomes
- TCP/IP, sockets, multicast, DHCP, NFS, FIX message framing and network troubleshooting.
- Kernel networking path, NIC queues, hardware offloads and kernel bypass.
- Low-latency measurement methodology, clock synchronization and failure detection.

## Deliverables
- [ ] Source for publisher/subscriber, replay harness and protocol tests.
- [ ] Network diagram, packet captures from your lab, tuning configs and latency/throughput report.

## Scope and constraints
All capture and replay must stay within systems you own or are authorized to test. No live market, exchange or third-party traffic. Onload, VMA and physical PTP measurements may require dedicated NICs. DPDK virtual testing is not equivalent to hardware performance.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
