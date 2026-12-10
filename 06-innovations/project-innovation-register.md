# Project Innovation and Experiment Register

Ideas and directions are preserved here without confusing them with implemented or validated capabilities.

| Project | Innovation / direction | Recorded status | Next proof |
|---|---|---|---|
| ScoutSA | Tournament organiser workflow linking tournaments, teams, players, coaches, results and statistics through stable IDs | Proposed vertical slice | Build one end-to-end workflow; test corrections and permissions using synthetic data; then adult organiser usability sessions |
| ScoutSA | Player Passport with readiness and visibility controls | Designed / research concept | Validate data ownership, consent, status definitions and access rules |
| ScoutSA | Verified opportunity provenance and safeguarding gates | Requirements and research | Demonstrate publisher verification and abuse-case tests |
| ScoutSA | ScoutSA Vision Intelligence (SVI): optional, separately governed assistive football-video computer-vision research; first candidate scope is player/ball detection and clip indexing, with a possible NVIDIA technology fit | **PROPOSED / DEFERRED — POST-TRACTION ONLY; no work authorized now** | Only after the core prototype is stabilized and documented external traction is demonstrated: define traction criteria in advance, obtain owner re-authorization, then assess data/safeguarding feasibility and CPU/GPU value. No current product or Version 1.0 commitment. |
| ScoutSA | **Global Scout App vision:** long-term ambition to become a leading global football scouting application, connecting discovery of talented players worldwide through verified player profiles/passports, authorized match and training videos, evidence-backed player references/recommendations, and carefully governed AI-assisted video analysis and discovery. Designed for international use with country-specific verification, safeguarding, privacy and football-governance controls. AI must assist human review; it must not independently rank, select, reject or promise a player's potential or opportunity. | **STRATEGIC VISION / PROPOSED / DEFERRED — NOT A CURRENT BUILD SCOPE** | Revisit only after the current South African prototype is stabilized, verified and accepted. Then define staged evidence-led expansion, lawful video/data provenance, minor-protection controls, international identity/interoperability, human review, measurable user demand, operational costs and explicit owner authorization. No implementation, footage collection, AI pipeline, international launch or Version 1.0 commitment is authorized by this entry. |
| ScoutSA | **SCOUTSA-MULTISPORT-001 — Multi-sport expansion architecture:** long-term option to extend the discovery and evidence platform beyond football into other sports, using shared foundations (athlete identity, consent and safeguarding, verified references, evidence/video provenance, opportunity discovery and human-reviewed insights) with separate sport-specific profiles, metrics, rules, competition records and verification standards. Football remains the first and only current sport scope. | **PROPOSED / DEFERRED — NO MULTI-SPORT BUILD AUTHORIZED** | Revisit only after the South African football product is stabilized, accepted and demonstrates meaningful use. Select one additional sport only after research with that sport's athletes, coaches and governing context; define sport-specific data validity, safeguarding, rights, operational cost and demand. Do not assume football metrics or verification transfer to another sport. |
| ScoutSA | **SCOUTSA-INSTITUTIONAL-001 — Institutional credibility and partnership pathway:** investigate potential future engagement with SAFA and relevant provincial/local football structures, CAF and FIFA; for later multi-sport expansion, consider the IOC and relevant international/national sport federations. Possible routes include official innovation programmes, development initiatives, technical pilots, research collaboration or structured introductions. These are prospective pathways only, not relationships or endorsements. | **PROPOSED / DEFERRED / UNVERIFIED — NO OUTREACH OR APPLICATION AUTHORIZED** | After prototype completion and owner acceptance, prepare an evidence-led institutional brief: working product, documented grassroots use, defined problem and pilot, measurable outcomes, governance and safeguarding, privacy/data/video rights, human oversight, costs and a clear request. Verify current programme eligibility and official contact routes at that time. Never imply FIFA/CAF/SAFA/IOC affiliation, endorsement, approval or partnership without written authorization. No logos, marks or institutional claims without permission. |
| SoulSync 3 | Deterministic policy core, immutable contracts, evidence verification and governed transitions | Implemented/tested in recorded runs, scope-specific | Re-run against current commit and supported runtimes |
| SoulSyncMobile | Offline SMS/URL threat scanning with ALLOW / WARN / DENY | Prototype/design; build gate open in recorded state | Reproducible build, device runtime and adversarial corpus |
| NAVIGRE | Indoor navigation and parking locator with confidence decay and scoring | Design/gate work recorded | Validate location confidence and parking discovery against real-world observations |
| Portfolio | Opportunity Exposure / "luck surface area" field note | External heuristic recorded; not validated or adopted as policy | Use the [Opportunity Exposure Experiment Record](../09-templates/opportunity-exposure-experiment.md) for any bounded local test; measure funnel stages separately and preserve downside, privacy and safety limits |
| UCI | Cyber threat intelligence dashboard and structured attack analysis | Research/product concept | Define reliable sources, deduplication, attribution/confidence and analyst workflow before infrastructure |
| ScoutSA | Funding, partnership and football ecosystem opportunity register | **PROPOSED / UNVERIFIED / NO OUTREACH** | After prototype completion and owner acceptance, verify official sources, eligibility, contact routes, safeguarding/privacy claims and specific pilot fit; see the [canonical opportunity register](../07-product-business/scoutsa-funding-partnership-opportunity-register.md) |

## Experiment template
- Experiment ID:
- Hypothesis and why it matters:
- User / risk:
- Smallest experiment:
- Inputs and data provenance:
- Method:
- Success and failure criteria:
- Results:
- Limitations and confounders:
- Decision: continue / change / stop / defer:
- Follow-up owner and date:

## Innovation discipline
An idea is not a feature. A prototype is not a product. A model score is not ground truth. A scanner is not comprehensive protection. A map estimate is not verified position. Preserve these boundaries in demos and marketing.

## Opportunity Exposure experiment tracks (2026-11-24)

These records turn OFN-001 / CG-042 into three distinct, bounded experiments. Registration is not execution or proof of results.

| Experiment | Track | Current status | Next proof |
|---|---|---|---|
| [OEX-2026-001](experiments/opportunity-exposure/OEX-2026-001-career-discoverability.md) | Career discoverability | Two OCJ application emails sent without attachments; two corrected packs prepared; fresh Z83 signature/initials and reasons for leaving still required | Complete Z83s and send corrective PDF follow-ups in the original threads before 27 Nov 2026 |
| [OEX-2026-002](experiments/opportunity-exposure/OEX-2026-002-scoutsa-controlled-demonstration.md) | ScoutSA controlled demonstration | **HOLD**; exact-head workflow #1009 passed at `d989fcd9` (128 Node, 12 Chromium, 25 specialist groups, 4 Firefox + 4 WebKit scripts), but UI-008 / baseline-pinned audit / independent acceptance remain unresolved | Close remaining review and obtain explicit owner acceptance before any external exposure |
| [OEX-2026-003](experiments/opportunity-exposure/OEX-2026-003-sme-security-snapshot.md) | SME security snapshot | Initial desk scan started; several existing offers found; differentiated need not established; no sales or outreach | Compare at least five offers on scope and cost; test whether third-party/operator assurance is a distinct buyer problem |

See the [portfolio index](experiments/opportunity-exposure/README.md). The three records are independent; no aggregate exposure score is used.


The OEX-2026-003 desk scan has identified direct counter-evidence to a novel supplier-assurance proposition: ASi Imperium publicly advertises supplier-specific assessments from R6,500. See the [experiment record](experiments/opportunity-exposure/OEX-2026-003-sme-security-snapshot.md). No distinct gap or buyer demand is established.


## Portfolio technology direction — selective Rust adoption (2026-11-27)

**Classification: PROPOSED PORTFOLIO DIRECTION — NOT AN IMPLEMENTATION, VALIDATION, OR TECHNOLOGY FREEZE.**

The portfolio will not replace Python or TypeScript wholesale. Rust is a selective option for bounded systems components where memory safety, explicit types, concurrency, native portability, or measured performance justify its additional learning, integration, and maintenance costs.

| Project | Proposed Rust role | Existing baseline to preserve | Trigger and proof required | Status |
|---|---|---|---|---|
| SoulSync 3 | First candidate: isolated, read-only Rust parity experiment for the 33-coordinate projection; potentially a shared typed core later | Python reference implementation; existing domain, semantic, serialization, hashing, and authority contracts | Freeze golden fixtures; prove differential parity, typed absence, immutability, provenance preservation, and measured value. Canonical serialization/hash work is excluded until byte-level compatibility is specified. | **PROPOSED / NOT IMPLEMENTED** |
| SoulSyncMobile | Possible native Rust threat-normalization/scoring kernel behind a narrow mobile interface | Expo / React Native / TypeScript UI and orchestration; current persistence and G-BOOT evidence boundary | Demonstrate a real bottleneck or cross-platform reuse benefit; prove fixture parity, fail-closed ALLOW/WARN/DENY behavior, Android/iOS builds, and device/offline/runtime evidence. | **PROPOSED / NOT SELECTED** |
| ScoutSA | Candidate backend/service layer (Axum + SQLx are examples for comparison, not selected dependencies) | Existing domain and safeguarding design, PostgreSQL boundary, TypeScript interface; current implementation holds | Only after external validation and all relevant policy, legal, access, and implementation gates. Compare lifecycle cost, maintainer capacity, RLS/transaction behavior, security reviewability, and operational support. | **DEFERRED / GATES UNCHANGED** |
| NAVIGRE / Mall-Navigre | Optional deterministic graph/routing library if real benchmarks establish a material need | Next.js / TypeScript application, localization boundary, current graph invariants and evidence gates | Prove TypeScript/Rust behavioral parity on identical graph fixtures, preserve R1–R6 and failure semantics, and measure representative end-to-end benefit. | **CONDITIONAL / NOT IMPLEMENTED** |
| Codex-Guidas | No current Rust requirement. A small standalone Rust CLI validator is only a future option if distribution or measured scale justifies it. | Python-based documentation, ledger, evidence, and consistency automation | Identify a concrete limitation in the current tooling; compare maintenance and portability; prove output parity before adoption. | **RETAIN PYTHON** |

### Portfolio-wide adoption controls

- Rust is a candidate tool, not a measure of engineering quality and not a default for every project.
- No project is to be rewritten merely to increase Rust usage.
- Keep the existing language implementation authoritative during any initial parity experiment.
- Do not infer that Rust automatically supplies application security, privacy compliance, authorization, safeguarding, data integrity, or correct business rules.
- Require an explicit contract, threat model where relevant, representative workload, failure tests, differential tests, maintainability assessment, and exact commit-level evidence before adoption.
- Keep experiments isolated and reversible. A benchmark, successful compile, or passing unit test is not alone proof of production suitability.
- Every project retains its own gate, ratification, and release authority. This cross-project note does not transfer authority between repositories.

**Next action:** treat SoulSync-3 as the first Rust learning/parity candidate, limited to a proposal and contract preparation. No Rust implementation or project gate transition is authorized by this register entry.


## GCHQ-derived UCI evidence-pipeline concept (2026-11-27)

**Status: PROPOSED RESEARCH DIRECTION ONLY — no service or collection authorization.**

A possible refinement to UCI's existing threat-intelligence concept is a source-preserving, staged evidence workflow: intake/reference → validation and safe handling → normalization/enrichment → analyst assessment → peer review → publication/correction decision. Keep original source artefacts distinct from derivatives and analyst interpretation, record transformation/version and explicit skipped/unsupported/error states, and apply retention/minimisation controls. Read-only linked-data exploration and representative-subset analytics are optional future techniques only where a concrete use case and fidelity evidence justify them. Never use reduced samples as evidence for incident conclusions or discard rare/high-severity signals.

Next proof: assess this workflow against the already documented UCI threat-intelligence methodology, risk register and Gate 0 service/data boundaries. No infrastructure, collection, scan service, active testing, public release, or customer activity is authorized.


## ScoutSA deferred opportunity — Vision Intelligence and NVIDIA alignment (SCOUTSA-SVI-001; 2026-12-09)

**Evidence class:** Proposed.  
**Work state:** Deferred; no feasibility work started or authorized.  
**Authority state:** No authorization to alter ScoutSA, collect footage, add dependencies, create an AI pipeline, spend money, apply to a programme, or change a product gate.

### Purpose and product boundary

Consider a future, separately governed **ScoutSA Vision Intelligence (SVI)** research layer to investigate whether assistive computer vision could help grassroots coaches and organisers index football footage and review basic player/ball observations. NVIDIA technologies such as TAO Toolkit, DeepStream and TensorRT are possible candidates for later evaluation, not selected dependencies or a reason to redesign ScoutSA.

SVI is **not a current ScoutSA feature, requirement, implementation plan, funding assumption or Version 1.0 commitment**. The original ScoutSA product, its current prototype, governance decisions, implementation gates and verification work remain the priority and are outside this record's change scope.

### Activation trigger — external traction first

Do not reopen this item until all of the following are evidenced and explicitly accepted by the ScoutSA owner:

1. The current core prototype has reached its intended stabilization and verification outcome under ScoutSA's own current project records. Recheck the live repository and current gates at that time; this register is not a substitute for them.
2. ScoutSA has documented external traction from relevant target users or organisations. Stronger evidence includes target users completing meaningful tasks, repeat use, a credible pilot request or commitment, or an active organisational collaboration. General praise, social-media views, follower counts or expressions of interest alone do not establish traction.
3. Before evaluating the traction evidence, the owner defines the applicable threshold and observation period so the decision is not retrofitted to favourable signals.
4. The owner explicitly reauthorizes a bounded SVI feasibility task with scope, exclusions, data authority, acceptance criteria, stop conditions and cost ceiling.

### Proposed measurable external-traction threshold (pending explicit owner ratification)

Use the following simultaneous minimum as the default threshold for reopening this opportunity:

1. **Three independent Vaal / Sedibeng football organisations** (for example, clubs, academies or schools) have opted into a bounded ScoutSA pilot in writing, each with a named adult representative, a defined use case and an agreed pilot session or schedule. General endorsements or informal conversations do not count.
2. **At least five distinct adult coaches or organisers**, drawn from at least two of those organisations, have each completed at least one meaningful, pre-defined ScoutSA core workflow using data approved for that pilot. Attendance at a presentation or passive viewing does not count as workflow completion.
3. **At least two of the participating organisations demonstrate repeat use**, completing a meaningful workflow on a second date at least 14 days after the first use and within a 60-day observation window.

Record the organisation count, adult-user count, task definition, completion evidence, dates and repeat-use evidence with data minimisation. Do not use follower counts, page views, generic praise, unqualified expressions of interest or raw registration totals as substitutes for use.

**No player-profile or minor-onboarding quota is imposed.** Do not collect or verify player records merely to unlock SVI. Any player/profile activity remains subject to its own approved purpose, lawful basis, consent/guardian, safeguarding, access and retention controls; record it separately and only where genuinely necessary.

This is an **early traction trigger, not product-market fit, commercial validation or permission to process video**. It opens an owner review only. The owner must explicitly ratify the threshold and authorize any bounded SVI feasibility task before work begins.

### Work to consider only after activation

- **Data reality check:** assess the footage ScoutSA can lawfully and realistically obtain, including low resolution, single-camera capture, variable lighting, camera movement, crowding and occlusion. Do not assume broadcast-quality inputs.
- **Data provenance and consent:** establish a video-specific ledger recording source, controller/owner, licence or permission, purpose, lawful processing basis, consent/guardian status where applicable, access, retention, withdrawal and deletion. Obtain qualified South African privacy and child-safeguarding review before any processing involving minors. Prefer properly licensed adult-only, staged or synthetic footage for initial feasibility work; do not collect or process minor footage by default.
- **Narrow first experiment:** test only basic player and ball detection plus clip indexing/segmentation on approved footage. Treat ball detection as a difficult hypothesis, not a promised capability. Defer movement analytics, event classification and player profiling unless separate evidence justifies them.
- **Human review:** every model-generated observation remains provisional until reviewed, corrected or rejected by an authorized human under the applicable consent and access rules. AI output must never independently change a Player Passport, eligibility, visibility, contact or opportunity decision.
- **NVIDIA fit, not lock-in:** at activation, check current NVIDIA documentation, licensing, programme terms and technical fit for TAO Toolkit, DeepStream and TensorRT. Keep model/runtime choices replaceable and retain a credible CPU/non-NVIDIA path.
- **Performance evidence:** compare a serious CPU baseline with an NVIDIA GPU only on representative, approved footage and a defined workload. Record task-appropriate detection metrics, false positives/false negatives, throughput, latency, processing time and cost per video hour, hardware needs and reproducibility. Do not assume GPU is better; do not purchase hardware or commit to paid compute before a measured need and funding ceiling are approved.
- **Funding realism:** reassess NVIDIA Inception eligibility and benefits against the official rules at the time of application. Treat it as startup ecosystem and technical enablement, not a direct cash grant or guaranteed capital. Build any cash-funding plan independently.

### Non-negotiable exclusions

No facial recognition or biometric identification; no automated talent ranking, player-potential prediction, selection or rejection; no inferred eligibility; no automated contact or opportunity decisions; no processing or distribution of footage without the required authority and safeguards; no pay-to-be-seen mechanism. AI observation is not verified fact, AI recommendation is not human authorization, and visibility is not opportunity.

### Possible Version 1.0 decision

Only after a separate feasibility result, representative performance evidence, data-protection and safeguarding review, coach/user validation, operational-cost assessment and explicit owner approval may SVI be considered for the original ScoutSA product or a later Version 1.0 scope. Integration requires its own decision record and acceptance gates. A successful experiment does not guarantee inclusion; a failed or uneconomic experiment should be recorded and stopped without harming the core product.

### Hold instruction

**Until the activation trigger is met: do not start the SVI research specification, create an SVI implementation branch, collect footage, build or train models, add packages, change ScoutSA architecture, modify the prototype or its PRs, purchase hardware, incur cloud costs, or submit an NVIDIA application.** This entry is a deferred opportunity record only. ScoutSA Core work continues under its existing plan and authority.

### Parallel-chat coordination guardrail for ScoutSA prototype stabilization (2026-12-09)

Use parallel chats only for distinct work packages with explicit ownership. Before work starts, each package must name: (a) one accountable chat/agent, (b) exact allowed files, (c) source branch and full base SHA, (d) permitted actions, (e) required evidence and (f) stop conditions.

- **Browser-verification owner:** owns the relevant Playwright/browser test file and its local test-runner/evidence output only. Does not modify application HTML/CSS or workflow configuration.
- **UI/CSS owner:** owns only the specifically assigned page source file(s), and only after the browser-verification owner has reproduced and localized a real rendering defect. Does not edit tests or workflows.
- **Independent reviewer:** read-only across the relevant source, diff, run logs and acceptance ledger. Reports findings against exact SHAs; does not edit either owner's files.
- **Integration owner:** maintains the shared task board/ledger, resolves findings, reviews exact diffs and controls branch integration. No merge, cherry-pick or release without explicit owner authorization.

No two work packages may write to the same file at the same time. No direct pushes to a shared branch while another package is active. Use separate branches for write-capable tasks, identify the common base SHA, and reconcile only after both diffs and their evidence are reviewed. If a task discovers it needs a file owned by another package, stop and request reassignment rather than editing across the boundary.

For the current PR #25 investigation, the known failure is scoped: workflow run #1191 at merge commit `7b8a3741801830b8301f66a05eddc81c22655f1e` ran the 390px Tournament Manager test and reported document/body width 634px against a 390px viewport after entering the Division section. The test file is `prototype/tests/tournament-manager.browser-smoke.cjs`; the page file is `prototype/tournament-manager.html`. Keep these as separate ownership boundaries. Do not mask page overflow with a blanket `overflow-x:hidden`; identify and correct the actual overflowing element while preserving intentional table-wrapper scrolling.


#### Cross-stack file-overlap correction — read-only until integration baseline is agreed (2026-12-09)

A read-only PR comparison identified overlapping files across two independent draft stacks:

| Stack / PR | Base / dependency | Relevant changed file(s) | Consequence |
|---|---|---|---|
| UI-008 PR #15 | Based on `prototype/internal-demo` | `prototype/tournament-manager.html` | Adds guarded test-hook markers in the page source. |
| UI-008 PR #17 | Stacked on PR #15 | `prototype/tests/tournament-manager.browser-smoke.cjs` | Changes the manager browser test, including section-state assertions. |
| Prototype PR #24 | Based on `prototype/internal-demo` at `f9665deb52cfaf7a925b32164e1457e7f43eca05` | `prototype/tests/tournament-manager.browser-smoke.cjs`, `prototype/tests/workspace-data-integrity.test.js`, and the execution-control ledger | The manager test is also changed in this independent stack. |
| Prototype PR #25 | Stacked on PR #24 head `edee8961adac89219de9eecb7c7c4052f94d9578` | `prototype/tests/tournament-manager.browser-smoke.cjs` | Extends the same test file with ID-fixture corrections and stronger horizontal-scroll checks. |
| Prototype PR #23 | Independent docs-only branch from the same prototype baseline | Execution-control ledger only | Review/documentation lineage; no source overlap with the UI fixes. |

**Immediate coordination correction:** Browser-test and UI/CSS investigators may work in parallel only as read-only diagnosis until the owner selects and records a single integration baseline and order for reconciling the two PR stacks. Do not create competing code commits in the overlapping files, cherry-pick one stack over another, or assume that merging either stack preserves the other stack's changes.

The known PR #25 failure at run #1191 is an observed browser failure, not a runner outage: 129/129 headless tests passed; browser groups reported 8/8, 8/8 and 25/25; the Tournament Manager narrow-viewport test reported document/body width 634px at a 390px viewport when checking the Division section. Exact failing condition: `division section must not create page-level horizontal overflow`. Run #1191 checked merge commit `7b8a3741801830b8301f66a05eddc81c22655f1e`, containing PR #25 head `45d8e5e5d1ca8b0b3630cc21aa579b82d544e50c` and PR #24 head `edee8961adac89219de9eecb7c7c4052f94d9578`.

**Safe next sequence:** (1) finish read-only diagnosis and identify which changes in each stack are required; (2) select one owner-controlled integration branch and exact base SHA; (3) apply one file owner at a time; (4) inspect the combined diff for lost hook guards, assertions or test scope; (5) execute exact-head verification only after the owner confirms the run is available and affordable. No PR merge or production/mainline integration is authorized by this coordination note.
