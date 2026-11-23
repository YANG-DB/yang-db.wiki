# Revival 2026

After a few quiet years, YANG-DB has been brought back to a maintained, easy-to-try state. The goals:
- a simpler test drive
- simpler maintenance
- a smaller code footprint
- focused tests without brittle fixtures
- a real extension point for outside contributors
- a current OpenSearch

The full plan is in [ROADMAP.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/ROADMAP.md).

## Releases
- **[0.9.0](https://github.com/YANG-DB/yang-db/releases/tag/v0.9.0)**, the latest: OpenSearch **2.19.7**.
- **[0.8.0](https://github.com/YANG-DB/yang-db/releases/tag/v0.8.0)**: the last release on OpenSearch 1.3.0. It is
  maintained on `release/0.8.x`.

The release notes are in [docs/releases](https://github.com/YANG-DB/yang-db/tree/main/docs/releases).

## Done so far (November 2026)

### OpenSearch 2.19.7 (Phase 5, release 0.9.0)
- Built against OpenSearch 2.19.7 and Lucene 9.12. Docker uses the official 2.19.7 images.
- OpenSearch 2.x removed the transport client. A new module, `fuse-opensearch-client`, keeps the same `Client`
  interface but talks to the REST API over HTTP. Configure it with `opensearch.http.port`, 9200 by default. An old `opensearch.port = 9300` setting still works.
- Indices and templates are untyped, because OpenSearch 2.x has no mapping types.
- Two bugs appeared only on a live cluster. The Docker end-to-end suite caught both, and both are fixed:
  - the index-initialization step stopped midway with a NullPointerException
  - count filters returned nothing, because REST returns aggregation results as different classes than the
    transport client did
- **The upgrade was rehearsed.** Tutorial data was loaded with 0.8.0 on OpenSearch 1.3, the cluster was upgraded
  in place to 2.19.7, and 0.9.0 returned identical results for every query without reloading. The procedure is in
  [OPENSEARCH_MIGRATION.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/OPENSEARCH_MIGRATION.md).

### Platform and footprint (Phases 0–1)
- One Docker quick start, using the official OpenSearch images. The legacy Elasticsearch 6.5 setup is gone.
- `main` is the default branch. `master` is a frozen 2019 snapshot.
- The Dragons sample domain moved out of the core build into `examples/dragons/`. The distribution is assembled in
  `distribution/`. The old system-test module is retired; the Docker end-to-end suite replaces it.
- **The Dragons playground** at `http://localhost:8888/dragons/swagger` has every tutorial query ready to run, plus a
  one-click data load.

### Tests (Phases 2–3)
- One shared copy of the Dragons fixtures (ontology, mappings and data) replaces drifted copies in seven modules.
- Mapping and translator tests check the structure of the output instead of comparing hand-typed JSON strings. 21
  obsolete tests were removed, and 11 that had been switched off run again.
- The full build runs **1,249 tests** with the integration suites included, and 0 fail.

### Extensions (Phase 4)
- A small `fuse-extension-api` module defines the extension contract. Extensions are found with Java's
  `ServiceLoader`, so adding a query language means adding a jar, not editing core configuration.
- GraphQL is now such an extension (`extensions/graphql`). Its endpoint is `/fuse/query/graphql`.

### Data loading fixes
- Relationship endpoint types are kept. Dragon/Horse → Kingdom relationships were being stored as Person → Kingdom.
- Dates before 1970 load correctly.
- `INSERT` no longer silently overwrites existing documents. `UPSERT` does, as documented.
- Time-partitioned relationships (Fire, Freeze) go to the index whose date range covers them. Dates outside every
  range fail loudly.
- The tutorial CSV files load cleanly.

### Query correctness fixes
- Undirected patterns `(a)-[r]-(b)` return both directions.
- Relationship endpoint types are respected: a horse is never returned as a dragon.
- Entities of different types that share an id (Person 22 and Dragon 22) stay distinct.
- Relationship ids are unique, so `distinct` no longer loses pairs.
- Untyped `MATCH (n)` returns every entity type, and `WHERE n:A OR n:B` works.
- Count filters (`WHERE count(r) > n`) return the right results.
- REST responses default to JSON. curl's default `Accept: */*` used to return a Java object string.

### Verified on every change
- GitHub CI runs the full build and the **Docker end-to-end suite** on every pull request. The suite checks every
  tutorial query, every playground query and the regression set against a live OpenSearch 2.19.7: 34 checks, all
  passing. ([docker/e2e](https://github.com/YANG-DB/yang-db/blob/main/docker/e2e/README.md))
- CodeQL security scanning runs after merges to `main` and weekly.

### Documentation
- **[Architecture tutorial](https://github.com/YANG-DB/yang-db/blob/main/docs/tutorial/architecture/README.md)**: every module explained, and one query followed from text to results
  through every translation, with the real output of each stage.

## Cypher support notes
- Node label union `(n:A|B)` is not supported by the openCypher 9 grammar. Use `MATCH (n) WHERE n:A OR n:B`.
- Cyclic patterns, which close a loop back to an already-matched node, are rejected with an explicit error.
- A count filter counts all of the start node's relationships. Row filters on the far end only restrict which
  neighbours are returned.

## What's next
- **Phase 6: OpenSearch 3.x on JDK 21.** OpenSearch 3 reads only indices created on 2.x, so moving to 2.19 first was
  the first step.
- **Phase 7: maintenance hygiene**, an ongoing effort: dependency updates, Dependabot, branch cleanup.

Details and status: [STATUS.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/STATUS.md) and
[KNOWN_ISSUES.md](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/KNOWN_ISSUES.md).
