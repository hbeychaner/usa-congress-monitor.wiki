> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/documentation/reference/symbols/deployment.md). Edit the repository source, not this wiki copy.

# deployment source reference

[All source areas](reference-symbols-README)

Generated from declarations; see the catalogue scope in the index.

## cdm/deployment/__init__.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/__init__.py)

No declarations in this module.


## cdm/deployment/capacity.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py)

- class: [`ResourceLimits(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L18)
- field: [`ResourceLimits.memory: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L19)
- class: [`Resources(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L22)
- field: [`Resources.limits: ResourceLimits`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L23)
- class: [`Deployment(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L26)
- field: [`Deployment.resources: Resources`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L27)
- class: [`ComposeService(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L30)
- field: [`ComposeService.profiles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L31)
- field: [`ComposeService.mem_limit: int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L32)
- field: [`ComposeService.deploy: Deployment`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L33)
- function: [`ComposeService.memory_limit(self) -> int \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L36)
- class: [`ComposeTopology(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L45)
- field: [`ComposeTopology.name: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L46)
- field: [`ComposeTopology.services: dict[ServiceName, ComposeService]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L47)
- class: [`DockerInfo(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L50)
- field: [`DockerInfo.memory_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L51)
- class: [`ComposeLabels(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L54)
- field: [`ComposeLabels.project: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L55)
- field: [`ComposeLabels.service: str \| None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L56)
- class: [`ContainerConfig(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L59)
- field: [`ContainerConfig.labels: ComposeLabels`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L60)
- class: [`HostConfig(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L63)
- field: [`HostConfig.memory: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L64)
- class: [`RunningContainer(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L67)
- field: [`RunningContainer.name: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L68)
- field: [`RunningContainer.config: ContainerConfig`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L69)
- field: [`RunningContainer.host: HostConfig`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L70)
- class: [`CapacityReport(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L73)
- field: [`CapacityReport.profiles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L74)
- field: [`CapacityReport.docker_memory_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L75)
- field: [`CapacityReport.requested_memory_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L76)
- field: [`CapacityReport.additional_running_memory_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L77)
- field: [`CapacityReport.reserve_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L78)
- field: [`CapacityReport.free_disk_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L79)
- field: [`CapacityReport.minimum_free_disk_bytes: int`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L80)
- field: [`CapacityReport.unbounded_services: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L81)
- field: [`CapacityReport.unknown_profiles: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L82)
- function: [`CapacityReport.blockers(self) -> list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L86)
- function: [`CapacityReport.admitted(self) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L104)
- class: [`CapacityAssessment()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L108)
- function: [`CapacityAssessment.__init__(self, policy: LocalCapacityPolicy) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L109)
- function: [`CapacityAssessment.assess(self, topologies: list[ComposeTopology], running: list[RunningContainer], docker: DockerInfo, profiles: list[str], free_disk_bytes: int) -> CapacityReport`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L112)
- field: [`CapacityAssessment.assess.selected: dict[tuple[str, ServiceName], int]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L120)
- field: [`CapacityAssessment.assess.unbounded: list[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L121)
- field: [`CapacityAssessment.assess.known_profiles: set[str]`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L122)
- class: [`DockerCapacityProbe()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L160)
- function: [`DockerCapacityProbe.__init__(self, root: Path, policy: LocalCapacityPolicy) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L161)
- function: [`DockerCapacityProbe._run(self, arguments: list[str], cwd: Path) -> str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L166)
- function: [`DockerCapacityProbe.inspect(self, profiles: list[str]) -> CapacityReport`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/capacity.py#L177)

## cdm/deployment/ollama.py

[Source](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py)

- class: [`ModelRequest(BaseModel)`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L17)
- field: [`ModelRequest.model: str`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L18)
- class: [`OllamaStartup()`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L21)
- function: [`OllamaStartup.__init__(self, config: OllamaConfig, session: requests.Session) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L22)
- function: [`OllamaStartup._available(self) -> bool`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L26)
- function: [`OllamaStartup.ensure(self, *, check_only: bool=False) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L37)
- function: [`OllamaStartup._start(self) -> None`](https://github.com/hbeychaner/usa-congress-monitor/blob/d14ee4e299ed62db24f6c354df1afb623a5f717e/cdm/deployment/ollama.py#L59)
