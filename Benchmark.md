# Benchmark

How fast YANG-DB answers its documented queries, how much work each one asks of OpenSearch, and how that compares
between releases and OpenSearch versions. Full results, per-query tables and the method:
**[docs/benchmark.md](https://github.com/YANG-DB/yang-db/blob/main/docs/benchmark.md)**. To rerun it: [docker/bench](https://github.com/YANG-DB/yang-db/blob/main/docker/bench/README.md).

**What's measured:** the 31 queries of the Dragons playground (27 Cypher, 4 GraphQL), on the tutorial data (scale 1,
about 42,700 stored documents) and on 10 disjoint copies of it (scale 10, about 426,800). For each query: p50
latency over 5 runs, and the OpenSearch work it causes (shard-level query, fetch and scroll operations plus gets).
Measured 2026-11-24 on an Apple M3, with each version on a fresh cluster.

| 29 queries every version answers alike | v0.8.0 · OpenSearch 1.3 | v0.9.0 · 2.19 | v0.9.1 · 2.19 | main · 2.19 |
|---|---:|---:|---:|---:|
| Scale 1: sum of p50 latencies | 1,425 ms | 1,544 ms | 1,520 ms | 1,408 ms |
| Scale 1: OpenSearch operations | 1,360 | 1,359 | 1,360 | 1,360 |
| Scale 10: sum of p50 latencies | 9,008 ms | 9,383 ms | 9,495 ms | 9,155 ms |
| Scale 10: OpenSearch operations | 3,444 | 3,348 | 3,408 | 3,456 |

* **OpenSearch 1.3 → 2.19 costs nothing measurable.** The move from the transport client to the REST API leaves
  the OpenSearch work the same, and latency within the run-to-run variation (about ±8%).
* **0.9.1's fixes change results, not cost.** GQ4 (GraphQL, two target types) works from 0.9.1 on; R9 (two count
  conditions) returns the right rows, in 61 instead of 239 ms at scale 10.
* **Ten times the data: 6.5 times the latency, 2.5 times the OpenSearch work.** Lookups by name barely change; queries
  that return everything grow with their result (Q9: 2.5 s for 29,640 relationships). A few queries make many more
  requests at scale 10 (Q9: 78 → 636 operations): that's what the next Phase 7 items target.

**0.10.0 against 0.9.1** (2026-11-28, scale 10): OpenSearch operations 3,543 → 1,374 (−61%), sum of p50 latencies
8,339 → 7,316 ms (−12%), the same rows ([release notes](https://github.com/YANG-DB/yang-db/blob/v0.10.0/docs/releases/v0.10.0.md#performance)).

**In CI:** every pull request runs the benchmark on the tutorial data and fails if a query does more than 10% more
OpenSearch work than the [baseline](https://github.com/YANG-DB/yang-db/blob/main/docker/bench/baseline.json).

Limits found while benchmarking (in [KNOWN_ISSUES](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/KNOWN_ISSUES.md)): a large CSV fails to load as
one bulk (L5); queries stay in the engine's memory for 5 minutes (Q14); a clock step makes the engine refuse
requests until the clock catches up (A11).
