> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/documentation/reference/symbols/scripts.md). Edit the repository source, not this wiki copy.

# scripts source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## scripts/bootstrap_env.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py)

- class: [`Command(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L21)
- class: [`EnvFile()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L26)
- function: [`EnvFile.__init__(self, path: Path) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L29)
- function: [`EnvFile.get(self, key: str) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L33)
- function: [`EnvFile.set(self, key: str, value: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L40)
- function: [`EnvFile.save(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L47)
- class: [`EnvBootstrapper()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L51)
- function: [`EnvBootstrapper.init(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L56)
- function: [`EnvBootstrapper.create_api_key(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L68)
- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/bootstrap_env.py#L85)

## scripts/build_member_graph.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/build_member_graph.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/build_member_graph.py#L11)

## scripts/build_perspectives.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/build_perspectives.py)

- function: [`parse_args() -> PerspectiveRequest`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/build_perspectives.py#L12)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/build_perspectives.py#L32)

## scripts/check_stack_capacity.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/check_stack_capacity.py)

- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/check_stack_capacity.py#L18)

## scripts/create_indices.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py)

- function: [`_load_env_defaults() -> dict`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py#L63)
- function: [`_make_client(url: str, user: str, password: str, api_key: str \| None=None)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py#L73)
- function: [`_print_status(rows: list[dict]) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py#L86)
- function: [`_print_audit(audit: dict) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py#L97)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/create_indices.py#L115)

## scripts/ensure_ollama.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ensure_ollama.py)

- class: [`OllamaCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ensure_ollama.py#L18)
- function: [`OllamaCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ensure_ollama.py#L19)

## scripts/export_openapi.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/export_openapi.py)

- class: [`OpenAPIExporter()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/export_openapi.py#L10)
- function: [`OpenAPIExporter.__init__(self, application: FastAPI) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/export_openapi.py#L11)
- function: [`OpenAPIExporter.render(self) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/export_openapi.py#L14)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/export_openapi.py#L18)

## scripts/ingest_district_boundaries.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ingest_district_boundaries.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ingest_district_boundaries.py#L36)

## scripts/ingest_votes.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ingest_votes.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/ingest_votes.py#L30)

## scripts/preview_analytics_retirement.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/preview_analytics_retirement.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/preview_analytics_retirement.py#L19)

## scripts/promote_voting_graph.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L13)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L20)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L21)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L22)
- field: [`Options.repair_evidence: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L23)
- field: [`Options.output: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L24)
- field: [`Options.candidate: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L25)
- field: [`Options.browser_report: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L26)
- class: [`VotingPromotionCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L29)
- function: [`VotingPromotionCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/promote_voting_graph.py#L30)

## scripts/queue_full_ingest.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py)

- function: [`_date(value: str) -> date`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py#L25)
- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py#L29)
- function: [`_config(args: argparse.Namespace) -> FullIngestConfig`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py#L57)
- function: [`_print_job(job: FullIngestJob) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py#L71)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_full_ingest.py#L75)

## scripts/queue_govinfo_bulk.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_govinfo_bulk.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/queue_govinfo_bulk.py#L19)

## scripts/reconcile_govinfo_bulk.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/reconcile_govinfo_bulk.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/reconcile_govinfo_bulk.py#L14)

## scripts/repair_graph_sources.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L13)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L19)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L20)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L21)
- field: [`Options.evidence: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L22)
- field: [`Options.rehearsal: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L23)
- field: [`Options.staging_url: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L24)
- class: [`SourceRepairCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L27)
- function: [`SourceRepairCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/repair_graph_sources.py#L28)

## scripts/report_govinfo_coverage.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/report_govinfo_coverage.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/report_govinfo_coverage.py#L19)

## scripts/set_metasubject_override.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/set_metasubject_override.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/set_metasubject_override.py#L15)

## scripts/stage_graph_repair.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L14)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L20)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L21)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L22)
- field: [`Options.output: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L23)
- field: [`Options.staging_url: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L24)
- class: [`GraphRepairCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L27)
- function: [`GraphRepairCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/stage_graph_repair.py#L28)

## scripts/submit_ingest.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/submit_ingest.py)

- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/submit_ingest.py#L16)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/submit_ingest.py#L44)

## scripts/train_topic_model.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/train_topic_model.py)

- function: [`parse_args(argv: Sequence[str] \| None=None) -> TopicTrainingOptions`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/train_topic_model.py#L22)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/scripts/train_topic_model.py#L48)
