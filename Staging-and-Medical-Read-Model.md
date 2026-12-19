# Staging and medical read model

The two local data releases serve different purposes. Neither is a public canonical release.

## Staging 01

`Data/Pathos-Staging-01/` contains prepared private data and a v11-shaped rehearsal. The builder in `staging/build_staging.py` reads a layered evidence database, identity overlay and scope database. It produces provisional entity/property proposals, typed assertion candidates, an external crosswalk, English preview and evidence-review database in a disposable rehearsal scope.

The staging code retains provenance for accepted rehearsal candidates, quarantines qualified or unresolved statements and separates cyclic taxonomy components for review. Candidate QID correspondences remain provisional. The verifier checks pinned Framework and Kit contracts, source-evidence correspondence and SQLite integrity, and verifies that the rehearsal has no enabled canonical profile.

Important inputs:

- `private-data/pathos-layered.sqlite3`
- `private-data/identity-overlay.sqlite3`
- Separate prepared scope input for the staging builder.

Do not equate a passing rehearsal with admitted identities or full production qualification.

## Medical 02

`Data/Pathos-Medical-02/medical-read-model.sqlite3` is a derived read model built from the exact Staging 01 layered and identity-overlay databases. `medical/build_medical.py` checks the expected SHA-256 hashes of both inputs, attaches them read-only and refuses to overwrite an existing output.

The builder indexes source-linked phenotype annotations, medical details, relations, logical definitions, identity candidates and evidence groups. The reader exposes three query modes:

| Mode | Returned material |
| --- | --- |
| `profile` | Evidence and related records for one source key; optionally original evidence from the matching layered database. |
| `feature` | Source-key evidence groups for a feature, without disease ranking. |
| `qid` | Source keys linked to a candidate Wikidata item, without merging profiles. |

`medical/read_medical.py` opens SQLite in read-only mode. Its optional output writes a separate new file. Supply only the verified matching base database when requesting original evidence.

## Interpretation

The model preserves explicit negative annotations, observed zeroes, reported zeroes, positive associations and unknown or unparsed frequencies. These are descriptive source records, not formal diagnostic rules. Source-specific frequency categories and denominators are retained; contributions are not pooled into a clinical probability. Missing annotations are unknown, not evidence of absence. No identity equivalence or diagnostic ranking is inferred.

Data release rebuilds, review outputs and exports remain private and outside Git.
