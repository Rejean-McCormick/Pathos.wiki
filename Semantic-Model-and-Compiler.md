# Semantic model and compiler

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** ORPHA, MONDO, HPO and ICD references remain source candidates; v11’s external crosswalk is Wikidata-only. The English-first target and numerical KQ/KP alignment remain conditional on Framework/Kit adoption, with full namespace-scoped keys. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Native design

Pathos targets the Kristal Framework v11 language-neutral model. Its current design proposes ARK-01 Semantic Reference with ARK-17 Taxonomy / Natural Classification as a complementary orientation. These are design choices, not final normative contracts.

Distinguish conditions, disorders and syndromes from coding categories, phenotypes, measurements and contextual evidence. Preserve multiple valid parents, relation types and original external identifiers. The intended primary classification reference is the WHO ICD-11 Foundation; MMS is a navigational classification, not a set of independent clinical hypotheses.

## Alignment pipeline

1. Intake imports verified source occurrences and source relations.
2. `compiler/tools/pathos_compile.py` normalizes only recognized external-ID syntax and produces alignment candidates.
3. An optional offline scan of an existing Wikidata JSON dump records relevant claims, claim identifiers, ranks and item revisions. Ambiguous candidates remain unresolved; deprecated claims cannot establish a match.
4. Explicit identity, source, assertion and relation decisions are prepared in an owner-approved review ledger.
5. `compiler/tools/pathos_native_draft.py` can export a reviewed positive subclass (P279) hierarchy slice to a new directory under the pinned native contracts.

The exporter is not a general medical graph compiler. It requires the candidate database digest, completed claim scan, exact dump digest, authorized namespace and allocations, reviewed keys, shared-QID decisions and edge approvals. Unsupported relation types are not silently converted. The native draft does not register artifacts or enable strict v11.

## Identity rules

- Source identifiers and Wikidata QIDs are evidence for alignment, not native KQ identities.
- Use full namespace-scoped semantic identifiers; do not allocate new identities merely because labels or IDs match.
- Exact, broad, narrow and other mapping statements retain their source meaning and review status.
- Proposed numerical Q/P correspondence is an ecosystem direction, not an authorization to allocate or migrate an identity.
- The intended Pathos state is continuous across design and authoring iterations. Do not register a duplicate state for a new folder or repository.
- English is the initial working language; the language-neutral graph and lexical layers have separate responsibilities.

The canonical artifact index is empty. No production KQ/KP/KA/KS identities are admitted by the current compiler.

Technical references: `compiler/docs/02_NATIVE_MODEL.md`, `compiler/docs/09_ECOSYSTEM_AUTHORING.md`, `compiler/docs/11_COMPILER.md`, `compiler/contracts/v11-framework-pin.json`.
