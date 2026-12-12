# F²OIA — Federal Federated Organizational Intelligence Architecture

**Aetheris Consulting | Research baseline v0.1.0 (December 4, 2026) | Repository publication: December 12, 2026**

F²OIA is the federal-agency profile of the Federated Organizational Intelligence Architecture (FOIA): a reference architecture for distributed intelligence inside **one organizational governance boundary**. It replaces the assumption of an unrestricted monolithic Company Brain with bounded, accountable intelligence nodes, governed knowledge exchange and human-directed execution.

> Coordinated governance. Distributed intelligence. Bounded knowledge. Coordinated execution. Human authority.

This is independent research, not an official federal architecture, agency implementation, authorization, security certification, or validated performance claim. FOIA here refers to an architecture, not the Freedom of Information Act.

## Start here

| Document | Purpose |
|---|---|
| [FOIA / F²OIA master specification v0.1.0](FOIA_F2OIA_Master_v0.1.md) | Original December 4 architecture: topology, inheritance, knowledge, security, telemetry, contracts, synthetic validation |
| [Federal agency profile](profiles/F2OIA.md) | Standalone adoption guide and boundaries |
| [Architecture family](profiles/SECTOR_PROFILES.md) | Universal, private-sector, government, federal, nonprofit inheritance |
| [Architecture diagram](diagrams/agency-hive.md) | Text-renderable reconstruction of the agency hive |
| [Research and companion specifications](research/) | December 6–9 candidate extensions |
| [Precursors](precursors/) | June workflow knowledge, WEOF and simulation lineage |
| [Publication notes and provenance](HISTORY.md) | Status, limitations and changes |

## Architecture at a glance

```mermaid
flowchart TB
 subgraph ORG["Single agency / institutional governance boundary"]
 H["Human institutional authority"] --> S["Agency strategic intelligence"]
 H --> F["Governed federation fabric"]
 S <--> F
 M["Portfolio / program / project intelligence"] <--> F
 F <--> D["Data brain"]
 F <--> C["Cloud brain"]
 F <--> Y["Cybersecurity brain"]
 F <--> B["Finance / HR / mission brains"]
 D --> A["Scoped actors and authorized systems"]
 C --> E["Scoped actors and authorized systems"]
 O["Independent observation and assurance"] -.-> F
 end
```

Working-group brains are governed intelligence nodes, not necessarily separate models, databases or autonomous decision-makers. Design inheritance does not imply operational federation between independent agencies. Templates from a reference commons are candidates, not authority or proof of actual local workflows.

## Independently adoptable companion architectures

- [Data Operations Center (DOC)](https://github.com/aetheris-consulting/Data-Operations-Center-) — operational visibility and control, not the organizational intelligence architecture itself.
- [AI Core Implementation Model / ACIM-E](https://github.com/aetheris-consulting/ai-core-implementation-model) — implementation methodology and lifecycle.
- [Aetheris Work Control Plane](https://github.com/aetheris-consulting/aetheris-work-control-plane) — workflow execution and verification implementation.
- [ECAS-AITX](https://github.com/aetheris-consulting/ECAS-AITX-Governance-Protocol) — explicit contextual authority and governance.
- [Nexus Relational Topology](https://github.com/aetheris-consulting/Nexus-Relational--Topology) and [Darkness-to-Light](https://github.com/aetheris-consulting/Darkness-2-Light) — related research; proposed integration, not validated dependencies.
- [Federated Adaptive Alignment Harness](research/federated_adaptive_alignment_harness.md) and [Influence Cartography](research/AETHERIS_Influence_Cartography_System_v0.1-draft.md) — independently versioned working drafts.

Build independently. Adopt selectively. Integrate progressively.

## Validation status

Start with synthetic data and three bounded nodes. Demonstrate deny-by-default access, purpose-bound retrieval, provenance, derivative sensitivity, independent verification, human authority, and controlled promotion. The [master specification](FOIA_F2OIA_Master_v0.1.md) defines acceptance cases and open research questions. No production testing or agency authorization is claimed. No license is newly selected by this publication.
