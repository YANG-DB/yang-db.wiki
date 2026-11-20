# Revival 2026

After a few quiet years, YANG-DB is being brought back to a maintained, easy-to-try state. The goals are a simpler
test drive, simpler maintenance, a smaller code footprint, focused tests without brittle fixtures, and a real
extension point for outside contributors. The full plan is in [ROADMAP.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/ROADMAP.md).

## Done so far (November 2026)
**Platform**
- Aligned on **OpenSearch 1.3.0** across the build, Docker and the docs, using the official OpenSearch images.
- One Docker quickstart; the legacy Elasticsearch 6.5 setup is gone.
- `main` is the default branch. `master` is a frozen 2019 snapshot.
- The full build runs green with **1,120 tests**, integration suites included. Previously a crashing suite could
  report a false green.

**Data loading**
- Relationship endpoint types are kept: Dragon/Horse → Kingdom were being stored as Person → Kingdom.
- Dates before 1970 (negative epoch milliseconds) load correctly.
- `INSERT` no longer silently overwrites existing documents. `UPSERT` does, as documented.
- Time-partitioned relations (Fire, Freeze) are routed to the range bucket covering their date, and dates outside
  every bucket fail loudly.
- The tutorial CSV files load cleanly.

**Query correctness**
- Undirected patterns `(a)-[r]-(b)` return both directions.
- Relationship endpoint types are respected: a horse is never returned as a dragon.
- Entities of different types that share an id (Person 22 and Dragon 22) stay distinct.
- Relationship ids are unique, so `distinct` no longer loses pairs.
- Untyped `MATCH (n)` returns every entity type. `WHERE n:A OR n:B` works.
- Count filters (`WHERE count(r) > n`) return the right results again.
- REST responses default to JSON. curl's default `Accept: */*` used to return a Java object string.

**Verified end to end**
- The whole Dragons tutorial is checked on a freshly built Docker image: **all 16 documented queries and 5 cursor
  checks pass** (OpenSearch 1.3.0). Commits verified this way carry a green `e2e/docker` status on GitHub.

**Docs and testing**
- Every example query in the Dragons tutorial is checked by an end-to-end suite
  ([docker/e2e](https://github.com/YANG-DB/yang-db/blob/main/docker/e2e/README.md)). Expected results are computed from the data actually stored in
  OpenSearch.

## Cypher support notes
- Node label union `(n:A|B)` is not supported by the openCypher 9 grammar. Use `MATCH (n) WHERE n:A OR n:B`.
- Cyclic patterns, which close a loop back to an already-matched node, are rejected with an explicit error.
- A count filter counts all of the start node's relationships; row filters on the far end only restrict which
  neighbours are returned.

## What's next
Shrinking the footprint (moving the Dragons demo out of the core build), one shared source of test fixtures,
structural assertions instead of golden JSON strings, an extension API for outside contributors, and the
OpenSearch 2.x upgrade. Details and status: [STATUS.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/STATUS.md),
[KNOWN_ISSUES.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/KNOWN_ISSUES.md).
