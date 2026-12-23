# Crash-Consistent Storage Engine with WAL & Snapshots

## Objective
Build a small durable key-value database and prove recovery behavior after simulated interruption. Focus on persistence guarantees, buffering and measurable I/O behavior.

## Source coverage
- projects.docx, p. 7–8: durable state engine, WAL, snapshots, page caching
- projects.docx, pp. 14–17: filesystem, memory and database fundamentals

## Prerequisites
C/Go file handling, Linux OS fundamentals and basic data structures.

## Technology stack
- Go or C/C++, append-only files, checksums, fsync/atomic rename
- In-memory index or page cache; optional mmap comparison
- fio for device baseline, perf/iostat, automated tests

## Proposed architecture
Client API -> in-memory index -> write-ahead log -> snapshot/compaction files. Each committed record has a checksum and ordering information; startup loads a validated snapshot then replays the remaining log.

## Implementation checklist
- [ ] Define record format, transaction/durability semantics and acknowledgement point.
- [ ] Implement put/get/delete with an index and checksummed append-only WAL.
- [ ] Implement replay, handling incomplete final records and reporting invalid/corrupted records.
- [ ] Add point-in-time snapshots with safe publication and a compaction strategy.
- [ ] Compare buffered writes versus explicit sync policies without overstating durability.
- [ ] Add page-cache or index-memory limits and expose operation metrics.
- [ ] Use fault injection and a deterministic test harness to interrupt writes at chosen stages.

## Performance, reliability and validation
- [ ] Verify acknowledged durable records survive controlled kill/restart in supported test conditions.
- [ ] Corrupt a test log or truncate its tail; confirm recovery semantics are documented and tested.
- [ ] Measure p50/p95/p99 read/write latency, throughput and recovery time at different store sizes.
- [ ] Report sync-policy performance/durability trade-offs, including degraded I/O behavior.
- [ ] Compare snapshot/replay performance; test the source's 30% improvement only as a hypothesis.

## Learning outcomes
- Database storage internals, WAL, crash consistency, filesystem cache and indexing.
- Fault injection, benchmarking, durability/correctness trade-offs.

## Deliverables
- [ ] Storage engine source, record-format specification, recovery tests, benchmark plots and CLI demo.

## Scope and constraints
Use disposable directories and synthetic data. Process-kill experiments do not prove safety under real power loss. This is not a production database.

## Definition of done
Complete the core checklist, commit the implementation and reproducible setup, and publish actual test results (including failures and limitations). Mark optional work explicitly as completed, deferred, or blocked; do not claim unmeasured improvements.
