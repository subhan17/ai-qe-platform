# ADR-007: Adopt Human-in-the-Loop Self-Healing Workflow

## Status

Accepted

## Context

The AI QE Platform is designed to operate at enterprise scale: thousands of tests, multiple contributing teams, and continuous execution across distributed Kubernetes infrastructure. As the platform matures, test suites grow to represent a significant portion of a team's confidence in the correctness of the product under test. When a UI test fails because a locator has drifted — a button's ID changed, an element was wrapped in a new container, a data-testid was renamed during a refactor — the failure is a signal, but not yet a verdict. The platform must distinguish between a broken test caused by a changed application surface and a broken test caused by a genuine regression in product behavior. That distinction is consequential, and it cannot always be resolved by an AI agent alone.

The Self-Healing Layer is designed to address locator drift at machine speed. When a locator fails, the Locator Healing Agent captures a rich evidence package — a DOM snapshot, a screenshot, a Playwright trace, an accessibility tree, and a record of historical locator patterns — and uses that context to generate semantically superior alternative locators with associated confidence scores. This is technically ambitious and operationally valuable. But the moment a healed locator is applied to the test suite without human review, the system introduces a class of failure that is materially worse than a broken test: a test that silently passes because its locator was updated to find a different element that superficially resembles the original target. Such a false pass masks a real product defect and erodes the fundamental purpose of the test suite.

The platform operates in environments where automated test results are used as quality gates in deployment pipelines. Engineering managers, release managers, and security and compliance teams rely on these results to make go/no-go decisions. In regulated industries — financial services, healthcare, government — audit trails and traceability of changes to test artifacts are not optional. A system that autonomously mutates test locators without a reviewable, attributable record of the change would be incompatible with these requirements, regardless of how accurate the AI's suggestions are in aggregate. The organizational trust required to rely on an AI-modified test suite does not exist — and cannot be assumed — at the point of adoption.

Confidence scores are a necessary artifact of any probabilistic system, and the platform produces them for every healing suggestion. A score of 95% carries real information: it means the healing engine has high semantic confidence that the proposed locator targets the same element the original was intended to locate. But confidence is not certainty. A 95% confidence score means approximately one in twenty suggestions may be incorrect. Across a test suite of thousands of tests, applied autonomously at the first opportunity, that rate produces dozens of silently wrong tests per healing cycle. No threshold — whether 90%, 95%, or 99% — eliminates this risk at scale, because the consequences of the failures that do occur are asymmetric: a false pass in a critical user journey is a high-severity incident, not a recoverable error.

The decision to mandate human review was therefore not a conservative hedge or a temporary limitation pending further AI capability. It reflects a foundational principle of the platform: AI agents propose, humans decide. The self-healing workflow must be designed so that the human reviewer has enough information to make a fast, confident decision — not so that the need for that decision is bypassed.

## Decision

All AI-generated locator fixes produced by the Self-Healing Layer must be surfaced to a human reviewer via a pull request before they are applied to the live test suite. The platform will automate every step of the healing workflow up to and including pull request creation: it will create a Git branch, commit the proposed locator change, generate a structured healing report, attach the full evidence package (screenshot, DOM snapshot, accessibility tree, Playwright trace, and confidence score), and notify the responsible team via the configured notification channel. The pull request will never be merged automatically under any configuration or threshold. Auto-merge is not a supported mode of operation.

The confidence score produced by the Locator Healing Agent is surfaced prominently in the pull request description as an input to the reviewer's decision, not as an automated gate that replaces it. High-confidence suggestions reduce the cognitive burden of review and increase the likelihood of fast approval. Low-confidence suggestions signal that the reviewer should invest more scrutiny or decline the proposal. The score informs the human; it does not act in place of the human. This design ensures that the confidence threshold remains a guide to review priority rather than a mechanism that bypasses review entirely.

The pull request itself is the audit record. The healing report embedded in the PR body links the proposed change to the specific test failure that triggered it, the evidence captured at the time of failure, the AI agent's reasoning, and the confidence score assigned to the suggestion. This evidence model means that every locator change in the test suite has an attributable, reviewable history in version control — accessible to security teams, compliance auditors, and future contributors who need to understand why a locator looks the way it does. The PR is not a notification mechanism; it is the authoritative artifact of the healing event.

To make mandatory human review operationally sustainable at scale, the platform mitigates review fatigue through evidence quality and batching. High-quality evidence — a clear before/after screenshot, a diff-highlighted DOM comparison, a confidence score with explanatory context — allows a reviewer to assess a healing proposal in under a minute when the suggestion is correct. Where multiple locators have drifted in a related component or deployment, the platform batches related healing proposals into a single pull request rather than creating one PR per locator, reducing the per-event overhead for the reviewer. The goal is not to make human review disappear; it is to make each review act fast, well-informed, and low-friction.

## Consequences

### Positive

- Every locator change in the test suite has a traceable, attributable history in version control, satisfying audit and compliance requirements in regulated environments without additional tooling.
- False passes caused by AI healing applying a locator to an unintended element are prevented, preserving the integrity of the test suite as a reliable quality signal.
- The pull request evidence model — screenshot, DOM snapshot, accessibility tree, trace, confidence score — builds organizational trust in AI-generated suggestions over time, creating a foundation for increasing reviewer confidence without reducing oversight.
- Engineers who review healing PRs develop domain knowledge of how the application UI is changing, making them more effective at distinguishing locator drift from product regression.
- The mandatory PR step decouples the healing event from the merge decision, allowing teams to batch, triage, and prioritize healing reviews according to their own release cadence without blocking test execution in the interim.
- The confidence score guides reviewer attention: high-confidence PRs can be reviewed and merged rapidly, while low-confidence proposals receive the additional scrutiny they warrant, optimizing the allocation of engineering time.
- The architectural principle — AI proposes, humans decide — applies uniformly across the platform, establishing a consistent governance model that can extend to future AI-generated artifacts such as test generation, defect drafts, and risk assessments.
- All AI agent decisions are fully traceable via distributed tracing, meaning the healing event chain from test failure to PR creation is observable and debuggable without gaps.

### Negative / Trade-offs

- Locator fixes do not land immediately after healing, meaning a test may continue to fail in subsequent pipeline runs until a human merges the approved PR. Teams with high-velocity pipelines must accept a window of test instability between healing and merge.
- At scale — hundreds of healing events per week across a large test suite — mandatory review creates a non-trivial demand on engineering time. If evidence quality degrades or batching logic is not well-tuned, review fatigue becomes a real operational risk that can cause healing PRs to accumulate unreviewed.
- The platform cannot self-correct autonomously during unattended execution windows — nights, weekends, release freezes — without human availability. This limits the operational benefit of running tests continuously if no one is available to action healing proposals.
- Teams that do not invest in reviewing and merging healing PRs will see test suite decay persist despite the platform detecting and proposing fixes, meaning the system's value is partially gated on organizational discipline and process adoption.
- The PR-per-healing-event model increases the volume of pull requests in the repository, which can create noise in notification channels and requires teams to configure appropriate filters or routing to prevent signal loss.

## Alternatives Considered

### Fully Autonomous Healing with Auto-Merge Above a Confidence Threshold

- **What it is:** Locator fixes with a confidence score above a configurable threshold (for example, 95%) are automatically merged into the test suite without human review.
- **Why it was not chosen:** This approach eliminates the review step precisely in the cases where the AI is most confident — but confidence is a probabilistic estimate, not a guarantee. At the scale of thousands of tests, even a 1-in-20 error rate on auto-merged fixes produces dozens of silently incorrect tests per cycle. The asymmetric cost of a false pass in a quality gate — particularly in a deployment pipeline — makes this risk unacceptable. Furthermore, auto-merge removes the audit trail that compliance and security teams require, and it short-circuits the organizational trust-building process that makes AI-generated changes credible to the teams who rely on the test suite.

### Optimistic Healing with Automated Rollback

- **What it is:** Locator fixes are applied automatically but the system monitors the next N pipeline runs and automatically reverts the change if the healed test produces anomalous results.
- **Why it was not chosen:** This approach introduces a window of production test suite instability between the auto-applied fix and any detected anomaly, during which the quality gate may be compromised. Rollback detection is itself probabilistic — it requires defining what "anomalous" means, which is non-trivial for flaky tests and intermittent failures. More fundamentally, it does not produce an audit record of the change at the time it was made; it produces a rollback record after the fact, which is insufficient for compliance traceability. The complexity of building reliable anomaly detection for rollback decisions exceeds the complexity of the PR review workflow it replaces.

### Shadow Healing with Deferred Review

- **What it is:** Healed locators are applied in a shadow copy of the test suite that runs in parallel, while the original locators continue to drive the authoritative pipeline. Human review is deferred and only required when a healing proposal has been shadow-validated over a defined number of successful runs.
- **Why it was not chosen:** Shadow execution at scale doubles the infrastructure cost of test runs and significantly increases operational complexity. The shadow pipeline must be maintained, monitored, and kept in sync with the authoritative suite, which introduces a new class of maintenance burden. More critically, shadow validation does not eliminate the need for human review — it defers it and adds cost — without providing stronger safety guarantees than a well-evidenced PR reviewed by a domain engineer. The PR review model achieves comparable safety at a fraction of the infrastructure cost.

### Confidence-Gated Approval Workflow with SLA Enforcement

- **What it is:** High-confidence healing proposals are automatically merged if no human reviewer acts within a defined SLA window (for example, 48 hours), effectively making approval opt-out rather than opt-in.
- **Why it was not chosen:** This inverts the organizational contract between the platform and its users. Teams adopt the platform with the understanding that AI changes require explicit approval; a default-merge-on-silence model removes their ability to maintain that contract without active monitoring of the PR queue. In high-stakes delivery environments, an unreviewed PR merged during a quiet period could introduce a false pass into a release pipeline. The model also creates perverse incentives: teams under delivery pressure may deprioritize healing PRs, knowing that inaction will eventually auto-resolve them, which undermines both review quality and accountability.
