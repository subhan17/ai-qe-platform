## 13. Configuration Architecture

Enterprise platforms spanning multiple environments, teams, and execution targets cannot be governed by a flat configuration file. Configuration in the AI QE Platform is a first-class architectural concern: it is hierarchical, environment-aware, secrets-segregated, schema-validated, and deterministic in its resolution order. The platform recognizes five distinct configuration levels, each of which overrides all levels below it. Level 1 is the set of platform defaults shipped with the platform binary — baseline values for timeouts, retry counts, concurrency limits, and logging behavior that represent safe, operable starting points. Level 2 is environment configuration, expressed as named profiles corresponding to `dev`, `staging`, `production`, and `dr`, allowing per-environment values for database endpoints, execution targets, API base URLs, and observability sinks. Level 3 is team configuration, scoped to a business unit or product team, enabling teams to override resource limits, agent thresholds, and notification routing without affecting the global environment profile. Level 4 is test suite configuration, scoped to a repository or a specific test suite, allowing individual teams to specify execution parallelism, shard counts, browser targets, and LLM invocation budgets per suite. Level 5 is runtime overrides, accepted as CI-injected environment variables or command-line flags, enabling ephemeral execution-specific parameters — feature flags, target environment pointers, temporary threshold changes — without modifying any persistent configuration artifact.

Configuration sources are heterogeneous by design. YAML and JSON files carry non-sensitive structural configuration at levels 2 through 4. Environment variables carry both non-sensitive configuration injected by CI systems and sentinel references to vault-resolved secrets. The hard separation between secrets and non-sensitive configuration is architecturally enforced: secret values are never present in configuration files, version control, or CI job logs. Instead, a secret reference token — for example, `vault://team-vault/db/password` — occupies the configuration field at rest. The `ConfigLoader` resolves this token at startup by delegating to the `SecretStorePlugin`, which returns the resolved value into the live `ConfigContext` without the token or the value ever appearing in a log stream. All configuration — across all levels — is validated at startup against a versioned JSON Schema before any test execution begins. Schema validation errors surface as fatal startup failures with precise field-level diagnostics, preventing silent misconfiguration from producing misleading execution results during a pipeline run. Multi-environment profile switching is managed through a single `PLATFORM_ENV` variable; the `ConfigLoader` selects the correct environment profile and merges all levels top-down to produce the resolved, validated `ConfigContext` that is injected into every downstream layer.

```mermaid
graph TD
    PD["Platform Defaults\nLevel 1"]
    EC["Environment Config\nLevel 2\ndev / staging / production / dr"]
    TC["Team Config\nLevel 3\nper business unit or product team"]
    SC["Suite Config\nLevel 4\nper repo or test suite"]
    RO["Runtime Overrides\nLevel 5\nCI variables and CLI flags"]
    VS["Vault Secret Resolver"]
    SV["Schema Validator"]
    CL["ConfigLoader"]
    CC["Resolved ConfigContext"]

    PD --> CL
    EC --> CL
    TC --> CL
    SC --> CL
    RO --> CL
    VS --> CL
    CL --> SV
    SV --> CC
```

---

## 14. Security Architecture

The AI QE Platform is designed for enterprise environments where test execution regularly touches credentials, PII-bearing test data, and application surfaces that are regulated under financial, healthcare, or data privacy law. Security is not a configuration option applied post-deployment; it is an architectural invariant enforced at every layer boundary. The foundational principle is the Zero-Secrets-in-Source Policy: no credential, API key, database password, bearer token, or private key may exist in source code, in a committed configuration file, in a Docker image, or in a CI artifact. This policy is not enforced through developer discipline alone — it is enforced architecturally. The `SecretStorePlugin` is the sole authorized path through which credentials enter the platform at runtime. Any configuration field that resolves to a credential must contain a vault reference token, not a literal value. Any code path that attempts to construct a credential outside the `SecretStorePlugin` interface violates the architectural contract and will be rejected in code review. There is no exception, and there is no escape hatch.

The `SecretStorePlugin` interface abstracts three enterprise vault providers as equivalent, interchangeable implementations: HashiCorp Vault, Azure Key Vault, and AWS Secrets Manager. From the perspective of every consumer within the platform — the database connection factory, the Playwright authentication fixture, the LLM provider adapter, the API client — the `SecretStorePlugin` presents a uniform retrieval interface. Provider selection is a configuration concern resolved at startup from the `ConfigContext`. Each plugin implementation handles provider-specific authentication, lease management, and secret rotation transparently. When a cloud provider rotates a credential — a common operational event in production environments — the lease management logic within the plugin handles token refresh, backoff, and re-injection into the `ExecutionContext` without requiring any consumer to handle provider-specific renewal semantics. This design means that migrating from one vault provider to another — for example, from HashiCorp Vault in an on-premises deployment to AWS Secrets Manager after a cloud migration — requires a plugin configuration change, not a codebase modification.

The Kubernetes security model applies in all cluster-deployed configurations. Test worker pods and agent service pods run under dedicated Kubernetes service accounts with the minimum RBAC permissions required for their function. Service accounts for worker pods are authorized only to read from the execution queue (Redis), write to the results store (PostgreSQL), and access the secrets they require for the specific test targets they execute. They are not authorized to access secrets for other teams' test suites, to modify cluster resources, or to call the Kubernetes API beyond their own pod lifecycle. Network policies enforce namespace-level isolation: worker pods in one team's namespace cannot initiate connections to database pods in another team's namespace. Secrets required for test execution are injected into pods as mounted volumes or environment variables populated by the Kubernetes Secrets API, which itself is populated by the `SecretStorePlugin`'s Kubernetes integration at deployment time. Browser container images never contain credentials at build time. All credential injection is a runtime operation, verifiable in the deployment manifest and auditable through Kubernetes audit logs.

Test data security is a distinct and non-trivial concern for a platform that processes real application data during test execution. The `DataMasker` component is a mandatory processing stage applied before any data value reaches a log entry, a report artifact, an Allure attachment, or an AI agent input. The `DataMasker` applies configurable masking rules for PII categories including email addresses, phone numbers, national identification numbers, and postal addresses; financial data categories including card numbers, account numbers, and transaction amounts; and health data categories aligned with HIPAA-adjacent compliance requirements, including patient identifiers, diagnosis codes, and health record references. Masking is applied using pattern matching, field-name heuristics, and explicit field declarations in the test data schema. A masked value is replaced with a consistent anonymized token — for example, `[MASKED_EMAIL]` — that is stable within a single test execution context, enabling debugging without exposing real values. AI agents receive masked inputs when operating over execution artifacts, ensuring that even a data breach of the LLM provider's API call log does not expose PII or regulated data from the test environment.

The `AuditLogger` records a structured, immutable audit entry for every event that has organizational accountability implications. These include: every AI agent invocation and its inputs, outputs, and confidence scores; every healing event from trigger through pull request creation; every secret access attempt, including both successful resolutions and authorization failures; every configuration resolution that selects a non-default value; and every quality gate decision including the threshold values, the measured metrics, and the pass or fail outcome. Audit entries are written in a structured JSON format compatible with SIEM ingestion pipelines, including fields for `timestamp`, `eventType`, `actor`, `resource`, `outcome`, `correlationId`, and `metadata`. The `AuditLogger` is not a debugging tool — it is an organizational accountability record and must be treated with the same retention and integrity requirements as application audit logs. Log entries are append-only and are written to a log sink that is independently accessible to security and compliance teams, separate from the operational log stream.

Dependency supply chain integrity is enforced through a combination of pinned dependency versions, checksum verification, and a plugin admission policy for production deployments. All platform dependencies are pinned to exact semantic version identifiers in `package.json` and verified against a `package-lock.json` whose integrity hash is validated at every CI build. Third-party plugins contributed externally to the platform core may not be loaded in production deployments unless they have completed the platform's security review process and have been registered in the approved plugin registry. Unpinned plugins, plugins sourced from unapproved registries, and plugins whose checksum does not match the registry record are rejected at startup with a fatal error. This policy prevents supply-chain compromise through malicious package updates or typosquatting attacks from reaching production test execution environments.

```mermaid
graph LR
    DEV["Developer or CI System"]
    SR["SecretResolver"]
    SSP["SecretStorePlugin"]
    VAULT["HashiCorp Vault"]
    AKV["Azure Key Vault"]
    AWSSM["AWS Secrets Manager"]
    EC["ExecutionContext"]
    PE["Playwright Engine"]
    AC["API Client"]
    AL["AuditLogger"]

    DEV -->|"requests execution"| SR
    SR -->|"delegates secret resolution"| SSP
    SSP -->|"provider: vault"| VAULT
    SSP -->|"provider: azure"| AKV
    SSP -->|"provider: aws"| AWSSM
    VAULT -->|"resolved credential"| SSP
    AKV -->|"resolved credential"| SSP
    AWSSM -->|"resolved credential"| SSP
    SSP -->|"injects credentials"| EC
    EC -->|"provides auth context"| PE
    EC -->|"provides auth context"| AC
    SR -->|"records access event"| AL
    SSP -->|"records resolution event"| AL
    EC -->|"records context binding"| AL
```

---

## 15. Cloud-Native Deployment Architecture

The AI QE Platform is designed so that local execution and Kubernetes cluster execution are manifestations of the same platform configuration, not separate operational modes requiring separate codebases or deployment scripts. A QE engineer running the platform on a local development machine and a DevOps engineer deploying it to a production Kubernetes cluster should be adjusting configuration values, not rewriting infrastructure definitions. The platform achieves this through four progressively scaled deployment modes that share the same execution model, the same configuration hierarchy, and the same plugin interfaces. Local Mode runs the platform as a Node.js process with local browser binaries installed by Playwright's browser management tooling and with PostgreSQL and Redis provided via Docker Compose. No Kubernetes knowledge is required, and the entire stack is operable from a single terminal session. This mode targets individual QE engineers and is the standard onboarding path. Docker Mode containerizes the test runner using official Playwright Docker images as the base, wires external PostgreSQL and Redis instances via Docker Compose networking, and requires no Kubernetes cluster. This mode targets local team CI environments, pre-production validation gates, and CI systems where Kubernetes is not available. Kubernetes Mode deploys test execution as Kubernetes Jobs, manages the results database as a StatefulSet, uses Redis as the execution queue with consumer groups per shard, enforces namespace-level isolation per team, and scales worker pods via Horizontal Pod Autoscaler. This is the production target for CI/CD at scale. Multi-Cloud Mode delivers the same Kubernetes manifests deployable to AWS EKS, Azure AKS, and GCP GKE through Helm chart parameterization: cloud-provider-specific storage classes, load balancer annotations, and service account configurations are injected as Helm values, while the core application manifests remain environment-neutral. This mode targets enterprises with multi-cloud requirements or data-residency constraints that dictate which cloud provider processes which test data.

The container image strategy uses official `playwright:focal` images as the base layer, ensuring that browser binaries, system dependencies, and Playwright's headless browser support are sourced from the same maintained foundation used by the Playwright project itself. A custom build layer above the base adds the platform agents, the LLM abstraction layer, the observability instrumentation, and the plugin registry. This two-layer approach means browser updates are consumed by updating the base image tag, while platform changes are applied in the custom layer — separating browser dependency management from application release cadence. Storage is split between PostgreSQL, which provides durable storage for test results, healing records, AI agent audit logs, and configuration state, and Redis, which provides the execution queue, shard assignment state, and live result cache for the reporting API's dashboard queries. Network topology within the Kubernetes cluster uses cluster-internal DNS for all service-to-service communication, eliminating hardcoded IP dependencies. An Ingress resource exposes the Reporting API and the live dashboard to authorized consumers outside the cluster, with TLS termination at the Ingress controller.

```mermaid
graph TB
    CI["CI System\nexternal"]
    EO["Execution Orchestrator"]
    RQ["Execution Queue\nRedis"]
    WP["Worker Pods\nPlaywright"]
    PG["PostgreSQL\nResults Store"]
    AS["Agent Services"]
    LLM["LLM Provider\nexternal"]
    SV["Secret Vault\nexternal"]
    SRES["SecretResolver\nsidecar or init container"]
    ING["Ingress"]
    RAPI["Reporting API Service"]

    CI -->|"triggers execution"| EO
    EO -->|"enqueues shards"| RQ
    RQ -->|"distributes shards"| WP
    WP -->|"writes results"| PG
    WP -->|"publishes failure events"| AS
    AS -->|"invokes reasoning"| LLM
    SV -->|"resolves credentials"| SRES
    SRES -->|"injects into pods"| WP
    SRES -->|"injects into services"| AS
    PG -->|"provides result data"| RAPI
    ING -->|"routes requests"| RAPI
```

---

## 16. Kubernetes Scaling Strategy

Horizontal scaling in the AI QE Platform is driven by queue depth, not by CPU or memory utilization. This distinction is deliberate and architecturally significant. Browser pods are inherently CPU-intensive: launching a headless Chromium or Firefox instance saturates a CPU core. Scaling based on CPU would trigger autoscaling only after worker pods are already resource-constrained, which is the wrong signal — by that point, test execution is degraded. Queue depth — the number of unassigned shards waiting in the Redis execution queue — is the leading indicator of scaling demand. As the Execution Orchestrator partitions a test suite into shards and enqueues them, the queue depth rises before any worker pod has started processing. The Horizontal Pod Autoscaler, configured with a custom metric via the Prometheus adapter, reads this queue depth and begins provisioning worker pods immediately, so that browser launch and suite execution latency overlap with pod scheduling rather than following it. Each worker pod follows a defined lifecycle: it dequeues a single shard assignment from the Redis consumer group, initializes its Playwright browser context using the parameters and credentials from its `ExecutionContext`, executes all test cases within that shard, emits structured results to PostgreSQL, and then terminates. Worker pods do not persist between shard assignments. This stateless, ephemeral design eliminates browser session leakage, memory accumulation across runs, and the coordination complexity that arises from long-lived workers managing multiple shards sequentially.

Shard distribution is computed by the Execution Orchestrator at the start of each pipeline run, before any worker pod is created. The orchestrator supports four shard distribution strategies, each appropriate to different execution contexts. The file-based strategy partitions test execution by test file, assigning one or more files per shard — the simplest strategy, appropriate for suites with uniform test density per file. The tag-based strategy groups tests by tag annotation, enabling execution of a regression suite for a specific feature area as an isolated shard. The estimated-duration strategy uses historical execution time data stored in PostgreSQL to build shards of approximately equal elapsed time, minimizing tail latency in parallel execution by ensuring no single shard runs significantly longer than its peers. The risk-score strategy, available when the Risk Analysis Agent has produced a risk assessment for the current change set, assigns highest-risk tests to earliest shards, ensuring that the most critical coverage completes first and can gate deployment even before the full suite has finished. Shard assignments are immutable once enqueued; the orchestrator does not rebalance in-flight shards. Resource allocation for worker pods specifies explicit CPU and memory requests and limits in the Kubernetes Job spec. Anti-affinity rules ensure that worker pods are scheduled across distinct nodes where possible, preventing a single node failure from eliminating an entire shard set simultaneously. If a worker pod fails mid-shard — due to node eviction, OOMKill, or infrastructure failure — the unacknowledged shard is returned to the Redis consumer group after the consumer heartbeat timeout expires and is requeued with an incremented retry counter. Partial results emitted by the failed pod before its termination are discarded to prevent partial shard results from corrupting the aggregated result set. The maximum retry count per shard is configurable and defaults to two, after which the shard is routed to the dead-letter stream and a failure event is published for human investigation.

```mermaid
sequenceDiagram
    participant CI as CI Trigger
    participant EO as Execution Orchestrator
    participant RQ as Redis Queue
    participant HPA as HPA
    participant WP as Worker Pod
    participant PG as PostgreSQL
    participant RL as Reporting Layer

    CI->>EO: trigger execution run
    EO->>EO: compute shard distribution
    EO->>RQ: enqueue all shards
    RQ-->>HPA: queue depth metric rises
    HPA->>WP: provision N worker pods
    WP->>RQ: dequeue shard assignment
    WP->>WP: initialize browser context
    WP->>WP: execute test shard
    WP->>PG: write shard results
    WP->>RQ: acknowledge shard completion
    WP->>WP: terminate
    RQ-->>HPA: queue depth falls
    HPA->>WP: scale down idle pods
    PG->>RL: results available for aggregation
    RL->>RL: aggregate across all shards
```

---

## 17. Observability Architecture

Observability is a first-class architectural concern in the AI QE Platform because the platform is AI-native — and AI-native systems introduce a category of opacity that traditional test execution platforms do not face. When a test fails in a conventional framework, the failure is a deterministic function of test logic, application behavior, and environment state. When a test fails in this platform, additional causal factors exist: Did the Locator Healing Agent receive the failure event? Did the LLM return a valid structured response? Did the confidence score cross the threshold for pull request creation? Did the notification channel receive the alert? These questions cannot be answered without instrumentation that follows the entire chain of causality from a CI trigger through shard execution through agent analysis through pull request creation. OpenTelemetry instrumentation is therefore applied at every layer: each test execution emits a root span with a correlation ID that propagates through every subsequent activity. Shard assignment, worker pod startup, individual test case execution, agent invocations, LLM API calls, healing decisions, Git operations, and notification dispatches all emit child spans under the same root trace. This means that a team investigating a missed healing event, an anomalous agent latency spike, or a stale dashboard can trace the complete execution graph in Jaeger or Zipkin from a single correlation ID, without requiring log correlation across disparate systems.

The platform exposes a curated set of Prometheus metrics covering the operational health of every major subsystem. `test_execution_duration_seconds` is a histogram tracking execution duration by suite and shard, surfacing p50, p95, and p99 latency to detect slow shards before they impact pipeline SLAs. `test_stability_rate` is a gauge per suite tracking the ratio of consistent results to total runs, enabling trending analysis of flakiness reduction over time. `healing_success_rate` is a gauge tracking the proportion of healing proposals that are accepted by human reviewers, indicating both AI confidence calibration quality and team adoption of the healing workflow. `ai_agent_latency_seconds` is a histogram per agent type, isolating whether LLM latency, tool invocation overhead, or event processing time is driving agent response times. `queue_depth` is a gauge tracking unassigned shards in the Redis execution queue, used directly by the HPA scaling controller and providing real-time visibility into execution demand. `worker_pod_count` is a gauge tracking active worker pod count, enabling correlation between scaling events and execution throughput. `environment_health_score` is a gauge derived from the Environment Health Agent's assessments, providing a composite signal for infrastructure readiness before a pipeline run is scheduled. Grafana dashboards consuming these metrics are organized into five purpose-built views: the Execution Overview provides current-run status and historical trend lines; the Agent Health dashboard surfaces LLM latency, invocation volumes, and error rates per agent; the Healing Dashboard presents healing event volume, proposal acceptance rates, and pending PR counts; the Environment Health dashboard displays infrastructure readiness scores and failure correlation by environment; and the CI Pipeline Metrics dashboard shows pipeline duration trends, quality gate outcomes, and deployment promotion rates. Structured log entries follow a consistent JSON schema with mandatory fields for `timestamp`, `level`, `correlationId`, `component`, `eventType`, `message`, and `metadata`. This schema enables compatible ingestion into ELK stack, Loki, or Splunk deployments through a configurable log sink plugin without log pipeline reconfiguration.

```mermaid
graph TD
    TE["Test Execution Layer"]
    AG["AI Agent Layer"]
    HE["Self-Healing Layer"]
    CI2["CI/CD Integration Layer"]
    OC["OpenTelemetry Collector"]
    PROM["Prometheus\nMetrics Store"]
    GRAF["Grafana\nDashboards"]
    TRACE["Trace Backend\nJaeger or Zipkin"]
    LOGS["Log Aggregator\nELK / Loki / Splunk"]

    TE -->|"spans and metrics"| OC
    AG -->|"spans and metrics"| OC
    HE -->|"spans and metrics"| OC
    CI2 -->|"spans and metrics"| OC
    TE -->|"structured logs"| LOGS
    AG -->|"structured logs"| LOGS
    HE -->|"structured logs"| LOGS
    OC -->|"metric families"| PROM
    OC -->|"trace spans"| TRACE
    PROM -->|"queries"| GRAF
    TRACE -->|"trace views"| GRAF
```

---

## 18. Reporting Architecture

Reporting in the AI QE Platform is not a post-execution artifact generation step. It is an analytical surface through which teams access AI-generated insights, historical trends, and structured evidence alongside raw execution data. The distinction matters: a report that presents only pass/fail counts delivers the same information as a CI job status badge. A reporting layer that surfaces root cause distributions, locator drift velocity, healing success rates, and risk-weighted coverage maps transforms test execution data into a continuous quality intelligence feed that engineering managers, release managers, and QE engineers can use to make decisions — not just to observe outcomes. Allure integration is enhanced beyond standard XML and JSON generation to carry AI-generated annotations as custom categories and attachments. Every failed test result in Allure carries an AI root cause classification (product defect, locator drift, environment issue, timing, test data, or network), a confidence score, a healing status (healed and pending review, healed and merged, not healed), a risk classification derived from the Risk Analysis Agent, and a structured evidence bundle containing the screenshot, DOM snapshot, accessibility tree, and Playwright trace captured at the time of failure. These annotations appear as structured metadata within the Allure report without requiring custom Allure plugins on the consumer side, because they are expressed through Allure's standard category, label, and attachment APIs.

The Reporting API is a REST service over PostgreSQL that provides the data layer for custom dashboards, CI quality gate evaluation, and external integrations. All worker pods write their shard results directly to PostgreSQL during execution; the Reporting API reads from PostgreSQL, not from individual worker pods, and not from an in-memory aggregation process. This design ensures that the reporting pipeline is durable, queryable, and independent of the execution infrastructure's lifecycle — a PostgreSQL query against the results schema returns complete data whether the query runs during active execution, immediately after completion, or thirty days later. Dashboard views are defined as purpose-built queries against this schema. The Pass Rate view provides current-run pass rate against a historical trend line, enabling immediate comparison of the current build against the rolling average. The Failure Trends view surfaces failure rate by suite, by environment, and by time window, enabling detection of degradation patterns across deployments. The Flaky Tests view identifies tests with high run-to-run instability scores, ranked by both frequency and severity. The Root Cause Distribution view presents a breakdown of classified failure causes, enabling teams to distinguish systemic product quality issues from infrastructure noise. The Locator Drift Analysis view identifies selectors that are changing at high velocity, providing early warning of UI refactors that will generate healing load. The Healing Success Rate view tracks accepted versus declined versus pending healing proposals, measuring both AI calibration quality and team review process health. The Business Coverage view maps executed test cases to user journeys or feature areas, providing coverage visibility in product terms rather than test file terms. The Risk Heat Map view presents AI-assessed risk by module and by change set, providing release readiness intelligence beyond pass rate alone.

```mermaid
graph LR
    WP["Worker Pods"]
    PG["PostgreSQL\nResults Store"]
    RAPI["Reporting API"]
    DASH["Dashboard"]
    AR["AllureReporter"]
    AH["Allure HTML"]
    CIA["CI Artifacts"]

    WP -->|"writes shard results"| PG
    PG -->|"provides data"| RAPI
    RAPI -->|"serves data"| DASH
    WP -->|"emits Allure XML and JSON"| AR
    AR -->|"generates report"| AH
    AH -->|"published as"| CIA
```

---

## 19. CI/CD Architecture

The AI QE Platform does not function as a passive test runner that reports results after the fact. It operates as a quality gate embedded in the deployment pipeline, responsible for producing a go or no-go signal with AI-generated supporting evidence at each promotion decision. This distinction changes how the platform integrates with CI/CD systems. Rather than attaching as a post-step reporter that publishes a test summary, the platform's CI/CD integration owns the quality gate step: it evaluates measured pass rate, flakiness index, coverage completeness, and AI risk scores against configurable thresholds defined in the team's quality gate policy, and it either approves pipeline promotion or blocks it with a structured report that includes the AI-generated root cause summary, the list of failing test cases with their classifications, and a link to the Healing Dashboard for any pending healing proposals. This model requires that the platform be a first-class pipeline participant, not an auxiliary observer. GitHub Actions integration implements this through a shard matrix that distributes test execution across parallel jobs, a result aggregation job that collects shard outcomes from PostgreSQL once all shard jobs complete, a quality gate step that queries the Reporting API for the final pass rate and flakiness metrics, and a PR comment step that posts an AI-generated summary directly onto the pull request. Jenkins integration is implemented through declarative pipeline stage definitions with parallel shard stages, a `post` stage that publishes results and evaluates the quality gate, and a pipeline step that fails the build and annotates the Jenkins build record with the AI summary when the gate is not passed. Azure DevOps integration publishes results to Azure Test Plans using the standard JUnit result format, decorates pull requests with AI insights via the Azure DevOps PR comment API, and integrates with Azure pipeline task definitions to surface quality gate decisions as pipeline-native pass/fail states.

Test Impact Analysis reduces pipeline execution time on non-release branches by computing which test cases are impacted by the files changed in the current commit or pull request. The impact computation is performed by the Execution Orchestrator using a dependency graph that maps source files to the test cases that exercise them. On every CI run triggered by a pull request or a feature branch push, only impacted tests are included in the shard distribution — significantly reducing execution time and resource consumption for incremental changes. Full suite execution is reserved for scheduled runs (nightly or pre-release) and for commits to release branches, where comprehensive coverage is required regardless of change scope. The quality gate policy is defined in the team's configuration at Level 3 of the configuration hierarchy and specifies thresholds for pass rate floor, maximum allowed flakiness index, and minimum required coverage percentage for impacted paths. When a quality gate evaluation fails, the AI QE Platform attaches an AI-generated summary to the gate decision record, enabling the reviewer who investigates the blocked promotion to understand the failure classification, the affected test areas, and any pending healing proposals without navigating to a separate dashboard. Notification delivery on failure routes to the configured channel — Slack or Microsoft Teams — with a structured message containing the failing test list, the root cause classifications produced by the Failure Analysis Agent, a direct link to the healing proposal if one was generated, and the quality gate threshold values that were not met.

```mermaid
graph TD
    PUSH["Push or PR Event\nGitHub"]
    TIA["Test Impact Analysis\nExecution Orchestrator"]
    SM["Shard Matrix\nGitHub Actions Jobs"]
    S1["Shard 1\nWorker Job"]
    S2["Shard 2\nWorker Job"]
    SN["Shard N\nWorker Job"]
    PG["PostgreSQL\nResults Store"]
    AGG["Result Aggregation Job"]
    QG["Quality Gate Evaluation\nReporting API"]
    PRC["PR Comment\nAI Summary"]
    BLOCK["Pipeline Blocked\nDeployment Prevented"]
    PROMOTE["Pipeline Promoted\nDeployment Approved"]
    NOTIFY["Notification\nSlack or Teams"]

    PUSH -->|"triggers workflow"| TIA
    TIA -->|"computes impacted tests"| SM
    SM --> S1
    SM --> S2
    SM --> SN
    S1 -->|"writes results"| PG
    S2 -->|"writes results"| PG
    SN -->|"writes results"| PG
    PG -->|"shards complete"| AGG
    AGG -->|"requests gate evaluation"| QG
    QG -->|"gate passes"| PROMOTE
    QG -->|"gate fails"| BLOCK
    QG -->|"posts AI summary"| PRC
    BLOCK -->|"sends alert"| NOTIFY
```
