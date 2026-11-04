> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/documentation/reference/symbols/topics.md). Edit the repository source, not this wiki copy.

# topics source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## cdm/topics/__init__.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/__init__.py)

No declarations in this module.


## cdm/topics/retirement.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py)

- class: [`ReferenceState(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L17)
- class: [`ReferenceKind(StrEnum)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L23)
- class: [`PublishedReference(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L30)
- field: [`PublishedReference.kind: ReferenceKind`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L31)
- field: [`PublishedReference.model_version: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L32)
- field: [`PublishedReference.congress: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L33)
- class: [`_PerspectiveLineage(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L36)
- field: [`_PerspectiveLineage.kind: PerspectiveKind`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L37)
- field: [`_PerspectiveLineage.congress: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L38)
- field: [`_PerspectiveLineage.model_version: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L39)
- class: [`TopicRunReview(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L42)
- field: [`TopicRunReview.run: CompletedTopicRun`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L43)
- field: [`TopicRunReview.state: ReferenceState`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L44)
- field: [`TopicRunReview.cache_state: ReferenceState`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L45)
- field: [`TopicRunReview.cache_shared_with: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L46)
- class: [`RetirementReport(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L49)
- field: [`RetirementReport.generated_at: AwareDatetime`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L50)
- field: [`RetirementReport.deletion_authorized: Literal[False]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L51)
- field: [`RetirementReport.current_run: CompletedTopicRun \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L52)
- field: [`RetirementReport.runs: list[TopicRunReview]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L53)
- field: [`RetirementReport.references: list[PublishedReference]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L54)
- field: [`RetirementReport.legacy_embedding_index: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L55)
- field: [`RetirementReport.unknown_cache_versions: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L56)
- field: [`RetirementReport.warnings: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L57)
- field: [`RetirementReport.limitations: tuple[str, ...]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L58)
- class: [`RetirementReporter()`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L69)
- function: [`RetirementReporter.__init__(self, publications: TopicPublicationStore, graphs: GraphStore, legacy_embedding_index: str) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L70)
- function: [`RetirementReporter._inventory(self) -> tuple[list[CompletedTopicRun], list[_PerspectiveLineage]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L80)
- field: [`RetirementReporter._inventory.runs: list[CompletedTopicRun]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L83)
- field: [`RetirementReporter._inventory.perspectives: list[_PerspectiveLineage]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L84)
- function: [`RetirementReporter.report(self) -> RetirementReport`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L117)
- field: [`RetirementReporter.report.references: list[PublishedReference]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L120)
- field: [`RetirementReporter.report.warnings: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L121)
- field: [`RetirementReporter.report.reviews: list[TopicRunReview]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/retirement.py#L180)

## cdm/topics/training.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py)

- class: [`TopicTrainingOutput(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L50)
- field: [`TopicTrainingOutput.documents: list[TopicDocument]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L51)
- field: [`TopicTrainingOutput.topics: list[TopicSummaryRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L52)
- field: [`TopicTrainingOutput.assignments: list[TopicAssignment]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L53)
- field: [`TopicTrainingOutput.over_time: list[TopicTimeBin]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L54)
- field: [`TopicTrainingOutput.metasubjects: list[Metasubject]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L55)
- field: [`TopicTrainingOutput.grouped_assignments: list[MetasubjectAssignment]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L56)
- field: [`TopicTrainingOutput.metasubject_over_time: list[MetasubjectOverTimeRow]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L57)
- function: [`TopicTrainingOutput.validate_coverage(self) -> Self`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L60)
- field: [`TopicTrainingOutput.validate_coverage.topic_totals: Counter[int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L125)
- field: [`TopicTrainingOutput.validate_coverage.group_totals: Counter[int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L126)
- function: [`TopicTrainingOutput.counts(self) -> TopicRunCounts`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L143)
- class: [`TopicTrainingJob()`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L153)
- function: [`TopicTrainingJob.__init__(self, client: Elasticsearch, publications: TopicPublicationStore, repository: MetasubjectRepository, modeler: TopicModeler, builder: MetasubjectBuilder, assigner_factory: Callable[[list[Metasubject]], MetasubjectAssigner], options: TopicTrainingOptions, report: Callable[[TrainingProgress], None], labeler: TopicLabeler \| None=None, progress: TrainingProgressConfig \| None=None) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L154)
- function: [`TopicTrainingJob._stage(self, stage: str, progress: float) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L179)
- function: [`TopicTrainingJob._fetch(self) -> list[TopicDocument]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L182)
- field: [`TopicTrainingJob._fetch.collected: list[JsonObject]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L211)
- function: [`TopicTrainingJob._embedding_progress(self, fraction: float) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L221)
- function: [`TopicTrainingJob._fit(self, documents: list[TopicDocument]) -> TopicTrainingOutput`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L230)
- function: [`TopicTrainingJob._actions(self, output: TopicTrainingOutput, run: TopicRunSpecification) -> Iterator[JsonObject]`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L294)
- function: [`TopicTrainingJob.execute(self) -> CompletedTopicRun \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/760137f37912f8a061a0f129c42856f9ad514628/cdm/topics/training.py#L344)
