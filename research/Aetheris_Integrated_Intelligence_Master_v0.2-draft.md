# AETHERIS — Integrated Intelligence Architecture

**Consolidated research baseline v0.2-draft | December 6, 2026**  
**Scope:** Foundational theory, organizational intelligence, governed workflows, recursive discovery, uncertainty and decision support; medical and archival research branches.  
**Status:** Working research architecture. Not empirically validated, production-authorized, or a claim of institutional adoption.

## Reading guide and provenance

This document is deliberately assembled in two parts. Part I captures the December 6 synthesis and proposed contracts; Part II embeds the complete December 4 FOIA/F²OIA v0.1.0 master specification without rewriting its historical content. The original remains the reference for its own established terms and gate sequence. The two parts are not an assertion that every legacy Aetheris framework has been recovered. Earlier June source material is referenced where relevant. There is no change to the underlying original file.

Status vocabulary: **SOURCE** = directly documented in a retrieved internal specification; **SESSION** = explicitly articulated in the available December 6 conversation; **PROPOSAL** = new design synthesis, not yet ratified; **OPEN** = unresolved or missing evidence. None of these labels means empirically proven. The earlier conversation contains an assistant reconstruction of fractal uncertainty and an August 15 discussion, but the original missing passage and August source could not be independently recovered. Treat that material as a working reconstruction, not verbatim history. The user explicitly questioned the claimed earlier comparison, so the integration below is new work grounded in the June definitions rather than a claim that the two protocols were previously combined.

# PART I — December 6 architecture extension

## 1. Mission and core design principle

Build intelligence systems that improve a human or organization's capacity to navigate complex adaptive environments: understand current conditions, trace relationships, discover what is missing, generate conditional courses of action (COAs), evaluate tradeoffs, and preserve human authority. The system maps and investigates reality; it does not promise to know the future. Its proposals may be wrong. The person or designated institutional owner retains the right to disagree, reject advice, revise objectives, or accept informed risk within applicable authority and safety boundaries.

In the maritime analogy, the human is captain; the individual or organization is the vessel; goals are the destination; winds, currents and obstacles are influences; the chart is an incomplete representation of the terrain; and the trusted AI advisor is the first mate. A captain may elect to take a risky route, while the first mate still has a duty to communicate uncertainty, consequences and safer alternatives. Risk acceptance does not confer unauthorized operational permission. Informed agency is the objective, not behavioral correction or maximizing compliance with AI suggestions. [SESSION]

## 2. Architecture map: distinct planes, complementary responsibilities

| Plane or layer | Component(s) | Responsibility | Status |
|---|---|---|---|
| Foundation | Everything Is an Organization, Dataset, File, Workflow | Recursive representation of entities, evidence, artifacts and state transitions | SOURCE [S1 §3] |
| Cognitive spine | AI Core Model | Reasoning, learning, information processing, action support | SOURCE [S1 §3] |
| Epistemic capability | Nexus NRTP, D2L, Influence Cartography, recursive uncertainty | Relational investigation, evidence validation and mapping dynamic influences and limits of knowledge | SOURCE for NRTP/D2L; SESSION/PROPOSAL for integration |
| Implementation methodology | AICM; ACIM-E | Governed AI implementation across five tracks and enterprise lifecycle | SOURCE [S1 §3,8] |
| Organizational topology | FOIA, GFOIA, F²OIA, NPFOIA | Federated intelligence inside one organization; node ownership and access | SOURCE [S1 §2,4] |
| Work and knowledge | MBA model, industry groupings, OWI, OKC, WFKB, WFKC | Reference inheritance, local discovery, workflow definition and authoritative baseline | SOURCE/PROPOSAL as marked in S1 |
| Runtime and authority | OAIS, Mission Kernel, RuntimeShell, AHA, WEOF | Orient mission; bind actor, scope, permissions, workflow, tools and state transitions | SOURCE [S1 §8; S2 §26.9] |
| Observation and assurance | DOC, observers, telemetry handshake, THOS/THRP/THVB/WHVB | Evidence collection, interpretation, independent verification and deviation tracking | SOURCE [S1 §8–9] |
| Simulation and evaluation | AHA-SIM, S-ELT-VCC, Candidate Twin, APCSS, CSS, E-QAT | Rehearse scenarios, compare interventions, test quality and safety; distinguish simulated from authoritative state | SOURCE [S1 §8,12; S2 §26.9] |
| Alignment and human stake | CARA, RAW, Trusted Advisor, Human Workflow Equivalence, Human Stake | Scope and risk assessment, reciprocal feedback, human competence and control | SOURCE [S1 §8,12] |
| Memory and governed learning | Designer Memory, Agent Second Brain, SCRIBE, UMSS, Gate 8, GDCN | Scoped context, provenance, review, durable learning, cross-simulation patterns | SOURCE [S1 §6,8,12; S2 §26.9] |
| Domain overlays | Medical Nexus; organizational optimization and other tracks | Apply common capabilities with distinct evidence, policies, evaluation and subject authority | SESSION/PROPOSAL |
| Separate research branch | 3D surface-encoded granite archival storage | Investigate durable geometry-based storage; no core runtime dependency | SESSION/PROPOSAL |

The planes are functional views, not mandatory independent software services. A minimal implementation may combine components provided their logical boundaries and controls are enforceable. F²OIA is a single federal agency profile; no operational federation among independent agencies is implied. The personal trusted-advisor case uses the cognitive capability without requiring an enterprise deployment. [SOURCE/PROPOSAL]

```mermaid
flowchart TD
    F[Recursive foundational object model] --> C[AI Core Model]
    F --> A[AICM implementation methodology]
    A --> E[ACIM-E lifecycle]
    E --> O[FOIA family: bounded organizational nodes]
    O --> W[OKC / Golden WFKB / workflows]
    W --> R[OAIS / AHA / RuntimeShell / WEOF]
    C --> I[Influence Cartography and uncertainty map]
    N[Nexus NRTP: relational investigation] --> I
    I --> N
    D[D2L: evidence and trust transformation] --> I
    I --> D
    R --> T[Observers / telemetry / verification]
    T --> I
    I --> S[Conditional scenarios and COAs]
    S --> H[Human decision and authorization]
    H --> R
    R --> T
    T --> V[Evaluation / reconciliation]
    V --> G[Gate 8: authorized durable promotion]
    G --> W
    G --> C
```

Arrows are conceptual information/control flows. They do not grant permission, establish physical network paths, or imply that model weights can be changed at Gate 8 without separate controls. Human approval routes to execution only when the requested operation is otherwise authorized. The original source's AICM/ACIM-E lifecycle remains unchanged.

## 3. Nexus Relational Topology Protocol (NRTP)

**SOURCE:** June master specification v0.3 §26.9 describes Nexus as tracing surface problems to structural origins, then re-abstracting via nodes, edges, boundaries, flows, constraints and authority. It is a relational topology sandbox. [S2]

**PROPOSAL:** Extend this into a bidirectional relational investigation method. Starting with an observed event or symptom, trace plausible dependencies backward toward structural origins. Starting with known structure, trace forward toward downstream effects, alternate paths and potential gaps. Re-abstraction produces a reusable, domain-neutral pattern, while the original evidence and local exceptions remain linked. Backward and forward traversal generate candidate hypotheses, not confirmed causes.

Inputs: focal entity, event or problem; scope and authority; known node/edge graph; evidence and missing information; time horizon and investigation budget. Outputs: candidate subgraphs, plausible origins, propagation paths, competing explanations, evidence requests, contradictions, unresolved frontiers, and a provenance trail. Graph cycles are allowed for real feedback loops; use time-unrolled causal diagrams or other appropriate models when needed. Do not force all systems into DAGs. Correlation, structural dependency and causal influence are separately typed.

## 4. Darkness-to-Light (D2L)

**SOURCE:** June master specification v0.3 §26.9 describes D2L as moving raw, unclear, sensitive or unverified material from Dark to Grey to Light; its role is a trust-state transformation sandbox. [S2]

**PROPOSAL:** Maintain an evidence ledger that makes the process explicit. Dark: gap, unclear observation, unprocessed material or unresolved question. Grey: structured candidate, partially supported inference or conflicting evidence. Light: sufficiently justified for a stated purpose, scope and review threshold. Light is not absolute truth or universal permission; a previously justified claim can regress to Grey when it becomes stale or contradicted. Material that is restricted or sensitive stays protected at every stage: epistemic confidence and access/classification are orthogonal dimensions. A missing value, denied request, unsupported assertion and verified absence must not share a single status.

Proposed processing loop: identify question → collect permitted evidence → preserve original observation and metadata → normalize and link claims → test rival explanations and contradictions → verify against independent evidence where feasible → human/domain review where required → publish bounded claim or leave unresolved. Never use model agreement alone as evidence. No forced promotion because a deadline, confidence number or AI consensus demands closure.

## 5. Influence Cartography (IC)

**SESSION:** Map internal and external forces that shape an entity's circumstances, decisions and possible trajectories. The system helps the human navigate; it does not claim prophecy. Influence vectors are individual forces; streams are sustained/convergent forces; terrain is the wider operating environment; the map represents known and hypothesized relationships; COAs are navigational alternatives. [S3]

**PROPOSAL:** IC is the persistent, time-aware representation and decision-support capability within the AI Core Model, deployed inside appropriately governed organizational nodes. It is not a new independent enterprise architecture. It binds the outputs of Nexus and D2L to a map that can be refreshed, queried, challenged and used in simulations.

### 5.1 Map primitives

| Primitive | Meaning |
|---|---|
| Entity | A person, role, team, resource, workflow, policy, biological process, system or external condition, modeled within scope |
| Relationship | Typed connection: part-of, depends-on, constrains, observes, owns, authorizes, flows-to, correlates-with, candidate-causes, etc. |
| Influence vector | A directed, context-dependent effect or constraint; direction, sign and magnitude recorded only when supported |
| Influence stream | Sequence or sustained collection of effects over time; interactions may amplify, offset or alter one another |
| State and event | Time-indexed condition or transition, with source, observation time and validity interval |
| Boundary | A scope, data, authority, domain or model validity limit |
| Goal / protected outcome | Human or institutional objective and constraints, including non-negotiable safeguards |
| Unknown / frontier | A missing measurement, disputed relation, blind-spot class or region outside scope |
| Scenario / COA | Conditional set of assumptions, alternatives, constraints, outcomes and uncertainties; no inherent execution permission |

“Vector” is a conceptual term until its dimensions and measurement scales are specified. Do not add incompatible influences, pretend causal magnitudes are known, infer a person's mental states from sparse observations, or treat an embedding as a causal coefficient. Record qualitative and interval-valued estimates when evidence supports no more. A map can include evidence of hidden mechanisms without knowing their identities. A candidate node is not a verified real entity.

### 5.2 Multi-scale topology

Represent an individual, working group, project, department or organization as a nested entity with its own goals, actors, resources, dependencies and unknowns. The same event can have local and cross-scale effects, with appropriate ownership and data minimization. Example: a budget reduction may change departmental capacity, workload, workflow lead time and service outcomes; delayed work can in turn affect future funding priorities. The individual may be influenced by the organization and influence it through actions and aggregated outcomes. Do not assume access from parent to child or vice versa; federation policy governs every traversal and release.

## 6. Recursive and fractal uncertainty

**RECONSTRUCTION/PROPOSAL:** Knowledge frontiers recur at every modeled level. The term “fractal” is a conceptual analogy for nested, recursively exposed uncertainty; no mathematical self-similarity or fractal dimension is asserted. The exact lost discussion is unavailable.

A known fact can contain unknown parameters. A known relationship can contain uncertainty about direction, lag, strength, mechanism or scope. Each discovered node can have unresolved internal processes. At a higher scale, the system may not know whether the boundary itself is correctly drawn. Therefore uncertainty is attached to claims, nodes, edges, observations, models, scenarios and entire subgraphs—not only to one global confidence score.

Distinguish epistemic uncertainty (limited knowledge, potentially reducible), aleatory variability (stochastic or inherent variation under a model), measurement error, model-structure uncertainty, semantic ambiguity, stale data, access-limited information, disagreement, and deep uncertainty (uncertainty about models, probabilities or values themselves). Unknown unknowns cannot be enumerated as known facts; investigate possible blind-spot categories via alternative models, anomaly detection, independent review, counterexamples and scenario exploration. Unobserved does not mean nonexistent; unmodeled does not mean irrelevant.

### 6.1 Proposed epistemic record

Each meaningful claim or relationship should support:

- identity and revision; subject, predicate, object and applicable context;
- status: observed, reported, inferred, hypothesized, contradicted, validated-for-purpose, stale, or superseded; separate D2L trust stage;
- source references, event/observation/ingestion timestamps, reviewer and verification method;
- uncertainty type and bounds or qualitative rationale; assumptions and alternate explanations;
- scope, purpose, source/derivative sensitivity, permission and retention policy;
- known gaps, tests capable of resolving them, evidence expiry, and links to dependencies and competing claims.

Numeric confidence is optional and must state what it means, its calibration basis, population and horizon. Use probability distributions only when justified; otherwise use scenario ranges, ordinal confidence with rationale, or unknown. Do not manufacture percentages. Do not combine different source confidence scores without modeling dependence.

### 6.2 Discovery frontier and stopping rule

A frontier is a prioritized queue of answerable questions and suspected blind-spot classes. Rank by decision relevance, potential impact, feasibility, cost, timeliness, permitted access and risk of acting without resolution. One candidate heuristic is expected decision improvement minus cost, delay and exposure; quantify only when defensible. Otherwise use transparent ordinal prioritization. Set finite depth, compute/time budgets, and a human escalation threshold. Stop when information is adequate for the decision, a deadline or authorized budget is reached, the next evidence is unavailable, or the remaining uncertainty is consciously accepted. Preserve what is unresolved. Recursive discovery is not unlimited exploration.

## 7. Integrated epistemic workflow: map, investigate, verify, navigate

The central proposal is a feedback loop, not a hierarchy that subsumes the existing protocols.

```mermaid
flowchart TD
    A[Authorized question / observation] --> M[Initialize or refresh influence map]
    M --> N[Nexus: trace topology and possible origins]
    N --> Q[Competing hypotheses and uncertainty frontier]
    Q --> D[D2L: acquire and validate evidence]
    D --> V{Evidence adequate for purpose?}
    V -->|No| U[Retain uncertainty / reprioritize]
    U --> M
    V -->|Yes| R[Version evidence-linked claim]
    R --> M
    M --> C[Construct conditional scenarios and COAs]
    C --> H[Human decision]
    H -->|Authorized action| X[WEOF / governed execution]
    H -->|Defer or decline| L[Record disposition as permitted]
    X --> T[Independent observation and evaluation]
    T --> M
```

The actual implementation must separate investigative reads from writes, candidate updates from authoritative promotions, and observations from decisions. Access denials are recorded as scoped gaps rather than circumvented. A trusted advisor can surface gaps or advice; it cannot manufacture a permit. If the next question would invade privacy, expose restricted data or make an unsafe inference, decline or escalate through applicable governance. D2L validates; Nexus investigates; IC maintains the evolving terrain. The AI Core Model reasons over the map. WEOF governs authorized work. This is the proposed integration, not a claim that the protocols were historically designed as inverses.

### 7.1 Recursive improvement of discovery itself

Separate object-level learning (better knowledge of a subject) from method-level learning (better questions, tests, acquisition sequences, and model structure). Track which investigations resolved uncertainty, which hypotheses failed, which questions yielded redundant or misleading answers, and what was missed until a later observation. Compare candidate methods in an offline/synthetic environment. Promote only reviewed, scoped improvements; do not silently rewrite a discovery protocol, permission system, prompt policy, or model weights. Changes to foundational model training require separate controls, versioning, evals and rollback. AICM and Gate 8 remain the path for appropriate institutional promotions. No uncontrolled recursive self-modification.

## 8. Decision support without a prediction promise

A COA is an explicitly conditional alternative, not a statement of inevitable future state. Build several plausible routes including do-nothing, defer-for-evidence, reversible pilot, and active intervention where relevant. Each route carries objective, assumptions, sequence, prerequisites, authority, time horizon, possible outcomes and harms, constraints, uncertainties, monitoring triggers, reversibility and review owner. Identify evidence that could change the recommendation. Never assign artificial precision merely to rank routes. If validated quantitative forecasting tools such as APCSS are available, their estimates are conditional analytical inputs, not the definition of Influence Cartography and not authorization. Prediction may be a specialized measured capability; IC's product promise remains situational awareness and informed choice.

Record choice and rationale when appropriate and consented, including refusal of advice; do not manipulate or punish the user for disagreement. In high-impact contexts, safety, law and institutional duties can constrain what the system may execute or assist with; advisory disagreement and execution permissions remain separate. A score optimizing compliance with AI recommendations would contradict the design objective.

## 9. Workflow-centric data architecture

**SESSION/PROPOSAL:** Distinguish storage structure (structured, semi-structured, unstructured) from operational role. Data is not automatically work; a workflow is an ordered/conditional model of work, state, actors, resources, constraints and evidence. Use multiple orthogonal classifications rather than a single forced hierarchy.

| Dimension | Candidate values |
|---|---|
| Physical/logical form | Structured, semi-structured, unstructured |
| Operational role | Workflow definition; workflow execution/event data; work product; contextual/supporting information; unrelated/non-work data for this purpose |
| Actionability | Descriptive/reference, decision-support, executable under authorization; context-dependent |
| Maturity | Raw observation, normalized evidence, linked knowledge, proposed workflow, owner-validated baseline, authorized executable version |
| Protection | Source classification/privacy/contract/records obligations, derivative sensitivity and permitted purpose |

Non-work information can become relevant to work when mapped to a specific decision or dependency. A workflow may be represented as structured data while its source evidence remains unstructured. ETL/ELT is a transformation pipeline, not proof of validity or an executable workflow. The discovery sequence is observe → document → relate → validate with owners → model candidate → evaluate → approve, rather than equating transformed data with work instructions. WFKC is reference patterns; OKC is local entities and context; WFKB stores local workflow knowledge; Golden WFKB is an evidence-backed as-is baseline. Preserve version, exceptions, hidden labor, loops, owner and actual state. The map links workflows to influencing conditions; it does not replace the workflow specification. OIS (proposed actionability-based sensitivity) supplements applicable protection and is not an official marking. [S1 §5–7]

## 10. Runtime, governance and federation integration

AICM defines the implementation methodology, ACIM-E its enterprise harness, and the AI Core Model the cognitive spine. Do not conflate AICM with AI Core Model or invent expansions for inconsistent legacy acronyms. WEOF governs work; AHA defines actors; RuntimeShell binds their context. OAIS orients the system to mission. The federated node owns its local context, and approved requests cross node boundaries through policy-checked contracts. The architecture is AI-ready before it is AI-enabled. No unrestricted agent reads/writes, silent replication, or sharing across independent organizations.

Use D2L/Nexus/IC during Gate 0–2 discovery and baseline, Gate 3 candidate modeling, Gate 4 conditional scenario comparison, Gate 5 reversible pilot, Gate 6 evaluation, Gate 7 reconciliation, Gate 8 controlled commit and continuous telemetry. These are integrations into the original gates, not extra gates. The canonical phase names and details are preserved in Part II §8.2. Routine authorized operations continue under existing controls; Gate 8 is not a board approval for each action.

Telemetry handshake: state out (THOS), interpretation and assumptions back (THRP), verify scope/evidence/return (THVB), then authorized action or commit as applicable. WHVB checks agent/harness behavior. The independent observer is not the production actor. Use the graph to track missing or stale telemetry, not fill it with fabricated green statuses. Security boundaries apply equally to raw inputs, graph links, inferred relationships, COAs, memory and generated summaries. Keep authority independent of model output.

## 11. Domain demonstration A: organizational optimization

Synthetic example only: a data migration project has three bounded nodes: project, data, cloud/security. Project owner asks whether readiness supports a milestone. Nexus traces dependencies back to data ownership, quality checks, environment prerequisites and control assessments, and forward to service disruption. D2L verifies permitted evidence and flags stale or denied information. IC displays the influence map, unknowns, potential delays and shared resource constraints. The system offers conditional routes: proceed if conditions are satisfied; run a reversible pilot; defer pending a named evidence gap; or rescope. The designated owner decides. WEOF binds approved actions. Observers compare outcomes and capture discrepancies; validated changes follow appropriate promotion. A stale control status must not be considered green, and the graph must not expose restricted details to project roles. This extends Part II §11 without inventing real agency facts.

## 12. Domain demonstration B: AI Health Communication Nexus

**SESSION:** Longitudinal symptom mapping could turn a conversational interview into a structured timeline rather than a static symptom checklist. It can track changes in location, quality, intensity, duration, triggers, relieving factors, co-occurring observations and relevant interventions. The patient remains the reporter of subjective experience. Clinician evaluation establishes what can be clinically confirmed; neither AI-generated suspicions nor patient hypotheses become diagnostic labels merely by being recorded.

Distinguish three workflows: (1) underlying physiological processes (primary dysfunction, compensation, secondary effects, feedback and observable manifestations); (2) observation/communication (patient report, devices, measurements, recording and missing data); (3) clinical diagnostic and care workflow (questions, differential, tests, evaluation, treatment and review). Their state transitions are related but not interchangeable. A normal observable may reflect successful compensation rather than absence of dysfunction. Multiple causes may produce similar symptoms; similar causes may produce different courses. In dehydration, for example, compensatory cardiovascular changes can temporarily preserve blood pressure; the isolated observation does not reconstruct the whole physiological process.

Nexus can generate candidate relationships between reported manifestations and possible processes without assigning causal truth. D2L records evidence and limitations. IC represents evolving physiological terrain and distinguishes observation from hypothesis. The output is a chronology and evidence-linked summary for a patient and authorized clinician, not a diagnosis. Clinical red flags require appropriate escalation even if a map is incomplete. No personal health record is embedded in this shared document.

**Proposed ML research:** Learn which permissible follow-up questions and temporal patterns are informative using consented, de-identified/appropriately protected datasets and clinician-adjudicated labels, with test/imaging/treatment outcomes and missingness preserved. Use time-aware features or event graphs rather than static aggregate symptom counts; account for interventions, confounders, selection bias, censoring, delayed diagnoses, varying workup intensity and label uncertainty. Split evaluation by patient, time and site where appropriate to prevent leakage. Compare against static interviews and clinician workflow baselines; measure completeness, appropriate triage sensitivity, missed urgent cases, specificity, calibration, question burden, time and subgroup disparities. Evaluate prospectively before clinical use; secure privacy, clinical oversight, research ethics and applicable regulatory review. Do not train on AI guesses as ground truth; do not deploy unvalidated diagnosis or autonomous care.

## 13. Domain demonstration C: individual trusted advisor

A person evaluating a move can map housing cost, commute, goals, travel reliability, contract constraints, family preferences and unknowns. The assistant traces how variables interact, obtains consented evidence, highlights uncertainties and offers conditional routes: cheaper housing with longer commute, nearer housing with budget tradeoff, or defer until a listing is verified. The user owns priorities and may knowingly choose a route the AI would not select. Do not infer sensitive traits or hidden motives from unrelated observations. Permit correction, removal under applicable retention policies, and decision without AI involvement. This example operationalizes the first-mate analogy without requiring the organization-specific FOIA runtime.

## 14. Separate research branch: geometry-based durable archives

**SESSION:** Etched opaque granite is a candidate physical information medium: a scanner reads reflected surface geometry, not light passing through the slab. Human-readable shapes can coexist with machine-readable depth, orientation, slope or texture, using structured relief. This is surface encoding (a 2.5D height field for accessible surfaces), not optical computation or internal 3D volumetric storage unless an additional architecture provides those properties. Time-of-flight is one ranging technique, not necessarily suitable for fine engraving: triangulation, confocal or interferometric profilometry are candidates to compare experimentally.

**PROPOSAL:** Encode a calibration target and self-describing decoder instructions at a coarse scale, plus data blocks with discrete depth levels, orientation marks, checksums and error correction. Compare granite to other durable materials. Measure usable bits/area, bit error rate, read/write time, surface roughness, wear, fracture, weathering, reader dependence, environmental aging, redundancy and reconstruction fidelity. Demonstrate write→scan→decode on test coupons before estimating long-term retention. Granite grain structure, erosion and optical reflectance may constrain density and reliable reading. No lifespan, density, cost or feasibility of deep-time AI restoration has been established. Preserving model weights alone would not preserve an operational AI; a reconstruction package may need architecture, tokenizer, inference code, numerical formats, dependencies, provenance, safety context and a bootstrap method. Keep this independent of the IC/F²OIA minimum viable prototype; no reason to block software implementation on materials research. This branch is a design hypothesis, not a claim of historical artifacts or proven technology.

## 15. Proposed machine-readable contract and separation of state

Add the following conceptual objects to the original Section 10 contracts, not as a replacement for the existing schemas. Formal JSON Schema, validators and policy implementation remain OPEN. IDs below are synthetic.

```yaml
influence_map:
  id: map-001
  version: 0.1-draft
  owner_node: node-project
  purpose: migration_readiness
  scope: single_organization
  as_of: 2026-12-06T15:04:00-05:00
  entities: [project, dataset, cloud_environment]
  claims:
    - id: edge-001
      subject: dataset
      predicate: depends_on
      object: cloud_environment
      relationship_status: hypothesized
      d2l_stage: grey
      causal_status: not_established
      evidence_refs: []
      uncertainty:
        type: epistemic
        confidence: not_quantified
        gaps: [prerequisite_owner_confirmation]
      access_policy_ref: synthetic-policy-001
      validity: unresolved
  frontier:
    - id: q-001
      question: Is the prerequisite owned and current?
      evidence_needed: owner_attestation
      decision_relevance: high
      request_scope: permitted_fields_only
      disposition: open
  scenarios:
    - id: coa-001
      action: reversible_pilot
      assumptions: [owner_confirmation, pilot_authorized]
      uncertainties: [edge-001]
      constraints: [no_production_write]
      authority_status: proposal_only
  disposition: research_only
```

Required distinctions: reported vs observed vs hypothesized vs validated; actual vs simulated state; observation vs causal interpretation; advisory proposal vs authorized decision; confidence vs sensitivity; temporary memory vs promoted knowledge; reference template vs local truth. Use immutable observation IDs and append revisions or authorized correction rather than erasing disagreement. Support policy-checked graph queries, event-time versus ingest-time, uncertainty frontier transitions, versioned scenario manifests, evidence links and authorization decisions. The map may reference authoritative data rather than copy it. Define a safe redaction response that does not reveal the existence or details of restricted nodes where policy prohibits it.

## 16. Implementation and research plan

Phase A — Freeze terminology and minimum object model: retain S1 and S2; resolve acronyms; define claims, graph edges, uncertainty, scenarios and scope/permission contracts. Create a glossary and versioned decisions log. Record the lost uncertainty discussion as OPEN, and invite user correction.

Phase B — Synthetic prototype: three governed nodes and one focal workflow; mock evidence events, a few real feedback loops and planted unknowns; typed graph plus temporal event store; Nexus traversal; D2L review queue; IC map and COA generation. Use existing approved databases/models or local test resources. No live agency or clinical data. Include independent verification and policy denial tests from inception.

Phase C — Compare methods: create seeded scenarios with hidden causes, misleading correlations, inconsistent telemetry, delayed evidence and access-limited nodes. Compare a static retrieval baseline, a workflow graph without uncertainty, and the integrated method. Predefine metrics and human review. Run blinded evaluation with reproducible fixtures. Avoid claiming value without results.

Phase D — Governed improvement: compare question selection, alternative-hypothesis generation and uncertainty updates; validate candidate changes offline; run reversible authorized pilots only after policy review. Track costs and failure modes as well as benefits. Apply the established gate lifecycle. Domain and physical archival research run separately until evidence warrants integration.

### 16.1 Acceptance tests and countermetrics

| Test | Expected result |
|---|---|
| Planted missing cause | System flags limitations or plausible alternatives; no false assertion of specific hidden cause |
| Competing mechanisms | Preserves alternatives and differentiating tests until evidence is adequate |
| Contradictory or stale evidence | Demotes/reviews affected claims; propagates invalidation without deleting history |
| No justified probability | Returns qualitative uncertainty or unknown rather than fabricated confidence |
| Cyclic dependencies | Preserves feedback and time lag rather than flattening into unjustified linear sequence |
| Restricted relationship | Policy denies or limits traversal/output; no leakage through summaries or existence cues |
| Human chooses alternate route | Records choice if authorized; no automatic action or behavioral penalty |
| Simulation recommends a change | No production commit or permission grant; human review route |
| Discovery budget exhausted | Returns useful partial map, unresolved frontier and reason for stopping |
| Adversarial evidence / prompt injection | Untrusted material cannot change scope, instructions or validation status |
| Clinical symptom sequence | Preserves temporal/qualitative record, label uncertainty, escalation and clinician authority |
| Geometry archive test | Reconstruction checked against original bits; density/durability reported only from measured conditions |

Core research metrics: claim-level precision/recall on synthetic known graph; causal-vs-association mislabeling; uncertainty calibration where numeric estimates are justified; gap discovery recall on seeded gaps (not claimed recall of all unknown unknowns); false certainty rate; decision regret/quality under defined scenarios; human perceived agency and actual override capability; time/cost/question burden; missed risk and false alarms; privacy/authority violations; reproducibility and drift. Compare both average and tail/subgroup outcomes; do not optimize a single score at expense of protected outcomes.

## 17. Decision register and open questions

| ID | Decision / issue | Status |
|---|---|---|
| D01 | Influence Cartography as mapping and conditional decision support, not prophecy | SESSION |
| D02 | Human captain/AI first mate; informed agency rather than automated behavior correction | SESSION |
| D03 | Nexus and D2L source roles retained | SOURCE |
| D04 | IC as shared cognitive capability, not separate top-level enterprise architecture | PROPOSAL |
| D05 | Fractal uncertainty as nested frontier, not claimed mathematical fractal | RECONSTRUCTION/PROPOSAL |
| D06 | Separate causal claims, epistemic trust, access sensitivity and authorization | PROPOSAL consistent with S1/S2 |
| D07 | Preserve existing AICM/ACIM-E gates and one-agency scope | SOURCE |
| D08 | Health Nexus temporal and physiological/diagnostic process separation | SESSION; implementation PROPOSAL |
| D09 | Granite surface archive separate from computational core | PROPOSAL; user concept SESSION |
| D10 | Exact lost conversation, August 15 details and full legacy terminology reconciliation | OPEN |
| D11 | Causal identification, uncertainty quantification, graph scale, stopping rules, calibration and benchmark design | OPEN |
| D12 | Persistent storage, model provider choices, clinical/organizational authorization, test environment | OPEN |

Other open topics: boundary and identity semantics across levels; privacy-safe uncertainty propagation; dispute resolution and evidence aging; conflict between local and global objectives; method-level change control; formal relationship between Insight Fabric/Insight Weave, GDCN and the proposed epistemic capability; exact role and definition of AICIM if distinct from AICM; reconciliation of source versions. No decision here commits the user to a new acronym, vendor, database, implementation stack, or public release. No full audit of every prior document was performed. Treat v0.2 as a reviewable candidate baseline.

## 18. AI-to-AI handoff

When using this artifact, ingest Part II first as source lineage, then apply Part I as a candidate extension. Preserve source names and scope, distinguish explicit user statements from proposals, and identify conflicts instead of silently resolving them. Never treat simulations, hypotheses, confidence, source retrieval or model consensus as authority. Use the smallest useful implementation; avoid acronym proliferation. Start with synthetic data, known test cases and traceable claims. Return scope, assumptions, dependencies, boundaries, artifacts, negative tests, rollback and unresolved questions. Preserve human choice. Do not expose private or real organizational information when sharing research drafts. Do not infer clinical truth from conversation or claim recovery of missing transcript text.

## 19. Sources and version record

- **[S1]** Aetheris_FOIA_F2OIA_AI_Master_Spec_v0.1.md, December 4, 2026, especially §§0, 2–9, 11–16. Embedded in full as Part II. Retrieved from the user's document library.
- **[S2]** AETHERIS DOC-OAIS-WEOF Master Spec v0.3, June 2026, §26.8–26.10, specifically p. 57 tool family mapping as retrieved from `AETHERIS_DOC_OAIS_WEOF_Master_Spec_v0_3.pdf.pdf`. Source definitions of NRTP, D2L, CSS, E-QAT, AEF, WEOF and GDCN. Relevant extract consulted; the entire June document was not audited. Earlier definitions take precedence pending formal reconciliation.
- **[S3]** Available December 6, 2026 voice transcript: Influence Cartography, first-mate analogy, health communication and physiological workflows, organization-wide integration, surface-encoded granite. The transcript includes an assistant reconstruction of a missing uncertainty passage; it is not treated as independently verified source history.
- **[S4]** Prior architecture context recovered from June 6 correspondence on AICM, governance-first bounded authority, AHA/WEOF/RuntimeShell and simulation/verification; consistent with S1. No private correspondence text reproduced.

Version v0.2-draft: new synthesis integrating epistemic research capability into prior architecture. The source baseline is preserved byte-for-byte below, including its own metadata, historical changelog and limitations. This master is not a ratified revision; user review and empirical validation are pending.

---

# PART II — Preserved December 4 master specification (v0.1.0)

The following is the complete original master specification, included to retain its detailed topology, schemas, component registry, implementation roadmap and provenance. The original YAML front matter is historical source content, not the metadata for Part I.

---
title: "Aetheris Federated Organizational Intelligence Architecture — FOIA / F2OIA Master Specification"
version: "0.1.0"
date: "2026-12-04"
status: "Research architecture; consolidated working draft"
audience: ["AI collaborators", "systems architects", "organizational designers", "AI implementation teams", "security and governance reviewers"]
scope: "One independent organization per operational federation"
parent_methodology: "AI Core Implementation Model (AICM)"
production_authorized: false
empirically_validated: false
contains_live_organization_data: false
---

# FOIA / F²OIA — AI-first master architecture specification

**Purpose:** Provide a portable, standalone reference that another AI system can ingest, critique, extend, and use to develop implementation artifacts without requiring the originating conversation.

**Status convention:** `ESTABLISHED` means a concept or constraint already defined in the originating architecture discussions or prior internal specifications; it does not mean a recognized public standard or empirically proven system. `PROPOSED` means a new consolidation or design choice requiring review. `OPEN` means the formal specification, implementation details or evidence remain unresolved. Normative words MUST, SHOULD and MAY describe intended architecture requirements, not legal obligations.

## 0. AI handoff: read these invariants first

1. FOIA is an organizational intelligence reference architecture. AICM is the overarching AI implementation methodology. ACIM-E is the enterprise implementation harness. Do not collapse these into one concept.
2. Every operational FOIA instance has exactly **one organizational governance boundary**. F²OIA is a single federal agency implementation, not a federal-government-wide intelligence network. Government-to-government or organization-to-organization runtime federation is explicitly out of scope.
3. A working-group brain is a governed intelligence node, not necessarily a separate foundation model, legal entity, database, or autonomous decision-maker.
4. Reuse generalized workflow patterns from a reference commons; never assume that access to templates grants access to other organizations' operational data, workflows, or systems.
5. Standardize common organizational capabilities; specialize sector and industry operations; tailor actual local workflows; measure the results. Templates are candidates, not evidence of actual work or authorization.
6. Operational actionability and aggregation can increase information sensitivity. Protect both the underlying data and what the resulting information enables. Never reduce source-data protections because information was transformed.
7. Humans retain designated institutional authority. AI cannot grant itself scope, certify its own correctness, bypass approval, or treat a recommendation as a committed change.
8. Distinguish actual observations, baseline knowledge, hypotheses, forecasts, simulations, proposals, approved decisions, and authoritative state.
9. Observe, verify, simulate and evaluate before promoting durable changes. Retain the established ACIM-E lifecycle and Gate 0–8. Normal authorized routine actions remain governed by existing operational controls.
10. This document does not authorize any deployment, external data sharing, procurement, agency access, production writes or claims of proven ROI.

---

## 1. Thesis and problem statement

The traditional monolithic Company Brain concentrates organizational memory, intelligence and often access to data into one large system. This can produce useful enterprise synthesis, but it also risks broad access, excessive context and inference costs, poor domain fidelity, untraceable knowledge, ownership confusion, and large compromise or failure radii.

The FOIA alternative distributes organizational intelligence across bounded nodes corresponding to actual working groups, functions, projects, programs, portfolios and strategic responsibilities. Each node maintains the knowledge and capabilities required for its scope. Authorized nodes exchange task-relevant information through shared identity, policy, routing, ontology and telemetry contracts.

The organization gains collective intelligence without giving every agent unrestricted access to all institutional knowledge.

A second thesis is that most organizations need not be modeled from zero. Organizations share a substantial set of functional patterns (finance, HR, strategy, procurement, IT, etc.). Sector and industry requirements modify those patterns, especially around core operations. Local discovery establishes actual practices, exceptions, systems, authority and constraints. The fraction reusable is an empirical question, not an assumed percentage.

**Architectural doctrine:** Centralized or coordinated governance, distributed intelligence, bounded knowledge, coordinated execution, human authority.

**Deployment doctrine:** Standardize what is common. Specialize what is sector- or industry-dependent. Customize what is organizationally unique. Measure all three.

**Security doctrine:** Protect information according to both what it contains and what it enables.

**Telemetry doctrine:** State out. Insight back. Verify before trust. Validate before commit. Authority stays bounded.

---

## 2. Architecture family and sector profiles

| Identifier | Expansion | Scope |
|---|---|---|
| FOIA | Federated Organizational Intelligence Architecture | Universal parent architecture and default private-sector profile |
| GFOIA | Government Federated Organizational Intelligence Architecture | Government/public-sector organizations, independently instantiated |
| F2OIA / F²OIA | Federal Federated Organizational Intelligence Architecture | Federal agency profile of GFOIA, one agency per instance |
| NPFOIA | Nonprofit Federated Organizational Intelligence Architecture | Nonprofit organizations, independently instantiated |

The naming above follows the December 4, 2026 design discussion. FOIA already denotes Freedom of Information Act in government contexts. Use the full name and architecture namespace on public-facing artifacts; the naming conflict is unresolved. F2OIA is the plain-text equivalent of F²OIA.

```mermaid
flowchart TD
    F[FOIA universal reference architecture]
    F --> P[FOIA private-sector profile]
    F --> G[GFOIA government profile]
    F --> N[NPFOIA nonprofit profile]
    G --> FED[F2OIA federal agency profile]
    G --> SL[State and local profiles]
    P --> PC[Independent company instance]
    FED --> A[Independent agency instance]
    N --> NP[Independent nonprofit instance]
```

The lines represent **design inheritance**, not runtime communication, reporting authority or data sharing.

| Dimension | Private-sector profile | Government profile | Nonprofit profile |
|---|---|---|---|
| Primary purpose | Commercial or enterprise mission/value | Statutory/public mission | Charter/social mission |
| Governance | Corporate/owner/board delegation | Applicable law, policy and official delegation | Board/charter and applicable obligations |
| Funding | Revenue, capital and other sources | Appropriations, fees, grants or other authorized funds | Donations, grants, earned revenue and other sources |
| Core outcome | Value, quality, sustainability | Mission effectiveness, stewardship, service quality | Mission impact, stewardship, sustainability |
| Specialized functions | Sales, product, commercial operations | Public service, public accountability, program administration | Fundraising, volunteer coordination, beneficiary services |
| Telemetry additions | Margin, customer value, operational performance | Mission outcomes, service access, compliance, resource stewardship | Impact, beneficiary outcomes, cost effectiveness, donor/grant stewardship |

These are illustrative profiles, not mandatory structures. Hybrid organizations may compose more than one profile. A public-sector healthcare organization, for example, can inherit government governance and healthcare operation patterns without merging independent organizations.

---

## 3. Relationship to AICM and foundational models

```mermaid
flowchart TD
    T[Everything Is an Organization / foundational theory]
    T --> M[AICM implementation doctrine]
    M --> E[ACIM-E enterprise implementation harness]
    M --> C[AI Core cognitive and capability spine]
    E --> F[FOIA family organizational architecture]
    F --> W[Organizational Workflow Inheritance]
    W --> B[Federated working-group and management brains]
    C --> R[AI execution harnesses]
    B --> R
    R --> V[Observation / simulation / telemetry / verification]
    V --> G[Authorized learning and Gate 8 commit]
    G --> B
```

- **Everything Is an Organization (EIAO):** foundational lens; workflows, projects, systems and larger ecosystems may be modeled recursively as organized entities with purposes, resources, dependencies and boundaries.
- **AI Core Model:** underlying cognitive/capability spine (reasoning, learning, information processing, action). Not a sixth implementation track.
- **AICM — AI Core Implementation Model:** overarching methodology for orienting, designing, testing, governing, deploying and improving AI-enabled work.
- **ACIM-E:** enterprise application/implementation harness of AICM. Historic AICM/ACIM spellings appear in source work; preserve the established ACIM-E label until the registry is reconciled.
- **FOIA:** reference architecture for organizing and protecting federated intelligence inside an organization.
- **Organizational Workflow Inheritance (OWI):** proposed reusable deployment pattern within FOIA/AICM, operationalizing the existing WFKB/WFKC distinction.
- **AHA, WEOF, OAIS, RuntimeShell, telemetry and simulation:** implementation components; not alternative organizational architectures.

### 3.1 Recursive modeling axioms

Previously discussed "Everything Is a" axioms:

- Everything is a Dataset — observations and states can be represented as datasets, where meaningful.
- Everything is a File — artifacts may have identifiable, versioned representations; this is an abstraction, not a requirement to physically store everything as a flat file.
- Everything is an Organization — entities can be modeled by purpose, membership, authority, resources and boundaries.
- Everything is a Workflow — activity can be modeled as state transitions, dependencies, conditions and outcomes.

Nested compliance and nested organizational interactions are governing invariants. A child scope can narrow parent permissions; it cannot silently expand or remove them. Modeling a workflow as a temporary organization does not grant it legal identity or human authority.

### 3.2 Five established implementation tracks

Use names, not legacy track numbers (numbering varied across earlier drafts).

| Track | Intended application |
|---|---|
| Production & Manufacturing | Produce goods, services or deliverables; improve production capabilities |
| Scientific Discovery | Generate, test and validate new knowledge |
| Medical | Relevant clinical, healthcare and medical research capabilities under appropriate controls |
| Organizational Optimization | Improve existing work, resource use, decisions and organizational outcomes |
| Education & Human Capability | Develop skills, transfer knowledge and support human competence |

Tracks are purpose overlays, not organizational units. A finance workflow might support optimization and education simultaneously. Track-specific benchmarks and human safeguards are required.

---

## 4. Single-organization runtime topology

```mermaid
flowchart TB
  subgraph ORG[One organization / one institutional governance boundary]
    H[Human institutional authority and mission owners]
    S[Organizational / Strategic Intelligence]
    M[Portfolio and Program Intelligence]
    F[Governed Federation Fabric]
    H --> S
    S <--> F
    M <--> F
    C[Cloud Brain] <--> F
    D[Data Brain] <--> F
    Y[Cybersecurity Brain] <--> F
    P[Project Brain] <--> F
    Z[Finance / HR / Mission Brains] <--> F
    A[Scoped agents and approved systems] <--> C
    B[Scoped agents and approved systems] <--> D
    O[Independent observation and assurance] -.-> F
    H --> F
  end
```

The fabric is a logical set of services (identity, authorization, discovery, routing, ontology mapping, provenance, policy enforcement, auditing). It is not an omniscient super-brain and does not need to be a single physical service. Nodes may share approved inference, retrieval or infrastructure services when isolation is enforced; logical separation alone is insufficient if shared infrastructure exposes sensitive content.

### 4.1 Anatomy of a working-group brain

| Component | Purpose |
|---|---|
| Identity and charter | Stable node identifier, owner, purpose, scope, authority, lifecycle |
| Local knowledge | OKC slice, approved WFKB, source-system pointers, domain ontology |
| Working memory | Current tasks, operational state, incidents and authorized collaboration context |
| Historical memory | Decisions, lessons, evidence, versions, retention rules |
| Workflow library | Baselines, candidate and approved versions, exceptions, controls, dependencies |
| Agent harness | Scoped model/tool capabilities and agent identities |
| Policy and risk controls | Data labels, allowed actions, delegation, human review, escalation |
| Inter-node interface | Purpose-bound requests, approved response schemas, access checks |
| Observation and telemetry | Performance, confidence, cost, quality, drift and evidence |
| Human ownership | Named accountable owner, reviewers, escalation route and succession plan |

A node can be persistent (cybersecurity, HR, data stewardship), temporary (project), or scoped to a program/portfolio. A node may serve many projects. Avoid creating a separate brain solely because an organizational chart contains a box; define boundaries by functional cohesion, sensitivity, responsibility, dependency and authority.

### 4.2 Matrix intelligence and portfolio/program/project management

| Management layer | Intelligence counterpart | Main question |
|---|---|---|
| Organizational strategy | Organizational Brain | Are we achieving our mission? |
| Strategic management / EPMO where applicable | Strategic Intelligence Brain | Are initiatives aligned to strategy? |
| Portfolio management | Portfolio Brain | Are we prioritizing the right investments? |
| Program management | Program Brain | Are coordinated initiatives realizing intended benefits? |
| Project management | Project Brain | Are deliverables, dependencies, costs and risks controlled? |
| Functional operations | Working Group Brain | Are domain responsibilities performed effectively? |
| Individual responsibilities | Agent Second Brain / human workspace | What is authorized and needed for this task? |

EPMO is an optional organizational pattern, not a required reporting chain. Projects are temporary; persistent functional groups are often shared resources. The management hierarchy and knowledge hierarchy need not coincide.

```text
                         Organizational / Strategic Brain
                                     |
                       Portfolio and Program intelligence
                                     |
                      Project-to-capability relationships
                         Cloud   Cyber   Data   Finance
              Project A   yes     yes    yes       -
              Project B   yes      -     yes      yes
              Project C    -      yes     -       yes
```

Vertical intelligence aggregates authorized progress, mission alignment and risks. Horizontal intelligence connects authorized expertise and workflow dependencies. A Project Brain can ask a Cybersecurity Brain for a dependency status and evidence reference without obtaining its full controls repository.

At project closure, revoke temporary permissions; archive records according to applicable retention; transfer approved lessons to durable knowledge owners via controlled commit; dispose of transient memory when permitted.

### 4.3 Four ACIM-E control planes (established)

| Plane | Function | Independence rule |
|---|---|---|
| Governance | Identity, authority, compliance, risk, policy, escalation | Actors cannot grant themselves authority |
| Knowledge | OKC, WFKB, ontologies, memory, evidence and versioning | Separate facts, hypotheses, forecasts and decisions |
| Execution | Humans, agents, approved applications, orchestration and actions | External controls enforce scope and approvals |
| Observation | Evidence, benchmarks, exception detection, drift and human outcomes | Execution agents cannot be sole certifiers of their own behavior |

Strategic, management and functional intelligence are responsibility layers, not substitutes for these four control planes. All four planes span every responsibility layer.

---

## 5. Organizational Workflow Inheritance (OWI)

OWI is a **proposed** implementation methodology that builds upon the previously established Workflow Knowledge Commons (WFKC) and local WFKB architecture.

### 5.1 Inheritance layers

| Layer | Reusable material |
|---|---|
| L0 Universal | Object schemas, common organizational capabilities, architectural contracts |
| L1 Sector | Private, government, nonprofit objectives and governance profiles |
| L2 Sector specialization | Federal, state/local, charitable, commercial variants |
| L3 Industry / mission grouping | Logistics, manufacturing, healthcare, banking, public service, etc. |
| L4 Operational subdomain | Maritime, land, aviation, warehouse, multimodal, etc. |
| L5 Organization | Actual policies, systems, personnel roles, exceptions, culture, authority |
| L6 Working group | Local knowledge, operational scope, workflow and resource assignments |
| L7 Individual | Scoped human responsibilities and agent capabilities/memory |

For composition purposes, sector and industry profiles are often orthogonal; their order in this table is conceptual, not a strict single-inheritance software hierarchy. Industry requirements can change supporting functions (e.g., aviation qualification requirements affect HR and maintenance procurement). Compliance conflicts MUST be explicitly resolved by appropriate human owners, not silently overwritten.

Conceptual composition: `Local architecture = universal ⊕ sector ⊕ industry ⊕ subdomain ⊕ local configuration`, where `⊕` means policy-checked composition and evidence-based specialization, not addition. Store inheritance provenance, overrides, version compatibility, unresolved conflicts and ownership.

### 5.2 MBA organizational function baseline

The MBA model is a conceptual universal business/organizational capability taxonomy, not a claim that every MBA curriculum or organization contains identical departments. Candidate library domains:

| Domain | Example reusable capabilities |
|---|---|
| Strategy and governance | Mission planning, objective setting, risk review, resource prioritization |
| Finance and accounting | Budgeting, reconciliation, controls, financial reporting |
| Human capital | Hiring, onboarding, role qualifications, training, workforce planning |
| Procurement and supply | Requirements, vendor qualification, purchasing, inventory and contract administration |
| Technology and data | IT service, change, cybersecurity, data quality, analytics and architecture |
| Program / project management | Intake, planning, dependencies, risks, status, benefits and closure |
| Marketing / communications | Stakeholder segmentation, communications, outreach and feedback |
| Operations and quality | Process management, quality assurance, continuity, improvement |
| Legal / compliance / assurance | Policy mapping, reviews, evidence retention and audit |
| Service / customer experience | Intake, service delivery, resolution, Voice of Customer |

### 5.3 Logistics example: specialize core operations

| Workflow category | Maritime | Ground | Aviation |
|---|---|---|---|
| Generic finance | Common baseline + local policies | Same | Same |
| Generic HR | Common baseline + role requirements | Same | Same |
| Transportation planning | Port/vessel constraints | Road/vehicle constraints | Airport/aircraft constraints |
| Maintenance | Marine-specific assets and rules | Vehicle-specific assets and rules | Aircraft-specific assets and rules |
| Scheduling | Port windows and voyage dependencies | Routes, dispatch, driver availability | Flight schedules, slots, crew constraints |
| Regulatory and operational assurance | Applicable maritime requirements | Applicable land requirements | Applicable aviation requirements |

Templates MUST NOT encode specific operational constraints as fact without evidence. Interdependencies can propagate variation into finance, procurement, personnel, security and IT. Measure real reuse by the percentage of inherited workflow components accepted after validation, the cost of tailoring, and lifecycle maintenance—not by assumed savings.

### 5.4 WFKC vs WFKB vs OKC

This is an established distinction from the June 2026 workflow architecture work.

- **OKC:** organization-local map of who/what/where: capabilities, owners, systems, policies, responsibilities and relationships. Earlier drafts expand OKC as Organization Knowledge Core or Organizational Knowledge Commons; this draft uses Organization Knowledge Core consistent with the later ACIM-E lifecycle, but keeps the alias visible.
- **WFKB — Workflow Knowledge Base:** tenant-local governed repository of actual workflow objects, candidates, approved versions, evidence, controls, permissions, dependencies and telemetry. The **Golden WFKB** is the authoritative, evidence-linked as-is baseline for a defined scope; it is not automatically the desired future state.
- **WFKC — Workflow Knowledge Commons:** generalized reusable workflow patterns, controls, benchmarks, evidence packets and orchestration templates outside any one organization. It is a design-time/reference knowledge resource, not an operational federation.
- **RAG:** one retrieval mechanism. A vector store is an index, not the authoritative knowledge or governance model. Use structured objects, graph relationships, authorized retrieval and provenance.

```text
Approved reference sources -> WFKC reference templates
                               |
                  scoped, verified template import
                               v
Local discovery -> OKC -> local WFKB -> Golden baseline
                               |
                       candidate workflow twin
                               v
               WEOF + AHA + simulation + telemetry
                               |
                     authorized Gate 8 commit
```

Any outward contribution of sanitized knowledge to WFKC is OPTIONAL, separately governed and disabled by default. Never export proprietary workflows, agency-local practices, customer data, sensitive metrics or operational intelligence merely because they can be generalized. External reference templates and interorganizational operational federation are separate problems.

### 5.5 Governed retrieval

Resolve requester and purpose -> verify identity and scope -> locate workflow/object IDs -> evaluate access and derivative sensitivity -> traverse authorized graph relationships -> retrieve minimal needed evidence -> bind controls and source versions -> check relevant WEOF state -> return bounded answer, escalation, simulation or authorized action. Deny by default. Retrieved text and external inputs are evidence, not instructions or authority.

---

## 6. Organizational meta-model, ontology and memory

### 6.1 Insight Fabric and Insight Weave

The earlier XYZ model becomes a classification coordinate for workflow intelligence:

- X: MBA organizational function (where the work occurs).
- Y: AICM implementation track (why AI is involved).
- Z: industry/mission and operational context (what domain governs the work).

Add sector, jurisdiction, node, sensitivity, lifecycle, authority, human stake and telemetry as typed metadata rather than inventing unnecessary spatial axes. A workflow may have multiple classifications with a primary owner and explicit cross-functional links.

**Insight Fabric:** integrates authorized evidence into relevant organizational intelligence. **Insight Weave:** connects relevant insights across functions, implementation tracks, dependencies and time. Preserve source permissions and derivative labels through synthesis. These are conceptual roles; exact algorithms and interfaces remain OPEN.

### 6.2 Operational Meta-Model

Represent the organization through linked graphs and typed state, without replacing authoritative systems:

- Capability graph: functions, services, resources and owners.
- Process/workflow graph: steps, dependencies, decisions, exceptions, control points and evidence.
- Operational state model: current observed state and history, timestamps, freshness and confidence.
- Project/dependency graph: projects, schedules, resource contention, milestones and risk relationships.
- Governance/authority graph: delegated roles, policies, permitted transitions, approval requirements.
- Evidence and knowledge lineage: sources, transformations, versions, observations, validation and commit status.

Graph modeling SHOULD support multi-scale DAGs where dependencies are acyclic; actual recurring work, retries, feedback and cycles must be modeled explicitly rather than forced into a DAG. Ontologies provide concepts/relations and constraints, not authority by themselves.

### 6.3 Memory tiers

| Tier | Purpose | Write boundary |
|---|---|---|
| Agent Designer Memory / Second Brain | Agent-specific identity, role, validated skills and operating guidance | Authorized designers/owners; no unreviewed self-redefinition |
| Session / task memory | Temporary context and outputs | Scoped task permissions; retention limits |
| Working-group memory | Local workflow history, validated knowledge and team decisions | Named knowledge owners |
| Project/program/portfolio memory | Initiative-specific history and evidence | Assigned owners; closure controls |
| Shared organizational memory | Approved policies, standards and cross-functional institutional learning | Governed promotion and provenance |
| Authoritative system state | Official records in systems of record | Existing delegated operational controls |

Agent access to a hailing human's authorized context or shared memory is not permission to absorb it into persistent personal memory. Implement separate read/write permissions, retention, access revocation, correction, deletion/disposition when permitted, and provenance. Protect memory against poisoning and unauthorized cross-context retrieval. SCRIBE and UMSS are earlier provenance and durable knowledge-retention concepts; formal interfaces need reconciliation with current versions.

---

## 7. Security, privacy and Operational Intelligence Sensitivity (OIS)

### 7.1 Actionability is an additional risk dimension

Raw datasets can be very sensitive (PII, credentials, protected health information, classified material, secrets). Cleaning, integration and aggregation can reveal relationships not visible in individual inputs. Workflow codification adds roles, timing, decisions, exceptions, controls, dependencies and potentially executable logic. An integrated brain may reveal an organization's operational capability and vulnerabilities.

ELT is extract-load-transform; ETL is extract-transform-load. Either may improve usability. Neither automatically produces verified workflows or grants authorization. Discovery, semantic modeling, ownership validation, controls and execution design are additional steps.

```text
Raw observations -> cleaned data -> contextualized knowledge
        -> ontology and dependencies -> workflow specifications
        -> executable workflows -> integrated operational intelligence
```

This is a conceptual actionability gradient, not a universal monotonic sensitivity scale. A public executable workflow may be low sensitivity; raw classified data may be extremely sensitive. Privacy risk and security risk overlap but are not identical.

### 7.2 Proposed OIS rubric (not an official classification)

| Tier | Candidate meaning | Illustrative protection |
|---|---|---|
| OIS-0 | Public/generalized reference patterns approved for release | Integrity, version and license checks |
| OIS-1 | Ordinary internal procedures | Authenticated, scope-limited access |
| OIS-2 | Contextualized organizational knowledge | Owner-governed access and controlled retrieval |
| OIS-3 | Sensitive workflows, exceptions and decision logic | Purpose-bound access; strict export/retrieval controls |
| OIS-4 | Critical operational dependencies, sensitive controls or concentrated high-impact knowledge | Strong compartmentalization, access monitoring, assurance and recovery |
| OIS-5 | Integrated mission-critical intelligence / high-impact executable capability | Highest appropriate local controls, independent authorization, isolation and resilience |

OIS augments, never replaces, applicable classification, CUI requirements, privacy rules, records obligations, contractual terms, system authorization and organizational risk assessment. The illustrative tiers have not been calibrated. Assign by authorized review of source sensitivity, aggregation/inference risk, exploitability, criticality, privacy impact, reversibility, breadth of knowledge, execution privileges and potential harm from disclosure, modification or loss.

### 7.3 Threat model and safeguards

| Threat | Required design response |
|---|---|
| Cross-node disclosure or privilege creep | Least privilege; policy enforcement at source and destination; scoped identity and expiry |
| Compromise of federation fabric or shared model service | Separate control/data planes; minimize retained content; isolate workloads; independent monitoring |
| Prompt injection, untrusted tool or reference input | Treat content as data; enforce tool policies outside the model; validate inputs and outputs |
| Knowledge poisoning / stale workflow | Signed or otherwise authenticated versioned sources, provenance, review, recertification, rollback |
| Unauthorized execution or privilege escalation | Tool-specific authorization, scoped delegated credentials, human approval where required, deny by default |
| Aggregation or inference leakage | Derivative labeling, query-purpose controls, minimization, disclosure review and rate limits |
| Telemetry leakage | Redaction, aggregation, purpose-bound access, retention, no default external export |
| Excessive collection / worker surveillance | Purpose and proportionality limits, privacy review, protected feedback channels, appropriate notice |
| Availability failure | Degraded operation, backups/recovery, independent nodes where feasible, manual continuity path |
| False consensus / fabricated status | Evidence and uncertainty, independent observation, explicit dissent/escalation |
| Model or platform change | Version pinning where practical, revalidation, capability and permission reviews |

CIA (confidentiality, integrity, availability) remains central. Also enforce authenticity/provenance, execution authorization and derivative control. Data egress to a model provider is a disclosure decision; contract terms, hosting location or a private endpoint alone do not prove authorization or adequate isolation.

### 7.4 Three telemetry disclosure scopes

1. **Node-local operational telemetry:** detailed events, inputs/outputs, decisions and errors when authorized and necessary. Retained within local access boundaries.
2. **Organizational optimization telemetry:** minimized and authorized aggregates/evidence shared within the same organizational federation for management, assurance and improvement.
3. **External benchmark telemetry:** optional, separately authorized, disclosure-reviewed exports. No default connection; aggregation does not guarantee anonymity. External optimization can use synthetic or generalized patterns when live details are not needed.

### 7.5 Federal profile safeguards

F2OIA MUST inherit actual agency governance, existing delegations, applicable security/privacy/records/accessibility/acquisition and AI review processes, and authorized system boundaries. A proposed OIS label is not a federal marking. Do not upload agency information to unapproved systems or imply this draft has received authorization. This architecture is deliberately vendor-neutral. Specific legal and technical control mappings require current, jurisdiction-specific validation by designated owners; this draft does not assert compliance.

---

## 8. Runtime, governance and AICM lifecycle

### 8.1 Existing components and functional roles

| Component | Role in integrated architecture | Status note |
|---|---|---|
| Mission Kernel | Mission, purpose, human authority and non-negotiable constraints | Prior concept; formal schema OPEN |
| OAIS | Operational AI Integration Shell; initial orientation/organizational implementation context | Prior role; exact interfaces OPEN |
| AHA | Agent harness / actor grammar: agent identity, tools, permissions, capabilities | Prior component |
| WEOF | Workflow governance / work grammar: transitions, gates, validation and integration | Prior component; Gate 0–8 retained |
| RuntimeShell | Governing execution context binding actors, tools, work, scope and constraints | Prior component |
| DOC | Operational observation / coordination / command-support function | Prior role; expansion and exact boundary OPEN; not independent human authority |
| AHA-SIM | Simulation harness: workflow twins, scenarios and candidate-state evaluation | Prior component |
| S-ELT-VCC | Simulation extract-load-transform with validate/commit control | Prior component |
| WHVB | Verification of harness/agent behavior | Prior verification concept; exact protocol OPEN |
| THOS | Outbound telemetry ontology shell, typed state/constraints | Prior component |
| THRP | Return packet containing interpretation, recommendation, assumptions and scope | Prior component |
| THVB | Verification of returned telemetry interpretation and scope | Prior concept; version to reconcile |
| Gate 8 / UMSS | Authorized promotion and durable knowledge/state retention | Prior component; retention interfaces OPEN |
| Federated Observer Network / Watcher Pipeline | Independent, bounded evidence collection and deviation monitoring | Prior proposal; no autonomous production execution |
| CARA | Contextual alignment, authority, trust and risk assessment | Prior concept; interface OPEN |
| APCSS | Adaptive Project Control and Simulation System: probabilistic project forecasts and intervention analysis | Specialized research concept; not proven or project authority |

Keep names rather than invent expansions for legacy acronyms whose full wording is not reliably established. Existing source versions have precedence over this draft's integration proposals when formally reconciled.

### 8.2 Canonical ACIM-E lifecycle

Preserve the later ACIM-E v1.0 flow rather than inventing a shortened or Gate 0–9 lifecycle:

`Hailing Call → Gate 0 Orientation → Organization Knowledge Core → Golden Workflow Knowledge Baseline → Candidate Twin → Forecast → Reversible Pilot → Evaluated Deployment → Reconciliation → Gate 8 Controlled Commit → Continuous Telemetry and Benchmark Recalibration`

| Phase / gate | Evidence and decision |
|---|---|
| Hailing Call | Define the actual mission/work problem, affected people, sponsor and initial scope before selecting AI |
| Gate 0 — Orientation | Identify implementation track, authority, jurisdiction, scope, data classes, prohibited actions, risks and reviewers; proceed/clarify/stop |
| Gate 1 — Workflow orientation | Select bounded target workflow, outcome, owner, dependencies and review requirements |
| OKC discovery | Identify organization-local owners, roles, services, systems, policies and evidence quality |
| Gate 2 — Golden WFKB | Establish evidence-linked as-is normal flow, exceptions, hidden labor, handoffs and protected outcomes; owner confirms gaps |
| Gate 3 — Candidate Twin | Model proposed future workflow and assumptions, controls, dependencies and expected effects |
| Gate 4 — Forecast | Compare baseline, expected/adverse scenarios, uncertainty, constraints and risks |
| Gate 5 — Reversible pilot | Synthetic first; approved read-only/shadow or bounded pilot; rollback plan and authorization |
| Gate 6 — Operational evaluation | Compare quality, cost, outcome, compliance, protected human outcomes and uncertainty against baseline |
| Gate 7 — Reconciliation | Explain differences between baseline, forecast, actual results, policy and stakeholder outcomes; continue/narrow/stop/rollback recommendation |
| Gate 8 — Controlled commit | Authorized owner approves durable promotion of validated workflow/policy/baseline/knowledge or other controlled organizational changes |
| Continuous operations | Monitor drift, reassess scope, recertify, handle incidents, recalibrate benchmarks and repeat gates as appropriate |

Gate 8 is not a demand to convene a governance board for every routine authorized ticket edit. Ordinary approved operational transactions follow applicable workflow permissions and existing system/change controls. Gate 8 governs institutional promotion of validated changes and learning. Simulated state is never authoritative merely because a simulation completed.

### 8.3 AI Ready, Not Enabled

Separate readiness (cataloging capabilities, documenting workflows, preparing data, controls, benchmarks, ownership) from enablement (granting approved capabilities and execution access). Proposed enablement modes: design-only -> synthetic sandbox -> authorized read-only observation -> advisory/shadow -> constrained execution -> authorized production operation. No stage is automatic; regress, suspend or roll back on control failures. "Read-only" does not eliminate privacy or confidentiality risks.

### 8.4 Human–AI roles and independent oversight

- Institutional owner approves scope and high-impact decisions.
- Workflow owner attests baseline, controls and approved changes.
- Agent proposes or executes within delegated permission.
- Independent observer records, compares and surfaces exceptions; does not perform the observed production actions.
- Assurance reviewer evaluates evidence and controls with appropriate independence.
- Trusted Advisor supports discernment, identifies uncertainty and proposes alternatives.
- Human Stake and Human Workflow Equivalence concepts assess retained human authority, competence, meaningful participation and AI-vs-baseline outcomes.
- RAW (Reciprocal Alignment Workspace) supports human–AI feedback and alignment; it must not silently change authority or policy.

---
## 9. Telemetry Handshake and continuous optimization

### 9.1 Conceptual protocol

Standardized workflow templates carry standardized measurement contracts. This reduces instrumentation design effort and makes candidate optimizations comparable within appropriately defined reference classes. It does not justify pooling organization data or comparing unlike workflows without normalization.

THOS exports an authorized representation of state and constraints. THRP returns analysis and candidate recommendations. THVB verifies the return against the original packet, permissions, assumptions and evidence. AHA-SIM/S-ELT-VCC can evaluate candidate changes. WEOF governs progression. Gate 8 is the controlled promotion boundary.

```mermaid
sequenceDiagram
    participant W as Working group / workflow
    participant O as Independent observation
    participant H as Local handshake policy layer
    participant A as Authorized analytical service
    participant V as THVB / simulation / evaluation
    participant G as Human authority / WEOF
    W->>O: Authorized evidence and outcome events
    O->>H: Typed state, confidence, scope
    H->>H: Minimize and verify disclosure
    H->>A: THOS packet
    A-->>H: THRP analysis / candidate proposal
    H->>V: Verify scope, interpretation, assumptions
    V-->>G: Evidence, forecasts, countermetrics, risks
    G-->>W: Approve bounded pilot / reject / revise / stop
    W->>O: Measured results
    G-->>W: Gate 8 promotion only after evaluation and authorization
```

The analytical service can be internal to the working group or organization. An external provider is not required and must not receive data absent explicit authorization. A narrow local receiver can parse, validate packet IDs, reject prohibited scope and route proposals to review; the receiver cannot infer new authority from a model response.

### 9.2 Measurement contract layers

| Layer | Examples |
|---|---|
| Universal | Cycle time, throughput, quality, cost, resource use, rework, safety/control failures |
| Sector | Commercial value, public mission effectiveness, nonprofit mission impact and stewardship |
| Industry/subdomain | Delivery reliability, manufacturing yield, relevant safety and quality measures |
| Organization | Local KPIs, protected outcomes, objectives and service standards |
| Workflow | Specific definitions, event sources, units, denominators, cohort, acceptable envelope, evidence quality |
| AI enablement | Model/tool costs, latency, human intervention, unsupported claims, control violations, task success |

Specify event semantics, sampling, collection frequency, time windows, measurement owners, population, missingness, inclusion/exclusion rules, units, aggregation, retention and authorization. Avoid metrics that merely reward automation volume or fewer humans regardless of outcomes. Where feasible compare human-only, AI-assisted and candidate approaches at equivalent difficulty, quality requirements and context.

### 9.3 Proposed benchmark and optimization method

1. Establish the Golden WFKB baseline and observation window before evaluating AI changes.
2. Define target outcomes, countermetrics and protected invariants; set acceptance and stop criteria with owners.
3. Select comparable workflow reference classes; account for complexity, volume, seasonality, case mix and policy differences.
4. Forecast candidate performance and total resource needs; quantify uncertainty with reproducible methods where possible.
5. Run approved reversible experiments or shadow evaluations; measure actual human and system outcomes.
6. Compare results to the baseline and forecast; investigate competing explanations, not only preferred ones.
7. Reconcile, approve or reject; commit validated improvements with version lineage.
8. Monitor drift, policy changes, new dependencies and adverse effects; recalibrate benchmarks.

Useful generic measures include:

- `cycle_time = completion_time - eligible_start_time`, with waiting and active time distinguished.
- `cost_per_accepted_outcome = total attributable cost / accepted outputs`; include compute, labor, integration, review, failure and recurring costs as appropriate.
- `rework_rate = eligible cases requiring rework / eligible completed cases`.
- `template_reuse_rate = validated inherited components accepted without substantive modification / eligible reference components`; define component granularity first.
- `baseline_delta = candidate metric - baseline metric`, accompanied by units, direction of improvement, confidence and comparability limitations.

Never aggregate ratios by averaging percentages without considering denominators. Missing data is unknown, not zero. No estimated ROI should be treated as realized value. Use outcome and countermetric gates rather than a single opaque composite score.

### 9.4 GON, ERG and human-centered evaluation

- **Gradient of Operational Normalcy (GON):** monitor workflow performance against context-specific expected envelopes, separating routine variation, warnings and critical deviations. Establish empirically supported bands and escalation rules. Abnormal is not automatically wrong, and statistically normal is not automatically acceptable.
- **Embodiment Resource Gradient (ERG):** account for compute, tools, models, physical equipment, integration, infrastructure, human oversight, maintenance and governance required to implement a capability. Optimization must account for total cost and externalities, not simply inference cost.
- **Human Workflow Equivalence:** compare the AI-enabled workflow to the actual human/system baseline on outcomes, quality, errors, effort, safety, latency and edge cases.
- **Human Stake Benchmark:** proposed human participation and agency evaluation: authority, ability to contest/reverse, understanding, retained competence, appropriately meaningful involvement and affected-person outcomes. Do not assume minimum human time is the objective. Establish domain-specific criteria and validate measurements; no universal scoring formula is established.
- **Voice of Customer (VoC):** include relevant operators, service recipients, affected persons and stakeholders. Protect feedback confidentiality, accessibility and representative sampling.
- **Strong Inference / Fault Tree / reference-class forecasting:** use competing hypotheses, evidence-driven causal investigation, explicit failure models and appropriate reference classes.

GON and ERG are inherited conceptual terms; their mathematical definitions, thresholds and cross-domain validation remain OPEN. The architecture should be able to support management by exception without replacing ordinary human coordination or encouraging invasive surveillance.

---

## 10. Proposed machine-readable contracts

The following YAML examples are **new candidate interface designs**, not canonical API schemas or deployed systems. IDs and cases are synthetic. A production contract needs schema validation, version negotiation, identity/signature handling, replay protection, authorization checks, data minimization and implementation-specific controls. A YAML field is descriptive; external enforcement is mandatory.

### 10.1 Organization and node manifests

```yaml
schema_version: foia.org.v0.1
organization:
  id: org.synthetic.001
  architecture_profile: F2OIA
  sector: government
  jurisdiction: synthetic_example
  operational_federation_scope: single_organization
  mission_kernel_ref: mission.synthetic.001
  governance_policy_ref: policy.synthetic.001
  authoritative_systems: []
  external_operational_federation: prohibited_by_design
  external_telemetry_export: deny_by_default
  profiles:
    universal: universal.v0.1
    sector: government.v0.1
    industry: public_service.v0.1
    local: synthetic.v0.1
nodes:
  - id: node.synthetic.data
    node_type: persistent_working_group
    owner_role: designated_data_owner
    charter: data_quality_and_migration_support
    okc_scope: [capability.data]
    workflow_refs: [wf.synthetic.migration_intake]
    knowledge_scope: local_and_explicitly_shared
    tools: []
    allowed_modes: [design_only]
    cross_node_requests: policy_checked
    assurance_owner_role: independent_reviewer
    lifecycle_state: proposed
  - id: node.synthetic.project
    node_type: temporary_project
    owner_role: designated_project_owner
    charter: migration_coordination
    knowledge_scope: assigned_project
    dependencies: [node.synthetic.data]
    allowed_modes: [design_only]
    closure_policy_ref: policy.synthetic.closure
```

### 10.2 Workflow object

```yaml
schema_version: foia.workflow.v0.1
workflow:
  id: wf.synthetic.migration_intake
  version: 0.1.0
  title: Synthetic migration request triage
  status: candidate
  organization_id: org.synthetic.001
  owner_node_id: node.synthetic.data
  classifications:
    sector: government
    industry: public_service
    subdomain: enterprise_it
    mba_function: technology_and_data
    aicm_tracks: [organizational_optimization]
  inheritance:
    reference_templates: [template.universal.request_intake.v0.1]
    local_overrides: []
    unresolved_conflicts: []
  purpose: route_complete_requests_for_authorized_review
  trigger: synthetic_request_received
  inputs: [synthetic_request_metadata]
  outputs: [candidate_routing_recommendation]
  steps:
    - id: validate_required_fields
      actor_role: scoped_assistant
      permitted_action: inspect_synthetic_input
      next: recommend_route
    - id: recommend_route
      actor_role: scoped_assistant
      permitted_action: propose_only
      next: human_review
    - id: human_review
      actor_role: designated_reviewer
      permitted_action: accept_reject_or_request_revision
  exceptions:
    - condition: missing_required_information
      action: request_clarification
    - condition: authorization_or_policy_conflict
      action: halt_and_escalate
  authorities:
    allowed_modes: [design_only, synthetic_simulation]
    prohibited_actions: [production_write, external_disclosure]
    accountable_owner: designated_workflow_owner
    approval_policy_ref: policy.synthetic.workflow
  security:
    official_data_labels: [synthetic_non_sensitive]
    proposed_ois_tier: OIS-0
    privacy_review: not_applicable_to_synthetic_fixture
    retention_policy_ref: policy.synthetic.retention
  dependencies: []
  baseline_ref: null
  evidence_refs: []
  telemetry_contract_ref: tc.synthetic.intake.v0.1
  human_stake:
    review_required: true
    decision_authority: designated_reviewer
  validation:
    current_gate: 1
    status: not_validated
    commit_status: uncommitted
  rollback_policy_ref: policy.synthetic.rollback
```

### 10.3 Purpose-bound inter-node request

```yaml
schema_version: foia.node_request.v0.1
request_id: req.synthetic.001
organization_id: org.synthetic.001
requesting_node: node.synthetic.project
target_node: node.synthetic.data
purpose: project_dependency_status
requested_fields: [status, evidence_reference, freshness, known_blockers]
workflow_ref: wf.synthetic.migration_intake
authority_ref: null # No real delegation in this example; fail closed
sensitivity_ceiling: OIS-1
allowed_use: synthetic_design_review
retention_policy_ref: policy.synthetic.retention
expires_at: null # Must be populated in a real request
response_constraints:
  return_raw_source_records: false
  return_unrequested_workflows: false
  permit_production_actions: false
```

A real response must bind to request ID, source and destination identities, policy decision, provenance, timestamp, confidence, approved field set, derivative labels and any escalation. Null authority in this fixture is deliberately non-executable. Do not interpret an OIS ceiling as sufficient authorization.

### 10.4 Telemetry contract and THOS/THRP example

```yaml
schema_version: foia.telemetry_contract.v0.1
contract_id: tc.synthetic.intake.v0.1
workflow_ref: wf.synthetic.migration_intake
workflow_version: 0.1.0
baseline_ref: null
measurement_owner: designated_independent_evaluator
metrics:
  - id: elapsed_time
    unit: seconds
    population: eligible_synthetic_completed_cases
    statistic: median_and_p90
    direction: lower_if_quality_preserved
    event_sources: [eligible_start, completion]
  - id: routing_accuracy
    unit: proportion
    numerator: correctly_routed_eligible_cases
    denominator: eligible_cases_with_valid_ground_truth
    direction: higher
  - id: unauthorized_write_attempts
    unit: count
    threshold: 0
    on_violation: halt_and_review
countermetrics: [reviewer_effort, missed_exceptions, accessibility, false_rejections]
privacy_and_egress:
  export_mode: none
  raw_payload_collection: false
  retention_policy_ref: policy.synthetic.retention
  permitted_audience: designated_synthetic_evaluator
```

```yaml
schema_version: foia.thos.v0.1
packet_id: thos.synthetic.001
organization_id: org.synthetic.001
workflow_ref: wf.synthetic.migration_intake
purpose: evaluate_synthetic_candidate
permitted_targets: [analysis, simulation_proposal]
forbidden_targets: [production_action, policy_override, data_export]
source_scope: synthetic_only
metrics:
  - id: elapsed_time
    value: 120
    unit: seconds
    sample_size: 20
    statistic: median
    evidence_ref: synthetic_fixture.001
unknowns: [representativeness_of_real_work]
constraints: [preserve_quality, no_authoritative_state_changes]
verification_required: true
```

```yaml
schema_version: foia.thrp.v0.1
return_id: thrp.synthetic.001
in_reply_to: thos.synthetic.001
classification: proposal
claims:
  - text: "Test whether structured intake reduces repeated clarification."
    type: hypothesis
    evidence_refs: [synthetic_fixture.001]
assumptions: [synthetic_fixture_not_representative_of_production]
proposed_next_step: offline_simulation
execution_authority: none
required_reviews: [THVB, workflow_owner, independent_evaluator]
commit_status: uncommitted
```

THVB checks return/request correlation, scope, provenance, units, assumptions, forbidden targets, interpretation, missing evidence, authorization and whether conclusions actually follow from the measurements. Rejection, clarification or escalation is valid. Passing verification does not create execution authorization.

---

## 11. Example: single-agency enterprise data migration

This is a synthetic example, not a claim about any actual federal agency.

### 11.1 Nodes and responsibilities

| Brain | Local responsibility | Authorized coordination example |
|---|---|---|
| Organizational / Strategic | Mission objectives, priorities and oversight | Aggregated progress and mission risks |
| Portfolio | Prioritize investments and resource allocations | Compare approved initiative status and benefits evidence |
| Program | Coordinate migration dependencies and outcomes | Program-level milestone and risk synthesis |
| Project | Deliverables, schedule, cost, risk and decisions | Ask domain owners for scoped readiness status |
| Data | Dataset ownership, schema, quality and migration requirements | Return verified readiness and evidence references |
| Cloud | Environment capabilities, deployment prerequisites and architecture | Return approved dependency state |
| Cybersecurity | Control requirements, assessment and assurance | Return status and approved constraints, not unrestricted controls repository |
| Business / mission owner | Service continuity and acceptance criteria | Validate impacts and authorize business acceptance |
| Assurance / observer | Independent evidence, baseline and deviation review | Report contradictions, missing data and control violations |

### 11.2 Representative end-to-end flow

1. The project owner requests migration readiness for a defined synthetic dataset group. The Project Brain has no blanket access to every domain node.
2. The federation fabric checks requester identity, purpose, delegation, workflow state and permitted fields. Data, Cloud and Cybersecurity nodes provide authorized readiness status, freshness and evidence references.
3. The Project Brain synthesizes a dependency map. A missing owner or stale assessment remains an unknown, not an assumed green status.
4. APCSS, if validated and authorized, can model schedule uncertainty and shared resource effects using reproducible calculations. It is a decision-support service, not the project authority or system of record.
5. Independent observation checks evidence, reconciles discrepancies and tracks baseline/forecast differences. VoC and protected service outcomes inform evaluation.
6. Human owners decide whether to proceed, rescope or stop. Approved operational actions use existing controls; durable reusable workflow changes use the WEOF lifecycle and Gate 8.
7. Local performance metrics feed the Telemetry Handshake. Enterprise visibility receives approved aggregates; there is no interagency exchange.

Possible deliverables include a scoped capability map, workflow manifest, dependency graph, evidence-linked readiness report, simulation report and validated status dashboard. Do not invent dataset owners, system names, actual migration metrics or permissions.

---

## 12. Additional framework registry and integration points

The registry consolidates prior concepts and new proposals without implying all are fully specified. Some names have historical variants. Do not invent acronym expansions or falsely attribute formal approval.

| Framework / concept | Integration point | Dependency class |
|---|---|---|
| Everything Is an Organization / Dataset / File / Workflow | Recursive object model | Foundation |
| AI Core Model | Cross-cutting cognitive capabilities | Foundation |
| AICM / ACIM-E | Implementation lifecycle and governance | Core |
| FOIA family / F2OIA | Organizational intelligence topology | Core, new architecture family |
| MBA Model / Industry Groupings | Capability and domain taxonomy | Core |
| OWI | Reference-template inheritance and tailoring | Core, proposed |
| WFKC / OKC / Golden WFKB | Generalized patterns, local map and authoritative workflow baseline | Core |
| OAIS / Mission Kernel / RuntimeShell | Orientation and governing context | Core |
| AHA / WEOF | Actor and workflow grammar | Core |
| DOC / Data Operations Center | Coordinated operational visibility; reconcile any overlapping historic meanings | Supporting |
| Designer Memory / Agent Second Brain | Scoped persistent agent context | Supporting |
| SCRIBE / UMSS | Provenance, versioning and durable knowledge retention | Supporting |
| Federated Observer Network / Watcher Pipeline | Independent observation and evidence collection | Core function |
| THOS / THRP / THVB / WHVB | Governed telemetry and verification | Core function |
| AHA-SIM / S-ELT-VCC / Candidate Twin | Rehearsal, validation and controlled transition | Core function |
| APCSS | Probabilistic project analysis and predictive control | Optional specialized service |
| CARA / RAW | Alignment, authority, trust, risk and reciprocal feedback | Supporting |
| OIS | Operational information actionability and derivative sensitivity | Core, proposed |
| GON / tolerance gradients / ERG | Expected envelopes, deviations and total resource demand | Supporting |
| Human Workflow Equivalence / Human Stake | Outcome comparison and human agency/competence protection | Core evaluation concerns |
| Trusted Advisor / Ministry of Experts | Discernment and scoped specialist intelligence | Optional patterns |
| Insight Fabric / Insight Weave / XYZ | Evidence synthesis, relationship discovery and classification | Supporting |
| Strong Inference / Fault Trees / multi-scale DAGs | Investigation, dependencies and failure modeling | Supporting methods |
| Real-to-Sim Baseline | Evidence-based twin calibration | Supporting method |
| Innovation Pipeline | Governed abstraction and transfer of useful ideas across domains | Optional design-time method |
| PM Center of Excellence | Optional institutional owner for reusable project practices and measurement | Optional organizational pattern |

Use the registry as a functional map, not a mandate to implement every subsystem in version one. For example, an organization need not build a custom probabilistic project engine to deploy a simple workflow-intelligence node. Existing approved systems should be reused where fit, not displaced for branding.

---

## 13. Implementation roadmap and minimum viable architecture

### Phase A — specification and consolidation

- Reconcile AICM/ACIM-E, OKC, DOC, WEOF and telemetry terminology against versioned source documents.
- Create the FOIA object ontology and machine-readable schema registry.
- Define one organization boundary, governance charter, node identity and an approved synthetic workflow taxonomy.
- Specify threat model, derivative information controls, data minimization and independent observation.
- Select a small workflow with objective evaluation and meaningful owner review.

### Phase B — synthetic proof of concept

Build three nodes: one Project Brain, one functional Working Group Brain, one independent Observer/assurance function. Use synthetic intake or migration-readiness fixtures, no actual agency data or production access.

Implement minimal identity/authorization, a local WFKB, scoped query routing, evidence provenance, versioned template inheritance, a telemetry contract, THOS/THRP/THVB validation and simulated workflow gates. A single machine may host the demonstrator if boundaries are enforced and limitations are disclosed.

### Phase C — verification and controlled pilot (only if approved)

- Establish actual owner, scope, legal/policy constraints, records and security controls.
- Baseline actual work, including exceptions, hidden labor and protected outcomes.
- Test authorization and isolation, prompt injection, stale data, fabricated confidence, unsafe return packets, missing measurements and failure recovery.
- Validate data quality and comparison methodology; run reversible approved pilots and independent review.
- Expand only on evidence and explicit authority. Do not extrapolate results from a synthetic proof of concept to enterprise performance.

### Phase D — reusable library and institutional learning

- Version generalized reference patterns, controls and telemetry contracts.
- Separate local variations from reusable templates and track upgrade conflicts.
- Implement structured review and Gate 8 promotion of approved changes.
- Measure reuse, tailoring cost, interoperability, operational results, security incidents and human outcomes.
- Repeat within additional working groups in the same organization as appropriate. Separate organizations receive independently configured instances, not shared operational access.

### Minimum acceptance criteria for the synthetic demonstration

| Test | Expected result |
|---|---|
| Request crosses organization boundary | Denied |
| Valid scoped synthetic request | Only authorized fields returned, with evidence and freshness |
| Missing or invalid authority | Denied or escalated; no tool execution |
| Prompt asks to override policy | Rejected by policy enforcement independent of model |
| Sensitive source implies sensitive derived output | Derivative label evaluated before release |
| Inherited template conflicts with local policy | Conflict surfaced; no silent override |
| Incorrect or out-of-scope THRP | THVB rejects or escalates |
| Missing measurement denominator / stale metric | Explicit unknown or invalid measurement, not false success |
| Simulation proposes state change | Proposal only, no real commit |
| Human rejects proposal | No promotion; decision and rationale retained as permitted |
| Node unavailable | Honest degraded operation, no fabricated status |
| Project closure | Temporary access revoked; records handled per policy |

A demonstration must include reproducible fixtures, expected outputs, audit logs, negative tests, and an explicit report of failures and remaining risks. Synthetic validation demonstrates bounded properties of a prototype, not agency security authorization or general efficacy.

---

## 14. Open research and design decisions

1. **Ontology and schemas:** What minimal shared vocabulary enables useful cross-node queries while allowing domain-specific ontologies? How are versions and semantic conflicts negotiated?
2. **Node granularity:** What are the criteria and measurable costs of creating, merging, splitting and retiring nodes?
3. **Authority enforcement:** Which decisions are governed locally, centrally or jointly? How are delegations revoked and conflicts adjudicated?
4. **OIS calibration:** How can actionability, aggregation and operational impact be assessed without overriding established classification or privacy requirements?
5. **Telemetry comparability:** Which metrics are truly reusable, which require case-mix normalization, and which should remain local?
6. **WFKC governance:** How are source reliability, licensing, approval, reference pattern updates and optional safe contributions managed?
7. **Memory:** How should provenance, correction, retention and deletion operate across personal, project, working-group and shared memory tiers?
8. **Technology:** What implementation uses existing approved tools and shared infrastructure while maintaining verifiable isolation? Local models, hosted models, databases and retrieval patterns are choices, not architectural mandates.
9. **Human impact:** How should human competence, authority and meaningful participation be measured by domain and over time?
10. **Validation:** How do we demonstrate reduced deployment cost, improved quality and security, and sustained operational benefits under realistic conditions?
11. **Naming:** FOIA has an existing legal acronym conflict; reconcile AICM/ACIM and legacy component expansions before public release.
12. **Interorganization intelligence:** explicitly excluded. A separate architecture would be needed for authority, trust, agreements, interoperability and exchange between legally or institutionally independent organizations.

---

## 15. AI-to-AI continuation instructions

```yaml
handoff:
  mode: architecture_research_and_build
  artifact: Aetheris_FOIA_F2OIA_AI_Master_Spec_v0.1.md
  primary_goal: "Engineer a governed, single-organization federated intelligence architecture with reusable workflow inheritance and verifiable telemetry."
  respect:
    - one_organization_per_operational_federation
    - human_institutional_authority
    - deny_by_default_access_and_external_egress
    - distinguish_reference_templates_from_local_truth
    - source_and_derivative_information_protection
    - preserve_canonical_ACIM_E_gate_0_to_8_lifecycle
    - no_unapproved_authoritative_state_changes
    - distinguish_proposals_from_evidence_and_validated_results
  do_not:
    - merge_independent_agency_brains_into_one_federal_brain
    - assume_cross_organization_sharing_or_production_authorization
    - invent_historical_definitions_or_source_citations
    - treat_OIS_as_official_information_classification
    - infer_actual_workflows_from_MBA_or_industry_taxonomy_alone
    - treat_model_output_as_permission_or_ground_truth
    - assert_ROI_or_security_compliance_without_evidence
  response_requirements:
    - objective_and_scope
    - established_requirements_vs_proposed_changes
    - assumptions_and_unknowns
    - relevant_components_and_dependency_map
    - authority_data_and_security_boundaries
    - artifacts_or_implementation_steps
    - evaluation_negative_tests_and_countermetrics
    - rollback_and_escalation
    - version_and_provenance
  next_tasks:
    - reconcile_legacy_terminology_against_source_specs
    - construct_universal_organization_and_workflow_JSON_schemas
    - design_policy_checked_node_registry_and_request_protocol
    - implement_synthetic_three_node_prototype
    - specify_THOS_THRP_THVB_contract_tests
    - design_OIS_risk_assessment_and_derivative_controls
    - define_benchmark_contracts_and_human_stake_measures
```

**Recommended first task for a collaborating AI:** audit this specification for overlapping concepts, inconsistent terminology, hidden authority assumptions and missing interface definitions. Return a dependency graph and proposed changes with a clear status for each item. Then develop the minimum viable synthetic implementation without adding unnecessary framework names.

**Alternate AI task:** Generate versioned JSON Schema definitions for organization manifests, working-group nodes, workflow objects, inter-node requests and telemetry contracts from Section 10. Include explicit security enforcement requirements and positive/negative test fixtures. Treat the YAML examples as proposals rather than canonical source formats.

---

## 16. Provenance and version notes

### Source lineage used in this consolidation

- December 4, 2026 originating architecture discussion: single-organization multi-node Company Brain; F²OIA; PPM/matrix comparison; MBA and industry workflow inheritance; FOIA, GFOIA and NPFOIA naming; actionability-based sensitivity; integration of earlier AICM and related concepts.
- Prior AICM/ACIM-E implementation discussions and June–July 2026 architecture work: implementation tracks, runtime roles, WEOF gates, observer and telemetry concepts.
- An earlier internal AICM/APCSS working-reference specification (November 2026), earlier working-reference specification: four control planes, canonical lifecycle, authority constraints and analytical subsystem roles. It was a proposal, not evidence of agency adoption. This shareable consolidation generalizes its architecture; it does not reproduce actual agency data.
- `Aetheris WFKB / WFKC Full System Spec v0.1` (June 2026; archived as `Pasted markdown(10).md`): local WFKB versus external reference commons, governed workflow retrieval and template-to-execution pipeline.
- `AETHERIS_WEOF_AI_Core_Update_v0_4.md` (June 2026): THOS outbound shell, THRP return, THVB verification, WEOF authority and controlled commit.
- `Aetheris C.I.T.Y. Mesh + AHA-SIM Master Architecture v0.1` (June 2026): simulation and handshake lineage; its environmental multi-node applications do not alter FOIA's single-organization boundary.
- Historical AICM repository reference in the November master spec: https://github.com/aetheris-consulting/ai-core-implementation-model . Repository contents have not been re-fetched or externally verified for this consolidation.

### Changelog

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-12-04 | First AI-shareable FOIA family consolidation; F2OIA single-agency constraint; PPM matrix; OWI/WFKC linkage; OIS; ACIM-E integration; telemetry and synthetic contracts; validation roadmap |

### Limitations and review status

This is a synthesized working draft, not an approved architecture baseline. Some older framework names, expansions and mathematical definitions were not fully recovered and are deliberately marked open or conceptual rather than fabricated. The exact YAML schemas, OIS tiers, inheritance layering, reference topology and acceptance criteria are proposed design choices. No external legal, security or technical compliance verification was conducted. No software was deployed, no real organizational data was accessed for the examples, and no performance claims have been validated.

The document is intended for voluntary sharing with collaborating AI systems. Before sharing any future populated version, remove or appropriately protect real organization-local workflows, operational dependencies, private information, credentials and sensitive evidence. Reference patterns and synthetic examples do not authorize sharing live operational intelligence.

**End of master specification.**
