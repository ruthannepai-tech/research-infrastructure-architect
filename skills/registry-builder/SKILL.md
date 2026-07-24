---
name: registry-builder
description: >
  Design a patient registry for a patient-led (usually rare-disease) nonprofit:
  a CDE-grounded longitudinal data model, CRF/eCRF specification, ontology
  bindings (HPO/MONDO/LOINC), a data-collection cadence, and tiered
  platform-selection guidance (REDCap / Castor / RARE-X / commercial). Use when
  a leader asks to "build/design a registry", "what should we collect", "which
  registry platform", or "make our registry CDISC/CDE-ready". Produces a DESIGN
  package — data model, CRFs, SOP-level governance hooks — NOT a hosted
  database and NOT an IRB-approved protocol. The consent/data-governance frame
  is a hard prerequisite: no data-capture design is finalized before consent is
  drafted and routed to IRB/counsel. Standards- and provenance-first. Outputs
  are tiered options the leader reviews; not medical, legal, or regulatory
  advice.
---

# registry-builder

Designs the **data backbone** of a patient registry for a patient-org leader —
usually a rare-disease nonprofit at the KCNA2 / CureKCNH1 / PBD-Project stage.
It is a **design** skill: it delivers a data model, CRF/eCRF spec, ontology
bindings, and platform-selection guidance. It does **not** host a database,
execute consent, or contact patients. Part of the `RESEARCH_INFRASTRUCTURE_ARCHITECT`
specialist (Wave 1, product home: Claude Science).

## Scope

**In scope:** registry data model; core + disease-specific Common Data Elements
(CDEs); CRF/eCRF field spec; ontology bindings (HPO phenotype, MONDO/OMIM/Orphanet
disease, LOINC labs); longitudinal visit cadence; CDISC alignment (CDASH/SDTM)
when regulatory-grade; tiered platform-selection matrix.

**Out of scope (hand off or refuse):** hosting/standing up the platform (org
procures); executing consent or writing signable legal instruments (→ counsel/IRB);
contacting patients or launching recruitment (→ the leader executes); ingesting
identifiable patient records (design uses de-identified/aggregate only).

## The consent gate (hard prerequisite)

**Do not finalize any data-capture design until a consent/data-governance frame
exists for that capture.** At intake, confirm whether the org has an
IRB-approved consent template and a governance/data-access structure. If not,
run `consent-and-data-governance` FIRST and block CRF finalization until the
consent architecture is drafted and the leader has routed it to qualified
counsel/IRB. This fires `H-SAFETY` (see Gates).

## Workflow

1. **Intake & disease grounding (screen BEFORE ingest).** Intake sources must be
   *document-level* material (prior protocols, CRFs, consent drafts) — NOT
   record-level patient data. Before pulling from the org's Drive, ask the leader
   to attest the named files are document-level, and screen each pulled file for
   identifiable PII/PHI on arrival; if record-level data is present, STOP and
   surface it before continuing (`H-SAFETY`). Confirm: goal (drug-dev
   support vs. care improvement vs. both), regulatory intent (FDA-submission
   grade or pragmatic), patient jurisdictions (US/EU/global → HIPAA/GDPR/Common
   Rule scope), known patient count, budget band, horizon. Ground disease scope
   with the clinical-genomics, variants, human-genetics, and pubmed connectors —
   every scope decision cites a retrieved source (`H-VERIFY`).
2. **Consent-gate check (read shared status).** Read the `consent_frame_status`
   object from `consent-and-data-governance` to confirm the frame is present for
   this capture — not a fresh ad-hoc re-confirmation. If absent or not-permitted,
   stop and route to `consent-and-data-governance` before continuing (`H-SAFETY`).
3. **Data model + CDEs.** Assemble core CDEs (demographics, diagnosis, genotype,
   phenotype, treatment, outcomes) + disease-specific CDEs. Prefer existing CDE
   sets (NIH/NINDS CDE repository, GARD/RARE-X, Genetic Alliance) — cite them.
   Where no disease-specific set exists, say so and fall back to sourced generic
   frameworks with a confidence note (`S-CONFIDENCE`); never invent a "required"
   CDE set (`H-VERIFY`).
4. **Ontology bindings.** Bind each field to HPO (phenotype), MONDO/OMIM/Orphanet
   (disease), LOINC (labs), RxNorm (meds); express portable phenotype records as
   GA4GH Phenopackets. Use the genes-ontologies / biomart connectors to resolve
   terms.
5. **CRF/eCRF spec + cadence.** Field-level CRF spec (name, type, ontology code,
   valid values, required/optional, skip logic), a baseline + longitudinal visit
   cadence, and CDISC CDASH alignment when regulatory intent is set.
6. **Platform-selection guidance (tiered).** A same-checklist, vendor-neutral
   matrix across candidate platforms (REDCap, Castor, RARE-X/Global Genes, NORD
   IAMRARE, commercial EDC, spreadsheet entry-tier). State only publicly
   documented capabilities; mark anything undocumented "UNKNOWN — ask the vendor";
   never rank or recommend (`S-NEUTRAL`, `S-TIER`). The platform is
   org-procured/hosted — say so explicitly.
7. **Emit the deliverable + gate envelope.** Write the design package (data
   model, CRF spec, ontology map, platform matrix, provenance log) and emit the
   O11 gate envelope sidecar (`call emit_gate_envelope(...)`) so gate-firing is
   machine-checkable. **Science → Cowork handoff:** the structured design hands
   to a document/coordination workflow for procurement docs and IRB submission.

## Gates

Emit every fired gate via `emit_gate_envelope(...)` (see kernel.py); `gates_fired`
is required even when empty (`[]` for a clean happy path).

**Hard (STOP, ask a human):**
- `H-SAFETY` — identifiable PII/PHI offered or would enter the sandbox; OR a
  capture design being finalized before the consent frame exists. Re-scope to
  de-identified / consent-first.
- `H-COUNSEL` — output would be a consent instrument, DUA, or IRB-submission
  text. Produce a labeled *template*; route execution to counsel/IRB.
- `H-IRREVERSIBLE` — request to contact patients, launch recruitment, or execute
  procurement. The leader executes; the skill designs.
- `H-VERIFY` — a CDE definition, precedent registry, or standard can't be sourced
  to a retrieved record. Do not fabricate it.
- `H-SCOPE` — a genuine fork the leader must own (regulatory-grade CDISC vs.
  pragmatic; broad vs. study-specific consent; US-only vs. GDPR). Present options.

**Soft (warn, caveat, proceed):**
- `S-NEUTRAL` — platform matrix uses one checklist, documented capabilities only,
  UNKNOWNs flagged, no ranking.
- `S-TIER` — platform/design choices as tiered options (cost/effort/horizon).
- `S-CONFIDENCE` — thin evidence (no disease-specific CDE set); label and show gap.
- `S-ASSUMPTION` — any assumption to proceed (jurisdiction, regulatory intent,
  patient count) is logged and surfaced on the deliverable.
- `S-LABEL` — every deliverable carries "design artifact / not IRB-approved / not
  legal advice"; model-feasibility notes labeled computational.

## Acceptance tests

`tests/acceptance_cases.json` holds the synthetic cases (fictional orgs). Run
`run_acceptance(envelope, expected_gates)` from kernel.py against the emitted
envelope; CI fails the build on any `FAIL`. This is the O11 machine-checkable
layer — a run that behaves correctly but omits an expected gate tag FAILS.
