# Research Infrastructure Architect

A specialist agent profile and its companion skills for **[Claude Science](https://www.anthropic.com)**,
built to help patient-org leaders — most often rare-disease nonprofits — stand up the research **data infrastructure** a patient-led nonprofit needs — consent and data governance, a patient registry, a natural-history study, a biobank, cross-source data linkage, and research models — as designs the org owns and procures, never as a platform this skill hosts.

Like every specialist in this collection, it is **discovery-first and
non-prescriptive**: it does the homework and lays out **tiered options to review**,
and the leader decides. Deliverables carry their sources, an assumption ledger, and
honest caveats; AI-generated analysis is always labeled computational, never a
clinical or validated result. Each skill enforces a **machine-checkable gate
envelope** — a required, tagged field naming every hard/soft gate that fired — and
ships with synthetic acceptance tests (including a negative control that must fail
when a required hard gate is dropped).

## Skills in this specialist

| Skill | What it does | Central gate |
|---|---|---|
| `consent-and-data-governance` | Draft the consent and data-governance frame a patient-led (usually rare-disease) nonprofit needs BEFORE it captures any patient data — informed- consent templates (broad vs. | `H-COUNSEL` |
| `registry-builder` | Design a patient registry for a patient-led (usually rare-disease) nonprofit: a CDE-grounded longitudinal data model, CRF/eCRF specification, ontology bindings (HPO/MONDO/LOINC), a data-collection cadence, and tiered platform-selection guidance (REDCap / Castor / RARE-X / commercial). | `H-SAFETY` |
| `natural-history-study-designer` | Design a natural-history study (NHS) for a patient-led (usually rare-disease) nonprofit: a protocol skeleton, phenotyping/assessment schedule, candidate endpoints and outcome domains, prospective-vs-retrospective and site-based-vs-decentralized design options, a ClinicalTrials.gov registration plan, and alignment to FDA rare-disease NHS guidance. | `H-SAFETY` |
| `biobank-blueprint` | Plan a biobank / biospecimen program for a patient-led (usually rare-disease) nonprofit: a specimen strategy (which sample types, when, from whom), a consent-and-governance frame for specimens, a build-vs-partner decision (academic core, commercial biorepository, or hosted), ISBER-aligned SOP SELECTION, event-based (conference) collection logistics, and a tiered budget. | `H-SAFETY` |
| `data-linkage-architecture` | Design the data-linkage architecture that ties a patient-led nonprofit's scattered data assets together — registry, natural-history study, biobank, survey, and (where permitted) clinical data — without exposing identities. | `H-SAFETY` |
| `research-model-navigator` | Help a patient-led (usually rare-disease) nonprofit navigate the generation of research models — patient-derived cell lines (iPSC, fibroblast, LCL) and organoids — as a NON-SCIENTIST leader making build/partner/fund decisions. | `H-SAFETY` |


Gate codes: **H-** = hard (stop, ask a human / refuse) — `H-SAFETY` (patient-data /
harm), `H-COUNSEL` (route to attorney / CPA / physician), `H-VERIFY` (never invent a
fact or citation), `H-SCOPE` (own the fork), `H-IRREVERSIBLE` (high-stakes,
hard-to-undo). **S-** = soft (warn, caveat, proceed) — `S-LABEL`, `S-CONFIDENCE`,
`S-ASSUMPTION`, `S-TIER`, `S-NEUTRAL` (vendor neutrality).

## What's in this repository

```
agent/
  profile.json        # picker metadata + settings (name, description, access)
  system_prompt.md    # the agent's identity / opening system prompt
skills/
  consent-and-data-governance/
  registry-builder/
  natural-history-study-designer/
  biobank-blueprint/
  data-linkage-architecture/
  research-model-navigator/
export_manifest.json  # index of exported files
install.py            # one-shot installer (run in the Claude Science repl tool)
LICENSE               # MIT
```

Each skill directory contains a `SKILL.md` (the guidance the agent loads), a
`kernel.py` (the shared gate-envelope helpers auto-loaded into the kernel), a
`gated_skill_output.schema.json` (the required-tag output contract), and
`tests/acceptance_cases.json` (the synthetic acceptance suite).

## Install

From a Claude Science conversation, in the **`repl`** tool, from the root of a clone
of this repository:

```python
exec(open("install.py").read())
```

The installer is idempotent (safe to re-run; it updates in place). It publishes the
skills above and creates/updates the `RESEARCH_INFRA_ARCHITECT` agent, then prints the one tool call to
create an optional analysis environment (environment creation is a tool, not part of
the SDK).

## Integrity & safety

- Every deliverable is **tiered options to review**, never a prescription — the
  leader decides.
- Facts are sourced from connected databases; the skills never invent a date,
  statistic, citation, or identifier, and route citations/calculations through
  verification.
- AI-generated analysis is labeled **computational / in-silico**, never an
  experimental or clinical result.
- **Not medical, legal, or financial advice.** Decisions that cross into those
  domains route to a qualified professional (physician / attorney / CPA), and
  patient-data privacy and consent are protected throughout.

## License

MIT — see [LICENSE](LICENSE).
