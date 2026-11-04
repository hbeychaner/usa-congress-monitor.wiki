> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/documentation/reference/symbols/scripts.md). Edit the repository source, not this wiki copy.

# scripts source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## scripts/backfill_bill_member_links.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/backfill_bill_member_links.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/backfill_bill_member_links.py#L13)

## scripts/backfill_committee_activities.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/backfill_committee_activities.py)

- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/backfill_committee_activities.py#L17)

## scripts/bootstrap_env.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py)

- class: [`Command(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L21)
- class: [`EnvFile()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L26)
- function: [`EnvFile.__init__(self, path: Path) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L29)
- function: [`EnvFile.get(self, key: str) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L33)
- function: [`EnvFile.set(self, key: str, value: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L40)
- function: [`EnvFile.save(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L47)
- class: [`EnvBootstrapper()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L51)
- function: [`EnvBootstrapper.init(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L56)
- function: [`EnvBootstrapper.create_api_key(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L68)
- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/bootstrap_env.py#L85)

## scripts/build_member_graph.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/build_member_graph.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/build_member_graph.py#L11)

## scripts/build_perspectives.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/build_perspectives.py)

- function: [`parse_args() -> PerspectiveRequest`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/build_perspectives.py#L12)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/build_perspectives.py#L32)

## scripts/check_stack_capacity.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/check_stack_capacity.py)

- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/check_stack_capacity.py#L18)

## scripts/create_indices.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py)

- function: [`_load_env_defaults() -> dict`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py#L63)
- function: [`_make_client(url: str, user: str, password: str, api_key: str \| None=None)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py#L73)
- function: [`_print_status(rows: list[dict]) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py#L86)
- function: [`_print_audit(audit: dict) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py#L97)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/create_indices.py#L115)

## scripts/export_openapi.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/export_openapi.py)

- class: [`OpenAPIExporter()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/export_openapi.py#L10)
- function: [`OpenAPIExporter.__init__(self, application: FastAPI) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/export_openapi.py#L11)
- function: [`OpenAPIExporter.render(self) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/export_openapi.py#L14)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/export_openapi.py#L18)

## scripts/health_check.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py)

- function: [`_parse_timestamp(value: str) -> datetime`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L27)
- function: [`_failure_category(error: str \| None) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L32)
- function: [`_job_snapshot(store: JobStore, window_minutes: int) -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L61)
- function: [`_check_redis() -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L100)
- function: [`_check_opensearch() -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L106)
- function: [`_check_celery() -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L117)
- function: [`_check_member_graph() -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L129)
- function: [`collect_health(window_minutes: int=15) -> dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L139)
- field: [`collect_health.report: dict[str, Any]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L141)
- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/health_check.py#L196)

## scripts/ingest_district_boundaries.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/ingest_district_boundaries.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/ingest_district_boundaries.py#L36)

## scripts/ingest_votes.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/ingest_votes.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/ingest_votes.py#L30)

## scripts/job_status.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/job_status.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/job_status.py#L15)

## scripts/monitor_ingest_progress.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py)

- class: [`IngestJob()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L43)
- field: [`IngestJob.job_id: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L44)
- field: [`IngestJob.status: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L45)
- field: [`IngestJob.resource: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L46)
- field: [`IngestJob.outdir: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L47)
- field: [`IngestJob.from_date: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L48)
- field: [`IngestJob.to_date: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L49)
- field: [`IngestJob.fetch_items: bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L50)
- field: [`IngestJob.hydrated: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L51)
- field: [`IngestJob.discovered: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L52)
- field: [`IngestJob.target: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L53)
- function: [`_connect_jobs()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L56)
- function: [`_load_active_ingest_jobs(conn: Connection) -> list[IngestJob]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L60)
- field: [`_load_active_ingest_jobs.jobs: list[IngestJob]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L68)
- function: [`_count_rows(db_path: Path, statement) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L89)
- function: [`_hydrated_count(job: IngestJob) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L100)
- function: [`_cached_list_count(job: IngestJob) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L110)
- function: [`_checkpoint_next_offset(job: IngestJob) -> int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L115)
- function: [`_fetch_bill_total(job: IngestJob, cache: dict[tuple[str \| None, str \| None], int \| None]) -> int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L127)
- function: [`_bar(done: int, total: int, width: int=44) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L162)
- function: [`_format_eta(seconds: float \| None) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L170)
- function: [`_render(jobs: list[IngestJob], total_hydrated: int, total_discovered: int, total_target: int, hydration_rate: float \| None, discovery_rate: float \| None) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L179)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L226)
- field: [`main.total_cache: dict[tuple[str \| None, str \| None], int \| None]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L232)
- field: [`main.last_time: float \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L233)
- field: [`main.last_hydrated: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L234)
- field: [`main.last_discovered: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L235)
- field: [`main.hydration_rate: float \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L267)
- field: [`main.discovery_rate: float \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/monitor_ingest_progress.py#L268)

## scripts/preview_analytics_retirement.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/preview_analytics_retirement.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/preview_analytics_retirement.py#L14)

## scripts/promote_voting_graph.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L13)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L20)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L21)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L22)
- field: [`Options.repair_evidence: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L23)
- field: [`Options.output: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L24)
- field: [`Options.candidate: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L25)
- field: [`Options.browser_report: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L26)
- class: [`VotingPromotionCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L29)
- function: [`VotingPromotionCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/promote_voting_graph.py#L30)

## scripts/queue_full_ingest.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py)

- function: [`_date(value: str) -> date`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py#L25)
- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py#L29)
- function: [`_config(args: argparse.Namespace) -> FullIngestConfig`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py#L57)
- function: [`_print_job(job: FullIngestJob) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py#L71)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_full_ingest.py#L75)

## scripts/queue_govinfo_bulk.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_govinfo_bulk.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/queue_govinfo_bulk.py#L19)

## scripts/reconcile_govinfo_bulk.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reconcile_govinfo_bulk.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reconcile_govinfo_bulk.py#L14)

## scripts/relemmatize_indices.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py)

- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L32)
- function: [`lemma_indices() -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L51)
- function: [`_root_fields(name: str) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L55)
- function: [`_changed_roots(name: str, before: dict, after: dict) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L59)
- field: [`_changed_roots.candidates: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L61)
- function: [`process_index(client, name: str, *, batch_size: int, dry_run: bool, max_docs: int \| None=None) -> tuple[int, int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L67)
- field: [`process_index.actions: list[dict]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L75)
- function: [`process_index.flush() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L77)
- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/relemmatize_indices.py#L119)

## scripts/repair_graph_sources.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L13)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L19)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L20)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L21)
- field: [`Options.evidence: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L22)
- field: [`Options.rehearsal: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L23)
- field: [`Options.staging_url: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L24)
- class: [`SourceRepairCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L27)
- function: [`SourceRepairCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/repair_graph_sources.py#L28)

## scripts/reparse_govinfo.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reparse_govinfo.py)

- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reparse_govinfo.py#L27)
- function: [`_matches(payload: dict, collections: set[str], congresses: list[int] \| None) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reparse_govinfo.py#L65)
- function: [`main() -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reparse_govinfo.py#L71)
- field: [`main.jobs_by_package: dict[str, str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/reparse_govinfo.py#L84)

## scripts/report_govinfo_coverage.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/report_govinfo_coverage.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/report_govinfo_coverage.py#L19)

## scripts/resume_queued_jobs.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/resume_queued_jobs.py)

- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/resume_queued_jobs.py#L39)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/resume_queued_jobs.py#L71)

## scripts/set_metasubject_override.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/set_metasubject_override.py)

- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/set_metasubject_override.py#L15)

## scripts/stage_graph_repair.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py)

- class: [`Operation(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L14)
- class: [`Options(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L20)
- field: [`Options.operation: Operation`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L21)
- field: [`Options.bundle: Path`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L22)
- field: [`Options.output: Path \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L23)
- field: [`Options.staging_url: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L24)
- class: [`GraphRepairCommand()`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L27)
- function: [`GraphRepairCommand.run(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/stage_graph_repair.py#L28)

## scripts/submit_ingest.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/submit_ingest.py)

- function: [`parse_args() -> argparse.Namespace`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/submit_ingest.py#L16)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/submit_ingest.py#L44)

## scripts/train_topic_model.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/train_topic_model.py)

- function: [`parse_args(argv: Sequence[str] \| None=None) -> TopicTrainingOptions`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/train_topic_model.py#L22)
- function: [`main() -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/69cde059f02933521bffc6881925f8a68fe8521d/scripts/train_topic_model.py#L48)
