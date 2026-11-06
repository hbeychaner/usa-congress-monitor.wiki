> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/documentation/reference/symbols/perspectives.md). Edit the repository source, not this wiki copy.

# perspectives source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## cdm/perspectives/__init__.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/__init__.py)

No declarations in this module.


## cdm/perspectives/boilerplate.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py)

- class: [`BoilerplateLearner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py#L18)
- function: [`BoilerplateLearner.__init__(self, config: PerspectiveConfig, base: Tokenizer) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py#L21)
- function: [`BoilerplateLearner.learn(self, texts_by_topic: Mapping[int, Sequence[str]]) -> BoilerplateLexicon`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py#L25)
- function: [`BoilerplateLearner._rare_names(self, topics: list[Sequence[str]]) -> frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py#L36)
- function: [`BoilerplateLearner._spread(self, analyzer: Analyzer, topics: list[Sequence[str]], *, corpus_cap: bool) -> frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/boilerplate.py#L52)

## cdm/perspectives/builder.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py)

- class: [`GroupSummary()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L35)
- field: [`GroupSummary.sample_titles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L36)
- field: [`GroupSummary.summary: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L37)
- function: [`_log_odds(hits: int, total: int) -> float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L40)
- class: [`PerspectiveBuilder()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L44)
- function: [`PerspectiveBuilder.__init__(self, config: PerspectiveConfig, clusterer: PerspectiveClusterer, terms: DistinctiveTerms, evidence: TermEvidence, subjects: SubjectContrast, labeler: PerspectiveLabeler, summarizer: ApproachSummarizer) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L47)
- function: [`PerspectiveBuilder.build(self, *, congress: int, topic_id: int, topic_label: str, bills: list[PerspectiveBill]) -> TopicPerspectives`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L65)
- function: [`PerspectiveBuilder._party_bills(bills: list[PerspectiveBill]) -> list[PartyBillCount]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L112)
- function: [`PerspectiveBuilder._bilateral(self, topic_label: str, bills: list[PerspectiveBill]) -> BilateralSupport \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L118)
- function: [`PerspectiveBuilder._pool(self) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L150)
- function: [`PerspectiveBuilder._supported(self, candidates: list[str], bills: list[PerspectiveBill]) -> list[TermUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L153)
- function: [`PerspectiveBuilder._summary(self, topic_label: str, group: str, terms: list[TermUse], subjects: list[SubjectUse], bills: list[PerspectiveBill]) -> GroupSummary`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L161)
- function: [`PerspectiveBuilder._party_terms(self, topic_label: str, bills: list[PerspectiveBill]) -> list[PartyTerms]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L184)
- field: [`PerspectiveBuilder._party_terms.result: list[PartyTerms]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L203)
- function: [`PerspectiveBuilder._perspective(self, congress: int, topic_id: int, topic_label: str, cluster: int, clusters: ClusterResult, bills: list[PerspectiveBill], terms: list[str]) -> Perspective`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L224)
- function: [`PerspectiveBuilder._parties(members: list[PerspectiveBill], everyone: list[PerspectiveBill]) -> list[PartyShare]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L254)
- field: [`PerspectiveBuilder._parties.shares: list[PartyShare]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/builder.py#L259)

## cdm/perspectives/clustering.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py)

- class: [`ClusterResult()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L28)
- field: [`ClusterResult.labels: Labels`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L29)
- field: [`ClusterResult.silhouette: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L30)
- field: [`ClusterResult.stability: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L31)
- field: [`ClusterResult.features: Matrix`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L32)
- function: [`ClusterResult.count(self) -> int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L35)
- function: [`ClusterResult.nearest(self, cluster: int, limit: int) -> list[int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L38)
- class: [`PerspectiveClusterer()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L46)
- function: [`PerspectiveClusterer.__init__(self, config: PerspectiveConfig, tokenizer: Tokenizer) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L49)
- function: [`PerspectiveClusterer.features(self, texts: Sequence[str]) -> Matrix \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L53)
- function: [`PerspectiveClusterer.cluster(self, texts: Sequence[str]) -> ClusterResult \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L76)
- field: [`PerspectiveClusterer.cluster.best: tuple[int, Labels, float] \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L86)
- function: [`PerspectiveClusterer._fit(features: Matrix, count: int, seed: int) -> Labels`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L105)
- function: [`PerspectiveClusterer._stability(self, features: Matrix, count: int, labels: Labels) -> float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/clustering.py#L109)

## cdm/perspectives/corpus.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py)

- class: [`CongressCorpus()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L42)
- field: [`CongressCorpus.congress: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L45)
- field: [`CongressCorpus.bills: dict[str, PerspectiveBill]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L46)
- field: [`CongressCorpus.documents: dict[str, TopicDocument]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L47)
- class: [`MemberPartyReader()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L50)
- function: [`MemberPartyReader.__init__(self, client: Elasticsearch) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L53)
- function: [`MemberPartyReader.read(self) -> dict[str, PartyGroup]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L56)
- field: [`MemberPartyReader.read.parties: dict[str, PartyGroup]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L57)
- class: [`MemberNameReader()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L75)
- function: [`MemberNameReader.__init__(self, client: Elasticsearch) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L78)
- function: [`MemberNameReader.read(self) -> BoilerplateLexicon`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L81)
- field: [`MemberNameReader.read.names: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L82)
- field: [`MemberNameReader.read.places: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L83)
- class: [`BipartisanVoteReader()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L102)
- function: [`BipartisanVoteReader.__init__(self, client: Elasticsearch, parties: dict[str, PartyGroup], config: PerspectiveConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L105)
- function: [`BipartisanVoteReader.read(self, congress: int) -> set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L118)
- field: [`BipartisanVoteReader.read.bills: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L134)
- function: [`BipartisanVoteReader.backed_by_both(self, yea_ids: list[str] \| None, nay_ids: list[str] \| None) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L143)
- function: [`BipartisanVoteReader._yea_share(self, party: PartyGroup, yea_ids: list[str], nay_ids: list[str]) -> float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L151)
- class: [`MeasureFilter()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L159)
- function: [`MeasureFilter.__init__(self, config: PerspectiveConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L162)
- function: [`MeasureFilter.is_policy(self, measure_type: str, title: str) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L168)
- class: [`CongressCorpusReader()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L172)
- function: [`CongressCorpusReader.__init__(self, client: Elasticsearch, parties: dict[str, PartyGroup], config: PerspectiveConfig, measures: MeasureFilter, votes: BipartisanVoteReader) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L175)
- function: [`CongressCorpusReader.read(self, congress: int) -> CongressCorpus`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L189)
- field: [`CongressCorpusReader.read.bills: dict[str, PerspectiveBill]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L209)
- function: [`CongressCorpusReader._measure_type(source: dict[str, Any], doc_id: str) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L234)
- function: [`CongressCorpusReader._bipartisan(self, sponsor_party: PartyGroup \| None, cosponsor_ids: list[str] \| None) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L242)
- function: [`CongressCorpusReader._sponsor_id(sponsor_ids: list[str] \| None) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L255)
- function: [`CongressCorpusReader._subjects(source: dict[str, Any]) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L259)
- function: [`CongressCorpusReader._party(self, sponsor_ids: list[str] \| None) -> PartyGroup \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/corpus.py#L266)

## cdm/perspectives/evidence.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py)

- class: [`TermEvidence()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L18)
- function: [`TermEvidence.__init__(self, config: PerspectiveConfig, tokenizer: Tokenizer) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L21)
- function: [`TermEvidence.describe(self, terms: Sequence[str], bills: Sequence[PerspectiveBill]) -> list[TermUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L25)
- field: [`TermEvidence.describe.users: dict[str, list[PerspectiveBill]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L29)
- field: [`TermEvidence.describe.described: list[TermUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L34)
- field: [`TermEvidence.describe.seen: set[frozenset[str]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L35)
- class: [`SubjectContrast()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L63)
- function: [`SubjectContrast.__init__(self, config: PerspectiveConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L66)
- function: [`SubjectContrast.top(self, inside: Sequence[PerspectiveBill], outside: Sequence[PerspectiveBill]) -> list[SubjectUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L69)
- field: [`SubjectContrast.top.scored: list[tuple[float, SubjectUse]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L74)
- field: [`SubjectContrast.top.kept: list[SubjectUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L91)
- function: [`SubjectContrast._same_idea(first: str, second: str) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/evidence.py#L100)

## cdm/perspectives/job.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/job.py)

- class: [`PerspectiveBuildJob()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/job.py#L11)
- function: [`PerspectiveBuildJob.__init__(self, runner: PerspectiveRunner, repository: PerspectiveRepository, report: Callable[[AnalysisProgress], None]) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/job.py#L12)
- function: [`PerspectiveBuildJob.run(self, request: PerspectiveRequest) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/job.py#L22)

## cdm/perspectives/labeler.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py)

- class: [`PerspectiveLabelConfig(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L12)
- field: [`PerspectiveLabelConfig.system_prompt: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L13)
- field: [`PerspectiveLabelConfig.max_words: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L23)
- field: [`PerspectiveLabelConfig.title_chars: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L24)
- class: [`PerspectiveLabeler()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L27)
- function: [`PerspectiveLabeler.__init__(self, ollama: OllamaClient, *, enabled: bool=True, config: PerspectiveLabelConfig \| None=None) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L30)
- function: [`PerspectiveLabeler.label(self, topic: str, terms: list[str], titles: list[str]) -> LabelResult`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/labeler.py#L47)

## cdm/perspectives/lexicon.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py)

- class: [`BoilerplateLexicon()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L9)
- field: [`BoilerplateLexicon.words: frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L10)
- field: [`BoilerplateLexicon.phrases: frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L11)
- field: [`BoilerplateLexicon.person_names: frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L12)
- field: [`BoilerplateLexicon.place_names: frozenset[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L13)
- function: [`BoilerplateLexicon.with_names(self, person_names: frozenset[str]) -> BoilerplateLexicon`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L15)
- function: [`BoilerplateLexicon.with_terms(self, words: frozenset[str], phrases: frozenset[str]) -> BoilerplateLexicon`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/lexicon.py#L20)

## cdm/perspectives/models.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py)

- field: [`MAJOR_PARTIES: tuple[PartyGroup, ...]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L11)
- class: [`PerspectiveBill(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L14)
- field: [`PerspectiveBill.doc_id: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L17)
- field: [`PerspectiveBill.title: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L18)
- field: [`PerspectiveBill.text: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L19)
- field: [`PerspectiveBill.sponsor_party: PartyGroup \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L20)
- field: [`PerspectiveBill.sponsor_id: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L21)
- field: [`PerspectiveBill.subjects: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L23)
- field: [`PerspectiveBill.bipartisan: bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L25)
- class: [`PartyShare(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L28)
- field: [`PartyShare.party: PartyGroup`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L31)
- field: [`PartyShare.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L32)
- field: [`PartyShare.share: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L33)
- field: [`PartyShare.lean: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L35)
- class: [`Perspective(LabelProvenance)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L38)
- field: [`Perspective.congress: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L43)
- field: [`Perspective.topic_id: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L44)
- field: [`Perspective.perspective_id: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L45)
- field: [`Perspective.label: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L46)
- field: [`Perspective.size: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L47)
- field: [`Perspective.terms: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L48)
- field: [`Perspective.sample_titles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L49)
- field: [`Perspective.parties: list[PartyShare]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L50)
- class: [`BillRef(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L53)
- field: [`BillRef.doc_id: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L54)
- field: [`BillRef.title: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L55)
- class: [`TermUse(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L58)
- field: [`TermUse.term: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L61)
- field: [`TermUse.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L62)
- field: [`TermUse.sponsors: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L63)
- field: [`TermUse.examples: list[BillRef]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L64)
- class: [`SubjectUse(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L67)
- field: [`SubjectUse.name: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L70)
- field: [`SubjectUse.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L71)
- field: [`SubjectUse.share: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L72)
- class: [`PartyTerms(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L75)
- field: [`PartyTerms.party: PartyGroup`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L78)
- field: [`PartyTerms.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L79)
- field: [`PartyTerms.terms: list[TermUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L80)
- field: [`PartyTerms.subjects: list[SubjectUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L81)
- field: [`PartyTerms.sample_titles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L82)
- field: [`PartyTerms.summary: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L83)
- class: [`BilateralSupport(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L86)
- field: [`BilateralSupport.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L89)
- field: [`BilateralSupport.bipartisan_bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L90)
- field: [`BilateralSupport.share: float`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L91)
- field: [`BilateralSupport.bilateral: bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L92)
- field: [`BilateralSupport.terms: list[TermUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L94)
- field: [`BilateralSupport.subjects: list[SubjectUse]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L95)
- field: [`BilateralSupport.sample_titles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L96)
- field: [`BilateralSupport.summary: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L98)
- class: [`PartyBillCount(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L101)
- field: [`PartyBillCount.party: PartyGroup`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L104)
- field: [`PartyBillCount.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L105)
- class: [`TopicPerspectives(ResponseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L108)
- field: [`TopicPerspectives.congress: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L111)
- field: [`TopicPerspectives.topic_id: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L112)
- field: [`TopicPerspectives.topic_label: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L113)
- field: [`TopicPerspectives.bills: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L114)
- field: [`TopicPerspectives.party_bills: list[PartyBillCount]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L115)
- field: [`TopicPerspectives.silhouette: float \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L116)
- field: [`TopicPerspectives.stability: float \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L117)
- field: [`TopicPerspectives.passed: bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L118)
- field: [`TopicPerspectives.party_terms: list[PartyTerms]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L119)
- field: [`TopicPerspectives.bilateral: BilateralSupport \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L120)
- field: [`TopicPerspectives.perspectives: list[Perspective]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L121)
- field: [`TopicPerspectives.skipped_reason: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/models.py#L122)

## cdm/perspectives/runner.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py)

- class: [`NoTopicModelError(RuntimeError)`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L20)
- class: [`PerspectiveRunner()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L24)
- function: [`PerspectiveRunner.__init__(self, config: PerspectiveConfig, topics: TopicModelReader, corpus: CongressCorpusReader, learner: BoilerplateLearner, builders: BuilderFactory) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L27)
- function: [`PerspectiveRunner.source_version(self) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L41)
- function: [`PerspectiveRunner.run(self, congress: int, model_version: str, *, topic_ids: list[int] \| None=None, top_topics: int \| None=None, on_topic: TopicCallback \| None=None) -> list[TopicPerspectives]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L47)
- field: [`PerspectiveRunner.run.bills_by_topic: defaultdict[int, list[str]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L59)
- field: [`PerspectiveRunner.run.results: list[TopicPerspectives]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L70)
- function: [`PerspectiveRunner._selected(self, bills_by_topic: dict[int, list[str]], topic_ids: list[int] \| None, top_topics: int \| None) -> list[int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/runner.py#L83)

## cdm/perspectives/summarizer.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/summarizer.py)

- class: [`ApproachSummarizer()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/summarizer.py#L23)
- function: [`ApproachSummarizer.__init__(self, ollama: OllamaClient, *, enabled: bool=True) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/summarizer.py#L26)
- function: [`ApproachSummarizer.summarize(self, topic: str, group: str, terms: list[str], subjects: list[str], titles: list[str]) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/summarizer.py#L30)

## cdm/perspectives/terms.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py)

- class: [`Tokenizer()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L138)
- function: [`Tokenizer.__init__(self, lexicon: BoilerplateLexicon, max_ngram: int=3) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L141)
- function: [`Tokenizer.content_words(text: str) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L146)
- function: [`Tokenizer.words(self, text: str) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L154)
- function: [`Tokenizer.terms(self, text: str) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L159)
- function: [`Tokenizer.ngrams(self, text: str) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L163)
- field: [`Tokenizer.ngrams.phrases: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L165)
- function: [`Tokenizer.stem(word: str) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L176)
- function: [`Tokenizer._keeps(self, run: list[str]) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L190)
- function: [`Tokenizer._is_sponsor_line(self, name: str, place: str) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L205)
- class: [`DistinctiveTerms()`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L210)
- function: [`DistinctiveTerms.__init__(self, config: PerspectiveConfig, tokenizer: Tokenizer) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L213)
- function: [`DistinctiveTerms.matching(self, texts: Sequence[str], terms: Sequence[str], limit: int) -> list[int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L217)
- function: [`DistinctiveTerms.top(self, texts: Sequence[str], groups: NDArray[np.intp], limit: int \| None=None) -> dict[int, list[str]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L226)
- field: [`DistinctiveTerms.top.result: dict[int, list[str]]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L247)
- function: [`DistinctiveTerms._longest(ranked: list[str]) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/7e03938872a438725983f473456121cc78a6b184/cdm/perspectives/terms.py#L264)
