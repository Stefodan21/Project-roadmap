# xv6 Operating Systems & Memory Lab

## Objective
Build a small set of OS experiments in C and xv6 that expose how processes, memory, scheduling, and concurrency actually work. Use a platform where modifying OS behavior is low risk.

## Source coverage
- LINUX KERNEL LEARNING OUTLINE.docx, phases 1–2
- projects.docx, pp. 14–15: OS fundamentals and systems programming

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- C, GCC/Clang, Make, GDB
- xv6 (RISC-V), QEMU, POSIX threads
- User-space C test harness; Git

## Proposed architecture
Run xv6 in QEMU with a reproducible disk image and serial console. Keep OS modifications separate from a host-side benchmark suite containing allocator, paging simulator, and synchronization exercises.

## Implementation checklist
- [ ] Practice pointers, structs, ownership, memory safety, CPU architecture, interrupts and system calls.
- [ ] Build and boot xv6; trace a system call from user mode into the kernel and back.
- [ ] Implement a small syscall with argument validation and a user-space test.
- [ ] Add an experimental round-robin or priority scheduling policy and inspect context switches.
- [ ] Implement or extend a user-space malloc/free allocator; test fragmentation and invalid usage.
- [ ] Build a paging/TLB simulator; model hits, misses, page faults and replacement policies.
- [ ] Build a bounded multithreaded queue using locks/condition variables; optionally compare a correctly synchronized lock-free version.
- [ ] Inspect xv6 file-system operations and inode/block allocation; add a small file-system test.
- [ ] Document process states, address translation, scheduling and synchronization trade-offs.

## Performance, reliability and validation
- [ ] Run xv6 regression tests and confirm the modified kernel still boots.
- [ ] Compare scheduling fairness, latency and throughput under repeatable workloads.
- [ ] Measure allocator fragmentation and allocation latency; test leaks and boundary cases.
- [ ] Compare paging policies on identical synthetic traces; report fault counts.
- [ ] Exercise concurrency under contention and confirm no lost/duplicated work.

## Learning outcomes
- C and pointer discipline; CPU/memory/interrupt fundamentals.
- System calls, process lifecycle, thread synchronization and virtual memory.
- Scheduling fairness, TLB/page faults, filesystem basics and reproducible testing.

## Deliverables
- [ ] xv6 patches, user-space utilities, C test harnesses and QEMU run instructions.
- [ ] Architecture diagrams for syscall and memory flows, benchmark report and lessons learned.

## Scope and constraints
Keep this as an educational OS, not a production kernel replacement. Implement one scheduling change first; advanced filesystem changes and lock-free structures are stretch work.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
