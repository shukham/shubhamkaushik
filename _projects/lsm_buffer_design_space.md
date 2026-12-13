---
layout: page
title: LearnedBuffer
description: "A systematic study of the LSM-tree in-memory buffer design space — nine implementations, 1,200+ experiments, and an adaptive buffer that switches implementations as the workload shifts."
img: assets/img/switching_buffer_card.png
importance: 1
category: Accepted
year: 2027
related_publications: chen2026lsmbufferdesign, kaushik2024lsmbuffer
---

Every read and write in an LSM-tree passes through the in-memory buffer before anything touches disk. It is the first stop for inserts, the first place checked on a point query, the structure that must be traversed on a range scan. When the buffer fills, it is sorted and flushed to storage, triggering a chain of compaction events that determines the long-term health of the tree. The buffer is not a peripheral component — it is the chokepoint.

Despite this centrality, the buffer is treated as an afterthought in most storage engine deployments. RocksDB ships with a skip-list as its default and offers a few alternatives, but the documentation offers no principled guidance on when to switch. The conventional wisdom — "skip-lists are good enough" — is not wrong, but it is incomplete. It does not explain what you give up, when you should care, or what happens when the workload changes.

We set out to build a systematic understanding of the buffer design space.

## The Design Space

The buffer's job sounds simple: accumulate key-value pairs and answer point and range queries against buffered data until the buffer is large enough to flush. But the underlying data structure controls insert cost, query cost, memory overhead, flush frequency, and tail latency — and these dimensions trade off against each other in ways that are not obvious from first principles.

We identified three structural families and characterized nine concrete implementations:

**Vector variants** store entries in a flat array and pay the cost of ordering at query time. They have the lowest memory overhead (no pointer indirection, contiguous storage) and the best raw ingestion throughput. The standard approach — `V-Qsort` — sorts the entire buffer on every point query, which becomes catastrophically expensive even at low query rates. We introduced `V-Qscan`, which does a backward linear scan instead, exploiting the fact that recent entries are more likely to match; and `V-Sorted`, which maintains sorted order on insert and skips the sort step at query time entirely.

**Node-based structures** (linked lists, skip-lists) maintain sorted order throughout the buffer's lifetime. RocksDB's production default, `InSkip-L`, is an inline skip-list with splice caching: it caches the insertion point from the previous write and reuses it when the next key is nearby, exploiting temporal locality in monotonic write streams. Node-based structures pay a higher per-entry memory cost but deliver predictable O(log n) point queries without any sorting step.

**Prefix-hash hybrids** partition the keyspace by hash prefix, then search only within the matching bucket. They are the fastest for point queries when memory is not constrained — but memory overhead scales with bucket count and can reach 50% or more of data size. We introduced `Hash-V`, which backs each bucket with a sorted vector rather than a skip-list or linked list, reducing per-bucket metadata overhead while keeping O(1) lookup.

## What We Found

The headline result: **switching buffer implementations under the same workload can change performance by several orders of magnitude**. The best buffer for inserts is often the worst buffer for reads. No single implementation dominates across all conditions.

A few findings stood out as particularly actionable:

- `V-Qsort` — still present in older RocksDB configurations — is catastrophic if any point queries touch the buffer before a flush. It sorts the entire buffer every time.
- `InSkip-L` is the safest all-around choice for mixed workloads, but it is never the best at any specific operation type.
- Hash-hybrid structures shine on point-query-heavy workloads but carry a steep memory cost that is easy to underestimate.
- Vector variants reduce flush and compaction overhead significantly — an effect that accumulates over long runs in ways that point benchmarks miss.

We ran over 1,200 experiments across all nine implementations, varying workload composition, buffer size, and memory pressure to understand not just peak performance but the full operating envelope of each design.

## The Adaptive Buffer

The harder problem is what to do when the workload shifts. A database that handles morning writes, afternoon analytics, and mixed traffic in between cannot be statically tuned — the buffer configuration optimal for one phase degrades another. Restarting to reconfigure is not viable in production.

We built an **adaptive buffer** that monitors the operation mix over a sliding window and switches to the best-fit implementation at each flush boundary. The switch happens at a natural quiescence point — the buffer is empty after a flush — so there is no need to migrate live data or stall the write path.

<div class="row justify-content-sm-center">
<div class="col-sm-8 mt-3 mt-md-0">
  {% include figure.html path="assets/img/switching_buffer_legend.png" class="img-fluid" %}
</div>
<div class="col-sm-8 mt-1 mt-md-0">
  {% include figure.html path="assets/img/switching_buffer.png" title="Adaptive buffer throughput across seven workload phases" class="img-fluid rounded z-depth-1" %}
</div>
</div>

Across a seven-phase workload spanning insert-heavy, read-heavy, update-intensive, and scan-heavy phases, the adaptive buffer tracks the best specialist in each phase without requiring any manual configuration change.

## What to Use When

From the experiments, we distill ten concrete guidelines:

1. **Write-heavy workloads** → `V-Qscan` (constant insert, cheap backward scan for rare queries)
2. **Memory-constrained** → vector variants (15% overhead vs. 50%+ for hash-hybrids)
3. **Minimizing compaction** → vector variants flush less frequently due to lower metadata overhead
4. **Unpredictable or mixed workloads** → `InSkip-L` (balanced across all operation types)
5. **Point-query-heavy with enough memory** → hash-hybrids; prefer `Hash-V` for lower overhead
6. **Avoid `V-Qsort` if any point queries touch the buffer** — the sort cost is prohibitive
7. **Static buffer allocation** → prevents tail-latency spikes from dynamic memory resizing
8. **Set `low_pri` write rate** → limits compaction debt accumulation in write-heavy phases
9. **Larger buffer sizes** → particularly important for node-based and hash-hybrid structures to amortize per-entry overhead
10. **Shifting workloads** → use the adaptive buffer
