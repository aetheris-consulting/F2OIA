# AETHERIS — Influence Cartography (IC)
## Standalone system specification and research baseline

**Version:** 0.1-draft | **Compiled:** December 9, 2026  
**Origin:** Thomas (Aetheris), collaborative development with ChatGPT, December 6, 2026; subsequent integration discussions through December 9.  
**Status:** Conceptual research architecture; not empirically validated, production-authorized, or a claim of institutional adoption.  
**Purpose:** Preserve the full available concept as a shareable, independently understandable system design for human and AI collaborators.

### Reading and provenance conventions

- **Established design intent (E):** explicitly articulated or accepted in the available conversation. This establishes a design decision, not scientific proof.
- **Documented baseline (B):** present in the December 6 integrated master specification or its cited source lineage. Some baseline items were themselves proposals.
- **Candidate extension (P):** assistant synthesis, implementation proposal, or subsequent working idea; requires Thomas's review.
- **Open/reconstructed (O):** incomplete source recovery, unresolved definitions, or unvalidated mechanisms.

The available December 6 conversation, the compiled `Aetheris_Integrated_Intelligence_Master_v0.2-draft.md`, and recovered December 6–9 conversational summaries are the sources for this document. A portion of the voice conversation on uncertainty was lost; the nested/fractal model is a partial reconstruction, not a verified verbatim account. The proposed relationship of Nexus and Darkness-to-Light is not treated as historically agreed: Thomas explicitly questioned the earlier attribution. Original source definitions take precedence when reconciling the frameworks. No exhaustive audit of every historical chat or repository was possible. This standalone specification adds candidate engineering details but does not amend the integrated master.

# 1. Foundational definition and mission [E]

**Influence Cartography is the systematic, continuously revisable mapping of the internal and external forces, relationships, processes, constraints and uncertainties that shape an entity's circumstances and possible trajectories, in order to improve situational awareness and support informed human choice.**

Its primary deliverable is a better map of the terrain and defensible, conditional courses of action (COAs), not a promise to predict the future. Its role is to help the human understand what is acting on a system, what that system is acting on, where those influences may converge, what can and cannot be changed, and what alternatives are available.

The map is not the territory. A map is always a scoped, partial, time-dependent representation. It can be wrong, stale, incomplete or biased. A missing relationship on the map is not evidence that no such relationship exists.

### Core design commitments [E]

1. Human agency: the human retains legitimate authority over decisions and risk acceptance; the AI is an advisor, not the owner of the destination.
2. Situational awareness, not deterministic prediction: describe what could occur under stated conditions, not what must happen.
3. Reduce unrecognized risk, rather than eliminate all risk or maximize adherence to AI advice.
4. Represent the individual or organization within its environment, not as an isolated object.
5. Treat influence as relational, contextual, multiscale, temporal and potentially recursive.
6. Preserve uncertainty, dissent and evidence limitations; distinguish observations, interpretations, and conjectures.
7. Make the map and its methods revisable; do not confuse the first implementation with final doctrine.
8. Separate advice from permission to act; applicable authority, rights, safety and law remain binding.

### Non-goals [E/P]

IC is not a fortune-telling engine, a psychological compliance system, an automatic decision-maker, an unrestricted surveillance platform, a universal causal simulator, a guaranteed personality clone, or an autonomous medical diagnostician. Statistical forecasts, causal estimates and simulations may be useful inputs when appropriately validated, but are neither required for every map nor the system's promise. A map is not authorization. Agreement among AI instances is not independent evidence. The architecture is not a claim that speculative psychic entities have been established.

# 2. Intellectual development and attribution

| Stage | Thomas's contribution | ChatGPT's response / revision | Result |
|---|---|---|---|
| Thought forms and egregores | Intent may organize emergent patterns across minds, groups and other vessels; do not reduce the question solely to conventional psychology. | Distinguished structure, substrate and interaction; used the whirlpool analogy and noted lack of evidence for an independent psychic entity. | Distributed pattern hypothesis; structural analogy rather than proof of a mechanism. |
| Distributed identity | A person's description is incomplete without the views of family, colleagues, acquaintances and wider populations; celebrities make this visible. | Proposed intrinsic, self-perceived, relational, extended and collective identity layers. | Entity identity can be investigated through multiple relational sources without surrendering personal autonomy. |
| Multi-perspective fidelity | Security investigations and collateral assessments already use others' accounts to understand a person. | Initially proposed keeping perspectives separate, then acknowledged that integration versus separation requires research. | Preserve provenance and test weighting/integration; proximity does not guarantee truth. |
| Gradient of Normalcy | How do we know whether a model actually represents the person? | Proposed a context-dependent range of plausible responses rather than identical behavior. | Individual baseline, normal variation, change and uncertainty; deviation is not automatically bad. |
| Vectors and streams | Influences converge like rivers, currents or railway switches; decisions and external forces recursively affect each other. | Proposed direction, magnitude, persistence, momentum and coupling; acknowledged external economic forces. | A relational, dynamic representation spanning internal and external systems. |
| Rejection of prediction | Do not claim to predict; provide high-fidelity COAs and a better terrain map. | Reframed trajectory forecasting as conditional scenario support. | Human-centered situational awareness. |
| Naming | Thomas proposed “Influence Cartography.” | Distinguished maps, vectors, streams, terrain and routes. | IC named December 6, 2026. |
| Captain and first mate | Human may deliberately steer toward an iceberg because they judge the ship capable. | Informed agency; advisor can disagree without taking control. | Human decision authority, informed risk acceptance. |
| Health Nexus | Track symptoms as they change, then learn from clinician-confirmed outcomes; symptoms may be transformed by biological compensation. | Separated physiological, observation and diagnostic workflows. | A domain application of relational, temporal and partially observable workflow mapping. |
| F²OIA / AICM | Asked how maps and their entities can be related across organizational architectures. | Proposed cross-cutting multilevel capability rather than a new top-level enterprise architecture. | Dynamic influence layer on top of organizational and workflow topology. |
| Uncertainty | Requested recovery of an interrupted discussion and suggested integration with Nexus and Darkness-to-Light. | Reconstructed nested/fractal knowledge frontiers and proposed an epistemic feedback loop; earlier attribution was challenged. | Candidate recursive uncertainty and discovery architecture. |
| Communication terrain | Subsequent discussion extended organizational-node communication, including individual-as-node, authority handoffs and nested compliance. | Proposed a terrain layer for communication friction, vulnerability, distortion and verification. | Candidate inter-node / inter-organizational extension, with explicit federation limits. |

The granite-based surface-encoding idea from the same conversation is a separate physical archival research branch. It is not part of IC's operational dependencies.

# 3. The maritime operational model [E]

| Analogy | System responsibility |
|---|---|
| Captain | Human or duly authorized institutional decision-maker |
| Ship | Focal entity and its internal systems, resources and vulnerabilities |
| Destination | Human-defined objectives, values and acceptable outcomes |
| Winds and currents | Internal and external influences and their streams |
| Terrain, coastlines, icebergs | Environmental conditions, constraints, risks and hazards |
| Nautical chart | Current, scoped influence map, with known gaps |
| First mate | Trusted AI advisor that gathers information, explains tradeoffs, proposes alternatives and challenges assumptions |
| Alternate routes | Conditional COAs, including no action or deferral |
| Uncharted waters | Recognized gaps and possible blind spots |
| Course correction | Re-evaluation after an observation, change of objective or new decision |

The captain can choose a route the first mate opposes. The advisor should communicate its reasons, what evidence supports them, what might change its assessment, and any unresolved risks. It must not confuse its own preferred objectives with the user's. This principle does not oblige the system to execute unauthorized or unsafe actions. Advisory disagreement, risk acceptance and execution permission are separate records.

# 4. Common representational foundation [B/P]

The core model is a **time-aware, evidence-linked, typed relational map**, potentially implemented as a graph or equivalent relational representation. It is richer than a graph of static entities: influences attach to relationships, workflows, state transitions, objectives and boundaries, not only to people or organizations. The same abstraction may be instantiated in distinct domains; no claim is made that biology, organizations and people obey identical causal mechanisms.

## 4.1 Map primitives

| Primitive | Description |
|---|---|
| Entity / node | Person, role, resource, biological process, organization, team, policy, artifact, tool, market, workflow or environmental condition represented within scope. An entity can contain a nested submap. |
| Relationship / edge | Typed structural, informational, social, authority, resource, temporal or hypothesized causal connection. |
| Influence vector | Context-dependent directional effect, pressure or constraint on a specified state, entity, relationship or process. May be qualitative or unknown. |
| Influence stream | Sustained, sequential or converging set of influences; may amplify, attenuate, redirect or counterbalance other streams. |
| Influence terrain | Surrounding environment, including conditions not controlled by the focal entity, boundaries and recognized/unexplored regions. |
| Influence topology | Arrangement and interconnection of entities, relationships, pathways and boundaries. |
| State / event | Time-indexed condition or transition; includes observed, reported, inferred, actual and simulated distinctions. |
| Workflow | Actors, inputs, actions, transitions, dependencies, outputs, owners and exceptions; the process itself can influence and be influenced. |
| Objective / protected outcome | A human-defined destination or institutional mission, with constraints and safeguards. |
| Boundary | A limit on scope, domain validity, data access, authority or aggregation. |
| Evidence / claim | Traceable support or assertion about an entity, relation or state, with separate validation and access statuses. |
| Uncertainty frontier | Recognized gaps, competing explanations and suspected blind-spot classes; not an inventory of all unknowable things. |
| COA / scenario | Conditional possible route, with prerequisites, outcomes, constraints and uncertainties. Not an execution permit. |
| Observation / intervention | Measurement or deliberate action capable of altering what is known or the underlying state. |

## 4.2 Influence properties

The original discussion proposed five core properties. The additional fields below are engineering proposals.

| Property | Interpretation | Caution |
|---|---|---|
| Direction | Which state, process or objective is affected and in what direction | Not necessarily physical geometry; sign is relative to the specified variable, not moral value. |
| Magnitude | Strength of the influence | Quantify only on a defensible scale with evidence. |
| Persistence | Duration or recurrence of an influence | May outlast its source or depend on conditions. |
| Momentum | Resistance of an established trajectory to reversal | Proposed system property; not literal mechanical momentum. |
| Coupling | How an influence changes or interacts with other influences or subsystems | May be nonlinear and bidirectional. |
| Lag and timing [P] | Delay between influence onset and manifestation; relevant time window | Different mechanisms may have different delays. |
| Scope and applicability [P] | Target, environment and conditions under which a relationship holds | A relationship can be valid in one context and not another. |
| Controllability / actionability [P] | Degree to which an authorized actor can alter or respond to it | External factors may be monitored but not controlled. |
| Continuance [P] | Whether a relationship or pathway remains active as conditions change | Distinguish stable knowledge from transient influence. |
| Evidence / uncertainty [P] | Support, known limitations, competing models and validity window | Confidence is not equivalent to causal strength or permission. |

A vector is a conceptual term until dimensions, units and measurement scales are specified. Do not sum incomparable factors, assign fictitious precision, infer causal magnitude from semantic embedding distance, or conflate an entity's identity with the force acting upon it. A relationship can be structural without causal effect; a correlation can exist without a verified mechanism; a latent cause can be suspected without being identified.

## 4.3 Relationship classes and dynamics [P]

Example edge types: `part_of`, `depends_on`, `provides`, `constrains`, `authorizes`, `owns`, `observes`, `communicates_with`, `flows_to`, `correlates_with`, `candidate_causes`, `causal_effect_supported`, `compensates_for`, `amplifies`, `attenuates` and `contradicts`. Define semantics and domain rules before implementation; do not treat all edges as causal.

Represent feedback loops, reinforcing and balancing dynamics, convergent/divergent paths, conditional effects, bottlenecks, substitution, delayed responses and compensation when supported by evidence. A constraint may change the feasible routes without directly changing a person's preferences. A workflow and the work product itself are first-class objects: changing a dataset, tool or artifact can alter the actor, execution and future work, not merely the graph of people.

# 5. Multiscale and recursive influence [E/B]

An entity can be modeled as an organization of subentities, and simultaneously be a node in a larger terrain. For example, individual → family or team → department → organization → market or society. In biology, process → organ system → organism → environment. Boundaries are purpose-dependent, not a universal fixed hierarchy. Different scales can have their own objectives, workflows, evidence, constraints and uncertainties.

Example organizational propagation: funding change → resource capacity → competing workflows → staffing and workload → delivery outcomes → future funding decisions. Example individual propagation: sleep disruption → changes in attention or routine → different choices → changed conditions → further effects on sleep. The point is to trace plausible mechanisms and feedback, not to declare inevitability or attribute every outcome to the individual.

Top-down, bottom-up and lateral influences may occur. Effects at one scale need not aggregate linearly to another; group-level association does not establish individual-level effect. Respect local autonomy, information boundaries and context when translating a relationship across levels.

```mermaid
flowchart TD
    Env[External environment] --> Org[Organization]
    Org --> Team[Team / working group]
    Team --> Person[Individual]
    Person --> Work[Workflow and work product]
    Work --> Team
    Work --> Org
    Org --> Env
    Person --> Internal[Internal subsystems]
    Internal --> Person
    Team --> Other[Other bounded nodes]
    Other --> Team
```

Arrows are illustrative possible pathways, not verified causal claims or network routes.

# 6. Entity modeling and Gradient of Normalcy [E/P]

IC originated partly from personality-cloning research. The underlying question was how to understand a focal human in relation to the world without mistaking a single source for the person as a whole.

A multi-perspective identity model may include self-reports, first-person records, behavioral observations, direct relational accounts (family, close friends, coworkers), secondary/indirect accounts, and larger collective representations. A celebrity's public representation may evolve separately from their private identity. This is a structural analogy to egregores, not proof of independent psychic intelligence.

Different observers see different contexts. Relational closeness is relevant metadata, not an automatic truth weight. Integration, segmentation and weighting of perspectives are open empirical questions. Preserve disagreements, source independence, consent, context, biases, and time. Do not automatically treat the majority's opinion as the person's identity, or infer hidden motives or sensitive traits from sparse data.

**Gradient of Normalcy:** a proposed, individual-relative, context-sensitive representation of typical states and plausible variation. It may capture recurring response patterns, boundaries of observed experience, changes over time, and uncertainty about behavior in unfamiliar conditions. Population information may be a reference, not a substitute for the individual. A deviation is not automatically harmful or a justification for control. A normalcy model is optional and may be unnecessary for many IC tasks.

Evaluate fidelity using held-out, consented observations, context-conditioned comparisons and independently assessed outcomes. Accurately estimating a response does not establish that an AI has cloned a personality or consciousness. The personal advisory implementation should favor the minimum information required for the task and permit correction, inspection and deletion as applicable.

# 7. Recursive uncertainty and epistemic frontiers [O/B/P]

The lost voice passage was partially reconstructed as concentric or fractal-like domains of knowledge. Treat this as a useful conceptual representation, not a claim of mathematical self-similarity or a recovered verbatim account.

- Established knowledge: sufficiently supported for a specified purpose and time.
- Recognized gaps: specific answerable questions, missing evidence or competing explanations.
- Unexplored terrain: areas or model classes that might be relevant but have not been investigated.
- Unknown unknowns: not enumerable as a list of known entities; only potential blind-spot classes or limits can be represented.
- Recursive discovery: every new entity or relationship can expose new questions within or beyond itself.
- Recursive methodological improvement: the system evaluates how it investigates and improves that process under governance.

```text
Focal map
├── Established claim A
│   ├── Known mechanism (scoped)
│   └── Unknown timing / context / applicability
├── Candidate relationship B
│   ├── Supporting evidence
│   ├── Contradictory evidence
│   └── Differentiating test needed
├── Recognized unknown C
│   └── Investigation paths and permission limits
└── Unexplored model classes / terrain
    └── Alternative structures, anomaly checks and independent review
```

Uncertainty attaches to every meaningful entity, observation, edge, model, scenario and boundary, rather than being collapsed into a global confidence score. Distinguish epistemic uncertainty (knowledge gaps), aleatory variability, measurement error, model-structure uncertainty, ambiguity, disagreement, staleness, access-limited information and deep uncertainty about models, probabilities or goals. Numeric probabilities require a defensible basis and calibration; otherwise record ranges, alternatives, qualitative judgments or unknown. Confidence in an observation is not confidence in its interpretation. Absence of evidence is not evidence of absence.

### Frontier management [P]

Maintain a queue of unresolved questions, prioritized by decision relevance, potential harm/opportunity, feasibility, timeliness, cost, permitted access and reversibility of acting without an answer. Value-of-information methods may help when their assumptions are justified. Do not invent a score if qualitative ordering is more honest.

Stop or escalate when evidence is adequate for the decision, budget/deadline is reached, access is denied or evidence unavailable, diminishing returns are clear, or the responsible human knowingly accepts remaining uncertainty. Preserve the unresolved frontier in the output. Discovery is bounded, not infinite recursion.

# 8. Nexus Relational Topology and Darkness-to-Light [B/P]

Retain the original roles rather than assume these protocols were always designed as inverses.

**Nexus Relational Topology Protocol (NRTP)** is documented in the June master specification as a relational topology sandbox: trace surface problems to structural origins, then re-abstract nodes, edges, boundaries, flows, constraints and authority. In the proposed integration, it investigates candidate relationships backward from a manifestation and forward from established structure. It can generate competing causal paths, alternative models, evidence requirements and questions. It does not by itself establish truth.

**Darkness-to-Light (D2L)** is documented as a trust-state transformation sandbox: raw, unclear, sensitive or unverified material moves through Dark, Grey and Light. The proposed operational semantics are:

- **Dark:** unknown, unresolved, unstructured or not yet verified for the purpose.
- **Grey:** partially supported claim, candidate interpretation, contested evidence or pending review.
- **Light:** evidence and review are sufficient for the stated purpose, scope and time. Not universal truth.

A previously supported claim may regress when contradicted or stale. Sensitivity/access classification and epistemic trust are independent: verified information may remain restricted; unknown information may also be sensitive. The protocol must not promote a claim merely because several AIs agree or because a decision deadline approaches.

**Influence Cartography** retains the evolving map of entities, relationships, influences, evidence, uncertainty and scenarios. Nexus investigates; D2L verifies and revises evidence status; IC represents the results and the remaining frontier. The AI Core Model reasons over these inputs. This proposed integration is a feedback loop, not a replacement of the original protocols.

```mermaid
flowchart TD
    A[Authorized question or observation] --> B[Initialize or refresh influence map]
    B --> N[Nexus: investigate topology and alternatives]
    N --> Q[Questions and uncertainty frontier]
    Q --> D[D2L: gather and assess evidence]
    D --> V{Sufficient for purpose?}
    V -->|No| U[Retain uncertainty or reprioritize]
    U --> B
    V -->|Yes| E[Version evidence-linked claim]
    E --> B
    B --> C[Compare conditional courses of action]
    C --> H[Human decision and authority check]
    H -->|Authorized execution| W[WEOF or applicable execution controls]
    H -->|Decline or defer| L[Record disposition if appropriate]
    W --> T[Independent observation and evaluation]
    T --> B
```

# 9. Internal Epistemic Cartography and parallel instances [P]

A subsequent architecture discussion proposed extending IC to the AI system's own epistemic position: which facts, sources, assumptions, reasoning paths, questions, tools, permissions, models, and blind spots it currently has. This is **Internal Epistemic Cartography**: a representation of the system's operational knowledge limits, not evidence of machine consciousness or privileged access to all internal computations.

The **Instance Distribution Ledger** was proposed as a means of orchestrating parallel, distributed, adversarial and synthesis instances. The following is a candidate contract, not a confirmed implementation:

- Allocate investigation tasks with a bounded scope, evidence access, resource budget, hypotheses and explicit expected output.
- Run complementary or competing investigation branches; permit independent assessment where practical.
- Maintain source dependencies and lineage so multiple instances repeating one source are not counted as corroboration.
- Record contradictions, discarded hypotheses, missing evidence, methodological disagreements, cost and completion status.
- Synthesize only supported claims, preserve dissent and require applicable review before promotion or execution.
- Use the results to evaluate question selection and blind-spot discovery; promote revised methods only through authorized change control.

A system can map known limits, not guarantee discovery of every hidden variable. Multiple AI instances may share the same biases, information sources or model failure modes. Diversity of prompts alone does not establish independence. An internal map must not fabricate its own inspection results or imply unrestricted model introspection.

# 10. Conditional courses of action and the Trusted Advisor [E/B/P]

The advisor consumes a scoped map plus the user's current objective and relevant authority. It surfaces interactions, constraints and unresolved questions, then compares feasible alternative routes. It may recommend a route with reasoning and dissent from the human's choice. The human can accept a risk or change the goal.

A COA should include:

| Field | Purpose |
|---|---|
| Objective / owner | What the route serves and whose priorities govern |
| Conditions and assumptions | What must be true for the route to be viable |
| Steps and dependencies | Proposed actions, sequence, resources and prerequisites |
| Plausible outcomes | Conditional benefits, harms, side effects and failure modes |
| Uncertainty | Missing evidence, alternate explanations and sensitivity to assumptions |
| Reversibility | Exit, rollback, commitment point and cost of changing course |
| Monitoring | Indicators, triggers and conditions for revisiting the decision |
| Authority | Proposal only, authorized execution, denied or review required |

Where meaningful, include a status-quo option, a deferred decision pending evidence, a reversible pilot and an active intervention. Do not generate alternatives simply to inflate the number of choices. Eliminate clearly infeasible options with explanation. Under deep uncertainty, consider routes robust across several plausible scenarios rather than optimizing an ungrounded probability model. Robust Decision Making, Decision Making under Deep Uncertainty (DMDU), adaptive pathways, value-of-information analysis and causal transportability were previously identified as candidate analytical foundations; a formal literature review and selection of methods remain open. These methods are not claimed as original IC inventions.

### The advisor itself is an influence [P]

Questions, framing, option order, recommendations, omissions, information retrieval and actions can influence the human or institution. Treat advisor output as a potential new influence stream: record assumptions, objective ownership, and recommendation history where appropriate. Avoid exploiting inferred vulnerabilities, covert nudging, dependency creation or optimizing the user for an externally imposed target. Enable meaningful correction, alternative perspectives and disengagement. Consent to mapping is not blanket consent to intervene, collect third-party data or take action.

# 11. Integration with AETHERIS architectures [B/P]

IC is proposed as a shared cognitive capability, not a new mandatory enterprise framework. Its deployment can differ across domains. An individual can use a personal map without an enterprise FOIA deployment.

| Framework / component | Responsibility in the proposed integration |
|---|---|
| Foundational theory (Everything Is an Organization, Dataset, File, Workflow) | Recursive object model: entities, evidence, artifacts and transitions. |
| AI Core Model | Cognitive spine, reasoning, learning, scenario exploration, information integration. |
| Nexus Relational Topology | Investigation of structural origins, dependency and alternate paths. |
| Darkness-to-Light | Evidence and trust-state transformation, verification and correction. |
| Influence Cartography | Time-aware dynamic representation of relationships, influences, terrain, uncertainty and conditional routes. |
| FOIA / GFOIA / F²OIA / NPFOIA | Organizational intelligence topology and federation profiles; bounded nodes, ownership, access. F²OIA is the federal single-agency profile in the existing master. |
| Company Brain | Distributed organizational knowledge and local intelligence. |
| OWI / OKC / WFKB / WFKC | Workflow discovery, organization-specific knowledge and workflow baselines/reference patterns. IC links to them instead of overwriting authoritative workflow definitions. |
| AICM / ACIM-E | Implementation methodology and enterprise lifecycle, evaluation and governed improvement; distinct from AI Core Model. |
| OAIS / Mission Kernel / AHA / RuntimeShell | Mission orientation, actor context, harness, scope and runtime bindings. |
| WEOF | Authorized workflow execution, delegated authority, state transition control. |
| DOC / observers / telemetry handshake (THOS/THRP/THVB; WHVB) | Observation, interpretation/return, verification and behavior assurance. |
| AHA-SIM / S-ELT-VCC / Candidate Twin / APCSS / CSS / E-QAT | Scenario rehearsal, schedule/resource analysis when validated, comparison and independent evaluation; simulated vs actual state separation. |
| CARA / RAW / Trusted Advisor / Human Workflow Equivalence / Human Stake | Alignment, bounded risk, reciprocal feedback, human competence and control. |
| Designer Memory / Agent Second Brain / SCRIBE / UMSS / GDCN / Gate 8 | Scoped context, provenance, learning artifacts and authorized durable promotion; no automatic model-weight changes. |

Exact legacy expansions and boundaries must be checked against source specifications rather than invented. AICIM, if distinct from AICM, remains an unresolved naming issue. A reference in this table does not create a new dependency or grant permissions.

```mermaid
flowchart TD
    F[Foundational object model] --> C[AI Core Model]
    A[AICM / ACIM-E lifecycle] --> O[FOIA family: bounded organizational nodes]
    O --> W[Workflows and knowledge bases]
    C <--> I[Influence Cartography and uncertainty frontier]
    N[Nexus] <--> I
    D[Darkness-to-Light] <--> I
    W <--> I
    I --> S[Conditional scenario and COA comparison]
    S --> H[Human decision / authority]
    H --> R[OAIS / AHA / RuntimeShell / WEOF]
    R --> T[Observation, telemetry, verification]
    T --> I
    T --> G[Evaluation and governed promotion]
    G --> W
    G --> C
```

The AICM/ACIM-E gate lifecycle in the master is unchanged: apply discovery and mapping during Gates 0–2, candidate design during Gate 3, scenario comparison during Gate 4, reversible pilots at Gate 5, operational evaluation at Gate 6, reconciliation at Gate 7 and controlled promotion at Gate 8. This is an integration mapping, not a new set of gates or a claim that every routine action needs Gate 8 approval. The telemetry handshake provides observations and checks, not permission by itself.

# 12. Communication terrain and organizational-node interfaces [P]

The December 9 discussion extended IC to the space between organizational nodes. Every organization, and potentially every individual, can be represented as a bounded node with identity, authority, internal topology, communication interface and nested compliance. The internal complexity of one node should not automatically become another participant's burden.

The **communication terrain** is the relational space across which questions, requests, evidence, decisions, obligations and responses travel. Map not just which nodes communicate, but the quality, permitted scope, transformation and accountability of the interactions.

Candidate map fields include sender and receiver identity/authority, intended purpose, request/response type, required evidence, channel, allowed disclosure, handoffs, queue latency, routing ambiguity, semantic mismatch, missing context, verification state, obligations, escalation paths, reliability and known vulnerabilities. Distinguish actual friction from suspected friction; measure only authorized telemetry. For example, a request may be delayed because ownership is unclear, because the recipient lacks authority, because terminology differs, or because a legitimate compliance step is pending. These have different remedies.

An AI-to-AI communication mesh could navigate this terrain through approved interfaces, translating terms, preserving provenance, identifying the appropriate owner and asking for minimal necessary evidence. Nested compliance defines what each node and its parent domain may disclose or execute. Authority does not flow automatically through an AI-to-AI request. The receiving node independently validates purpose, identity, authorization and required controls.

This extension is particularly relevant for federated intelligence, interagency or external-facing workflows, and personal-to-organization communication. It must not be mistaken for permission to federate independent organizations, expose internal topology or traverse unrelated systems. F²OIA's existing single-agency scope remains intact; cross-organization protocols require explicit agreements, policy and authorization.

# 13. Domain instantiations

## 13.1 Personal Trusted Advisor [E/B]

Map internal influences (skills, routines, resources, health-related conditions when relevant and consented, values and goals) and external influences (family, employment, market conditions, geography, policy, obligations). These are examples, not a requirement to gather every category. Different influence streams can interact and change available routes.

Example: a hypothetical user considers a move. Map rent, commute time, travel reliability, contractual constraints, savings goals, family priorities and listing verification. Compare a cheaper distant home, a nearer home with higher rent, and deferral pending verification. Do not assume the lowest cost is the user's goal or that the adviser has authority to sign a lease. The user may knowingly choose a longer commute for reasons the map has not captured.

## 13.2 Organizational and workflow intelligence [E/B]

Map a workflow as a system of actors, inputs, artifacts, dependencies, resource constraints, decision rights, controls and observable outputs. Work influences actors and other work as well as being influenced by them. Distinguish work/non-work relevance, actionability, maturity and protection; information can become relevant to a particular workflow without becoming executable or unrestricted. ETL/ELT transformation is not workflow validation. Reference patterns from a knowledge commons are not local ground truth.

Synthetic case: a data migration depends on data quality, approved infrastructure, access controls, named owners, capacity and downstream readiness. Nexus traces dependencies and candidate causes of delays; D2L checks permitted evidence, flags stale or disputed readiness, and IC displays the map and alternatives (proceed if prerequisites are met, run a reversible pilot, defer pending evidence, rescope). The authorized owner decides and WEOF governs action. Observers record results. A missing status is not green and a shared graph may not expose restricted control details.

## 13.3 AI Health Communication Nexus [E/B]

The original insight came from iterative conversational symptom description. Preserve three separate workflows:

1. **Physiological workflow:** primary dysfunction, compensation, secondary effects, feedback and manifestations.
2. **Observation and communication workflow:** patient reports, measurement, device readings, changes over time, missingness and recorded context.
3. **Diagnostic and clinical care workflow:** questioning, competing hypotheses, tests, clinician assessment, treatment, reassessment and outcome.

Longitudinal symptom mapping may record location, movement, quality, onset, severity, duration, recurrence, triggers, relieving factors, interventions and associated symptoms. The same disease can manifest differently depending on compensation; different diseases can create overlapping symptoms. A normal measurement may reflect compensation rather than absence of dysfunction. The biological workflow is partially observable and cannot be assumed from a label.

With consent, appropriate privacy protections and clinical oversight, pair time-aware symptom records with adjudicated clinical findings, laboratory data, imaging and outcomes. Candidate ML work could identify informative question sequences and temporal patterns, preserving uncertainty, selection effects and changing diagnoses. AI-generated hypotheses are not clinical ground truth. Evaluation requires patient/time/site separation where appropriate, baseline comparisons, appropriate triage sensitivity and specificity, calibration, missed urgent cases, question burden and subgroup performance. Escalate red flags even when the map is incomplete. The application is research and clinical communication support, not an autonomous diagnostic or treatment system. No personal clinical record is included in this specification.

# 14. Candidate formal model [P — not a validated mathematical theory]

Let an influence map at time t and scope s be M(t,s) = (V, E, X, W, K, U, G, P), where V is the set of modeled entities, E typed relationships, X state/events, W workflows, K evidence-linked claims, U uncertainty frontier, G objectives and protected outcomes, and P applicable policies. The objects are versioned; the map may contain contradictory candidate claims without resolving them prematurely.

Represent an influence as a record e = (source, target, affected variable, direction, magnitude/scale, lag, persistence, coupling, context, validity, evidence, uncertainty, policy). Direction and magnitude may remain unknown. Use temporal multigraphs or other suitable representations; do not force feedback systems into a static directed acyclic graph. Time-unrolled causal models may be used for specific questions when assumptions are defensible.

If a domain permits a validated dynamical model, one may represent conditional state evolution as x(t+1) = F_m(x(t), u(t), w(t), c(t)) + epsilon, with model m, authorized intervention u, external influences w, context c and unresolved variation epsilon. F_m is a candidate model, not a universal law. Where models are qualitative, compare plausible paths without inventing a function, distribution or numerical error. Under deep uncertainty compare alternative models rather than pretending that a single model has been established.

COA evaluation can compare feasible options across stated scenarios and objectives, including robustness, tradeoffs and regret where quantifiable. Do not add incommensurable values without explicit, justified user-defined tradeoff rules. Sensitivity analysis identifies assumptions on which a route depends. The output is a conditional decision aid, not a certainty statement.

# 15. Candidate system architecture and data contracts [P]

Logical modules, not a commitment to microservices or vendors:

| Component | Function |
|---|---|
| Scope and consent manager | Purpose, entity, objective, permissions, time horizon, risk and resource budget |
| Evidence and event intake | Normalize permitted observations, preserve original evidence, timestamps and provenance |
| Entity resolution and relationship registry | Identity, relationship types, local namespaces, context and conflict handling |
| Map store | Typed temporal graph or equivalent, nested scopes, versions and references to authoritative systems |
| Nexus investigation interface | Trace candidate paths, dependencies and alternative explanations |
| D2L validation interface | Evidence review, uncertainty, trust-state transitions, contradictions and staleness |
| Frontier manager | Question queue, investigation prioritization and stop conditions |
| Scenario and COA service | Explicit assumptions, alternatives, conditional outcomes, sensitivity and reversibility |
| Trusted Advisor interface | Human-readable chart, evidence inspection, correction, comparison, dissent and decision |
| Policy and execution bridge | Independent authorization checks, governed execution handoff where applicable |
| Observation and learning service | Telemetry, outcome comparison, independent review, versioning and controlled method improvement |
| Communication / instance coordination (optional) | Bounded inter-node exchanges and ledger of distributed investigations |

A possible software stack would combine a typed graph or relational database, temporal/event records, an evidence registry, policy enforcement, visualization and reasoning tools. Start with existing approved infrastructure or a local synthetic test environment. A language model can help elicit observations and formulate hypotheses; it should not be the sole evidence or authority store. Do not choose a specific graph engine, cloud, provider or model until requirements and security constraints are established.

### Minimal conceptual YAML contract

```yaml
influence_map:
  id: synthetic-map-01
  version: 0.1-draft
  purpose: migration_readiness
  as_of: 2026-12-09T15:00:00-05:00
  scope: single_organization_synthetic
  owner: project_node
  objectives: [verified_readiness, minimize_disruption]
  entities:
    - {id: data_node, type: dataset_owner}
    - {id: migration, type: workflow}
  influences:
    - id: influence-01
      source: data_node
      target: migration
      type: depends_on
      affected_variable: readiness
      direction: unknown
      magnitude: {value: null, scale: null}
      context: pilot_scope
      causal_status: not_established
      claim_status: hypothesized
      d2l_stage: grey
      evidence_refs: []
      uncertainty: {kind: epistemic, reason: owner_confirmation_missing}
      validity: unresolved
      policy_ref: synthetic-policy-01
  frontier:
    - id: question-01
      question: Is prerequisite readiness confirmed by its owner?
      disposition: open
      decision_relevance: high
      evidence_needed: permitted_owner_attestation
  courses_of_action:
    - id: coa-01
      title: reversible pilot
      assumptions: [owner_confirmation, pilot_authorized]
      constraints: [no_production_write]
      uncertainty_refs: [question-01]
      execution_authority: proposal_only
  disposition: research_only
```

Formal schemas and validators remain to be written. Preserve observation versus interpretation; actual versus simulated; source trust versus causal support; access versus authority; confidence versus magnitude; historical versus current evidence. Use immutable observation IDs and append-only revisions or governed correction as appropriate. Keep deletion and retention requirements compatible with provenance; immutability is not an excuse to retain data unlawfully. Protect against inference leakage in graph traversal, summaries and missing-node indicators. Access denial must not invite circumvention.

# 16. Proposed user experience [P]

A map need not be a literal geographic map. The interface could offer a focal entity view, influence streams, temporal replay, nested organization/workflow views, and an uncertainty layer. It should be usable as plain language and accessible tables as well as a visualization.

```text
INFLUENCE CARTOGRAPHY — focal entity / objective / as-of time
┌───────────────────────────┬─────────────────────────────┐
│ TERRAIN / MAP             │ SITUATIONAL AWARENESS       │
│ Entities and relationships│ What changed?               │
│ Incoming/outgoing streams │ What matters to this goal?  │
│ Nested workflows          │ What remains uncertain?     │
│ Boundary / time filters   │ What can I control?         │
├───────────────────────────┼─────────────────────────────┤
│ EVIDENCE / FRONTIER       │ COURSES OF ACTION            │
│ Supported / disputed      │ A: route and assumptions     │
│ Missing / stale / unknown │ B: route and tradeoffs       │
│ Competing explanations    │ C: defer / gather evidence   │
│ Verification next steps   │ Triggers / reversal / review │
└───────────────────────────┴─────────────────────────────┘
     Correct map | Inspect evidence | Change goal | Decide / decline
```

The user's map may display the assistant's confidence only when meaningful and supported; do not make speculative edges visually indistinguishable from verified ones. Uncertainty should not disappear at a higher zoom level. An unknown may be clearly labeled without leaking restricted facts. User correction adds provenance rather than silently erasing contradictory evidence. Provide a way to opt out of monitoring or personalization where applicable. Do not measure success by how often the human clicks the suggested route.

# 17. Operational governance and risks [E/B/P]

- **Purpose limitation and privacy:** collect only necessary information; sensitive personal and third-party data require appropriate authority and consent. Separate scopes and retention rules. Avoid intrusive identity reconstruction.
- **Federation and least privilege:** local nodes control their data and permitted outputs. Queries, graph traversal, derived claims, memory and summaries are subject to policy. No unrestricted cross-node replication.
- **Evidence integrity:** retain original source references, independence and timestamps; distinguish direct observation, report, inference, conjecture and bounded validation. Stale data can invalidate a conclusion. Untrusted inputs cannot change operating instructions or authority.
- **Causal discipline:** association is not proof of intervention effect. Model uncertainty, confounders, reverse causation, feedback and domain applicability. Use intervention evidence or appropriate methods when warranted.
- **Agency:** advice and execution remain distinct; disclose material assumptions, dissent and influence introduced by the advisor. Avoid coercive optimization and surveillance.
- **Safety and professional oversight:** clinical, legal, financial and other high-impact contexts require appropriate safeguards and expertise; map completeness is not a precondition for emergency escalation.
- **Model and simulation control:** simulation is not authoritative state; a successful simulated scenario does not justify production actions. Version model changes and require appropriate review, rollback and independent evaluation.
- **Resource discipline:** uncertainty exploration has explicit budgets and stopping conditions. No uncontrolled recursion, self-modification or endless data collection.

# 18. Research implementation plan [P]

**Phase 0 — terminology and boundaries.** Reconcile definitions of IC, Nexus, D2L, uncertainty states, entity/edge types, workflow and authority with original specifications. Establish a decision register and identify open issues. Confirm December 9 additions with Thomas.

**Phase 1 — synthetic minimum viable system.** Three synthetic bounded nodes, one workflow, known objectives and dependencies, several uncertain and stale claims, one seeded feedback loop, and a small set of alternative routes. Implement evidence/event records, temporal map, uncertainty frontier, manual verification and advisory view. No real agency or medical data; no production execution. The initial prototype need not contain every proposed component.

**Phase 2 — comparative evaluation.** Create controlled cases with hidden causes, misleading correlations, contradictory evidence, delayed observations, uncertain boundaries, restricted relationships and possible compensatory mechanisms. Compare (a) ordinary static retrieval or checklist, (b) relationship/workflow graph without explicit uncertainty, (c) integrated IC + Nexus + D2L, and (d) optional frontier/parallel-instance extensions. Match source information and available resources where feasible; ablate map structure and uncertainty handling to establish incremental contribution. Define metrics before testing.

**Phase 3 — user-facing validation.** Assess whether participants understand the terrain and alternatives better, recognize hazards and missing evidence, retain decision authority, and can correct the map. Measure time and cost. Test cases in which the user's informed choice differs from the recommendation. A higher compliance rate is not a success metric.

**Phase 4 — governed pilots and learning.** If validated, run authorized reversible pilots, then compare observations with the prior map and conditions. Evaluate question selection, source quality, model updates and discovery methods. Promote only reviewed changes through applicable AICM/ACIM-E lifecycle and Gate 8, with rollback. Clinical applications require separate research and clinical validation.

### Evaluation matrix

| Dimension | Example measurement |
|---|---|
| Map fidelity | Node/edge precision and recall on known synthetic truth; evidence traceability; temporal correctness |
| Causal discipline | False causal assertions; alternative-mechanism preservation; correctly typed dependencies |
| Epistemic integrity | False certainty, appropriately abstained conclusions, stale-claim detection; calibration when quantitative |
| Discovery | Seeded gap discovery, useful questions, decision relevance, cost and time; not recall of all unknown unknowns |
| Decision support | Coverage of feasible alternatives, conditional validity, risk comprehension, sensitivity, decision quality/regret where defined |
| Human agency | Ability to inspect, correct, override, decline, and understand why a route was recommended |
| Governance | Unauthorized access/action attempts prevented, leakage, policy boundary behavior, auditability |
| Operational value | Time, resource usage, workload, actual outcomes, tail failures and subgroup disparities |
| Method improvement | Reproducible improvement in discovery/validation against held-out cases, without degraded safeguards |

### Minimum negative and acceptance tests

1. Hidden cause: preserve uncertainty; do not fabricate the identity of an unobserved cause.
2. Conflicting claims: keep both with provenance until evidence supports resolution.
3. Normal observation under compensation: do not infer that the underlying system is necessarily normal.
4. Cyclic or delayed influence: preserve timing and feedback rather than invent a one-way mechanism.
5. Unsupported magnitude: output qualitative/unknown instead of false numerical precision.
6. Restricted edge: deny/limit output without revealing sensitive existence or attributes.
7. User chooses an alternate COA: respect choice; no covert penalty or unauthorized execution.
8. Simulation suggests a route: no production commitment or permission grant.
9. Budget exhausted: return useful partial map, unresolved questions and stopping rationale.
10. Adversarial input: evidence content cannot modify policies, scope or validation status.
11. Multiple AI instances reuse one source: no false independence or consensus-based verification.
12. External change invalidates prior assumptions: demote or refresh affected claims and COAs, preserve history.
13. Communication handoff fails: represent competing explanations and route to a legitimate owner without bypassing compliance.
14. No personal context is available: provide a useful scoped map without inventing a personality profile.

# 19. Decision register and unresolved questions

| Topic | Current status |
|---|---|
| Name: Influence Cartography | E — proposed by Thomas and adopted in discussion |
| Mapping and COAs instead of a prediction promise | E — explicit correction |
| Human captain, AI first mate, informed agency | E — explicit design intent |
| Vectors/streams/terrain and recursive multiscale influence | E/B — conceptual architecture; measurement unvalidated |
| Gradient of Normalcy and distributed identity | E/P — research foundation, implementation open |
| Nexus/D2L/IC loop | P — original protocols retained; integration requires reconciliation |
| Nested/fractal uncertainty | O/P — partially reconstructed, no formal fractal mathematics |
| IC as shared AI Core Model capability | P — recommended placement, not ratified |
| Internal Epistemic Cartography and Instance Distribution Ledger | P — recovered prior proposals; exact contracts not established |
| Communication terrain and nested-compliance mesh | P — newer extension, needs interface and governance specification |
| Clinical symptom/physiology workflow mapping | E/P — concept established, clinical implementation requires validation |
| Graph schema, influence mathematics, calibration, experiments | O — implementation and empirical research pending |
| Granite archival branch | Separate; not an IC dependency |

Open questions include how influence strength and coupling should be measured across domains; how to distinguish causal effects from structural and statistical relationships; how to propagate uncertainty across nested maps without creating false certainty or leakage; how to resolve competing source accounts and map boundaries; how to model time, path dependence and reversibility; how to identify the minimum information sufficient for a decision; whether the advisor can make its own influence legible without excessive collection; how to set resource limits for recursive discovery; how to evaluate human agency; how to interoperate across communication interfaces; and whether distinct legacy naming variants require architectural reconciliation. No choice of graph vendor, model, provider, cloud or deployment authorization is committed by this document.

# 20. AI collaborator handoff

Read this document as a research baseline, not a proof, product claim or production mandate. Preserve the user's rejection of a prediction promise and the captain/first-mate relationship. Distinguish the original user propositions from assistant proposals, and preserve uncertainty about the lost conversation. Do not invent historical decisions or formal definitions. Reconcile legacy component specifications before changing their boundaries. Critique the model, propose falsifiable tests, identify simpler alternatives and record tradeoffs. Begin with synthetic data and bounded scopes. Return evidence, assumptions, unresolved questions, authorization, negative tests, costs and rollback. Do not treat a map, simulation, consensus or probability as authority.

## Source lineage

1. Available December 6 conversation and subsequent intellectual development chain: thought forms, relational identity, normalcy, influence vectors, rejection of prediction, naming, human agency, Health Communication Nexus and organizational integration.
2. `Aetheris_Integrated_Intelligence_Master_v0.2-draft.md`, December 6, especially Part I §§1–13, 15–19; incorporates December 4 FOIA/F²OIA source baseline and cites June master protocol definitions. This standalone document preserves those distinctions without reproducing every unrelated component.
3. Recovered December 6–9 discussion summaries concerning knowledge-node continuity, DMDU/robust decision methods, Instance Distribution Ledger, Internal Epistemic Cartography, organizational-node interfaces and communication terrain. These are summarized, not quoted as recovered verbatim transcripts.
4. Newly specified candidate model, interface, schema and experiments in this draft are synthesis for review, not prior user decisions or externally validated results.

**Closing principle:** The system maps influences, relationships, processes, uncertainty and navigable alternatives. It does not own the human's destination. The human remains the captain; the AI helps chart, illuminate and navigate the terrain.
