# F²OIA — Federal agency profile

**Editorial adoption guide, December 12, 2026.** Based on the [December 4 master specification](../FOIA_F2OIA_Master_v0.1.md). This is an explanatory profile, not a new ratified standard.

## Scope and invariants

- One agency per operational federation. Inter-agency runtime federation is out of scope.
- Design inheritance from universal FOIA and GFOIA is not operational data sharing.
- Human institutional authority and official systems of record retain their responsibilities.
- Every intelligence node has a charter, accountable owner, bounded knowledge, permitted actions, evidence and escalation routes.
- Protect source information and derived actionability; OIS is a proposed supplemental risk rubric, not an official classification.
- AI-ready does not mean AI-enabled: authorization, privacy, records, security and procurement reviews are separate deployment prerequisites.

## Minimum architecture

| Capability | Responsibility |
|---|---|
| Node registry | Identity, ownership, scope, lifecycle and approved capabilities |
| Federation fabric | Purpose-bound discovery, authorization, routing, ontology mapping and evidence |
| OKC | Local organizational context, entities and relationships |
| WFKB / Golden WFKB | Local workflow knowledge / evidence-backed as-is baseline |
| WFKC | Generalized reference patterns; no automatic export or access to other organizations |
| Governance, knowledge, execution and observation planes | Enforce authority, evidence boundaries, approved actions and independent assurance |
| Telemetry handshake | THOS state out, THRP interpretation back, THVB verification, WHVB behavior verification |

Strategic, portfolio/program/project and functional nodes can overlap in a matrix. A project node receives only authorized evidence relevant to the request; it does not inherit unrestricted access to a functional node.

## Adoption path

1. Orient to mission and authority under ACIM-E Gate 0.
2. Select a synthetic workflow and define three nodes with test identities and scoped access.
3. Establish an evidence-linked baseline and candidate workflow.
4. Simulate, evaluate, reconcile, and promote only under authorized Gate 8 control.
5. Measure denial correctness, evidence quality, scope enforcement and outcomes; document failures.

The master defines the canonical lifecycle, contracts and acceptance cases. DOC, FAAH, Influence Cartography and other companion systems can support this profile, but their implementations are not mandatory by brand. Equivalent capabilities require verifiable boundaries. No actual agency data or deployment approval is implied.
