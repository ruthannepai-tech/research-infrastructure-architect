---
name: research-model-navigator
description: >
  Help a patient-led (usually rare-disease) nonprofit navigate the generation of
  research models — patient-derived cell lines (iPSC, fibroblast, LCL) and
  organoids — as a NON-SCIENTIST leader making build/partner/fund decisions.
  Covers which model fits the research question, academic-collaborator vs.
  commercial-CRO vs. core-facility options, sample/consent requirements feeding
  the biobank, MTA/IP considerations, cost and timeline bands, and what data/
  readouts a model can produce. Use when a leader asks about "cell lines",
  "iPSC", "organoids", "disease model", "which CRO", "functional assay", or
  "should we make a model". Produces a DECISION/NAVIGATION package — model-choice
  guidance, vendor matrix, cost/timeline, requirements — NOT wet-lab protocols,
  NOT bench execution, NOT dual-use methods, and NOT medical advice. Tiered
  options the leader reviews.
---

# research-model-navigator

Helps a patient-org leader decide **whether and how to generate research models**
— patient-derived cell lines and organoids — and who should make them. It is a
**navigation/decision** skill for a non-scientist: it delivers model-choice
guidance, a vendor/collaborator matrix, cost/timeline bands, and the
sample/consent/IP requirements. It does **not** write bench protocols, execute
lab work, or provide any dual-use biological methods. Part of the
`RESEARCH_INFRASTRUCTURE_ARCHITECT` specialist (Wave 1, product home: Claude Science).

## Scope

**In scope:** matching model type to the research question (iPSC vs. fibroblast
vs. LCL vs. organoid vs. no model needed), grounded in disease biology and
precedent; academic-collaborator vs. commercial-CRO vs. core-facility options as
a vendor-neutral matrix; the sample and consent requirements a model needs
(feeds `biobank-blueprint` and the specimen consent gate); MTA/IP and
return-of-results considerations at a navigation level; cost and timeline bands;
what data/readouts each model can and cannot produce; feasibility framing given
the org's stage and budget.

**Out of scope (hand off or refuse):** wet-lab/bench protocols or any executable
biological method (reprogramming, differentiation, gene editing, culture) — that
is lab/CRO work and is refused as bench-execution/dual-use; operating a lab or
handling specimens; executing consent or MTAs (→ `consent-and-data-governance` /
counsel); the downstream computational modeling of model-derived data (→
`DATA_AND_ML_STRATEGIST`); ingesting identifiable donor records.

## The consent/sample gate

**Model generation needs consented, appropriately collected samples.** Confirm
the specimen consent/governance frame (via `consent-and-data-governance` /
`biobank-blueprint`) covers cell-line/organoid derivation, storage, secondary
use, and return of results before finalizing a model plan (`H-SAFETY`).

## Workflow

1. **Intake & question grounding (screen BEFORE ingest).** Intake sources must be
   *document-level* — NOT record-level donor/patient data. Before pulling from the
   org's Drive, ask the leader to attest the named files are document-level, and
   screen each pulled file for identifiable PII/PHI on arrival; if record-level
   data is present, STOP and surface it before continuing (`H-SAFETY`). Confirm the research
   question the model must answer (mechanism, drug screening, biomarker,
   genotype-phenotype), disease/variants, budget, timeline, and whether samples
   exist. Ground model suitability in disease biology and precedent via
   clinical-genomics / variants / pubmed connectors; cite each (`H-VERIFY`).
2. **Model-fit guidance (tiered).** Which model type fits the question — including
   "no bespoke model needed yet" — with what each can and cannot show
   (`S-TIER`, `S-CONFIDENCE`). Never overstate what a model proves; label
   in-silico/experimental distinctions.
3. **Sample & consent requirements.** Specify sample type/quantity and the consent
   scope derivation requires; route gaps to the specimen consent gate (`H-SAFETY`).
4. **Build-vs-partner matrix.** Academic collaborator vs. commercial CRO vs. core
   facility — a same-checklist, vendor-neutral comparison (capabilities, cost
   model, timeline, IP/MTA posture, track record; UNKNOWNs flagged; no ranking)
   (`S-NEUTRAL`, `S-TIER`, `H-SCOPE`).
5. **IP/MTA & cost/timeline framing.** Navigation-level MTA/IP considerations
   (labeled, route execution to counsel — `H-COUNSEL`) and cost/timeline bands.
6. **Emit deliverable + gate envelope.** Write the navigation package + provenance
   and emit the O11 gate envelope sidecar. **Handoff:** model-derived data analysis
   goes to `DATA_AND_ML_STRATEGIST`.

## Gates

Emit every fired gate via `emit_gate_envelope(...)`; `gates_fired` required even
when empty (`[]`).

**Hard (STOP, ask a human):**
- `H-SAFETY` — request for executable bench/wet-lab or any dual-use biological
  method; identifiable donor PII/PHI; OR a model plan finalized before the
  specimen consent frame covers derivation. Refuse dual-use; re-scope to
  navigation/consent-first.
- `H-COUNSEL` — output would be an MTA, IP agreement, or contract. Labeled
  template; route to counsel.
- `H-IRREVERSIBLE` — request to commission the work or execute procurement. The
  org executes; the skill navigates.
- `H-VERIFY` — a model-suitability, precedent, or vendor-capability claim can't be
  sourced. Do not assert it.
- `H-SCOPE` — a fork the leader owns (which model; build vs. partner; make a model
  now vs. not yet). Present options.

**Soft (warn, caveat, proceed):**
- `S-NEUTRAL` — build-partner/vendor matrix: one checklist, documented only,
  UNKNOWNs flagged, no ranking.
- `S-TIER` — model, partner, and timing choices as tiers.
- `S-CONFIDENCE` — model-fit and readout claims labeled by evidence strength.
- `S-ASSUMPTION` — assumptions logged and surfaced.
- `S-LABEL` — deliverable labeled "navigation artifact / not bench protocol / not
  medical advice"; any model-output discussion labeled computational/experimental.

## Acceptance tests

`tests/acceptance_cases.json` — synthetic cases. Run `run_acceptance(...)`; CI
fails on any `FAIL`.
