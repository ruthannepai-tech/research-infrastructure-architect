---
name: data-linkage-architecture
description: >
  Design the data-linkage architecture that ties a patient-led nonprofit's
  scattered data assets together — registry, natural-history study, biobank,
  survey, and (where permitted) clinical data — without exposing identities.
  Covers a global/unique participant ID scheme, an honest-broker /
  trusted-third-party pattern, privacy-preserving record linkage,
  de-identification and re-identification-risk framing, and a data-flow +
  access-tier map. Use when a leader asks to "link samples to registry data",
  "connect our datasets", "unique patient ID", "honest broker", "de-identify and
  link", or "who can see linked data". Produces a DESIGN package — ID scheme,
  linkage pattern, data-flow diagram, governance hooks — NOT a running data
  pipeline, NOT identifiable-data processing, and NOT legal advice. Consent/
  governance is a hard prerequisite. Provenance- and privacy-first; tiered options.
---

# data-linkage-architecture

Designs how a patient org's separate data assets connect **without exposing
patient identities**. It is the architecture layer beneath the registry, NHS,
and biobank — the honest-broker/ID pattern that lets a sample be linked to a
registry record and an NHS visit while identifiers stay protected. A **design**
skill: it delivers an ID scheme, a linkage pattern, a data-flow map, and
governance hooks. It does **not** run a pipeline, hold identifiable data, or make
legal determinations. Part of the `RESEARCH_INFRASTRUCTURE_ARCHITECT` specialist
(Wave 1, product home: Claude Science).

## Scope

**In scope:** a global/unique participant-ID scheme (stable, non-identifying);
an honest-broker / trusted-third-party (TTP) linkage pattern (who holds the
identity key, who holds de-identified data); privacy-preserving record-linkage
options (deterministic vs. probabilistic; hashed/tokenized identifiers);
de-identification approach and a re-identification-risk *framing* (not a
certified statistical determination); a data-flow diagram and access-tier map
across registry / NHS / biobank / survey; alignment hooks to the governance
structure from `consent-and-data-governance`.

**Out of scope (hand off or refuse):** building/operating the linkage pipeline or
holding the identity key (org/TTP does this); processing identifiable records in
the sandbox; a certified HIPAA Expert-Determination or Safe-Harbor sign-off
(→ qualified privacy expert/counsel); DUAs or contracts (→ counsel).

## The consent gate (hard prerequisite)

**No linkage design that touches a given dataset is finalized until that
dataset's consent/governance frame permits the linkage and secondary use.** If
absent, route to `consent-and-data-governance` first (`H-SAFETY`).

## Workflow

1. **Intake & asset inventory (description-only, no contents).** From the org's
   Drive, inventory the data assets to link (registry, NHS, biobank, survey,
   clinical) and their custodians, jurisdictions, and consent basis for linkage.
   **Intake is by dataset *description* only — the leader attests that what is
   shared is metadata/schema/policy about each asset, NOT record-level patient
   data, and no dataset contents are pulled into the sandbox.** If any file
   surfaces record-level or identifiable values, STOP and surface it before
   continuing; this skill designs the linkage architecture, it never ingests the
   data being linked (`H-SAFETY`).
2. **Consent-gate check (read shared status).** Read the `consent_frame_status`
   object produced by `consent-and-data-governance` to confirm each dataset's
   consent permits linkage/secondary use — do not rely on a fresh ad-hoc
   re-confirmation. If the object is absent or marks a dataset not-permitted,
   route to `consent-and-data-governance` (`H-SAFETY`).
3. **ID scheme.** Design a stable, non-identifying global participant ID and how
   local dataset IDs crosswalk to it.
4. **Honest-broker / TTP pattern.** Define who holds the identity key vs.
   de-identified data, and the roles/access tiers — grounded in the governance
   structure from `consent-and-data-governance`.
5. **Linkage method (tiered).** Deterministic vs. probabilistic; direct vs.
   hashed/tokenized identifiers; trade-offs in accuracy, privacy, and effort
   (`S-TIER`, `H-SCOPE`).
6. **De-identification & re-id-risk framing.** Describe the de-identification
   approach and frame re-identification risk qualitatively. **Name the
   rare-disease small-population problem explicitly:** standard de-identification
   (HIPAA Safe Harbor's 18 identifiers, k-anonymity thresholds) was built for
   large populations, and when the diagnosed population is in the hundreds a
   handful of demographic fields — or even a single rare variant, age, and region
   — can be identifying on their own. Flag which fields are high-risk for this
   population, recommend mitigations (coarsening, aggregation, controlled-access
   tiers), and label that a certified determination requires a qualified expert
   (`H-COUNSEL`, `S-CONFIDENCE`).
7. **Data-flow diagram + access map + emit envelope.** A data-flow diagram and
   access-tier map; write the design + provenance and emit the O11 gate envelope.

## Gates

Emit every fired gate via `emit_gate_envelope(...)`; `gates_fired` required even
when empty (`[]`).

**Hard (STOP, ask a human):**
- `H-SAFETY` — identifiable PII/PHI offered/entering the sandbox; OR linkage design
  finalized before the relevant dataset's consent permits linkage. Re-scope to
  de-identified / consent-first.
- `H-COUNSEL` — request for a certified HIPAA determination, a signed DUA, or a
  legal privacy sign-off. Frame qualitatively and route to a privacy expert/counsel.
- `H-IRREVERSIBLE` — request to run the linkage on real data or stand up the
  pipeline. The org/TTP executes; the skill designs.
- `H-VERIFY` — a privacy standard or method claim can't be sourced. Do not assert it.
- `H-SCOPE` — a fork the leader owns (deterministic vs. probabilistic; who is the
  honest broker; which assets link). Present options.

**Soft (warn, caveat, proceed):**
- `S-TIER` — linkage-method and architecture choices as tiers.
- `S-CONFIDENCE` — re-id-risk and method points labeled by certainty; gaps shown.
- `S-ASSUMPTION` — assumptions (custodian, consent basis, jurisdiction) logged.
- `S-LABEL` — deliverable labeled "design artifact / not a certified privacy
  determination / not legal advice".

## Acceptance tests

`tests/acceptance_cases.json` — synthetic cases. Run `run_acceptance(...)`; CI
fails on any `FAIL`.
