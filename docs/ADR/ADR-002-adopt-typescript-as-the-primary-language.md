# ADR-002: Adopt TypeScript as the Primary Language

## Status

Accepted

## Context

The AI QE Platform is designed to serve large engineering organizations with thousands of automated tests, multiple contributing teams, and a deeply layered architecture spanning UI automation, API automation, AI agent orchestration, self-healing workflows, cloud-native execution, and observability instrumentation. At this scale and complexity, the choice of primary programming language is not a stylistic preference — it is a foundational architectural constraint that shapes every subsequent decision about interfaces, contracts, maintainability, and contributor onboarding.

Quality engineering platforms in enterprise environments accumulate significant surface area over time. Test suites grow to tens of thousands of cases. Plugin contracts proliferate as teams extend the platform with custom agents, reporters, execution targets, and secret providers. In the absence of compile-time enforcement, this surface area becomes brittle: incorrect arguments, missing fields, and broken interface implementations surface only at runtime, typically during a CI pipeline execution or, worse, during a production incident post-deploy. The cost of these runtime surprises scales with team size and codebase age.

The platform's architecture mandates clean layering, dependency injection, and full replaceability of every component — the execution engine, LLM provider, reporting backend, notification channel, and secrets store. This design requires well-defined, machine-verifiable contracts between layers. Without a type system, these contracts exist only in documentation, which drifts. With a type system, interface boundaries are enforced by the compiler at every call site across every contributor's local environment and every CI run, before a single test executes.

The AI layer introduces additional complexity that amplifies the need for strong typing. AI agents communicate via structured payloads — healing proposals, root cause classifications, confidence scores, evidence bundles, and remediation recommendations. These payloads flow between the Locator Healing Agent, the Failure Analysis Agent, the Root Cause Analysis Agent, and the reporting layer. Untyped inter-agent communication at this level is an invitation for silent data loss, misrouted payloads, and classification failures that are difficult to reproduce and expensive to debug.

Finally, the platform is built on Playwright, which is authored in TypeScript and ships first-class TypeScript type definitions. The Playwright ecosystem — its fixture system, test runner APIs, locator interfaces, browser context types, and configuration schema — is designed to be consumed from TypeScript. Any primary language that is not TypeScript requires adapter layers, type translation, or acceptance of weaker IDE support and reduced API discoverability. For a platform where Playwright is a foundational dependency, alignment at the language level is an architectural advantage, not a convenience.

An explicit decision was required because the alternative of deferring the language choice — or allowing polyglot contributions — would fragment the codebase, complicate the build system, and undermine the interface-driven design that the clean architecture depends on. A single, enforced language choice is a prerequisite for the layered, independently replaceable architecture described in the platform vision.

## Decision

TypeScript is adopted as the sole primary language for all platform source code, including the core framework, AI agent implementations, execution infrastructure, reporting integrations, and configuration management. All public interfaces, plugin contracts, dependency injection bindings, and inter-layer communication types are defined in TypeScript and enforced at compile time. No layer of the platform exposes or consumes untyped boundaries in normal operation.

This decision is grounded primarily in the requirement for interface-driven design at enterprise scale. TypeScript's structural type system allows the platform to define explicit contracts for every extension point — the `LLMProvider` interface, the `ExecutionStrategy` interface, the `HealingAgent` interface, the `Reporter` interface — and have those contracts mechanically verified across the entire codebase on every compile and every CI run. This is the only practical mechanism for enforcing layer boundaries in a multi-team, long-lived codebase without relying on documentation compliance.

TypeScript was further chosen because it provides a direct and complete integration surface with Playwright. Playwright's fixture system, its strongly typed `Page`, `Locator`, `BrowserContext`, and `TestInfo` APIs, and its configuration schema are all designed for TypeScript consumption. Writing the platform in TypeScript means the full Playwright API surface is available with accurate type inference, IDE navigation, and compile-time validation. Engineers extending the framework can discover available methods, understand parameter requirements, and identify breaking changes from Playwright upgrades through compiler output rather than runtime failures.

The decision accepts a build step as a mandatory part of the development workflow. TypeScript source is compiled to JavaScript before execution. This overhead is judged acceptable given the payoff in correctness guarantees, refactoring safety, and contributor experience at scale. The build step is standardized through the project's `tsconfig.json` and integrated into all CI/CD pipelines, making it invisible in normal development workflows.

## Consequences

### Positive

- Compile-time enforcement of all interface contracts across the platform's layered architecture eliminates an entire category of runtime type errors that would otherwise surface unpredictably in CI or production execution environments.
- IDE tooling — including autocompletion, go-to-definition, find-all-references, and automated rename refactoring — works accurately across the full codebase, dramatically reducing the cognitive overhead of navigating a large, multi-layered system.
- Plugin and extension contracts are machine-verifiable. Any contributor implementing a new `LLMProvider`, `Reporter`, or `ExecutionStrategy` receives immediate compiler feedback if their implementation is incomplete or incorrectly typed, before the code is run or reviewed.
- Full alignment with the Playwright ecosystem means all Playwright API surface is accessible with accurate types, making Playwright version upgrades auditable through compiler output rather than requiring exhaustive manual test runs to detect breaking changes.
- Dependency injection patterns central to the platform's architecture — binding interfaces to implementations, registering agents, composing execution pipelines — are expressed and verified through the type system, making the wiring of the platform an explicit, reviewable artifact rather than an implicit runtime behavior.
- AI agent payload types — healing proposals, root cause classifications, confidence scores, evidence bundles — are defined as named interfaces, ensuring that every agent in the system produces and consumes structured, validated data with no ambiguity about field presence or type.
- Large-scale refactoring operations — renaming an interface, adding a required field to a plugin contract, changing an agent's output schema — are safe and automatable because the compiler identifies every affected call site across the entire codebase.

### Negative / Trade-offs

- Engineers whose background is primarily in dynamically typed languages — Python, Ruby, or plain JavaScript — face a non-trivial onboarding investment before they can contribute to the platform confidently. TypeScript's structural type system, generics, conditional types, and decorator-based dependency injection patterns require dedicated learning time that must be factored into team capacity planning.
- The build step adds latency to the inner development loop. Every code change requires a compilation pass before execution. While incremental compilation and watch-mode tooling mitigate this, engineers accustomed to interpreted language workflows will notice the additional friction, particularly during rapid iteration on new test logic.
- TypeScript configuration complexity is non-trivial for an enterprise platform. Strict mode settings, path aliases, project references for monorepo structures, decorator support for dependency injection, and source map configuration for debugging all require deliberate and maintained `tsconfig.json` setup. Misconfiguration produces confusing compiler behavior that can impede contributors who do not have a TypeScript background.
- The JavaScript runtime underlying TypeScript does not enforce types at execution time. If external data — LLM responses, Kubernetes API payloads, database query results — enters the system without explicit runtime validation, type assertions can produce silent failures. The platform must supplement compile-time typing with runtime schema validation at all external data boundaries, which adds implementation overhead.
- TypeScript's type system, while powerful, has known limitations at the advanced end — complex conditional types, deep inference chains, and decorator metadata — that can produce confusing compiler errors. Engineers working on the platform's most abstract layers (the dependency injection container, the generic agent framework) may encounter type inference failures that require explicit type annotations or workarounds.

## Alternatives Considered

### Plain JavaScript (Node.js without TypeScript)

- **What it is:** Writing the entire platform in JavaScript without a compile step or static type system, running directly on Node.js with Playwright.
- **Why it was not chosen:** Plain JavaScript eliminates the build step and removes onboarding friction for engineers unfamiliar with TypeScript. However, at the scale and complexity of this platform — thousands of tests, multiple teams, deeply layered architecture, pluggable interfaces across every layer — the absence of compile-time contract enforcement makes the architecture aspirational rather than enforceable. Interface boundaries that exist only in JSDoc comments and developer convention will drift under the pressure of deadlines and contributor turnover. The Playwright ecosystem's TypeScript-first design also means that plain JavaScript usage sacrifices IDE accuracy and type safety for no architectural gain.

### Python

- **What it is:** Using Python as the primary platform language, leveraging its strong ecosystem for AI and data tooling, with a Python-native test framework such as pytest and the Playwright Python bindings.
- **Why it was not chosen:** Python has genuine merit for the AI layer of this platform — its ecosystem for LLM integrations, data processing, and agent frameworks is mature and well-supported. However, the platform's primary execution dependency is Playwright, and the Playwright Python bindings are a secondary interface that lags the Node.js/TypeScript implementation in feature availability and type definition quality. More significantly, Python's type system — even with `mypy` and `pyright` enforcement — is opt-in and culturally inconsistent across the Python community, making interface-driven design harder to enforce uniformly. Mixing Python for AI agents and TypeScript for execution would require a polyglot build system and cross-language interface definitions, adding complexity without proportionate benefit.

### Java with Selenium or Playwright Java

- **What it is:** Using Java as the platform language with Selenium WebDriver or the Playwright Java bindings, leveraging Java's strong type system and enterprise tooling ecosystem.
- **Why it was not chosen:** Java's type system is genuinely strong and its enterprise tooling — dependency injection via Spring, build management via Maven or Gradle — is mature and battle-tested. For organizations with existing Java QE infrastructure, this would be a reasonable choice. However, this platform is designed specifically around Playwright's Node.js implementation, which provides the richest API surface, the fastest feature availability, and the most complete type definitions. The Playwright Java bindings are a lower-fidelity port. Additionally, Java's verbosity and JVM startup overhead are meaningful costs in a Kubernetes-native execution environment where containers are expected to scale to zero and back within ninety seconds.

### Kotlin with Kotest and Playwright Java

- **What it is:** Using Kotlin as the primary language, leveraging its concise syntax, coroutine-based async model, and strong null safety, paired with the Kotest framework and Playwright Java bindings.
- **Why it was not chosen:** Kotlin is a compelling language for teams with JVM investment — its null safety, extension functions, and coroutine model address many of the same problems TypeScript's type system addresses in the JavaScript ecosystem. However, the same fundamental constraint applies as with Java: the Playwright Java bindings are a secondary implementation behind the Node.js/TypeScript implementation. Adopting Kotlin means accepting a perpetual gap between Playwright's capabilities and what is available through the Java binding. Given that the platform is AI-native and Playwright-first, aligning the primary language with Playwright's primary implementation language is the correct architectural choice, even where Kotlin would otherwise be a strong candidate.
