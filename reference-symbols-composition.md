> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/documentation/reference/symbols/composition.md). Edit the repository source, not this wiki copy.

# composition source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## cdm/__init__.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/__init__.py)

No declarations in this module.


## cdm/container.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py)

- class: [`Container()`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L49)
- function: [`Container.__init__(self, config: AppConfig) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L56)
- function: [`Container.job_store(self) -> JobStore`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L60)
- function: [`Container.job_dispatcher(self) -> JobDispatcher`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L64)
- function: [`Container.job_submitter(self) -> JobSubmitter`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L68)
- function: [`Container.analytics_jobs(self) -> AnalyticsJobs`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L72)
- function: [`Container.elastic_client(self) -> Elasticsearch`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L76)
- function: [`Container.ollama_client(self) -> OllamaClient`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L80)
- function: [`Container.topic_labeler(self) -> TopicLabeler`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L84)
- function: [`Container.embedding_store(self, model: str \| None=None, *, index: str \| None=None) -> EmbeddingStore`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L87)
- function: [`Container.topic_publications(self) -> TopicPublicationStore`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L104)
- function: [`Container.retirement_reporter(self) -> RetirementReporter`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L110)
- function: [`Container.perspective_repository(self) -> PerspectiveRepository`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L118)
- function: [`Container.party_service(self) -> PartyService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L124)
- function: [`Container.similar_bill_service(self) -> SimilarBillService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L132)
- function: [`Container.committee_service(self) -> CommitteeService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L140)
- function: [`Container.bill_service(self) -> BillService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L144)
- function: [`Container.vote_service(self) -> VoteService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L152)
- function: [`Container.vote_breakdown_service(self) -> VoteBreakdownService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L156)
- function: [`Container.state_service(self) -> StateService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L160)
- function: [`Container.search_service(self) -> SearchService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L164)
- function: [`Container.subject_service(self) -> SubjectService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L170)
- function: [`Container.topic_service(self) -> TopicService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L174)
- function: [`Container.member_service(self) -> MemberService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L183)
- function: [`Container.jobs_engine(self) -> Engine`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L189)
- function: [`Container.admin_service(self) -> AdminService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L193)
- function: [`Container.graph_service(self) -> GraphService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L197)
- function: [`Container.sponsored_bills(self) -> SponsoredBillReader`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L206)
- function: [`Container.neighborhood_service(self) -> NeighborhoodService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L210)
- function: [`Container.topic_neighborhood_service(self) -> TopicNeighborhoodService`](https://github.com/hbeychaner/usa-congress-monitor/blob/e61f90892bbe8d87dabaace5d60039bddd2f2cae/cdm/container.py#L220)
