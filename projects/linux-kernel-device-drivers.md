# Linux Kernel Build, Drivers & Debugging

## Objective
Build a real Linux kernel in a disposable VM, extend it with a small driver, and learn the development and debugging workflow used by kernel engineers.

## Source coverage
- LINUX KERNEL LEARNING OUTLINE.docx, phases 3–5
- projects.docx, pp. 2, 8, 10, 13: custom kernel and modules
- goasl.docx, pp. 1, 3: Linux internals, C/C++ and debugging

## Prerequisites
xv6 Operating Systems & Memory Lab or equivalent C and OS familiarity.

## Technology stack
- Linux kernel source, C, Kbuild/Kconfig, Git
- QEMU/KVM, serial console, GDB/kgdb, ftrace, perf
- io_uring (user-space comparison), Rust for Linux (optional when supported)

## Proposed architecture
A Linux development VM builds and boots a custom kernel. An out-of-tree character-device module exposes a controlled buffer to a user-space test client. Additional experiments explore block/network driver interfaces without replacing a production device driver.

## Implementation checklist
- [ ] Build a baseline kernel with a saved configuration; boot it using a VM snapshot.
- [ ] Configure a custom kernel; document version, patches and configuration differences.
- [ ] Inspect scheduler, memory management, VFS, and networking subsystem entry points.
- [ ] Write hello-world and character-device modules with open/read/write/release behavior.
- [ ] Implement locking, safe user/kernel data copying, error handling, and clean unload.
- [ ] Study a simple block and virtual network driver; optionally experiment with a RAM-backed or virtual device in the VM.
- [ ] Trace syscalls and kernel events with ftrace and perf; practice kgdb using a separate debug VM.
- [ ] Compare a controlled synchronous I/O workload with io_uring.
- [ ] Read kernel coding-style and contribution guidance; create a documentation or small tested patch, and practice a review-ready commit series.
- [ ] Optional: evaluate Rust for Linux using a supported kernel configuration and a minimal module.

## Performance, reliability and validation
- [ ] Verify successful boot, module insertion/removal, and correct behavior with concurrent clients.
- [ ] Test invalid lengths, failed allocation paths and unload behavior.
- [ ] Capture and explain a trace from a reproducible bug; record root cause and fix.
- [ ] Benchmark sync versus io_uring with identical workloads and queue depths.
- [ ] Run available static analysis/build checks; preserve a rollback/recovery runbook.

## Learning outcomes
- Linux kernel configuration and compilation; process, VM, VFS and networking internals.
- Driver lifecycle, kernel locking, user/kernel boundaries and debugging.
- Patch submission practices, Git history, LKML review etiquette and reproducibility.

## Deliverables
- [ ] Kernel configuration and patch series; module source and test client.
- [ ] Build/boot guide, traces, benchmark data and a documented bug fix.
- [ ] A review-ready patch; actual upstream submission is optional.

## Scope and constraints
Use isolated VMs and snapshots, not your daily driver. Do not try to replace the core production scheduler with a loadable module. In-tree scheduler experiments belong on a separate kernel branch.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
