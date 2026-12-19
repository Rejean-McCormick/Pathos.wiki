# Governance and publication

Pathos is intended as a reusable public knowledge Kristal, but the current source workspace, evidence databases, identity proposals and rehearsal products are private development material pending review.

## Publication rules

- Keep source code and documentation separate from downloaded medical sources, SQLite databases, identity overlays and raw evidence exports.
- Audit code, configuration, reports and Git history for credentials, private paths, sensitive evidence and data redistribution risks before pushing. A Git ignore rule cannot remove data already committed.
- Check each publisher's actual release terms, attribution, redistribution and derivative-use restrictions. Do not assume that publicly accessible data can be redistributed without conditions.
- Preserve original source authority, identifiers, release information and evidence provenance.
- Never put patient observations, real case material, private clinical audit records or temporary review tokens into the repository or Wiki.
- Keep AI-generated assertions as proposals until reviewed. Do not invent canonical domain facts, identities or missing evidence.
- Maintain continuity of the intended Pathos semantic state and do not create a second state merely because code has moved or been reorganized.

## Independent gates

Successful parsing, SQLite integrity, schema conformance, semantic review, rights review, canonical registration, qualification, publication and activation are distinct operations. Follow the native owner tooling and approved contracts; no automatic Git publication or activation is authorized by a build or test.

The GitHub Wiki documents the project; it is not the canonical medical knowledge artifact. Hosting the Wiki or code does not admit candidate identities or grant downstream clinical authority.

Keep the repository and Wiki private until disclosure is explicitly approved and the appropriate validation and rights gates have been satisfied.

Technical references: `compiler/AGENTS.md`, `compiler/docs/07_HOSTING_AND_PUBLICATION.md`, `compiler/docs/06_VALIDATION.md`.
