# Codex-Guidas

A living engineering knowledge base documenting lessons learned, development methodologies, architectural principles, innovations, security practices, testing strategies, failures and proven solutions across our projects.

The master compendium of software engineering principles, operating rules, project methodologies, and hard-earned lessons from our development journey. Rooted in truth, evidence-based execution, and the 33-Tier approach.

> **Build to learn. Test to know. Measure to improve. Expand only when evidence earns it.**

## Why this repository exists

We preserve reusable engineering knowledge so that each project benefits from the mistakes, discoveries, experiments and verified practices of the others. This is not a document-counting exercise: knowledge should help us make better decisions, prevent recurring defects, reduce risk, build useful products and validate real-world value.

## Start here

| Area | Purpose |
|---|---|
| [Repository Agent Instructions](AGENTS.md) | Active repository-local permissions, source-of-truth, evidence and completion boundaries for coding agents |
| [Project Operating Guide](00-foundation/project-operating-guide.md) | Practical lifecycle for applying Codex-Guidas to project research, decisions, design, implementation, verification, agent use and learning |
| [Project Onboarding Method](00-foundation/project-onboarding.md) | Establish a project's identity, ownership, baseline, boundaries, gates and first bounded milestone |
| [Operating principles](00-foundation/operating-principles.md) | Portfolio-wide rules and evidence ladder |
| [Lessons learned ledger](01-lessons-learned/ledger.md) | Cross-project lessons CG-001 onward |
| [Evidence-first development](02-methodologies/evidence-first-development.md) | Research, decision, implementation and verification workflow |
| [External Repository Learning Method](02-methodologies/external-repository-learning.md) | A bounded method for inspecting external repositories, extracting evidence-backed patterns and deciding project fit |
| [External Repository Review Record](09-templates/external-repository-review.md) | Reusable source-pinned review template with project-fit and non-adoption decisions |
| [Project Onboarding Record](09-templates/project-onboarding-record.md) | Reusable intake and baseline record for new projects, existing repositories and new maintainers |
| [Architecture Decision Record](09-templates/architecture-decision-record.md) | Evidence-linked record for consequential, reversible or hard-to-reverse project decisions |
| [Project Task Contract Template](09-templates/project-task-contract.md) | Reusable scope, baseline, permissions, evidence, acceptance and closeout record for material work |
| [Agent Instructions Template](09-templates/agent-instructions-template.md) | Adaptable project-local operating contract for coding agents, including permissions, commands and verification boundaries |
| [Agent Behaviour Evaluation Record](09-templates/agent-evaluation-record.md) | Pre-registered scoring and evidence record for bounded coding-agent trials |
| [Architecture patterns](03-architecture/project-patterns.md) | Reusable design patterns and boundaries |
| [Security and safeguarding](04-security/safeguarding-and-threat-modeling.md) | Threat modelling, privacy and safety lessons |
| [Testing and CI](05-testing-verification/verification-and-ci.md) | Verification layers and regression discipline |
| [Innovation register](06-innovations/project-innovation-register.md) | Ideas, experiments and next proof |
| [Opportunity Exposure field note](06-innovations/opportunity-exposure-field-note.md) | External 33-heuristic opportunity framework, source provenance and application guardrails |
| [Opportunity Exposure experiment portfolio](06-innovations/experiments/opportunity-exposure/README.md) | Three separate, pre-registered career, ScoutSA and SME opportunity experiments with explicit hold points |
| [Product validation](07-product-business/product-validation.md) | Usability, adoption and commercial evidence |
| [Venture funding & accelerator pipeline](07-product-business/venture-funding-pipeline.md) | Cross-project future funding pipeline; YC Spring 2027 snapshot and ScoutSA post-prototype gates |
| [ScoutSA Funding, Partnership & Ecosystem Opportunity Register](07-product-business/scoutsa-funding-partnership-opportunity-register.md) | Consolidated funding, club, academy, tournament and scouting leads; unverified and held for post-prototype review |
| [Repository inventory](08-project-crosswalks/repository-inventory.md) | 13-repository portfolio snapshot, exact main SHAs, supporting repositories, Rust decision states and re-audit triggers |
| [Historical project crosswalk](08-project-crosswalks/project-status.md) | Cross-project lessons and status synthesis, explicitly dated 2026-11-18 |
| [UCI methodology integration boundary](08-project-crosswalks/uci-methodology-integration-boundary.md) | Proposed boundary between Codex-Guidas, UCI and the two 33 frameworks |
| [Lesson template](09-templates/lesson-template.md) | Standard format for new entries |
| [Opportunity Exposure experiment record](09-templates/opportunity-exposure-experiment.md) | Bounded method for testing one exposure hypothesis with separate funnel stages and downside controls |
| [Framework Assessment Record](09-templates/framework-assessment-record.md) | Proposed evidence-linked record for bounded framework assessments |
| [Defect Intelligence](11-defect-intelligence/README.md) | Defect intake, similarity search, verification and learning loop |
| [33-Perspective Register](doctrines/33-perspective-master-register.md) | Proposed lenses for evidence-led, proportionate decision review |

## Reusable knowledge packs

The [Reusable Knowledge Packs](packs/README.md) directory provides bounded, versioned units that can be copied into existing repositories or used to seed new ones. It includes an adoption record, machine-readable manifest, provenance rules and explicit maturity limitations. Teams can fork the whole repository or selectively adopt one pack; copying a pack does not transfer project-specific authority or prove its controls.

## Technical integrity framework

The [Tri-Tier 33 Framework](doctrines/tri-tier-33/README.md) assesses codebase (Mind), persistence (Body), user interface (Spirit) and their seven Harmony seams. It is a proposed v0.3.0 technical instrument, distinct from the broader 33-Perspective strategic review. Its 99 tiers are proportionate assessment lenses, not 99 mandatory manual exercises or a certification.

## Philosophy and doctrine

The [doctrines](doctrines/README.md) record how we reason, build for human realities, sustain a portfolio and communicate uncertainty. They guide decisions but do not substitute for project-specific controls or evidence. The [invariants catalogue](03-architecture/invariants-catalogue.md) translates recurring boundaries into practical checks.

## Evidence and status discipline

Entries distinguish **Observed**, **Derived**, **Proposed**, **Verified** and **Superseded** knowledge. Historical project notes are not a fresh repository audit. Verify exact source artifacts, full commit hashes, test runs and current status before relying on them as release or audit evidence.

A passing test proves only the tested cases in the recorded environment. A design is not implementation. A build is not runtime verification. Synthetic data is not market demand. A prototype is not a validated product.

## Contribution rule

Every significant lesson should include its source, context, date, evidence class, impact, root-cause confidence, corrective/preventive action, verification method and residual risk. Do not promote a proposal to a verified practice without reproducible evidence.

Transfer principles, not assumptions: a technique must be adapted and re-validated in each project's context.

## Initial knowledge import

The first import is a curated synthesis from prior work on ScoutSA, SoulSync 3, SoulSyncMobile, NAVIGRE and the UCI threat-intelligence concept. It is intentionally conservative where current repository evidence has not yet been re-audited.


## External repository pattern review

The selective source review of [CyberChef, Bailo, Stroom, Sleeper, LD-Explorer and Coreax](10-source-audits/2026-11-27-gchq-repository-pattern-review.md) records source commits, transferable patterns, non-adoption decisions and applicability boundaries. It is static source inspection, not a test run or product audit. Lessons CG-043–CG-053 capture the derived controls; local adoption remains project-specific.

The [2026-11-27 NAVIGRE and SoulSyncMobile Mainline Evidence Rebaseline](10-source-audits/2026-11-27-mall-navigre-soulsyncmobile-rebaseline.md) records exact-main CI, separate forensic branches, open documentation PRs and the still-open physical-device/runtime gaps.

The [SoulSyncMobile Agent Instructions Pilot Evaluation Protocol](10-source-audits/2026-11-27-soulsyncmobile-agent-evaluation-protocol.md) provides a source-pinned task, exact prompt, pass/fail rubric and execution evidence requirements. It is prepared but not executed.

The [SoulSyncMobile Product and System Reassessment](10-source-audits/2026-11-27-soulsyncmobile-product-and-system-reassessment.md) is a read-only review of the current feature boundary, data handling, threat heuristics, CI evidence and proposed keep/change/add/defer/scrap decisions. It does not authorise application implementation.

The [AI Mathematics and Cryptographic Security Review](10-source-audits/2026-11-27-ai-mathematics-and-cryptographic-security-review.md) separates current P vs NP and AI-proof claims from cryptographic risk and records a source-level SoulSyncMobile data-at-rest concern for owner triage. No application implementation was changed.

## Source archaeology

The initial source audit is recorded in [Repository Archaeology — 2026-11-18](10-source-audits/2026-11-18-repository-archaeology.md). It inspected selected primary files and commits across ScoutSA, SoulSync 3, SoulSyncMobile and NAVIGRE. It is a partial audit, not a fresh test execution. The [33-Tier Framework method](02-methodologies/33-tier-framework.md) is also indexed here; its own source explicitly leaves detailed specification and validation of all 33 tiers as open work.

## UCI relationship boundary

Codex-Guidas is a reusable engineering knowledge base, not an institutional command layer. UCI maintains its own proposed institutional governance; projects retain their own implementation and release authority. The UCI cross-reference is informational and does not make the proposed charter binding on Codex-Guidas or other projects.
