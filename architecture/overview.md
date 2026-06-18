# Architecture Overview — AI QE Platform

> **Authoritative sources:** [docs/prompts/framework_architect_prompt.md](../docs/prompts/framework_architect_prompt.md) · [docs/Vision.md](../docs/Vision.md) · [docs/ADR/](../docs/ADR/)
>
> Companion documents (generated separately): AI Agent Architecture · Self-Healing Architecture · Cloud Architecture · Plugin Architecture · Security Architecture · CI/CD Architecture · Observability Architecture

---

## 1. Executive Summary

The AI QE Platform is an enterprise-grade, AI-native Quality Engineering system designed to transform software quality from a reactive, manual discipline into a proactive, intelligent, and continuously self-improving capability. It is not a test automation framework with AI bolted on — AI is a first-class architectural layer woven through every execution event, failure signal, and quality decision the platform produces.

**Platform identity:** A Quality Engineering system of record for large engineering organizations running thousands of concurrent tests across Kubernetes infrastructure, multiple CI/CD pipelines, and multi-team contribution environments.

| Concern | Technology |
|---|---|
| UI Automation | Playwright (TypeScript-first, cross-browser) |
| Primary Language | TypeScript (compile-time contract enforcement) |
| AI Layer | Claude Sonnet — default; pluggable LLM abstraction |
| Agent Communication | Redis Streams (event-driven, durable, ordered) |
| Cloud Execution | Kubernetes, Docker, GitHub Actions, Jenkins, Azure DevOps |
| Persistence | PostgreSQL (durable state) · Redis (queues + event streams) |
| Reporting | Allure enhanced with AI insights |
| Observability | OpenTelemetry · Prometheus · Grafana |
| Secrets | HashiCorp Vault · Azure Key Vault · AWS Secrets Manager |

**Governing Architecture Decision Records:**

| ADR | Decision |
|---|---|
| [ADR-001](../docs/ADR/ADR-001-adopt-playwright-as-the-ui-automation-engine.md) | Playwright as the UI automation engine |
| [ADR-002](../docs/ADR/ADR-002-adopt-typescript-as-the-primary-language.md) | TypeScript as the primary language |
| [ADR-003](../docs/ADR/ADR-003-adopt-layered-clean-architecture.md) | Layered Clean Architecture with ten independently replaceable layers |
| [ADR-004](../docs/ADR/ADR-004-adopt-event-driven-agent-communication.md) | Event-driven agent communication via Redis Streams |
| [ADR-005](../docs/ADR/ADR-005-adopt-claude-sonnet-as-default-llm-provider.md) | Claude Sonnet as default LLM with mandatory pluggable abstraction |
| [ADR-006](../docs/ADR/ADR-006-adopt-plugin-based-architecture.md) | Plugin-based extensibility via TypeScript interface contracts |
| [ADR-007](../docs/ADR/ADR-007-adopt-human-in-the-loop-self-healing-workflow.md) | Human-in-the-loop self-healing — auto-merge is explicitly prohibited |

---

## 2. Architectural Goals

Derived from [docs/Vision.md](../docs/Vision.md) and [docs/prompts/framework_architect_prompt.md](../docs/prompts/framework_architect_prompt.md).

1. **Autonomous Quality Intelligence** — AI agents independently analyze failures, classify root causes, and surface actionable insights without manual investigation.

2. **Self-Healing Test Infrastructure** — Detect and recover from locator drift through AI-driven workflows that propose, validate, and surface fixes for mandatory human approval. Auto-merge is architecturally prohibited.

3. **Enterprise-Scale Execution** — Support thousands of concurrent tests on distributed, cloud-native infrastructure with dynamic worker allocation, sharding, and failover — from a developer laptop to a Kubernetes cluster.

4. **Unified UI and API Coverage** — A single coherent platform for UI automation (Page Object, Component Object, Screenplay), REST/GraphQL API testing, contract validation, and service virtualization.

5. **Deep CI/CD Integration** — Embed quality gates natively into GitHub Actions, Jenkins, and Azure DevOps with risk-aware deployment decisions and test impact analysis tied to code changes.

6. **Observability as a First-Class Concern** — Distributed tracing, structured logging, and Prometheus metrics at every layer, including full traceability of AI agent decisions.

7. **Pluggable, Extensible Architecture** — Every layer — LLM provider, execution engine, reporting backend, secret store, notification channel — is independently replaceable without changes to business logic (ADR-006).

8. **Compliance and Security by Default** — Vault-integrated secrets management, data masking, and full audit trails for all AI-generated changes. No credential ever touches source code.

9. **Incremental Adoption** — Teams can adopt one layer at a time. The platform delivers value at each layer independently; full system adoption is not required before benefit is realized.

10. **Human Oversight Over Autonomous Action** — AI agents propose; humans decide. No irreversible action (merge, deploy, delete) is ever taken without explicit human approval (ADR-007).

---

## 3. High-Level System Architecture

The diagram below shows the major system groupings and the primary execution flow — from CI/CD triggers through distributed Kubernetes execution, through the event bus to the AI agent layer, and out to reporting, pull request automation, and human review.

```mermaid
graph TB
    subgraph CI["CI/CD Pipeline Layer"]
        GHA[GitHub Actions]
        Jenkins[Jenkins]
        ADO[Azure DevOps]
    end

    subgraph Execution["Cloud Execution Layer"]
        K8S[Kubernetes Workers]
        Docker[Docker Containers]
        Local[Local Workers]
    end

    subgraph Core["Framework Core"]
        UI["UI Layer\n(Playwright)"]
        API["API Layer\n(REST · GraphQL · Contract)"]
        TD["Test Data Layer"]
        Config["Configuration Layer"]
    end

    subgraph Bus["Event Bus"]
        ES[(Redis Streams)]
    end

    subgraph Agents["AI Agent Layer"]
        LHA[Locator Healing Agent]
        FAA[Failure Analysis Agent]
        RCA[Root Cause Analysis Agent]
        TGA[Test Generation Agent]
        DDA[Defect Drafting Agent]
        TDA[Test Data Agent]
        RA[Risk Analysis Agent]
    end

    subgraph LLM["LLM Abstraction Layer"]
        Claude[Claude Sonnet\n— default]
        OAI[OpenAI]
        Gemini[Gemini]
        AzureOAI[Azure OpenAI]
    end

    subgraph Heal["Self-Healing Layer"]
        HE[Healing Engine]
        PR[Git / PR Automation]
    end

    subgraph Report["Reporting Layer"]
        Allure[Allure + AI Insights]
        Dash[Quality Dashboard]
    end

    subgraph Storage["Persistence"]
        PG[(PostgreSQL)]
        RedisCache[(Redis Cache)]
    end

    subgraph Notify["Notification"]
        Slack[Slack]
        Teams[Microsoft Teams]
    end

    subgraph Sec["Security Layer"]
        Vault[HashiCorp Vault]
        AKV[Azure Key Vault]
        AWS[AWS Secrets Manager]
    end

    CI --> Execution
    Execution --> Core
    Core --> ES
    ES --> Agents
    Agents --> LLM
    Agents --> Heal
    Heal --> PR
    PR --> Notify
    Agents --> Report
    Core --> Report
    Core --> Storage
    Agents --> Storage
    Config --> Sec
```

---

## 4. Logical Architecture

### Execution and Event Flow

The platform's logical architecture separates **synchronous execution** (test workers running Playwright against the application under test) from **asynchronous intelligence** (AI agents consuming failure events and producing analysis and healing proposals off the critical path).

Test workers never block on AI agent responses. Workers publish domain events to Redis Streams and continue execution immediately. Agents process events independently, at their own pace and scale, and publish their outputs as further downstream events. This temporal decoupling is the mechanism by which AI agent latency (seconds to tens of seconds per LLM invocation) is prevented from inflating test suite execution duration.

```mermaid
sequenceDiagram
    participant CI as CI/CD Pipeline
    participant Worker as Test Worker (K8s Pod)
    participant Bus as Redis Streams
    participant Heal as Locator Healing Agent
    participant RCA as Root Cause Analysis Agent
    participant LLM as LLM Provider
    participant PR as PR Automation
    participant Reviewer as Human Reviewer
    participant Report as Reporting Layer

    CI->>Worker: Dispatch shard assignment
    Worker->>Worker: Execute test suite (Playwright)
    Worker->>Bus: Publish test.locator.failed
    Worker->>Bus: Publish test.execution.completed

    Note over Worker,Bus: Worker continues immediately — not blocked

    Bus->>Heal: Consume test.locator.failed
    Heal->>LLM: DOM snapshot + accessibility tree + locator history
    LLM-->>Heal: Candidate locators + confidence scores
    Heal->>Bus: Publish test.locator.healed (proposal)
    Bus->>PR: Consume test.locator.healed
    PR->>PR: Create branch · commit patch · attach evidence
    PR->>Reviewer: Open pull request (never auto-merged)

    Bus->>RCA: Consume test.execution.completed
    RCA->>LLM: Failure context + stack trace + environment state
    LLM-->>RCA: Root cause classification + confidence
    RCA->>Bus: Publish test.failure.classified
    Bus->>Report: Consume test.failure.classified
    Worker->>Report: Deliver execution artifacts
    Report->>Report: Generate Allure report with AI insights
```

### Domain Event Taxonomy

All platform components communicate exclusively through published domain events. No component calls another component's interface directly; all coordination flows through the event bus. This is the mechanism by which ADR-006's Open-Closed Principle is enforced at runtime: new consumers subscribe to existing events; existing producers are never modified to accommodate new consumers.

| Event | Producer | Consumer(s) |
|---|---|---|
| `test.locator.failed` | UI Layer (Test Worker) | Locator Healing Agent |
| `test.execution.completed` | Cloud Execution Layer | Root Cause Analysis Agent, Failure Analysis Agent, Reporting Layer |
| `test.suite.finished` | Cloud Execution Layer | Risk Analysis Agent, Reporting Layer |
| `test.locator.healed` | Locator Healing Agent | PR Automation, Notification Layer |
| `test.failure.classified` | Root Cause Analysis Agent | Reporting Layer, Defect Drafting Agent |
| `test.defect.drafted` | Defect Drafting Agent | Notification Layer, Reporting Layer |
| `test.data.requested` | Test Data Layer | Test Data Generation Agent |
| `test.data.generated` | Test Data Generation Agent | Test Data Layer |

### Dependency Direction

Per ADR-003, all dependencies point inward toward the domain. Infrastructure layers (AI agents, execution backends, reporting, secrets) are treated as external to the domain and accessed only through interface boundaries. The domain core has zero knowledge of which concrete implementation is bound at runtime.

```mermaid
graph LR
    subgraph Domain["Domain Core"]
        Orchestrator[Test Orchestration]
        Failure[Failure Classification Rules]
        Healing[Healing Decision Logic]
    end

    subgraph Infra["Infrastructure (Adapters)"]
        LLMAdapter[LLM Adapter]
        ExecAdapter[Execution Adapter]
        ReportAdapter[Report Adapter]
        SecretAdapter[Secret Adapter]
        NotifyAdapter[Notification Adapter]
    end

    subgraph Interfaces["Interface Contracts"]
        ILLMProvider[LLMProvider]
        IExecutor[ExecutionStrategy]
        IReporter[Reporter]
        ISecrets[SecretProvider]
        INotify[NotificationChannel]
    end

    Domain --> Interfaces
    Interfaces <|.. Infra

    style Domain fill:#e8f4f8,stroke:#2980b9
    style Interfaces fill:#fef9e7,stroke:#f39c12
    style Infra fill:#eafaf1,stroke:#27ae60
```

---

## 5. Layered Architecture

Per [ADR-003](../docs/ADR/ADR-003-adopt-layered-clean-architecture.md), the platform is composed of **ten independently replaceable layers**. Each layer is defined by a stable TypeScript interface contract. Higher layers depend on abstractions; no layer reaches into the internals of any other layer. Dependency injection and an inversion of control container wire concrete implementations to interfaces at runtime.

```mermaid
graph TD
    subgraph Presentation["Consumer-Facing Layers"]
        UI["UI Layer"]
        API["API Layer"]
    end

    subgraph Domain["Domain Layers"]
        TD["Test Data Layer"]
        Config["Configuration Layer"]
        Agent["AI Agent Layer"]
        Heal["Self-Healing Layer"]
        Report["Reporting Layer"]
    end

    subgraph Infrastructure["Infrastructure Layers"]
        Cloud["Cloud Execution Layer"]
        Sec["Security Layer"]
        Obs["Observability Layer"]
    end

    UI --> Config
    UI --> Obs
    API --> Config
    API --> Obs
    TD --> Config
    TD --> Sec
    Agent --> Obs
    Agent --> Config
    Heal --> Agent
    Heal --> Obs
    Report --> Agent
    Report --> Obs
    Cloud --> UI
    Cloud --> API
    Cloud --> Obs
    Sec --> Config

    style Presentation fill:#d6eaf8,stroke:#2980b9
    style Domain fill:#d5f5e3,stroke:#27ae60
    style Infrastructure fill:#fdebd0,stroke:#e67e22
```

### Layer Responsibilities

| Layer | Responsibility | Key Abstractions | Primary Implementations |
|---|---|---|---|
| **UI Layer** | Playwright-based browser automation. Exposes Page Object Model, Component Object Model, and Screenplay pattern. Captures locator failure events, traces, and accessibility snapshots. | `UIDriver`, `PageObject`, `ComponentObject` | `PlaywrightDriver` |
| **API Layer** | REST, GraphQL, and contract testing. Handles OAuth, JWT, request chaining, schema validation, API mocking, and service virtualization. | `APIClient`, `GraphQLClient`, `ContractValidator`, `MockServer` | `PlaywrightAPIClient`, `PactContractValidator` |
| **Test Data Layer** | Centralized test data resolution and lifecycle. Sources from JSON, YAML, CSV, databases, external APIs, and AI-generated synthetic data. Applies data masking. | `TestDataProvider`, `DataMaskingPolicy`, `DataFactory` | `FileDataProvider`, `DatabaseDataProvider`, `AIDataProvider` |
| **Configuration Layer** | Environment-specific configuration management. Resolves all secrets at runtime from the Security Layer. Never stores credentials. | `ConfigProvider`, `EnvironmentResolver` | `YamlConfigProvider`, `EnvConfigProvider` |
| **AI Agent Layer** | Seven specialized AI agents communicating through the event bus. All agents operate against the `LLMProvider` abstraction — no agent holds direct provider SDK references. | `AIAgent`, `LLMProvider`, `AgentContext`, `AgentResult` | `LocatorHealingAgent`, `FailureAnalysisAgent`, `RootCauseAnalysisAgent`, `TestGenerationAgent`, `DefectDraftingAgent`, `TestDataAgent`, `RiskAnalysisAgent` |
| **Self-Healing Layer** | Orchestrates the healing workflow: captures evidence, coordinates with the Locator Healing Agent, creates Git branches, generates pull requests with full evidence, and notifies reviewers. **Auto-merge is not a supported operation under any configuration.** | `HealingOrchestrator`, `EvidenceCapture`, `PRAutomation` | `GitHubPRAutomation` |
| **Reporting Layer** | Aggregates execution results, AI classifications, and healing events into Allure reports enhanced with AI insights. Exposes quality dashboards for managers and release teams. | `Reporter`, `ReportAggregator`, `DashboardProvider` | `AllureReporter`, `CustomAPIReporter` |
| **Cloud Execution Layer** | Abstracts execution targets. Manages shard assignment, worker lifecycle, queue-based test distribution, and failover. Same interface whether the underlying target is local, Docker, or Kubernetes. | `ExecutionStrategy`, `WorkerAllocator`, `ShardCoordinator` | `KubernetesExecutor`, `DockerExecutor`, `LocalExecutor` |
| **Security Layer** | Vault-backed secret resolution. Enforces that no credential is embedded in source or exposed in logs or reports. Applies data masking policies. | `SecretProvider`, `DataMasker` | `HashiCorpVaultProvider`, `AzureKeyVaultProvider`, `AWSSecretsManagerProvider` |
| **Observability Layer** | OpenTelemetry instrumentation, structured logging, and Prometheus metrics across all layers. Enables full distributed tracing of every AI agent decision from trigger to output. | `Tracer`, `MetricsCollector`, `StructuredLogger` | `OTelTracer`, `PrometheusCollector` |

---

## 6. Component Architecture

### Core Interface Contracts

The following class diagram captures the primary interfaces, their relationships, and the concrete adapter families that implement them. No business logic class references any concrete adapter class — all bindings are resolved through the DI container at runtime.

```mermaid
classDiagram
    class UIDriver {
        <<interface>>
        +launchBrowser(config: BrowserConfig) BrowserContext
        +navigateTo(url: string) void
        +captureTrace() TraceArtifact
        +captureAccessibilityTree() AccessibilitySnapshot
        +captureScreenshot() Screenshot
        +captureDOMSnapshot() DOMSnapshot
    }

    class PageObject {
        <<abstract>>
        #page: Page
        #tracer: Tracer
        +navigate() Promise~void~
    }

    class ComponentObject {
        <<abstract>>
        #locator: Locator
        +isVisible() Promise~boolean~
        +interact() Promise~void~
    }

    class APIClient {
        <<interface>>
        +get(endpoint: string, options?: RequestOptions) Promise~APIResponse~
        +post(endpoint: string, body: unknown, options?: RequestOptions) Promise~APIResponse~
        +authenticate(strategy: AuthStrategy) void
        +mock(pattern: string, handler: MockHandler) void
    }

    class LLMProvider {
        <<interface>>
        +complete(prompt: AgentPrompt) Promise~AgentResponse~
        +streamComplete(prompt: AgentPrompt) AsyncIterable~AgentResponseChunk~
    }

    class AIAgent {
        <<interface>>
        +subscribe() EventType[]
        +onEvent(event: DomainEvent) Promise~void~
    }

    class HealingOrchestrator {
        -evidenceCapture: EvidenceCapture
        -healingAgent: AIAgent
        -prAutomation: PRAutomation
        +handleLocatorFailure(failure: LocatorFailure) Promise~void~
    }

    class ExecutionStrategy {
        <<interface>>
        +allocateWorkers(count: number) Promise~Worker[]~
        +assignShard(worker: Worker, shard: ShardConfig) Promise~void~
        +teardown(worker: Worker) Promise~void~
    }

    class SecretProvider {
        <<interface>>
        +resolve(key: string) Promise~string~
    }

    class Reporter {
        <<interface>>
        +onTestResult(result: TestResult) void
        +onSuiteComplete(summary: SuiteSummary) Promise~void~
    }

    class ConfigProvider {
        <<interface>>
        +get(key: string) unknown
        +getEnvironment() Environment
    }

    class NotificationChannel {
        <<interface>>
        +send(message: NotificationMessage) Promise~void~
    }

    UIDriver <|.. PlaywrightDriver : implements

    LLMProvider <|.. ClaudeSonnetAdapter : implements
    LLMProvider <|.. OpenAIAdapter : implements
    LLMProvider <|.. GeminiAdapter : implements
    LLMProvider <|.. AzureOpenAIAdapter : implements

    AIAgent <|.. LocatorHealingAgent : implements
    AIAgent <|.. FailureAnalysisAgent : implements
    AIAgent <|.. RootCauseAnalysisAgent : implements
    AIAgent <|.. TestGenerationAgent : implements
    AIAgent <|.. DefectDraftingAgent : implements
    AIAgent <|.. TestDataAgent : implements
    AIAgent <|.. RiskAnalysisAgent : implements

    ExecutionStrategy <|.. KubernetesExecutor : implements
    ExecutionStrategy <|.. DockerExecutor : implements
    ExecutionStrategy <|.. LocalExecutor : implements

    SecretProvider <|.. HashiCorpVaultProvider : implements
    SecretProvider <|.. AzureKeyVaultProvider : implements
    SecretProvider <|.. AWSSecretsManagerProvider : implements

    Reporter <|.. AllureReporter : implements
    Reporter <|.. CustomAPIReporter : implements

    NotificationChannel <|.. SlackChannel : implements
    NotificationChannel <|.. TeamsChannel : implements

    HealingOrchestrator --> AIAgent : delegates to
    HealingOrchestrator --> UIDriver : captures evidence via
    PageObject --> UIDriver : uses
    ComponentObject --> UIDriver : uses
    AIAgent --> LLMProvider : invokes via
```

### LLM Abstraction Layer

Per [ADR-005](../docs/ADR/ADR-005-adopt-claude-sonnet-as-default-llm-provider.md), all AI agents operate exclusively against the `LLMProvider` interface. No agent class holds a reference to the Anthropic SDK, OpenAI SDK, or any provider-specific type. Provider selection is a runtime configuration concern resolved by the DI container.

```mermaid
graph LR
    subgraph Agents["AI Agent Layer"]
        LHA[Locator Healing Agent]
        RCA[Root Cause Analysis Agent]
        FAA[Failure Analysis Agent]
        TGA[Test Generation Agent]
    end

    subgraph Abstraction["LLM Abstraction"]
        I[LLMProvider\ninterface]
    end

    subgraph Adapters["Provider Adapters — resolved at runtime"]
        C[ClaudeSonnetAdapter\n— default]
        O[OpenAIAdapter]
        G[GeminiAdapter]
        A[AzureOpenAIAdapter]
    end

    Agents --> I
    I <|.. C
    I <|.. O
    I <|.. G
    I <|.. A
```

### Event Bus Component Topology

Per [ADR-004](../docs/ADR/ADR-004-adopt-event-driven-agent-communication.md), Redis Streams is the event transport. Each event type is a named stream. Agents use consumer groups for independent, horizontally scalable consumption. Multiple Kubernetes worker pods can publish to the same stream concurrently with no service-to-service coupling.

```mermaid
graph LR
    subgraph Producers
        W1[Worker Pod 1]
        W2[Worker Pod 2]
        WN[Worker Pod N]
    end

    subgraph Streams["Redis Streams"]
        S1[test.locator.failed]
        S2[test.execution.completed]
        S3[test.suite.finished]
        S4[test.locator.healed]
        S5[test.failure.classified]
    end

    subgraph Consumers
        LHA[Locator Healing Agent\nconsumer-group: healing]
        RCA[Root Cause Analysis Agent\nconsumer-group: rca]
        FAA[Failure Analysis Agent\nconsumer-group: failure-analysis]
        RA[Risk Analysis Agent\nconsumer-group: risk]
        PRA[PR Automation\nconsumer-group: pr-automation]
        REP[Reporting Aggregator\nconsumer-group: reporting]
        NOT[Notification Dispatcher\nconsumer-group: notifications]
    end

    W1 --> S1
    W2 --> S1
    WN --> S2
    W1 --> S2
    WN --> S3

    S1 --> LHA
    S2 --> RCA
    S2 --> FAA
    S3 --> RA
    S4 --> PRA
    S4 --> NOT
    S5 --> REP
    S5 --> NOT
```

### Plugin Registration Model

Per [ADR-006](../docs/ADR/ADR-006-adopt-plugin-based-architecture.md), the DI container is the single point of registration for all concrete implementations. The core never references implementations by class name — only by interface token.

```mermaid
graph TD
    subgraph Container["DI Container — runtime wiring"]
        REG[Plugin Registry]
    end

    subgraph Registrations["Registered at startup from environment config"]
        R1["LLMProvider → ClaudeSonnetAdapter"]
        R2["ExecutionStrategy → KubernetesExecutor"]
        R3["SecretProvider → HashiCorpVaultProvider"]
        R4["Reporter → AllureReporter"]
        R5["NotificationChannel → SlackChannel"]
    end

    subgraph Core["Domain Core — depends only on interfaces"]
        D1[AI Agents]
        D2[Healing Orchestrator]
        D3[Test Orchestration]
    end

    REG --> R1
    REG --> R2
    REG --> R3
    REG --> R4
    REG --> R5
    R1 --> D1
    R2 --> D3
    R3 --> D2
    R4 --> D3
    R5 --> D2
```

### Folder Structure

The following folder structure reflects the layered architecture. Each top-level directory under `src/` maps to a named layer. No directory imports from a sibling directory except through the interface contracts defined in `src/core/`.

```
src/
├── core/                   # Shared interfaces, base abstractions, DI container
│   ├── interfaces/         # All public interface contracts (LLMProvider, Reporter, …)
│   ├── events/             # Domain event types and schema definitions
│   └── container/          # DI container registration and wiring
├── ui/                     # UI Layer — Playwright driver, POM, COM, Screenplay
│   ├── driver/
│   ├── pages/
│   └── components/
├── api/                    # API Layer — REST, GraphQL, contract testing clients
│   ├── client/
│   ├── graphql/
│   └── contracts/
├── agents/                 # AI Agent Layer — all seven agent implementations
│   ├── healing/
│   ├── failure-analysis/
│   ├── root-cause/
│   ├── test-generation/
│   ├── defect-drafting/
│   ├── test-data/
│   └── risk-analysis/
├── healing/                # Self-Healing Layer — orchestration, evidence, PR automation
│   ├── orchestrator/
│   ├── evidence/
│   └── pr-automation/
├── data/                   # Test Data Layer — providers, factories, masking
│   ├── providers/
│   ├── factories/
│   └── masking/
├── config/                 # Configuration Layer — env resolvers, schema
├── reporting/              # Reporting Layer — Allure, dashboard, aggregators
├── execution/              # Cloud Execution Layer — K8s, Docker, local, sharding
│   ├── kubernetes/
│   ├── docker/
│   └── local/
├── security/               # Security Layer — vault adapters, secret resolution
│   ├── vault/
│   ├── azure-keyvault/
│   └── aws-secrets/
├── observability/          # Observability Layer — OTel, Prometheus, logging
│   ├── tracing/
│   ├── metrics/
│   └── logging/
└── integrations/           # Third-party adapter implementations (notification channels, etc.)
    ├── slack/
    └── teams/
```
