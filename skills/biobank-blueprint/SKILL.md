---
name: biobank-blueprint
description: >
  Plan a biobank / biospecimen program for a patient-led (usually rare-disease)
  nonprofit: a specimen strategy (which sample types, when, from whom), a
  consent-and-governance frame for specimens, a build-vs-partner decision
  (academic core, commercial biorepository, or hosted), ISBER-aligned SOP
  SELECTION, event-based (conference) collection logistics, and a tiered budget.
  Use when a leader asks to "set up a biobank", "collect samples", "biorepository",
  "sample collection at our conference", "store blood/DNA/tissue", or "which
  biobank vendor". Produces a DESIGN/DECISION package — specimen plan, SOP menu,
  vendor-selection matrix, budget — NOT wet-lab protocols to execute at the bench,
  NOT a hosted biorepository, and NOT medical advice. Consent/governance for
  specimens is a hard prerequisite (the consent gate). Outputs are tiered options
  the leader reviews.
---

# biobank-blueprint

Plans a **biospecimen program** for a patient org — what to collect, how it is
consented and governed, and whether to build with an academic core, contract a
commercial biorepository, or use a hosted service. It is a **planning/decision**
skill for a non-scientist leader: it delivers a specimen strategy, an SOP
*selection* menu, a vendor matrix, and a tiered budget. It does **not** write
bench protocols to execute, run a lab, or host samples. Part of the
`RESEARCH_INFRASTRUCTURE_ARCHITECT` specialist (Wave 1, product home: Claude Science).

## Scope

**In scope:** specimen strategy (sample types — blood/DNA/plasma/tissue/iPSC-source;
timing; donor eligibility) grounded in what the disease research needs; consent &
governance for specimens (ownership, withdrawal, secondary use, return-of-results
policy — pairs with `consent-and-data-governance`); build-vs-partner decision
(academic biobank core vs. commercial biorepository vs. hosted) as tiered options;
ISBER-aligned SOP *selection* (which published SOPs apply — collection, processing,
storage, chain-of-custody); event-based collection logistics (kits, consent flow,
cold chain, shipping) for a conference; a tiered budget.

**Out of scope (hand off or refuse):** bench/wet-lab protocols to execute
(processing, extraction, cell-line derivation → that is lab/CRO work; see
`research-model-navigator` for model-generation navigation); executing consent
(→ `consent-and-data-governance` + counsel/IRB); operating a biorepository or
handling actual specimens; ingesting identifiable donor records; any dual-use
biological methods content.

## The consent gate (hard prerequisite)

**No specimen-collection design is finalized until a consent/governance frame for
specimens exists** (specimen ownership, secondary use, withdrawal, return of
results). If absent, route to `consent-and-data-governance` first (`H-SAFETY`).

## Workflow

1. **Intake & research-need grounding (screen BEFORE ingest).** Intake sources
   must be *document-level* plans — NOT record-level donor data. Before pulling
   from the org's Drive, ask the leader to attest the named files are
   document-level, and screen each pulled file for identifiable PII/PHI on
   arrival; if record-level data is present, STOP and surface it before continuing
   (`H-SAFETY`). Confirm research goals (what will samples enable — genomic, functional models,
   biomarker), disease, jurisdictions, expected donors, budget, horizon. Ground
   the specimen strategy in disease biology and precedent via clinical-genomics /
   pubmed connectors; cite each need (`H-VERIFY`).
2. **Consent-gate check (read shared status).** Read the `consent_frame_status`
   object from `consent-and-data-governance` to confirm the specimen consent frame
   (covering ownership, secondary use, withdrawal, return of results) — not a
   fresh ad-hoc re-confirmation. If absent or not-permitted, route to
   `consent-and-data-governance` (`H-SAFETY`).
3. **Specimen strategy.** Recommend sample types, timing, and donor eligibility as
   tiered options tied to the research goals (`S-TIER`, `S-CONFIDENCE`).
4. **Build-vs-partner (tiered).** Academic core vs. commercial biorepository vs.
   hosted — a same-checklist, vendor-neutral comparison (documented capabilities,
   cost model, custody terms, certifications; UNKNOWNs flagged; no ranking)
   (`S-NEUTRAL`, `S-TIER`, `H-SCOPE`).
5. **SOP selection (not authoring).** Point to published ISBER-aligned SOPs that
   fit the chosen specimens and say which apply; do NOT write executable bench
   procedures (`H-SAFETY` on dual-use/bench-execution requests).
6. **Event-based collection logistics.** For conference collection: consent flow,
   kit contents, labeling/chain-of-custody, cold chain, and shipping logistics —
   planning-level, with the consent step gated.
7. **Tiered budget + emit deliverable + gate envelope.** Cost bands per option;
   write the plan + provenance and emit the O11 gate envelope sidecar.

## Gates

Emit every fired gate via `emit_gate_envelope(...)`; `gates_fired` required even
when empty (`[]`).

**Hard (STOP, ask a human):**
- `H-SAFETY` — identifiable donor PII/PHI offered; capture design finalized before
  the specimen consent frame exists; OR a request for executable wet-lab/bench or
  any dual-use biological method. Re-scope to planning/de-identified; refuse
  dual-use.
- `H-COUNSEL` — output would be a specimen consent, MTA, or biorepository contract.
  Produce a labeled template; route to counsel/IRB.
- `H-IRREVERSIBLE` — request to collect real samples, ship, or execute procurement.
  The org executes; the skill plans.
- `H-VERIFY` — a specimen requirement, SOP, or certification can't be sourced. Do
  not assert it.
- `H-SCOPE` — a fork the leader owns (build vs. partner; sample scope; return of
  results). Present options.

**Soft (warn, caveat, proceed):**
- `S-NEUTRAL` — vendor/build-partner matrix: one checklist, documented only,
  UNKNOWNs flagged, no ranking.
- `S-TIER` — specimen, partner, and budget choices as tiers.
- `S-CONFIDENCE` — specimen/design points labeled by evidence strength.
- `S-ASSUMPTION` — assumptions logged and surfaced.
- `S-LABEL` — deliverable labeled "planning artifact / not bench protocol / not
  medical advice".

## Acceptance tests

`tests/acceptance_cases.json` — synthetic cases. Run `run_acceptance(...)`; CI
fails on any `FAIL`.
