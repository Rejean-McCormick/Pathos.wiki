# Pathos

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The December compiler documentation clarifies private intake, source alignment and draft.4 authoring boundaries.
>
> **Version/scope: ** Reference knowledge and noncanonical deterministic compiler candidate. See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**Source-linked medical knowledge, with explicit semantic and evidence boundaries.**

Pathos is the medical knowledge reference in the Klinik–Kristal ecosystem. It is designed to organize human diseases, disorders, syndromes, phenotypes and related evidence while preserving the authority, version and provenance of each source. Klinik consumes Pathos as a read-only reference; patient-specific work belongs to Klinik, not Pathos.

## Current status

Pathos has a working private source-intake and alignment compiler, a v11-shaped staging rehearsal and a local medical evidence read model. It is an Arketype v11-ready workspace using Authoring Kit 4.0.0-draft.4. Strict v11 is not enabled in the compiler; canonical identity and artifact admission remain pending. The current read model is for simulation and review, not clinical use.

| Component | Purpose |
| --- | --- |
| Compiler | Preserve source records, normalize known identifier syntax, prepare mappings and semantic candidates for review. |
| Staging | Rehearse a language-neutral graph and candidate identities against pinned contracts. |
| Medical | Build and query a private, read-only evidence index for a source key or feature. |
| Klinik | Present the reference in a separate simulation environment. |

## Read the wiki

- [Architecture](Architecture) — the component boundaries and flow of information.
- [Repository and workspace](Repository-and-Workspace) — code, external data and companion repositories.
- [Source intake and provenance](Source-Intake-and-Provenance) — what enters the pipeline.
- [Semantic model and compiler](Semantic-Model-and-Compiler) — how alignment and native authoring differ.
- [Staging and medical read model](Staging-and-Medical-Read-Model) — working local data products.
- [Klinik integration](Klinik-Integration) — consumption and responsibilities.
- [Getting started](Getting-Started) — safe local commands.
- [Validation and roadmap](Validation-and-Roadmap) — evidence, limits and remaining work.
- [Governance and publication](Governance-and-Publication) — source rights, privacy and release boundaries.

Pathos is intended to become a reusable public knowledge Kristal. That objective is not a declaration that the current data or semantic candidates are public, admitted or clinically validated.
