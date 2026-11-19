> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/documentation/reference/symbols/workers.md). Edit the repository source, not this wiki copy.

# workers source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## cdm/workers/__init__.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/__init__.py)

No declarations in this module.


## cdm/workers/analytics_runner.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py)

- class: [`AnalysisCancelled(Exception)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py#L22)
- class: [`AnalyticsJobRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py#L26)
- function: [`AnalyticsJobRunner.__init__(self, store: JobStore, training: Callable[[TopicTrainingOptions, Callable[[AnalysisProgress], None]], TopicTrainingJob], graph: Callable[[Callable[[AnalysisProgress], None]], GraphBuildJob], perspectives: Callable[[PerspectiveRequest, Callable[[AnalysisProgress], None]], PerspectiveBuildJob], cleanup: Callable[[str], None]) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py#L27)
- function: [`AnalyticsJobRunner.run(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py#L46)
- function: [`AnalyticsJobRunner.run.report(update: AnalysisProgress) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_runner.py#L58)

## cdm/workers/analytics_tasks.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_tasks.py)

- function: [`_container() -> WorkerContainer`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_tasks.py#L14)
- function: [`run_analytics_job(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/analytics_tasks.py#L24)

## cdm/workers/celery_app.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/celery_app.py)

No declarations in this module.


## cdm/workers/dispatch.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py)

- class: [`TaskName(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L16)
- class: [`TaskModule(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L26)
- class: [`JobDispatcher()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L30)
- function: [`JobDispatcher.__init__(self, app: Celery, queues: QueueConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L33)
- function: [`JobDispatcher.dispatch(self, kind: str, job_id: str, *, countdown: int \| None=None) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L63)
- class: [`JobSubmitter()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L78)
- function: [`JobSubmitter.__init__(self, store: JobStore, dispatcher: JobDispatcher) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L81)
- function: [`JobSubmitter.job_id(kind: str, payload: JsonObject) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L86)
- function: [`JobSubmitter.exists(self, kind: str, payload: JsonObject) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L91)
- function: [`JobSubmitter.submit(self, kind: str, payload: JsonObject, *, dispatch_existing: bool=True, dispatch: bool=True) -> JobRow`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L98)
- field: [`JobSubmitter.submit.existing: JobRow \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/dispatch.py#L107)

## cdm/workers/failures.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/failures.py)

- class: [`FailureClassifier()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/failures.py#L11)
- function: [`FailureClassifier.is_transient(self, exc: BaseException) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/failures.py#L60)
- function: [`FailureClassifier.is_retryable_error(self, error: str \| None) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/failures.py#L80)

## cdm/workers/govinfo_runner.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py)

- class: [`GovInfoCollection(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L41)
- class: [`GovInfoRecordParser(Protocol)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L47)
- function: [`GovInfoRecordParser.parse(self, xml: bytes \| str, package: GovInfoPackage) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L48)
- class: [`GovInfoCollectionSpec()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L51)
- function: [`GovInfoCollectionSpec.__init__(self, parser: GovInfoRecordParser, resource: str, parser_version: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L54)
- class: [`GovInfoPackageRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L62)
- function: [`GovInfoPackageRunner.__init__(self, store: JobStore, redis_client: Redis, submitter: JobSubmitter, dispatcher: JobDispatcher, redis_config: RedisConfig, session: requests.Session, rate_limiter: TokenBucket) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L65)
- function: [`GovInfoPackageRunner.run(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L94)
- class: [`GovInfoBatchRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L198)
- function: [`GovInfoBatchRunner.__init__(self, store: JobStore, dispatcher: JobDispatcher) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L201)
- function: [`GovInfoBatchRunner.run(self, batch_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L205)
- class: [`ReconciliationRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L216)
- function: [`ReconciliationRunner.__init__(self, store: JobStore, client: Elasticsearch) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L219)
- function: [`ReconciliationRunner.run(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/govinfo_runner.py#L223)

## cdm/workers/heartbeat.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/heartbeat.py)

- class: [`JobHeartbeat()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/heartbeat.py#L15)
- function: [`JobHeartbeat.__init__(self, store: JobStore, interval_seconds: float) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/heartbeat.py#L18)
- function: [`JobHeartbeat.watch(self, job_id: str) -> Iterator[None]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/heartbeat.py#L23)
- function: [`JobHeartbeat._beat(self, job_id: str, stop: threading.Event) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/heartbeat.py#L35)

## cdm/workers/index_runner.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py)

- class: [`ArchiveReplayer()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L22)
- function: [`ArchiveReplayer.__init__(self, client: Elasticsearch) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L25)
- function: [`ArchiveReplayer.replay(self, payload: IndexPayload) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L28)
- class: [`IndexJobRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L56)
- function: [`IndexJobRunner.__init__(self, store: JobStore, redis_client: Redis, client: Elasticsearch, indexing: IndexingConfig, default_group: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L57)
- function: [`IndexJobRunner.run(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L76)
- function: [`IndexJobRunner._claim_batch(self, job_id: str, payload: IndexPayload) -> list[JobRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L94)
- function: [`IndexJobRunner._index(self, payload: IndexPayload, jobs: dict[str, IndexPayload]) -> dict[str, IndexOutcome \| Exception]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L107)
- function: [`IndexJobRunner._finalize(self, job_id: str, jobs: dict[str, IndexPayload], outcomes: dict[str, IndexOutcome \| Exception]) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L127)
- field: [`IndexJobRunner._finalize.own_error: Exception \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L133)
- field: [`IndexJobRunner._finalize.own_result: IndexOutcome \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L134)
- function: [`IndexJobRunner._check_complete(self, payload: IndexPayload, outcome: IndexOutcome) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/index_runner.py#L153)

## cdm/workers/ingest_runner.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py)

- class: [`IngestSession()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L31)
- function: [`IngestSession.__init__(self, job_id: str, store: JobStore, redis_client: Redis, redis_config: RedisConfig, archive: JsonlRecordArchive, quarantine: SQLiteQuarantineArchive, library: LatestRecordArchive \| None=None, flush_every: int=100, on_flush: Callable[[str, int], str \| None] \| None=None) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L37)
- function: [`IngestSession.archive_record(self, resource: str, record: JsonObject) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L63)
- function: [`IngestSession.publish_record(self, resource: str, record: JsonObject) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L68)
- function: [`IngestSession.flush_resource(self, resource: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L78)
- function: [`IngestSession.flush_all(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L88)
- function: [`IngestSession.update_progress(self, resource: str, stage: CoverageStage, values: dict[str, int \| str \| None]) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L92)
- function: [`IngestSession.quarantine_validation_failure(self, resource: str, record: JsonObject, error: str, source_url: str \| None) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L104)
- class: [`IngestJobRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L121)
- function: [`IngestJobRunner.__init__(self, store: JobStore, redis_client: Redis, submitter: JobSubmitter, redis_config: RedisConfig, congress_api: CongressApiConfig, bill_states: IndexedBillStateReader, library: RecordLibrary, rate_limiter: TokenBucket, partial_index_every: int, dispatcher: JobDispatcher, queues: QueueConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L125)
- function: [`IngestJobRunner.should_queue_index_job(cls, resource: str) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L152)
- function: [`IngestJobRunner.run(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L155)
- function: [`IngestJobRunner._library_archive(self, payload: IngestPayload) -> LatestRecordArchive \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L199)
- function: [`IngestJobRunner._item_filter(self, payload: IngestPayload) -> StaleBillFilter \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L207)
- function: [`IngestJobRunner._run_pipeline(self, payload: IngestPayload, job_outdir: Path, session: IngestSession) -> list[ResourceResult]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L212)
- function: [`IngestJobRunner._queue_index_jobs(self, job_id: str, payload: IngestPayload, job_outdir: Path, results: list[ResourceResult], session: IngestSession) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L248)
- function: [`IngestJobRunner._flush_index(self, job_id: str, payload: IngestPayload, job_outdir: Path, resource: str, attempt: int, part: int) -> str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L272)
- function: [`IngestJobRunner._submit_index(self, job_id: str, payload: IngestPayload, job_outdir: Path, resource: str, expected_count: int \| None, *, attempt: int \| None=None, part: int \| None=None) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/ingest_runner.py#L287)

## cdm/workers/maintenance.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py)

- class: [`QueueDepthProbe()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L26)
- function: [`QueueDepthProbe.__init__(self, app: Celery) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L29)
- function: [`QueueDepthProbe.depth(self, queue: str) -> int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L32)
- class: [`ActiveJobProbe()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L45)
- function: [`ActiveJobProbe.__init__(self, app: Celery, timeout_seconds: float=5.0) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L48)
- function: [`ActiveJobProbe.job_ids(self) -> set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L52)
- class: [`RecoveryResult(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L67)
- field: [`RecoveryResult.recovered: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L68)
- field: [`RecoveryResult.skipped: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L69)
- class: [`JobRecoveryService()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L72)
- function: [`JobRecoveryService.__init__(self, store: JobStore, redis_client: Redis, dispatcher: JobDispatcher, probe: QueueDepthProbe, classifier: FailureClassifier, queues: QueueConfig, active_jobs: ActiveJobProbe) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L111)
- function: [`JobRecoveryService.index_redispatch_budget(self) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L129)
- function: [`JobRecoveryService.recover(self) -> RecoveryResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L135)
- function: [`JobRecoveryService._candidates(self) -> list[JobRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L146)
- function: [`JobRecoveryService._stale_active(self, now: datetime) -> list[JobRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L174)
- function: [`JobRecoveryService._failed_candidates(self) -> list[JobRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L185)
- function: [`JobRecoveryService._batched_package_ids(self) -> set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L201)
- field: [`JobRecoveryService._batched_package_ids.ids: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L202)
- function: [`JobRecoveryService._requeue(self, candidates: list[JobRow]) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L210)
- field: [`JobRecoveryService._requeue.recovered: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L212)
- field: [`JobRecoveryService._requeue.seen: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L213)
- class: [`RetentionResult(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L240)
- field: [`RetentionResult.pruned_jobs: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L241)
- field: [`RetentionResult.streams_deleted: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L242)
- field: [`RetentionResult.archives_deleted: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L243)
- field: [`RetentionResult.orphan_archives_deleted: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L244)
- field: [`RetentionResult.orphan_bytes_freed: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L245)
- field: [`RetentionResult.vacuumed: bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L246)
- field: [`RetentionResult.protected: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L247)
- class: [`RetentionService()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L250)
- function: [`RetentionService.__init__(self, store: JobStore, redis_client: Redis, ledger: LedgerConfig, govinfo: GovInfoConfig, data_root: Path=Path('data')) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L262)
- function: [`RetentionService.stream_source_job_id(cls, stream_name: str) -> str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L277)
- function: [`RetentionService.run(self) -> RetentionResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L285)
- function: [`RetentionService._protected_job_ids(self) -> set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L310)
- field: [`RetentionService._protected_job_ids.protected: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L311)
- function: [`RetentionService._delete_streams(self, protected: set[str], pruned_ids: set[str]) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L318)
- function: [`RetentionService._exists(self, job_id: str) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L346)
- function: [`RetentionService._delete_archives(self, pruned: list[PrunedJob]) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L353)
- class: [`GovInfoRefreshScheduler()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L371)
- function: [`GovInfoRefreshScheduler.__init__(self, submitter: JobSubmitter, discovery: GovInfoDiscovery) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L376)
- function: [`GovInfoRefreshScheduler.run(self, now: datetime) -> tuple[int, list[str]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L384)
- field: [`GovInfoRefreshScheduler.run.queued: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/maintenance.py#L386)

## cdm/workers/operations.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py)

- class: [`OperationsContainer(Container)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L42)
- function: [`OperationsContainer.analytics_cleanup(self) -> AnalyticsCleanup`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L46)
- function: [`OperationsContainer.enqueue_analytics_cleanup(self, parent_job_id: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L54)
- function: [`OperationsContainer.redis_client(self) -> Redis`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L64)
- function: [`OperationsContainer.job_heartbeat(self) -> JobHeartbeat`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L68)
- function: [`OperationsContainer.failure_classifier(self) -> FailureClassifier`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L72)
- function: [`OperationsContainer.task_retrier(self) -> TaskRetrier`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L76)
- function: [`OperationsContainer.govinfo_session(self) -> requests.Session`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L80)
- function: [`OperationsContainer.govinfo_rate_limiter(self) -> TokenBucket`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L84)
- function: [`OperationsContainer.congress_rate_limiter(self) -> TokenBucket`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L88)
- function: [`OperationsContainer.bill_state_reader(self) -> IndexedBillStateReader`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L95)
- function: [`OperationsContainer.record_library(self) -> RecordLibrary`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L99)
- function: [`OperationsContainer.ingest_runner(self) -> IngestJobRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L103)
- function: [`OperationsContainer.govinfo_package_runner(self) -> GovInfoPackageRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L113)
- function: [`OperationsContainer.govinfo_batch_runner(self) -> GovInfoBatchRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L121)
- function: [`OperationsContainer.reconciliation_runner(self) -> ReconciliationRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L125)
- function: [`OperationsContainer.index_runner(self) -> IndexJobRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L129)
- function: [`OperationsContainer.daily_ingest_planner(self) -> DailyIngestPlanner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L136)
- function: [`OperationsContainer.coverage_gap_planner(self) -> CoverageGapPlanner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L140)
- function: [`OperationsContainer.static_refresh_planner(self) -> StaticRefreshPlanner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L144)
- function: [`OperationsContainer.queue_depth_probe(self) -> QueueDepthProbe`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L148)
- function: [`OperationsContainer.active_job_probe(self) -> ActiveJobProbe`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L152)
- function: [`OperationsContainer.recovery_service(self) -> JobRecoveryService`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L156)
- function: [`OperationsContainer.retention_service(self) -> RetentionService`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L164)
- function: [`OperationsContainer.govinfo_refresh_scheduler(self) -> GovInfoRefreshScheduler`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/operations.py#L170)

## cdm/workers/planners.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py)

- function: [`congress_for_year(year: int) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L18)
- function: [`_iso_utc(moment: datetime) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L22)
- function: [`_parse_utc(value: str) -> datetime`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L26)
- class: [`DailyIngestPlanner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L31)
- function: [`DailyIngestPlanner.payload(self, today: date) -> IngestPayload`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L42)
- function: [`DailyIngestPlanner.bill_refresh_payload(self, today: date) -> IngestPayload`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L63)
- class: [`CoverageGapPlanner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L74)
- function: [`CoverageGapPlanner.__init__(self, store: JobStore, ledger: LedgerConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L88)
- function: [`CoverageGapPlanner.holes(self, intervals: list[tuple[datetime, datetime]], lookback_start: datetime, current: datetime) -> list[tuple[datetime, datetime]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L92)
- field: [`CoverageGapPlanner.holes.holes: list[tuple[datetime, datetime]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L110)
- function: [`CoverageGapPlanner.chunk(self, start: datetime, end: datetime) -> list[tuple[datetime, datetime]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L120)
- field: [`CoverageGapPlanner.chunk.chunks: list[tuple[datetime, datetime]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L121)
- function: [`CoverageGapPlanner.payloads(self, now: datetime \| None=None) -> list[IngestPayload]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L128)
- field: [`CoverageGapPlanner.payloads.payloads: list[IngestPayload]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L133)
- function: [`CoverageGapPlanner._intervals(rows: list[CoverageRow]) -> list[tuple[datetime, datetime]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L166)
- class: [`StaticRefreshPlanner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L179)
- function: [`StaticRefreshPlanner.payloads(self, today: date) -> list[IngestPayload]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L188)
- field: [`StaticRefreshPlanner.payloads.payloads: list[IngestPayload]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/planners.py#L192)

## cdm/workers/results.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py)

- class: [`JobResult(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L15)
- field: [`JobResult.job_id: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L20)
- field: [`JobResult.skipped: bool \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L21)
- field: [`JobResult.status: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L22)
- field: [`JobResult.cancelled: bool \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L23)
- field: [`JobResult.deferred: bool \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L24)
- field: [`JobResult.index_jobs: list[str] \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L25)
- field: [`JobResult.resource: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L26)
- field: [`JobResult.packages_dispatched: list[str] \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L27)
- field: [`JobResult.batched_jobs: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L28)
- class: [`RetryableTask(Protocol)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L31)
- class: [`RetryableTask._Request(Protocol)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L34)
- field: [`RetryableTask._Request.retries: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L35)
- field: [`RetryableTask.request: _Request`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L37)
- function: [`RetryableTask.retry(self, *, exc: BaseException, countdown: int, max_retries: int) -> BaseException`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L39)
- class: [`TaskRetrier()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L48)
- function: [`TaskRetrier.__init__(self, store: JobStore, queues: QueueConfig, classifier: FailureClassifier) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L51)
- function: [`TaskRetrier.handle(self, task: RetryableTask, job_id: str, exc: Exception) -> NoReturn`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L61)
- class: [`SkippedClaim()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L82)
- function: [`SkippedClaim.__init__(self, store: JobStore) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L85)
- function: [`SkippedClaim.result(self, job_id: str) -> JobResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/results.py#L88)

## cdm/workers/runtime.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py)

- class: [`WorkerContainer(OperationsContainer)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L50)
- function: [`WorkerContainer.graph_repair_capture(self) -> GraphRepairCapture`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L54)
- function: [`WorkerContainer.graph_repair_rehearsal(self, url: str) -> GraphRepairRehearsal`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L57)
- function: [`WorkerContainer.graph_source_repair(self, staging_url: str \| None=None) -> LiveGraphRepair`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L60)
- function: [`WorkerContainer.voting_graph_promotion(self) -> VotingGraphPromotion`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L69)
- function: [`WorkerContainer.topic_training_job(self, options: TopicTrainingOptions, report: Callable[[AnalysisProgress], None]) -> TopicTrainingJob`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L72)
- function: [`WorkerContainer.graph_build_job(self, report: Callable[[AnalysisProgress], None]) -> GraphBuildJob`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L113)
- function: [`WorkerContainer.perspective_build_job(self, request: PerspectiveRequest, report: Callable[[AnalysisProgress], None]) -> PerspectiveBuildJob`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L124)
- function: [`WorkerContainer.topic_model_reader(self) -> TopicModelReader`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L136)
- function: [`WorkerContainer.metasubject_override_store(self) -> MetasubjectOverrideStore`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L144)
- function: [`WorkerContainer.metasubject_repository(self) -> MetasubjectRepository`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L150)
- function: [`WorkerContainer.congress_corpus_reader(self) -> CongressCorpusReader`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L158)
- function: [`WorkerContainer.boilerplate_learner(self) -> BoilerplateLearner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L169)
- function: [`WorkerContainer.perspective_builder(self, *, use_llm: bool, lexicon: BoilerplateLexicon) -> PerspectiveBuilder`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L176)
- function: [`WorkerContainer.perspective_runner(self, *, use_llm: bool) -> PerspectiveRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L191)
- function: [`WorkerContainer.analytics_runner(self) -> AnalyticsJobRunner`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/runtime.py#L201)

## cdm/workers/tasks.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py)

- function: [`_container() -> OperationsContainer`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L33)
- function: [`warm_store(sender: WorkController \| None=None, **_: object) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L38)
- function: [`_execute(task: object, job_id: str, run: Callable[[str], JobResult], container: OperationsContainer \| None=None) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L61)
- function: [`_retry(task: object, job_id: str, exc: Exception, container: OperationsContainer \| None=None) -> NoReturn`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L73)
- function: [`run_ingest_job(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L88)
- function: [`run_analytics_cleanup(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L93)
- function: [`run_govinfo_bulk_job(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L99)
- function: [`run_govinfo_bulk_batch(self: object, batch_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L105)
- function: [`run_index_job(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L111)
- function: [`run_reconciliation_job(self: object, job_id: str) -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L116)
- function: [`schedule_daily_ingest() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L122)
- function: [`schedule_coverage_gaps() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L138)
- function: [`schedule_bill_refresh() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L151)
- function: [`schedule_static_refresh() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L168)
- function: [`schedule_topic_training() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L180)
- function: [`schedule_member_graph_build() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L186)
- function: [`schedule_perspective_build() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L192)
- function: [`schedule_vote_refresh() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L202)
- function: [`schedule_govinfo_refresh() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L213)
- function: [`recover_failed_ingest_jobs() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L220)
- function: [`trim_logs() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L227)
- function: [`run_retention_maintenance() -> JsonObject`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/workers/tasks.py#L234)
