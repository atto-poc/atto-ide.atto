# atto-ide.atto

Atto desktop IDE that integrates existing semantic indexing, coverage, debugger and profiler tools.
Please see https://github.com/atto-studio which is written mostly in Rust - whereas atto-ide.atto is in atto!

## Proof of concept

Open a project, navigate to a symbol and inspect a test run using shared tool evidence.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Edit a fixture project and show refreshed diagnostics and symbol references.

### Architecture
- document model
- compiler adapter
- index client
- diagnostics view

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Diagnostics tied to document revision; stale results never presented as current.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Workspace actor, AttoIndex adapter, diagnostics store, editor/LSP adapter. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Start with synthetic workspace and source edits, use revision-tagged compiler/index results and cancel stale work; link debugger/profiler only via documented interfaces.

### Executable acceptance workload
Edit file while old diagnostic request runs, verify only current revision displayed; compare symbol lookup to clean index.

### Formal obligations
Revision consistency, stale result rejection and workspace isolation. Document bounds, assumptions and counterexamples.

### Benchmark
Diagnostic latency, incremental work and memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
