# Embedded Firmware & Real-Time Systems Lab

## Objective
Implement a small real-time sensor and control workload that demonstrates timing, interrupts, task priorities and hardware-style I/O without requiring a physical board initially.

## Source coverage
- projects.docx, pp. 14, 16: FreeRTOS, simulated board/driver, timing and scheduling
- LINUX KERNEL LEARNING OUTLINE.docx, phases 1 and 4: hardware architecture, interrupts and drivers

## Prerequisites
C basics and OS scheduling familiarity.

## Technology stack
- C, FreeRTOS, QEMU supported board target/toolchain
- Optional STM32/ESP32, STM32CubeIDE/ESP-IDF, UART/SPI/I2C
- Serial output, timing instrumentation, automated host-side tests

## Proposed architecture
Emulated or physical microcontroller runs periodic sensor acquisition, a queue to a processing task and a lower-priority telemetry task. A simulated peripheral generates deterministic input and fault cases; serial output reports timings.

## Implementation checklist
- [ ] Study registers, memory-mapped I/O, timer interrupts, task stacks and priorities.
- [ ] Build and boot a supported FreeRTOS demo in QEMU or on a board.
- [ ] Implement periodic task, queue/semaphore exchange and serial telemetry.
- [ ] Write a simulated driver or board-supported UART/SPI/I2C peripheral driver; handle timeouts.
- [ ] Implement a tiny priority/round-robin scheduling simulator separate from FreeRTOS.
- [ ] Add deadline counters and controlled overload; investigate priority inversion and mitigation.
- [ ] If physical hardware is available, build a sensor example and compare real timing with the emulator.

## Performance, reliability and validation
- [ ] Demonstrate task execution order, cross-task communication and deadline detection.
- [ ] Measure jitter, missed deadlines and queue depth under increasing load.
- [ ] Test missing/stuck peripheral response, timeout recovery and bounded memory use.
- [ ] Clearly distinguish emulator timing from hardware interrupt-latency evidence.

## Learning outcomes
- Embedded C, firmware, interrupt-driven design, real-time scheduling and deterministic timing.
- Driver interfaces, concurrency, instrumentation and reproducible testing.

## Deliverables
- [ ] Firmware/source, emulator or hardware setup, serial logs, test fixtures and timing report.

## Scope and constraints
A supported board target is needed for QEMU, not every STM32/ESP32 board is emulatable. Use simulated sensor inputs and avoid controlling physical equipment during timing experiments.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
