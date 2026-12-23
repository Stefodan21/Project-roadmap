# UEFI Boot Validation & Automated Test Platform

## Objective
Build an automated virtual-machine boot-test system that detects firmware regressions, records structured results and produces reports an engineer can diagnose without guessing.

## Source coverage
- projects.docx, pp. 18–19: UEFI test runner, SQL API, scheduler, communication and collaboration
- projects.docx, p. 1: BIOS/UEFI hardware lab
- goasl.docx, pp. 1, 5: BIOS troubleshooting and enterprise documentation

## Prerequisites
None beyond basic Linux and Git familiarity.

## Technology stack
- Python, Bash, QEMU, OVMF/UEFI, serial console
- FastAPI, PostgreSQL, SQL, configurable worker pool
- pytest, GitHub Actions, Docker for supporting API/database where appropriate

## Proposed architecture
Python CLI launches a VM from a versioned build/image, watches for serial boot milestones, captures logs, enforces a timeout and reports a result. Worker pool submits results to a FastAPI/PostgreSQL service with build/test/run entities and searchable failure history.

## Implementation checklist
- [ ] Boot a known-good Linux VM using OVMF; identify expected milestones from serial logs.
- [ ] Produce a controlled failing boot configuration and capture the divergent point; restore the known-good config.
- [ ] Write a Python test runner with timeouts, cleanup, meaningful exit codes and saved logs.
- [ ] Design PostgreSQL schema for firmware builds, configurations, test cases, runs and outcomes.
- [ ] Implement FastAPI endpoints for recording and querying results, including tests that first fail after a given build.
- [ ] Add queued parallel VM runs with configurable 1, 2 and 4 workers and resource caps.
- [ ] Add CI for runner unit tests, schema/API tests, and optional VM boot tests on a compatible runner.
- [ ] Write a one-page design explanation covering flaky tests, retry policy and build-blocking failures.
- [ ] Ask a partner (or independently repeat a blinded diagnosis) to troubleshoot using only the report; improve the report based on feedback.

## Performance, reliability and validation
- [ ] Prove successful boot and intentional failure are distinguished and repeatable.
- [ ] Verify a timed-out run terminates the VM and records firmware/build ID, VM config, last milestone and diagnostic logs.
- [ ] Check regression query against seeded SQL test data.
- [ ] Measure test throughput, p95 queue wait and CPU/RAM with 1, 2 and 4 workers.
- [ ] Compare original versus improved failure report and state which details enabled diagnosis.

## Learning outcomes
- BIOS/UEFI boot process, VM automation, Linux shell and Python tooling.
- API/schema design, SQL, concurrent test execution and scaling.
- Design communication, PR review and hardware/software collaboration.

## Deliverables
- [ ] Runner CLI, API, database schema, CI tests, boot logs and worker benchmark.
- [ ] Design proposal, sample PR review, before/after incident report and troubleshooting walkthrough.

## Scope and constraints
Use QEMU/OVMF and disposable disk images. Do not change or flash the firmware of your personal machine for this project. Hardware firmware validation is a distinct follow-on.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
