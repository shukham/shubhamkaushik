---
layout: page
title: Tectonic
description: "A benchmarking system for key-value stores: a Rust workload generator, a unified multi-database execution layer, and an LLM-powered frontend that lets you describe a workload in plain English."
img: assets/img/tectonic.png
importance: 1
category: Published
year: 2026
related_publications: ott2025tectonic, chanda2026texbench, kaushik2026texbenchllm
---

Benchmarking a key-value store should be straightforward — run a workload, measure throughput and latency, compare. In practice it is not, and the gap between benchmark results and production behavior is wide enough that it routinely leads engineers to the wrong configuration choices.

The root problem is that existing benchmarks — YCSB, KVBench, db_bench — model a world that does not exist. They generate static workloads: a fixed mix of operations, randomly distributed keys, and one database at a time. Real production traffic shifts over time (write-heavy on ingest, read-heavy on serving), uses structured keys with skewed access patterns (tenant IDs, user prefixes, timestamps), and is never purely one operation type. Benchmarking against a static workload measures how a system handles a scenario that will never appear in production.

## Building a Workload Generator

The first step was to build a workload generator that could actually model these properties. We wrote **Tectonic** in Rust — a deliberate choice for throughput and memory efficiency, since the generator itself should never become the bottleneck in a benchmark.

The core abstraction is a *workload specification*: a JSON file that describes the workload as a hierarchy of *sections* (isolated key spaces) and *groups* (interleaved operation sets). This gives precise control over when operations share keys and when they don't, which matters enormously for modeling multi-tenant systems where different tenants have separate key ranges.

A three-phase workload — write-heavy preload, read-heavy serving, mixed range-query and update phase — looks like this:

```json
"sections": [
  { "groups": [{ "inserts": { "op_count": 900000 }, "point_queries": { "op_count": 100000 } }] },
  { "groups": [{ "inserts": { "op_count": 100000 }, "point_queries": { "op_count": 900000 } }] },
  { "groups": [{ "range_queries": { "op_count": 500000 }, "updates": { "op_count": 100000 } }] }
]
```

No code changes required to shift the workload composition. The key generator supports uniform random strings, fixed constants, structured composite keys (e.g., `usertable:user1234`), weighted mixes, and hot-range distributions that bias access toward specific prefixes — the kind of skew that shows up in production but never in YCSB.

Tectonic achieves **2× higher throughput** than YCSB and KVBench and uses **up to 84% less memory** during generation, which matters when running long benchmark suites where the generator itself can become a confounding factor.

## Growing into a Framework

A workload generator solves half the problem. The other half is execution: running the same workload against multiple storage engines and ensuring the results are actually comparable. This is where existing tools fall apart. Each database has its own driver, its own benchmark harness, and its own configuration surface. Comparing RocksDB and Cassandra against the "same" YCSB workload means running two different tools with two different client implementations — and hoping the differences don't matter.

**Tectonic+** separates generation from execution at the protocol level. The `generate` command produces a reproducible workload file from a spec. The `execute` command replays that exact file against any supported backend. The same bytes, in the same order, against every engine. This is a property that YCSB cannot guarantee.

The database layer is a unified abstraction that currently supports RocksDB, Apache Cassandra, Redis, and ScyllaDB, compiled in as optional features. Adding a new backend means implementing a small trait — the workload execution logic does not change.

## Comparing Engines in Plain English

The last friction point is configuration: writing a workload specification by hand requires understanding the JSON schema, the key generator options, and how sections and groups interact. For users who just want to know how their system handles a particular access pattern, this is too high a bar.

**TexBench** wraps the full Tectonic+ stack behind a natural language interface. Describe the workload in plain English — "a write-heavy preload followed by read-heavy serving with skewed key access" — and TexBench calls an LLM to translate it into a Tectonic spec, then benchmarks every selected database against that spec in parallel, side by side.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.html path="assets/img/texbench_architecture.png" title="TexBench architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">TexBench compiles a natural-language workload description into a Tectonic specification and benchmarks it against multiple key-value stores side by side.</div>

The LLM-assisted spec generation is **16.7× faster** than prompting an LLM to write a spec directly, because TexBench uses structured prompting against the Tectonic schema rather than generating free-form JSON from scratch. The result is a spec that can be inspected, versioned, and replayed — not a black box.
