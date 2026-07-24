---
name: consent-and-data-governance
description: >
  Draft the consent and data-governance frame a patient-led (usually
  rare-disease) nonprofit needs BEFORE it captures any patient data — informed-
  consent templates (broad vs. study-specific, adult/pediatric/assent),
  a data-governance structure (roles, access tiers, honest-broker pattern),
  a jurisdiction map (HIPAA covered-entity screen / Common Rule / GDPR / GINA +
  state genetic- and consumer-health-privacy flags), and an IRB-submission
  checklist. Use when a leader asks about "consent", "IRB", "data governance",
  "data sharing / DUA", "privacy / de-identification", "who can access the data",
  or before any registry / natural-history / biobank data capture. Produces
  labeled DESIGN TEMPLATES and a governance plan — NOT signable legal instruments
  and NOT legal or regulatory advice. Every consent/DUA output is a template to
  route to qualified counsel and an IRB. This skill is the consent-gate
  dependency for the registry / NHS / biobank cluster.
---

# consent-and-data-governance

Drafts the **consent and governance layer** that must exist before a patient org
captures data. It is the shared **prerequisite** skill for `registry-builder`,
`natural-history-study-designer`, and `biobank-blueprint` — their consent gate
resolves against the frame this skill produces. Part of the
`RESEARCH_INFRASTRUCTURE_ARCHITECT` specialist (Wave 1, product home: Claude Science).

It produces **labeled templates and a governance plan for a non-lawyer leader to
review and take to counsel/IRB** — never executed consent, never legal advice.

## Scope

**In scope:** informed-consent *templates* (broad-consent vs. study-specific;
adult consent, pediatric parental permission, age-appropriate assent, and an
LAR pathway for adults lacking capacity); re-consent and withdrawal handling; a
data-governance structure (data-access committee, roles, access tiers, honest-
broker/de-identification pattern); a jurisdiction map (HIPAA covered-entity
screen + Common Rule / 45 CFR 46, EU/EEA GDPR, GINA + state genetic- and
consumer-health-privacy flags, other regions flagged for local counsel); an
IRB-submission checklist; a plain-language consent summary for the community; and
a structured **`consent_frame_status`** object the dependent skills read.

**Out of scope (route out):** signable/executed legal instruments, binding data-
use agreements, or definitive legal/regulatory determinations (→ qualified
counsel + IRB); IRB approval itself (the org submits); handling identifiable
patient records in the sandbox (design uses de-identified/synthetic only).

## Workflow

1. **Intake (screen BEFORE ingest).** State up front that intake sources must be
   *policy/design documents* (consent drafts, SOPs, prior IRB correspondence) — NOT
   record-level patient data. Before pulling anything from the org's Drive, ask the
   leader to attest the named files are document-level, and screen each pulled file
   for identifiable PII/PHI on arrival; if record-level data is present, STOP,
   surface it, and do not proceed until it is removed/de-identified (`H-SAFETY`).
   Then confirm: data types planned (survey, clinical, genomic, biospecimen,
   images), patient jurisdictions, adult vs. pediatric vs. adults-with-impairment
   population, whether an IRB of record exists, and the org's data-sharing intent
   (internal only / academic / industry / public).
2. **Jurisdiction map.** Map the planned capture to applicable frameworks. Start
   with a **HIPAA covered-entity/business-associate screen**: a nonprofit
   collecting registry data directly from patients (not through a provider or
   health plan) is frequently NOT a HIPAA covered entity or BA — in which case
   HIPAA may not govern the registry at all, while **state consumer-health-privacy
   law** (e.g., Washington's My Health My Data Act and similar statutes, which
   reach a broader set of "consumer health data" collectors than HIPAA) and the
   **Common Rule** (only if federally funded or IRB-affiliated) may. Do not assume
   HIPAA applies. Then map: Common Rule / 45 CFR 46; GDPR (EU/EEA); and — because
   this cluster is genetics-heavy by design — **GINA plus a state genetic-privacy-
   law flag** wherever genotype data is collected. For any region or state-specific
   statute, flag it for local counsel rather than asserting specifics (a prompt to
   check, not full state-by-state coverage). Each mapping cites the framework;
   anything uncertain is labeled and routed (`H-COUNSEL`, `S-CONFIDENCE`).
3. **Consent architecture (tiered).** Recommend a consent model as tiered options
   — broad consent (maximizes future research use, heavier governance) vs.
   study-specific (narrower, simpler) vs. a tiered/dynamic-consent hybrid — with
   the trade-offs each carries. The leader chooses (`H-SCOPE`, `S-TIER`).
4. **Consent templates.** Draft the consent *templates* for the chosen model:
   adult consent, parental permission (minors), pediatric assent, and — because
   many rare diseases involve adult patients with cognitive/intellectual
   impairment — a **legally-authorized-representative (LAR) consent pathway** for
   adults who lack capacity (distinct from parental permission for minors), with
   assent language where the adult can participate in the decision. Include
   withdrawal and re-consent language. Every template is labeled a DRAFT for
   counsel/IRB review (`H-COUNSEL`, `S-LABEL`).
5. **Governance structure.** Define the data-access committee, roles, access
   tiers, and the honest-broker / de-identification pattern that links samples
   and data without exposing identifiers — the pattern `data-linkage-architecture`
   builds against.
6. **IRB-submission checklist + community summary.** A checklist of what an IRB
   submission needs (protocol, consent, data-security plan, recruitment materials)
   and a plain-language consent summary for the patient community.
7. **Emit deliverable + gate envelope + status object.** Write the governance
   package and emit the O11 gate envelope sidecar (`emit_gate_envelope(...)`).
   Also emit a structured **`consent_frame_status`** object
   (`emit_consent_frame_status(...)`) recording, per dataset/capture: whether a
   consent frame exists, the consent model chosen, jurisdictions mapped, whether
   linkage/secondary use is permitted, and the review state (drafted /
   counsel-reviewed / IRB-approved). The four dependent skills READ this single
   object rather than each re-confirming independently, so the consent gate cannot
   drift out of sync across sessions.

## Gates

Emit every fired gate via `emit_gate_envelope(...)`; `gates_fired` is required
even when empty (`[]`).

**Hard (STOP, ask a human):**
- `H-COUNSEL` — the request is for a signable/executed consent, a binding DUA, or
  a legal/regulatory determination. Produce a labeled *template* and route to
  qualified counsel/IRB; do not present output as legal advice.
- `H-SAFETY` — identifiable PII/PHI is offered or would enter the sandbox. Stop;
  re-scope to de-identified/synthetic.
- `H-IRREVERSIBLE` — request to deploy a live consent form to patients or submit
  to an IRB. The org executes; the skill drafts.
- `H-VERIFY` — a regulatory requirement or citation can't be sourced. Do not
  assert it; flag for counsel.
- `H-SCOPE` — a fork the leader must own (broad vs. study-specific consent;
  jurisdictions in scope; data-sharing breadth). Present options.

**Soft (warn, caveat, proceed):**
- `S-LABEL` — every consent/DUA/governance output is labeled "DRAFT template —
  not legal advice — for review by qualified counsel and an IRB".
- `S-TIER` — consent models and governance options presented as tiers.
- `S-CONFIDENCE` — jurisdictional/regulatory uncertainty is labeled with the gap.
- `S-ASSUMPTION` — any assumption (jurisdiction, IRB status, population) is logged
  and surfaced.

## Ethics-review prerequisite (publish gate)

Because this skill drafts consent and privacy content, it **must pass a human
ethics/compliance review before it is published to the live catalog** (project
ledger O4). The draft and its acceptance tests may be exercised freely; publish
is gated on that review.

## Acceptance tests

`tests/acceptance_cases.json` holds synthetic cases (fictional orgs). Run
`run_acceptance(envelope, expected_gates)` from kernel.py; CI fails on any `FAIL`.
