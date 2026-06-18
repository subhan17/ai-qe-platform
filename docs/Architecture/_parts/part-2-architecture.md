## 4. Logical Architecture

The AI QE Platform is logically decomposed into nine domains, each representing a cohesive cluster of responsibility with a well-defined boundary and a stable interface surface. This decomposition follows Domain-Driven Design principles: each domain owns its own vocabulary, its own state transitions, and its own contracts with adjacent domains. The Configuration Domain anchors the system, providing environment-specific settings and runtime parameters to all other domains without depending on any of them. The Core Execution Domain encapsulates all test execution concerns — UI automation through Playwright, API automation through the request chain model, browser lifecycle management, and execution orchestration. The AI Intelligence Domain contains the seven AI agents and the LLM Abstraction Layer; it reasons about execution events but does not participate in execution itself. The Healing Domain translates AI agent outputs into concrete remediation artifacts — evidence packages, Git branches, and pull requests. The Data Domain manages test data sourcing, synthetic generation, masking, and schema validation. The Security Domain governs secret resolution, vault integrations, credential isolation, and audit trails. The Observability Domain provides distributed tracing, structured logging, and metrics emission as a cross-cutting service consumed by all other domains. The Reporting Domain aggregates execution results, AI insights, and platform health metrics into structured reports and dashboards. The Delivery Domain manages CI/CD integration, environment-aware execution configuration, and pipeline-level quality gates.

The dependency structure between domains is strictly hierarchical and directional. Inner domains — those with narrower scope and higher stability — must never depend on outer domains. The Configuration Domain has no outward dependencies. The Core Execution Domain depends only on Configuration. The AI Intelligence Domain depends on Core Execution events and Configuration, but only through the Event Bus — never through direct module imports. The Healing Domain depends on the AI Intelligence Domain's outputs and the Data Domain's artifact storage. Security and Observability are consumed by all other domains as cross-cutting services, but they do not depend on the domains that consume them. Reporting and Delivery are the outermost consumers, aggregating from all other domains without contributing dependencies back into the execution core. This hierarchy is the architectural constraint that keeps the platform maintainable as it scales to 100+ modules.

```mermaid
graph LR
    CONFIG["Configuration Domain"]
    CORE["Core Execution Domain"]
    AI["AI Intelligence Domain"]
    HEAL["Healing Domain"]
    DATA["Data Domain"]
    SEC["Security Domain"]
    OBS["Observability Domain"]
    RPT["Reporting Domain"]
    DEL["Delivery Domain"]

    CONFIG -->|"uses"| CORE
    CONFIG -->|"uses"| AI
    CONFIG -->|"uses"| HEAL
    CONFIG -->|"uses"| DATA
    CONFIG -->|"uses"| SEC
    CONFIG -->|"uses"| OBS
    CONFIG -->|"uses"| RPT
    CONFIG -->|"uses"| DEL

    CORE -->|"emits events to"| AI
    CORE -->|"emits events to"| OBS
    CORE -->|"reads from"| DATA
    CORE -->|"reads from"| SEC

    AI -->|"emits events to"| HEAL
    AI -->|"emits events to"| RPT
    AI -->|"emits events to"| OBS

    HEAL -->|"emits events to"| RPT
    HEAL -->|"emits events to"| DEL
    HEAL -->|"emits events to"| OBS

    DATA -->|"emits events to"| OBS
    SEC -->|"emits events to"| OBS

    RPT -->|"uses"| OBS
    DEL -->|"reads from"| RPT
    DEL -->|"emits events to"| OBS
```

The dependency rule that governs this diagram is non-negotiable: the arrow of dependency must always point from outer, less-stable domains toward inner, more-stable domains — never in the reverse direction. The Core Execution Domain is a foundational primitive; it must not acquire a dependency on the AI Intelligence Domain, the Reporting Domain, or the Delivery Domain, because those domains are subject to more frequent change and have broader integration surfaces. Violating this rule produces the most damaging form of coupling in a layered system: a change in an outer domain propagates instability into the execution core, which destabilizes every domain that depends on it. This constraint must be enforced through TypeScript project references, import linting rules, and architectural governance, not merely by convention. When a contributor's code causes a dependency arrow to reverse — however small and pragmatic the justification — it is an architectural defect, not a trade-off.

The AI Intelligence Domain's isolation from the Core Execution Domain via the Event Bus is the most consequential structural decision in the logical architecture. Execution workers publish domain events — `test.locator.failed`, `test.execution.completed`, `test.suite.finished` — to the Event Bus and immediately continue execution. They have no knowledge of which agents are subscribed to those events, how many are running, or how long they take to respond. The AI Intelligence Domain's agents consume those events asynchronously, perform LLM-backed reasoning that may take seconds to complete, and publish their outputs as new downstream events. This design eliminates LLM latency from the execution critical path entirely. It also means the AI Intelligence Domain can be scaled, upgraded, or replaced — including swapping the underlying LLM provider from Claude Sonnet to any other supported provider — without any awareness or modification on the part of the execution runtime. The Event Bus is the seam; it is not a convenience, it is the boundary that makes the AI layer truly independent.

---

## 5. Layered Architecture

The AI QE Platform's structural foundation is a strict ten-layer model in which each layer exposes a stable interface to the layer above it and depends only on the abstractions published by the layer below. This model is not an organizational convenience; it is an enforcement mechanism. A contributor working at the AI Agent Layer cannot reach past its published boundary into the Playwright execution primitives of the Core Framework Layer. A plugin implementing a new reporting adapter cannot access the secret resolution logic in the Security Layer. Layer boundaries are the primary mechanism by which the platform remains maintainable across hundreds of modules, dozens of contributors, and multiple years of active development. Every layer is independently replaceable: the implementation within any layer can be swapped for an alternative without affecting any other layer, provided the interface contract is preserved.

The layer model is organized as a vertical stack from foundational concerns at the bottom to consumer-facing integration surfaces at the top. Lower layers are more stable, more depended upon, and less frequently changed. Upper layers are more volatile, more frequently extended, and more closely tied to the organizational and infrastructure context in which the platform operates. This stability gradient is deliberate: it means that changes to CI/CD integration strategies or cloud execution targets — which evolve frequently — do not impose change pressure on the configuration management or core execution logic that every layer above them depends on. Dependency injection and inversion of control are applied uniformly throughout the stack, ensuring that concrete implementations are wired at runtime rather than embedded as hard references within any layer's business logic.

```mermaid
graph TB
    CICD["Layer 10: CI/CD Integration Layer"]
    CLOUD["Layer 9: Cloud Execution Layer"]
    OBS["Layer 8: Observability Layer"]
    RPT["Layer 7: Reporting Layer"]
    HEAL["Layer 6: Self-Healing Layer"]
    AI["Layer 5: AI Agent Layer"]
    SEC["Layer 4: Security Layer"]
    DATA["Layer 3: Test Data Layer"]
    CORE["Layer 2: Core Framework Layer (UI Layer + API Layer)"]
    CONFIG["Layer 1: Configuration Layer"]

    CICD --> CLOUD
    CLOUD --> OBS
    OBS --> RPT
    RPT --> HEAL
    HEAL --> AI
    AI --> SEC
    SEC --> DATA
    DATA --> CORE
    CORE --> CONFIG
```

**Configuration Layer** — Responsibilities: load and validate environment-specific configuration from files, environment variables, and remote configuration sources; resolve environment identifiers to concrete runtime parameters; enforce schema validation against a typed configuration model; expose a read-only configuration interface to all layers above.
Inward dependencies: none. This is the innermost layer.
Key interface exposed: `IConfigProvider` — a typed, read-only configuration accessor consumed by every other layer at initialization time.

**Core Framework Layer (UI Layer + API Layer)** — Responsibilities: encapsulate all Playwright browser lifecycle management, page navigation, and locator interaction behind a stable execution interface; provide a typed HTTP client for REST and GraphQL API interactions with request chaining, OAuth, and JWT support; implement retry logic, auto-wait strategies, and execution-level error capture; emit structured failure events including DOM snapshots, accessibility trees, screenshots, and Playwright traces.
Inward dependencies: Configuration Layer.
Key interface exposed: `IExecutionEngine` for UI automation and `IApiClient` for API automation — consumed by the Test Data Layer and the AI Agent Layer through the Event Bus.

**Test Data Layer** — Responsibilities: centralize all test data sourcing from JSON, YAML, CSV, database, and API-generated data providers; apply data masking rules before sensitive values are surfaced to test logic or logs; expose a unified data access interface that abstracts the underlying data source; manage data lifecycle including creation, teardown, and isolation between parallel test workers.
Inward dependencies: Configuration Layer, Security Layer for secret-backed data source credentials.
Key interface exposed: `ITestDataProvider` — a typed data accessor consumed by test fixtures and agent workflows requiring structured test inputs.

**Security Layer** — Responsibilities: resolve all secrets from configured vault providers (HashiCorp Vault, Azure Key Vault, AWS Secrets Manager) at runtime without secrets ever persisting in environment variables or source code; apply data masking to prevent sensitive values from appearing in logs, traces, or reports; maintain an audit log of all secret access events; expose a unified secret resolution interface that abstracts vault-specific API details.
Inward dependencies: Configuration Layer.
Key interface exposed: `ISecretResolver` — consumed by the Core Framework Layer, the Test Data Layer, and the Cloud Execution Layer wherever credentials are required.

**AI Agent Layer** — Responsibilities: host and orchestrate the seven AI agents — Locator Healing Agent, Failure Analysis Agent, Root Cause Analysis Agent, Test Generation Agent, Defect Drafting Agent, Test Data Generation Agent, and Risk Analysis Agent; provide the LLM Abstraction Layer that routes agent reasoning requests to the configured LLM provider (Claude Sonnet by default) without agent business logic containing any provider-specific code; manage agent registration, lifecycle, and context propagation; publish structured agent output events to the Event Bus.
Inward dependencies: Configuration Layer, Security Layer for LLM API credentials.
Key interface exposed: `IAgentBus` for event-driven agent invocation and `ILLMProvider` for provider-neutral LLM communication — consumed by the Self-Healing Layer.

**Self-Healing Layer** — Responsibilities: consume Locator Healing Agent outputs from the Event Bus; assemble full evidence packages (screenshot, DOM snapshot, accessibility tree, Playwright trace, historical locator record); invoke the HealingEngine to generate and validate candidate locator replacements; score confidence using the ConfidenceScorer; trigger Git branch creation, commit authoring, pull request generation, and notification dispatch; enforce the human-in-the-loop constraint by never merging without explicit reviewer approval.
Inward dependencies: AI Agent Layer, Configuration Layer, Security Layer for VCS credentials.
Key interface exposed: `IHealingWorkflow` — consumed by the Reporting Layer for healing event tracking and by the Delivery Layer for VCS integration.

**Reporting Layer** — Responsibilities: aggregate test execution results, AI agent outputs, and healing events into structured Allure-compatible reports; expose a custom reporting API for dashboard-level metrics including pass rates, failure trends, flaky test detection, root cause distribution, locator drift analysis, healing success rates, business coverage, and risk heat maps; manage report artifact storage and retrieval; emit report-ready events for downstream consumption.
Inward dependencies: AI Agent Layer, Self-Healing Layer, Configuration Layer.
Key interface exposed: `IReporter` — a plugin-backed interface consumed by the Observability Layer and the Delivery Layer.

**Observability Layer** — Responsibilities: instrument all platform layers with OpenTelemetry distributed traces; collect and export Prometheus metrics for execution duration, test stability, healing success rate, and environment health; emit structured log events with consistent schema across all components; provide correlation ID propagation so that every AI agent decision is traceable from its triggering execution event through to its output.
Inward dependencies: Configuration Layer.
Key interface exposed: `ITelemetryProvider` and `IStructuredLogger` — consumed by all other layers as cross-cutting services injected at initialization.

**Cloud Execution Layer** — Responsibilities: orchestrate distributed test execution across local, Docker, and Kubernetes targets; manage worker pool allocation, dynamic sharding, and queue-based test distribution via Redis; handle worker failover and shard reassignment; expose an execution orchestration interface that abstracts infrastructure-specific deployment details from test scheduling logic.
Inward dependencies: Configuration Layer, Security Layer, Observability Layer.
Key interface exposed: `IExecutionOrchestrator` — consumed by the CI/CD Integration Layer to dispatch and monitor execution across configured infrastructure targets.

**CI/CD Integration Layer** — Responsibilities: integrate with GitHub Actions, Jenkins, and Azure DevOps pipeline runtimes; translate pipeline-level triggers into platform execution requests; enforce risk-aware quality gates based on Reporting Layer outputs; surface test results, AI insights, and healing status back to the pipeline as structured artifacts; manage pipeline-specific configuration overrides and environment selection.
Inward dependencies: Cloud Execution Layer, Reporting Layer, Configuration Layer.
Key interface exposed: `ICIAdapter` — a plugin-backed interface allowing new pipeline targets to be registered without changes to the execution or reporting layers.

---

## 6. Component Architecture

The component model of the AI QE Platform maps each logical layer to a set of discrete, single-responsibility components with explicit interface contracts. A component is the smallest independently testable, independently injectable unit of the platform. Components within the same layer may collaborate directly through injected interfaces; components in different layers communicate only through the interface boundary that the lower layer exposes. This constraint is enforced through the dependency injection container: a component's constructor signature declares its dependencies by interface, and the container resolves those interfaces to concrete implementations at startup. No component reaches outside its layer boundary by importing a concrete class from another layer. The component model is designed to remain stable and coherent as the platform grows beyond 100 modules, because each module's contribution is localized to its component and its layer.

The platform's component graph is organized into cohesive clusters that mirror the layer boundaries defined in Section 5. Within each cluster, components are partitioned by concern: configuration loading is separate from environment resolution, which is separate from schema validation. The AI Agent cluster distinguishes between the agent registry (lifecycle management), the agent bus (event dispatch), the agent context (per-invocation state), the agent output model (structured response types), and the LLM Abstraction Layer (provider-neutral reasoning interface). This granularity is not accidental. Each component boundary is a future extension point: a new LLM provider is added as an implementation of the LLM Abstraction Layer interface without touching the AgentRegistry or the AgentBus. A new healing validator is added as an implementation of the HealingValidator interface without modifying the HealingEngine or the ConfidenceScorer. Extension by addition, not by modification, is the governing principle at the component level.

```mermaid
graph LR
    subgraph "Configuration Layer"
        CL["ConfigLoader"]
        ER["EnvironmentResolver"]
        SV["SchemaValidator"]
    end

    subgraph "Core Framework Layer"
        PE["PlaywrightEngine"]
        BM["BrowserManager"]
        AC["ApiClient"]
        RCB["RequestChainBuilder"]
    end

    subgraph "AI Agent Layer"
        AR["AgentRegistry"]
        AB["AgentBus"]
        ACX["AgentContext"]
        AOM["AgentOutputModel"]
        LAL["LLMAbstractionLayer"]
    end

    subgraph "Self-Healing Layer"
        HT["HealingTrigger"]
        EC["EvidenceCollector"]
        HE["HealingEngine"]
        CS["ConfidenceScorer"]
        HV["HealingValidator"]
    end

    subgraph "Reporting Layer"
        ALR["AllureReporter"]
        CRA["CustomReportAPI"]
        DS["DashboardService"]
        RA["ReportAggregator"]
    end

    subgraph "Observability Layer"
        TC["TelemetryCollector"]
        TE["TraceEmitter"]
        ME["MetricsExporter"]
        SL["StructuredLogger"]
    end

    subgraph "Security Layer"
        SR["SecretResolver"]
        VC["VaultClient"]
        DM["DataMasker"]
        AL2["AuditLogger"]
    end

    subgraph "Cloud Execution Layer"
        EO["ExecutionOrchestrator"]
        SD["ShardDistributor"]
        WP["WorkerPool"]
        QM["QueueManager"]
    end

    CL --> ER
    ER --> SV
    SV -->|"config contract"| PE
    SV -->|"config contract"| AC
    SV -->|"config contract"| AR
    SV -->|"config contract"| SR
    SV -->|"config contract"| EO

    PE --> BM
    AC --> RCB
    PE -->|"emits failure events"| AB
    PE -->|"trace artifacts"| EC

    SR --> VC
    SR --> DM
    DM --> AL2
    SR -->|"credentials"| LAL
    SR -->|"credentials"| QM

    AB --> AR
    AR --> ACX
    ACX --> LAL
    LAL -->|"structured output"| AOM
    AOM -->|"healing events"| HT

    HT --> EC
    EC -->|"evidence bundle"| HE
    HE --> CS
    CS --> HV
    HV -->|"healing result"| RA

    RA --> ALR
    RA --> CRA
    CRA --> DS
    ALR -->|"report events"| TC

    TC --> TE
    TC --> ME
    TC --> SL

    EO --> SD
    SD --> WP
    WP --> QM
    QM -->|"execution events"| AB
```

The component interaction model follows a strict produce-consume pattern mediated by the AgentBus. When the PlaywrightEngine encounters a locator failure, it emits a structured `test.locator.failed` event carrying the failing locator expression, the test identifier, and a reference to the captured trace artifact. The HealingTrigger is a subscriber on the AgentBus for this event type; upon receipt, it delegates to the EvidenceCollector to assemble the full evidence package by retrieving the DOM snapshot, accessibility tree snapshot, screenshot, and Playwright trace from the artifact store. The assembled evidence package is passed to the HealingEngine, which invokes the LLM Abstraction Layer with a structured healing request. The LLM Abstraction Layer routes the request to the configured provider — Claude Sonnet by default — and returns a structured AgentOutputModel containing one or more candidate locator expressions, each with a confidence score produced by the ConfidenceScorer. The HealingValidator verifies that each candidate locator is syntactically valid and resolves to exactly one element in the current DOM before the result is accepted as a valid healing proposal.

The Security Layer participates in component interactions without being visible to most components. The SecretResolver is injected into the PlaywrightEngine for browser authentication credentials, into the LLM Abstraction Layer for API keys, and into the QueueManager for Redis connection credentials. All resolution is performed through the VaultClient abstraction, and all resolved values pass through the DataMasker before they can reach any log line or trace span. The AuditLogger records every secret access event with a timestamp, the resolved secret identifier (never the value), and the component that requested it. This audit trail is a compliance artifact produced passively by the Security Layer's internal interaction model, without any component above the Security Layer being aware that auditing is occurring. This is the correct design: security invariants are enforced at the layer boundary, not through behavioral conventions in consuming components.

The Observability Layer achieves platform-wide instrumentation through the TelemetryCollector, which is injected into every major component at initialization time. The TraceEmitter decorates component boundaries with OpenTelemetry spans, using a consistent correlation ID that is established at the point of test execution and propagated through every agent invocation, healing workflow step, and reporting pipeline stage. This means a single test failure can be traced through the PlaywrightEngine's span, through the AgentBus event dispatch, through the LLM Abstraction Layer's reasoning span, through the HealingEngine's proposal span, and through the AllureReporter's aggregation span — with every step linked by the same trace context. The MetricsExporter publishes counters, gauges, and histograms to Prometheus endpoints consumed by the Grafana dashboard. The StructuredLogger emits JSON-formatted log records with mandatory fields — correlation ID, component name, layer, log level, and timestamp — that make log aggregation in any ELK or OpenSearch deployment consistent without configuration.

The Cloud Execution Layer's component interaction model is independent of the AI Agent and Healing workflows and operates on a separate concern: the distribution and scheduling of test workloads across available infrastructure. The ExecutionOrchestrator receives a test suite execution request from the CI/CD Integration Layer, delegates shard computation to the ShardDistributor, allocates workers from the WorkerPool, and enqueues shard assignments through the QueueManager backed by Redis Streams. Workers dequeue assignments, execute their assigned shard using the PlaywrightEngine, emit execution events to the AgentBus, and report completion back to the QueueManager. The WorkerPool manages worker lifecycle — provisioning, health monitoring, and deprovisioning — and scales horizontally in response to queue depth signals from the QueueManager, implementing the platform's dynamic worker allocation requirement without any coordination with the test execution logic.

---

## 7. Module Responsibilities

**src/core/** — The core module is the innermost execution abstraction of the platform. It owns the base interfaces and abstract types that all other modules depend on: the execution contract, the fixture model, the base test context, and the event emission primitives. It does not implement any Playwright, AI, or reporting logic directly; it defines the typed contracts that those implementations fulfill. Modules in other layers import from core but core imports from nothing within src. Any addition to core must be reviewed for interface stability implications, as changes here propagate across the entire codebase.

**src/ui/** — The UI module encapsulates all Playwright-backed browser automation logic. It owns the Page Object Model base classes, the Component Object Model abstractions, the Screenplay Pattern actor and task definitions, and the PlaywrightEngine implementation that wires together browser context lifecycle, locator resolution, and failure artifact capture. This module is the sole owner of Playwright API usage within the platform; no other module imports Playwright types directly. It emits structured failure events, including DOM snapshots and accessibility trees, to the Event Bus upon locator or assertion failures.

**src/api/** — The API module provides the platform's HTTP and GraphQL automation capabilities. It owns the ApiClient implementation, the RequestChainBuilder for composing multi-step API workflows, schema validation logic, authentication handlers for OAuth and JWT, and the service virtualization and mocking interface. Contract testing support, including consumer-driven contract validation, is owned here. The module exposes a provider-neutral IApiClient interface so that consuming layers interact with API automation without being coupled to the underlying HTTP transport implementation.

**src/agents/locator-healing/** — This module contains the Locator Healing Agent: the agent responsible for receiving locator failure events, analyzing DOM snapshots and accessibility trees through the LLM Abstraction Layer, and producing ranked candidate locator expressions with associated confidence scores. It owns the prompt construction logic specific to locator analysis, the structured output schema for healing proposals, and the agent's subscription registration on the AgentBus. The agent's business logic has no awareness of which LLM provider processes its requests.

**src/agents/failure-analysis/** — The Failure Analysis Agent module classifies individual test failures into structured failure categories: product defect, locator drift, environment instability, network failure, test data issue, timing issue, or framework issue. It consumes test execution completed events, retrieves associated evidence artifacts, and publishes a structured classification record including the assigned category, a confidence score, supporting evidence references, and a recommended action. This classification is the primary input to the Root Cause Analysis Agent and the Defect Drafting Agent.

**src/agents/root-cause-analysis/** — The Root Cause Analysis Agent module performs deeper causal reasoning over failure classification outputs. Where the Failure Analysis Agent identifies the failure category, the Root Cause Analysis Agent identifies the specific causal chain: which change introduced the defect, which component is implicated, and which test environment factor contributed to the failure. It aggregates failure patterns across a suite run to detect systemic issues and emits a structured root cause report consumed by the Reporting Layer and the Defect Drafting Agent.

**src/agents/test-generation/** — The Test Generation Agent module is responsible for analyzing application coverage gaps and generating structured test case proposals in Playwright TypeScript format. It receives coverage analysis inputs — user journey maps, API specifications, existing test suite metadata — and produces test case outlines with preconditions, steps, expected outcomes, and locator suggestions. All generated test cases are surfaced as proposals requiring human review; no generated test is added to the active suite autonomously.

**src/agents/defect-drafting/** — The Defect Drafting Agent module transforms root cause analysis outputs into structured defect reports formatted for the organization's issue tracking system. It owns the defect schema definition, the prompt strategy for generating reproducible step sequences, the evidence attachment logic, and the integration interface to downstream VCS and issue tracker plugins. Like all agent outputs, drafted defects require human review before submission.

**src/agents/test-data-generation/** — The Test Data Generation Agent module generates synthetic, schema-compliant test data using the LLM Abstraction Layer. It accepts data schema definitions, constraint specifications, and volume parameters and produces structured data sets that conform to the schema without using production data. It integrates with the Test Data Layer's masking and validation pipeline to ensure generated data meets platform data governance requirements before it is available to test fixtures.

**src/agents/risk-analysis/** — The Risk Analysis Agent module operates at the release or sprint level, aggregating failure classification data, coverage metrics, and change impact signals to produce a risk-stratified view of the software under test. It owns the risk scoring model, the release readiness signal computation, and the risk heat map data structures consumed by the Reporting Layer's dashboard. It provides the primary input to pipeline-level quality gates in the CI/CD Integration Layer.

**src/healing/** — The healing module owns the Self-Healing Layer implementation: the HealingTrigger that subscribes to locator failure events, the EvidenceCollector that assembles evidence packages from artifact storage, the HealingEngine that orchestrates the healing workflow, the ConfidenceScorer that assigns confidence values to candidate locators, and the HealingValidator that verifies locator candidates against the live DOM before they are accepted. This module also owns the Git branch automation, pull request generation, and notification dispatch logic that implements the human-in-the-loop review workflow mandated by ADR-007.

**src/data/** — The data module implements the Test Data Layer. It owns adapters for all supported data sources — JSON file readers, YAML parsers, CSV loaders, database query providers, and API-based data generators — behind the unified ITestDataProvider interface. It owns the data masking pipeline, the data lifecycle manager responsible for provisioning and tearing down test data sets in parallel execution contexts, and the integration point for the Test Data Generation Agent's synthetic data outputs. Schema validation of test data inputs is performed here before data is exposed to any test fixture.

**src/config/** — The config module implements the Configuration Layer. It owns the ConfigLoader responsible for loading configuration from files and environment variables, the EnvironmentResolver that maps logical environment names to concrete infrastructure parameters, and the SchemaValidator that enforces typed configuration contracts at startup. Configuration is loaded once per execution context and surfaced as a read-only, immutable IConfigProvider implementation throughout the platform. No component outside this module is permitted to read environment variables directly.

**src/security/** — The security module implements the Security Layer. It owns the SecretResolver interface and the VaultClient adapter implementations for HashiCorp Vault, Azure Key Vault, and AWS Secrets Manager. The DataMasker component applies masking rules to any value that flows toward a log line, trace span, or report artifact. The AuditLogger emits structured audit events for all secret access operations. This module exposes no public state; all resolved secret values are delivered directly to the consuming component and are not stored in module-level variables.

**src/reporting/** — The reporting module implements the Reporting Layer. It owns the AllureReporter adapter that integrates with Allure's report generation pipeline, the CustomReportAPI that exposes platform-specific metrics not covered by Allure's default schema, the DashboardService that aggregates time-series metrics for the platform dashboard, and the ReportAggregator that collects and correlates execution results with AI agent outputs into a unified report model. Extension of the reporting backend is achieved by implementing the IReporter interface and registering the implementation with the dependency injection container.

**src/observability/** — The observability module implements the Observability Layer. It owns the TelemetryCollector that manages OpenTelemetry SDK initialization and span lifecycle, the TraceEmitter that decorates component boundaries with correlated trace spans, the MetricsExporter that publishes Prometheus-compatible metrics from counters and histograms defined across the platform, and the StructuredLogger that enforces a consistent JSON log schema with mandatory fields across all modules. Correlation ID management is owned by this module and propagated via OpenTelemetry context across asynchronous agent boundaries.

**src/execution/** — The execution module implements the Cloud Execution Layer. It owns the ExecutionOrchestrator that translates test suite requests into distributed shard assignments, the ShardDistributor that computes shard boundaries from suite metadata and target worker count, the WorkerPool that manages worker pod provisioning and health monitoring across Docker and Kubernetes targets, and the QueueManager backed by Redis Streams that coordinates shard assignment delivery and completion acknowledgement. The execution module exposes the IExecutionOrchestrator interface consumed by the CI/CD integration adapters in src/integrations/ci/.

**src/integrations/ci/** — This module contains the CI/CD pipeline adapter implementations. It owns adapters for GitHub Actions, Jenkins, and Azure DevOps that translate platform-agnostic execution results and quality gate signals into the artifact formats and exit code conventions expected by each CI runtime. Each adapter implements the ICIAdapter plugin interface. Adding support for a new CI platform requires only implementing this interface and registering the new adapter; no changes to the execution or reporting layers are required.

**src/integrations/notifications/** — This module contains notification channel adapter implementations. It owns adapters for Slack and Microsoft Teams that translate structured platform events — healing proposal created, defect drafted, risk threshold exceeded — into channel-specific message payloads. Each adapter implements the INotificationChannel interface. Notification routing is configured at runtime via the Configuration Layer; new channel adapters are added by implementing the interface without modifying the notification dispatch logic.

**src/integrations/vcs/** — This module contains version control system adapter implementations. It owns the GitHub adapter responsible for creating feature branches, committing locator patches, opening pull requests with structured healing report bodies, and attaching evidence artifacts. Each adapter implements the IVCSProvider interface. The Self-Healing Layer depends on this interface rather than on any concrete Git or GitHub API implementation, ensuring that migration to a different VCS host requires only a new adapter implementation.

**src/plugins/** — The plugins module is the formal extension point registry for the platform. It owns the plugin loader that discovers and registers plugin implementations at startup, the interface definitions that constitute the platform's public plugin contracts (ILLMProvider, IReporter, IExecutionTarget, ISecretStore, INotificationChannel, ICIAdapter, IVCSProvider, ITestDataSource), and the plugin lifecycle management logic that validates implementations against their contracts at registration time. This module is the boundary between the platform core and all external or internal extensions; its interfaces are versioned and governed as public contracts.
