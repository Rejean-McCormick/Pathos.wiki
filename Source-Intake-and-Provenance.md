# Source intake and provenance

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The private intake verifies source bytes and retains source locators and provenance. Source keys, classification branches and relations are not counts of diseases or admitted concepts. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Pathos keeps source-specific identifiers and relations rather than flattening medical vocabularies into a single list of diseases.

## Input families

| Source | Role and boundary |
| --- | --- |
| WHO ICD-11 MMS | Coding and classification navigation. The local MMS index is not the full ICD-11 Foundation graph. |
| MONDO | Disease ontology and mapping candidates, not a replacement for original classification authority. |
| HPO and HPO annotations | Phenotype terms, source annotations, frequency and evidence context. |
| Orphanet / Orphadata | Rare disease records, classifications, crosswalks and contextual phenotype evidence. |
| Wikidata | External claim evidence for the intended identity alignment; matching claims do not by themselves admit identities. |
| Verified terminology SQLite index | Existing, read-only reference input for selected legacy classification records; not a patient database. |

The full WHO Foundation and additional reviewed crosswalks are planned extensions. Medication sources are outside the current disease-focused intake.

## Intake process

`compiler/tools/pathos_intake.py` verifies the expected source file hashes and imports source occurrences into private SQLite. It accepts the original source archive or directory plus the existing terminology index. It preserves source record locators, release and hash information, original identifiers and payloads, locale and source-specific relation semantics. Unresolved relations and ambiguous parent candidates remain visible for review.

Re-serialized XML snippets are derived extracts, not exact original source bytes. A record appearing in two languages is not two medical entities. A source key count is not a disease count.

`compiler/tools/review_pathos_intake.py` provides read-only review of the intake.

## Evidence discipline

Retain the source, release, record key, qualifier, reference, population, age/onset, sex, frequency representation and denominator when available. Distinguish classification membership, hierarchy, association, source mapping and exclusion. Missing evidence must remain unknown.

The authoritative source is always the exact original release, not a derived index. Keep receipts and original packages outside the Git repository; the source catalogue and acquisition audit under `compiler/sources/` record intake metadata. Rights and attribution must be checked independently of successful parsing.

Technical references: `compiler/docs/10_PRIVATE_INTAKE.md`, `compiler/docs/01_SEMANTIC_BOUNDARY.md`, `compiler/docs/03_EPISTEMIC_MODEL.md`.
