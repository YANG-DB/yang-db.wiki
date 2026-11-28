# Version features

Releases and their downloads: [GitHub releases](https://github.com/YANG-DB/yang-db/releases). Full release notes are in
[docs/releases](https://github.com/YANG-DB/yang-db/tree/main/docs/releases).

## 0.10.0: faster, consistent cursors, V1 spec (November 2026, latest)
[Release](https://github.com/YANG-DB/yang-db/releases/tag/v0.10.0) · [notes](https://github.com/YANG-DB/yang-db/blob/v0.10.0/docs/releases/v0.10.0.md) · image `ghcr.io/yang-db/yang.db:0.10.0`. Same OpenSearch (2.19.7); replace the
engine, no reindex.
* **Faster**: against 0.9.1 at 10× the tutorial data, OpenSearch operations −61% and latency −12%, the same rows
  ([[Benchmark]]): plain searches before scrolls, growing bulks, less engine CPU per row
* **Consistent cursors (opt-in)**: `opensearch.paging.mode = pit` or `"consistent": true` on a cursor reads one Point
  in Time snapshot for the whole query; the default stays `scroll`
* **V1 as a specification**: JSON Schema (`GET /fuse/query/v1/schema`), rules page, text form (`POST /fuse/query/v1/print`)
* **Fixes**: V1 OR on one property returned nothing (Q16), V1 where-by without `joinType` (Q17), queries never removed
  from memory (Q14), requests refused after a clock step (A11), a start-up hang (S1), start-up log errors (O1)
* **Changes to note**: idle queries are removed after their ttl (5 minutes by default); `fuse-core`'s self-contained jar
  is `fuse-core-<version>-all.jar`; `/swagger` is Swagger UI 5 over OpenAPI 3.1; the image is Temurin JDK 11 on Ubuntu

## 0.9.1: bug fixes (November 2026)
[Release](https://github.com/YANG-DB/yang-db/releases/tag/v0.9.1) · [notes](https://github.com/YANG-DB/yang-db/blob/v0.9.1/docs/releases/v0.9.1.md). Same OpenSearch (2.19.7); replace the engine, no reindex.
* Every open known issue fixed, each with a test: count filters with two conditions, relationship-property and
  enum-range queries, a state leak between queries, the id generator, load failures reported as HTTP 400, single-index
  mappings, and API routes (`/v1/run`, `sparql` as a language name, `/cypher` without a `type`)
* GraphQL: a relationship with several target types returns all of them (`Own` returns dragons and horses)
* Removed routes that never worked (`elastic/view`, the Dragons clause routes)
* A test suite no longer wipes an OpenSearch already running on the test port
* Performance: the same as 0.9.0 and as 0.8.0 on OpenSearch 1.3 ([[Benchmark]])

## 0.9.0: OpenSearch 2.19 (November 2026)
[Release](https://github.com/YANG-DB/yang-db/releases/tag/v0.9.0) · [notes](https://github.com/YANG-DB/yang-db/blob/main/docs/releases/v0.9.0.md)
* Runs on **OpenSearch 2.19.7** (Lucene 9.12); the Docker setup uses the official 2.19.7 images
* Connects to OpenSearch over the **REST API** (HTTP, port 9200, `opensearch.http.port`). The `fuse-opensearch-client`
  module replaces the transport client that OpenSearch 2.x removed
* Untyped indices and templates (OpenSearch 2.x has no mapping types)
* Dependencies aligned with 2.19: netty 4.1, Jackson 2.18, log4j 2.25, graphql-java 24
* Fixed two bugs that only appeared on a live cluster: the index-initialisation step stopping midway, and count filters returning nothing
* In-place upgrade from 0.8 (OpenSearch 1.3 → 2.19 on the same data) rehearsed: every query returns the same results
* A built distribution is attached to every release

## 0.8.0: OpenSearch 1.3 (November 2026)
[Release](https://github.com/YANG-DB/yang-db/releases/tag/v0.8.0) · [notes](https://github.com/YANG-DB/yang-db/blob/main/docs/releases/v0.8.0.md). The last release on
OpenSearch 1.3; fixes go to the `release/0.8.x` branch.
* The project builds and runs again: OpenSearch 1.3.0, one Docker quickstart, and every tutorial query checked end to end
* The **Dragons playground** (`/dragons/swagger`): every tutorial query ready to run, plus a one-click data load
* Smaller core: the Dragons sample moved to `examples/`, and the distribution is assembled in `distribution/`
* One shared copy of the test fixtures. Mapping and translator tests check structure instead of comparing JSON strings
* Correctness fixes in loading (relationship endpoint types, pre-1970 dates, `INSERT` vs `UPSERT`, time partitions)
  and in queries (undirected patterns, endpoint types, same-id entities, count filters, untyped `MATCH (n)`)
* **Extension API** (`fuse-extension-api`): plugins and new query languages are found with `ServiceLoader`. GraphQL
  is now such an extension
* CI: the full build and the Docker end-to-end suite run on every pull request

## Next (planned)
* **Phase 6**: OpenSearch 3.x on JDK 21 ([roadmap](https://github.com/YANG-DB/yang-db/blob/main/docs/revival/ROADMAP.md))
* **Loading large files** in one request (L5), and the remaining V1 gaps (Q18–Q20)
* **More engine speed**: a second profiling round (ROADMAP 7.12); Cypher `RETURN` that selects (7.11)

How the engine works inside: [the architecture tutorial](https://github.com/YANG-DB/yang-db/blob/main/docs/tutorial/architecture/README.md).

---

## History: the 2019–2020 plans (V0.51–V0.53)
These were the plans before the project paused. Status as of November 2026, checked against the code:

| Planned feature | Status |
|---|---|
| Multi-language endpoint (Cypher, SPARQL, GraphQL, V1) | **Done**: `/fuse/query/{lang}`. Gremlin was not added |
| OWL ↔ ontology translation | **Done** (OWL → ontology: `POST /fuse/sparql/ontology/{id}`) |
| SPARQL query translator | **Done** (SPARQL → ASG) |
| GraphQL schema and queries | **Done**, as an extension (`extensions/graphql`) |
| SQL DDL → ontology | **Done** (`POST /fuse/sql/ontology/{id}`) |
| Projection of query results into an index | **Done**: the `projection` cursor |
| Parent types in the ontology | **Partly**: `parentType` in the ontology model |
| Sniffer client for a YANG-DB cluster | **Partly**: `SnifferFuseClient` |
| CSV → RDF ingestion | **Partly**: a converter class exists, with no REST route |
| Temporal event predicates (EVERY, FOLLOWED_BY, WITHIN) | Not built (only a placeholder class) |
| JSON-LD translation, JSON/XML → RDF, facets/aggregations in V1, gRPC, cache in Redis/Ignite, federated queries (Overpass), Cyber sample, bundled visual query tools | Not built |

### V0.5 (2019): completed features
As listed at the time:
***
Adding a profile ability to view cursors physical query against the actual E/S Database
* Each Query Step is displayed with the tagged name it was assigned and shows the count of the elements (documents) fetched from the database along with the actual elasticsearch query that was called
***
Adding a Kibana operational dashboard to view yangDb realtime execution matrix
Adding GraphQL query support
* add GraphQL IDL schema translation into V1 Ontology
* add GraphQL query translation into V1 query language
* add input type where clause default support for every GraphQL entity
***
Inner Query support
* add depended inner query - the inner query results are the base of the outer query constraints
* add $eval evaluator that will evaluate constraint values in place during query execution

***

 - Fix: Fixed the findPath between two nodes so that any requeired constraint can be assigned to the relationship/s between the nodes
 - Fix: Fixed Cursor Type ForwardOnly to inspect cycles within the returning assignments
