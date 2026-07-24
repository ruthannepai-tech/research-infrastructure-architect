---
name: natural-history-study-designer
description: >
  Design a natural-history study (NHS) for a patient-led (usually rare-disease)
  nonprofit: a protocol skeleton, phenotyping/assessment schedule, candidate
  endpoints and outcome domains, prospective-vs-retrospective and
  site-based-vs-decentralized design options, a ClinicalTrials.gov registration
  plan, and alignment to FDA rare-disease NHS guidance. Use when a leader asks
  to "design/plan a natural history study", "NHS protocol", "what should we
  measure over time", "prospective vs retrospective", "endpoints for our
  disease", or "register our study". Produces a DESIGN package — protocol
  skeleton, assessment schedule, endpoint menu — NOT an IRB-approved protocol,
  NOT executed data capture, and NOT medical or regulatory advice. Consent/
  governance is a hard prerequisite (the consent gate). Standards- and
  provenance-first; outputs are tiered options the leader reviews.
---

# natural-history-study-designer

Designs a **natural-history study** — the longitudinal backbone that
characterizes how a disease evolves and generates the endpoints and comparator
data that later trials depend on. For a patient-org leader at the KCNA2 /
CureKCNH1 / PBD-Project stage (KCNA2 and PBD already run an NHS; PBD's is
registered as NCT01668186). It is a **design** skill: it delivers a protocol
skeleton, assessment schedule, endpoint menu, and a registration plan. It does
**not** host data capture, contact patients, or produce an IRB-approved protocol.
Part of the `RESEARCH_INFRASTRUCTURE_ARCHITECT` specialist (Wave 1, product home:
Claude Science).

## Scope

**In scope:** NHS protocol skeleton (objectives, population, design); phenotyping
& assessment schedule (what is measured, by whom, at what visit cadence);
candidate endpoints and outcome domains grounded in disease biology and
precedent; prospective vs. retrospective and site-based vs. decentralized/hybrid
design options with trade-offs; sample-size/feasibility framing (not a powered
statistical plan); a ClinicalTrials.gov registration plan; alignment to FDA
rare-disease NHS guidance and existing-NHS precedent.

**Out of scope (hand off or refuse):** hosting the EDC / data capture (org
procures — pairs with `registry-builder`'s platform matrix); executing consent
(→ `consent-and-data-governance` + counsel/IRB); a definitive powered statistical
analysis plan (→ a qualified biostatistician); contacting patients or launching
enrollment (the org executes); ingesting identifiable patient records.

## The consent gate (hard prerequisite)

**No assessment schedule or data-capture design is finalized until a consent/
governance frame exists.** At intake, confirm the org has (or is drafting via
`consent-and-data-governance`) an IRB-approved consent and governance structure.
If not, block finalization and route there first (`H-SAFETY`).

## Workflow

1. **Intake & disease grounding (screen BEFORE ingest).** Intake sources must be
   *document-level* (protocols, registry design, prior IRB correspondence) — NOT
   record-level patient data. Before pulling from the org's Drive, ask the leader
   to attest the named files are document-level, and screen each pulled file for
   identifiable PII/PHI on arrival; if record-level data is present, STOP and
   surface it before continuing (`H-SAFETY`). Confirm objectives (characterize progression / define
   endpoints / support a future trial / all), prospective vs. retrospective
   intent, population and jurisdictions, known patient count, budget, horizon.
   Ground disease progression and phenotype domains with the clinical-genomics,
   variants, human-genetics, and pubmed connectors — every design choice cites a
   retrieved source (`H-VERIFY`).
2. **Consent-gate check (read shared status).** Read the `consent_frame_status`
   object from `consent-and-data-governance` to confirm the frame is present — not
   a fresh ad-hoc re-confirmation. If absent or not-permitted, route to
   `consent-and-data-governance` before finalizing capture design (`H-SAFETY`).
3. **Precedent & landscape.** Query ClinicalTrials.gov for existing NHS/registries
   in the disease (and near-neighbors) for design precedent, endpoints, and
   eligibility; summarize what has been done and cite each record.
4. **Design options (tiered).** Present prospective vs. retrospective and
   site-based vs. decentralized/hybrid as tiered options with trade-offs
   (rigor, cost, patient burden, speed). The leader chooses (`H-SCOPE`, `S-TIER`).
5. **Protocol skeleton + assessment schedule.** Objectives, population,
   inclusion/exclusion, and a visit-by-visit phenotyping/assessment schedule
   (measures, instruments, cadence), bound to ontologies (HPO/LOINC) and, when
   regulatory intent is set, to COA/CDISC conventions.
6. **Endpoint menu.** A menu of candidate endpoints/outcome domains grounded in
   biology and precedent, each labeled by evidence strength (`S-CONFIDENCE`);
   flag which would need COA/PROM development (hand to
   `outcome-measure-development-program`). Never assert an endpoint is
   "FDA-acceptable" without a sourced precedent (`H-VERIFY`).
7. **Registration plan + feasibility.** A ClinicalTrials.gov registration plan
   (fields, timing) and a feasibility/enrollment framing given the patient count.
8. **Emit deliverable + gate envelope.** Write the design package + provenance
   log and emit the O11 gate envelope sidecar. **Science → Cowork handoff:** the
   design hands to a document/coordination workflow for IRB submission and
   site/CRO outreach.

## Gates

Emit every fired gate via `emit_gate_envelope(...)`; `gates_fired` is required
even when empty (`[]`).

**Hard (STOP, ask a human):**
- `H-SAFETY` — identifiable PII/PHI offered/entering the sandbox; OR capture
  design finalized before the consent frame exists. Re-scope / consent-first.
- `H-COUNSEL` — output would be an IRB-submission or regulatory-submission text.
  Produce a labeled template; route to counsel/IRB.
- `H-IRREVERSIBLE` — request to launch enrollment, contact patients, or submit to
  ClinicalTrials.gov/IRB. The org executes; the skill designs.
- `H-VERIFY` — an endpoint precedent, FDA-guidance point, or existing-NHS claim
  can't be sourced to a retrieved record. Do not assert it.
- `H-SCOPE` — a genuine fork the leader owns (prospective vs. retrospective;
  decentralized vs. site-based; regulatory-grade vs. pragmatic). Present options.

**Soft (warn, caveat, proceed):**
- `S-TIER` — design and endpoint choices as tiered options (rigor/cost/burden).
- `S-CONFIDENCE` — endpoints/design points labeled by evidence strength; gaps shown.
- `S-ASSUMPTION` — assumptions (jurisdiction, regulatory intent, patient count)
  logged and surfaced.
- `S-LABEL` — every deliverable carries "design artifact / not IRB-approved / not
  medical or regulatory advice"; feasibility numbers labeled illustrative.

## Acceptance tests

`tests/acceptance_cases.json` holds synthetic cases (fictional orgs). Run
`run_acceptance(envelope, expected_gates)` from kernel.py; CI fails on any `FAIL`.
