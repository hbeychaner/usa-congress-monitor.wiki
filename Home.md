> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/README.md). Edit the repository source, not this wiki copy.

# Congress Tracker documentation

Understand how source records become searchable bills, member activity, votes,
topics, and graphs. These repository pages are the **canonical documentation**.
The [GitHub wiki](https://github.com/hbeychaner/usa-congress-monitor/wiki) is a
publication target, not a second editing location.

**Current local scope (2026-11-03):** controlled Compose API/UI and one
index/maintenance worker are running after verified backup/native retirement.
Acquisition, analytics publication, Beat and automatic retention scheduling are
off. [Acceptance evidence and remaining limits](OPERATIONS_RUNBOOK#controlled-cutover-acceptance)
distinguish this scoped release from historical completeness or unattended
production certification.

## Start here

| Your question | Read |
|---|---|
| What should we simplify, make robust, or implement next? | [Engineering improvement plan](IMPLEMENTATION_PLAN) |
| What runs, and why are there several databases? | [Architecture](architecture) |
| Can I see the system rather than just read about it? | [Visual atlas: C4, data flow, relationships, and request sequence](reference-visuals) |
| What are the records, identifiers, fields, and relationships? | [Data structures](reference-data-models) |
| Where does each record go, and what can be searched? | [Indexing and storage reference](reference-indexing) |
| How are records fetched, retried, replayed, and refreshed? | [Ingestion guide](guides-ingestion) |
| What do topics, perspectives, similarity, and graph edges mean? | [Analytics guide](guides-analytics) |
| Which page calls which endpoint and service? | [API and frontend reference](reference-api-and-frontend) |
| Which class, function, or field implements this? | [Generated source symbol index](reference-symbols-README) |
| How do I configure, run, test, or deploy it? | [Configuration and deployment](guides-configuration-and-deployment) |
| How do I recover failed jobs or restore state? | [Operations runbook](OPERATIONS_RUNBOOK) |
| How do I update the docs and prepare the wiki? | [Documentation maintenance](CONTRIBUTING) |

### Suggested reading paths

- **First-time reader:** architecture -> visual atlas -> data structures ->
  ingestion -> indexing -> API and frontend.
- **Data investigator:** data structures -> indexing -> analytics -> source
  symbols for the relevant package. A diagram edge is a logical identifier
  reference, not a database-enforced foreign key.
- **Operator:** root [quick start](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/README.md#quick-start) -> configuration
  and deployment -> ingestion -> operations runbook.
- **Contributor:** architecture -> subsystem guide -> exact source declaration ->
  related tests -> [improvement roadmap](IMPLEMENTATION_PLAN) ->
  documentation maintenance.

## The mental model

1. Congress.gov and GovInfo supply legislative records; Voteview supplies
   additional roll calls, positions, and voting metadata.
2. SQLite owns durable job history and replayable acquisition state.
   RabbitMQ delivers work; it is not the job ledger.
3. Acquisition publishes records into Redis Streams. Indexing turns them into
   searchable projections; acknowledging a stream record is not the same as
   marking an acquisition job complete.
4. Bills from multiple sources converge on canonical bill IDs. Full text is
   stored on bill documents, not in a separate bill-text index.
5. Elasticsearch serves indexed entities and derived analysis. Python modules
   retain historical `opensearch` names; the shipped containers use
   **Elasticsearch**, not interchangeable OpenSearch binaries.
6. FastAPI exposes typed responses; React renders them. Offline analytics and
   admin-triggered builds add projections, not new authoritative source facts.

## Reference material and provenance

The prose documents source behavior, not a claim that a particular deployment
has completed all historical backfills. Check durable coverage and live health
before drawing conclusions about missing records.

| Reference | Status |
|---|---|
| [Mapping definitions](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/opensearch_mappings.yaml) | Executable mapping input, despite the historical filename |
| [Generated endpoint specifications](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/generated_endpoint_specs.json) | Captured endpoint catalogue; runtime specs live in [source](https://github.com/hbeychaner/usa-congress-monitor/tree/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/cdm/data_collection/specs) |
| [Original upstream endpoint docs](https://github.com/hbeychaner/usa-congress-monitor/tree/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/original) | Upstream reference snapshots, not application API documentation |
| [Original OpenAPI JSON](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/original/swagger.json) / [YAML](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/original/swagger.yaml) | Congress.gov snapshots, not FastAPI's `/openapi.json` |
| [Spec comparison report](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/specs_swagger_report.json) | Historical comparison artifact |
| [September failure reconciliation](FAILURE_RECONCILIATION_2026-09-07) | Dated incident report, not current operating instructions |
| [Frontend style guide](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/frontend/STYLE_GUIDE.md) | UI design conventions |
| [Frontend implementation plan](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/frontend/WEB_APP_IMPLEMENTATION_PLAN.md) | Historical planning context; source and current reference take precedence |

## Visuals and wiki

The [visual atlas](reference-visuals) embeds Mermaid diagrams for rendering
on GitHub and in the wiki. Editable `.mmd` files remain in
[https://github.com/hbeychaner/usa-congress-monitor/tree/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/diagrams](https://github.com/hbeychaner/usa-congress-monitor/tree/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/documentation/diagrams); the worker C4 container view remains at the repository
[root](https://github.com/hbeychaner/usa-congress-monitor/blob/8806c1a3188e2164e4953a75a8a3aaeb83e8aa32/worker-architecture.mmd) for existing links.

To regenerate references and prepare a local, unpublished wiki:

```bash
uv run python tools/build_documentation.py --wiki documentation/wiki
uv run python tools/build_documentation.py --check --wiki documentation/wiki
```

The output includes `Home.md`, `_Sidebar.md`, `_Footer.md`, and flat wiki page
names with rewritten internal links. The output directory is ignored by Git.
Nothing is uploaded, committed, or pushed by these commands.
