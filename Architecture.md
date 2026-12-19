# Architecture

Pathos separates source authority, semantic authoring and derived consumption. The distinction is essential: a successful import or a queryable database is not an admitted knowledge graph.

## Data flow

```mermaid
flowchart TD
  S[Versioned medical sources] --> I[Private source intake]
  I --> C[Alignment candidates]
  W[Existing Wikidata claims] --> C
  C --> R[Identity and relation review]
  R -. explicit future admission .-> K[Native Kristal canonical artifacts]
  C --> T[Private staging rehearsal]
  T --> M[Medical evidence read model]
  M --> A[Klinik read-only review]
  K -. future qualified materializations .-> A
```

The diagram describes logical responsibilities, not a single executable end-to-end build. The existing Staging 01 release additionally requires prepared layered, identity-overlay and scope inputs. A fresh compiler run alone does not reproduce that release.

## Ownership

| Layer | Responsibility |
| --- | --- |
| Original publishers | Source records, classification semantics and release terms. |
| Pathos | Its own reviewed, source-linked assertions and logical contracts; private preparation and derived medical indexes. |
| Kristal Framework / Authoring Kit | Native logical contracts, schemas and authorized registration mechanisms. |
| diK | Lexical layers and multilingual resolution; not semantic identity ownership. |
| Klinik | Patient-specific observations, private reasoning, decision policies and audit. |
| Konstellation | Visualization and derived navigation, not medical authority. |
| Klinik-Pathos-Diag | Engineering diagnostics across the environment; not medical qualification. |

## Canonical versus derived

The future canonical state consists of admitted identities, typed graph, external crosswalks, lexical catalogue and source-linked assertions under the native Framework contracts. The compiler's canonical index is currently empty.

Private source indexes, staging proposals, SQLite databases, search results, navigation trees and AI-generated proposals are derived. Rebuilding or hosting these products does not authorize identity admission, clinical use or synchronization of canonical state.

See [Semantic model and compiler](Semantic-Model-and-Compiler) and [Governance and publication](Governance-and-Publication).
