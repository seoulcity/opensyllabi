# Open Syllabi Architecture Plan

## Purpose

Open Syllabi is not planned as a passive repository of collected curriculum documents. It is planned as a standards-editing and standards-publishing system that uses collected documents only as evidence.

The platform should support:

- educational institutions
- companies
- learning communities
- nonprofits and public agencies

The system should remain lean at the start, but it must scale into an open standards infrastructure.

## Core product stance

The project should separate four layers:

1. `Evidence layer`
   Raw syllabus, curriculum, framework, course, policy, and standards documents.
2. `Observation layer`
   Extracted claims from sources, still source-bound.
3. `Canonical standard layer`
   Editorially maintained graph of content, practices, performance expectations, progression, and evidence.
4. `Publication layer`
   Public standard docs, exports, APIs, snapshots, mappings, and change logs.

## Recommended repository layout

```text
docs/
  README.md
  planning/
    open-syllabi-architecture.en.md
    open-syllabi-architecture.ko.md
    canonical-standard-graph.en.md
    canonical-standard-graph.ko.md
    localization-strategy.en.md
    localization-strategy.ko.md

knowledge-base/
  README.en.md
  README.ko.md
  raw/
    README.en.md
    README.ko.md
  schema/
    README.en.md
    README.ko.md
  wiki/
    README.en.md
    README.ko.md
  runs/
    README.en.md
    README.ko.md
  exports/
    README.en.md
    README.ko.md
```

## Why two top-level spaces

### `docs/`

This is the stable planning space for people:

- product intent
- ontology decisions
- governance
- language policy
- publication model

### `knowledge-base/`

This is the operational space for the agentic index:

- raw source inputs
- schema and extraction rules
- compiled wiki pages
- run logs and reviewable outputs
- exported deliverables

This follows the spirit of Karpathy's LLM Wiki pattern: raw sources remain immutable, while the LLM compiles and maintains a structured knowledge layer instead of rediscovering everything at query time. The core idea is cumulative knowledge, not repeated retrieval. [REF-KARPATHY-LLM-WIKI](../references/bibliography.en.md#ref-karpathy-llm-wiki)

## Canonical database implications

The repository structure should map cleanly to the future system architecture:

- `raw/` -> object storage source of truth for documents
- `schema/` -> controlled extraction and ontology definitions
- `wiki/` -> compiled markdown knowledge layer
- `runs/` -> provenance and execution trace
- `exports/` -> public publication artifacts

The actual canonical database should still live in a relational core, with the markdown wiki as a compiled and inspectable surface rather than the authoritative database itself.

## Design principles

- Evidence is immutable.
- Canonical standards are editorial.
- Every canonical node must have provenance.
- Performance expectations are the center of the graph.
- Content and practice are basis sets, not the final unit.
- Progression and assessment must be first-class, not attached later.
- Design support guidance belongs in an overlay, not in the canonical node definition.

## Operating loop

The system should use this loop:

1. Collect
2. Ingest
3. Extract
4. Normalize
5. Propose canonical structures
6. Review
7. Publish
8. Re-map new evidence back to the canonical graph

This makes the knowledge base cumulative and reviewable, instead of answer-only.

## Short-term deliverables

- a first canonical ontology draft
- a first domain-specific standard graph draft
- a bilingual documentation policy
- an agentic index workspace structure
- a future-ready markdown convention for compiled pages

## Medium-term deliverables

- canonical graph database
- structured evidence extraction pipeline
- public standard publishing pipeline
- export formats such as JSON, CSV, Parquet, and CASE-compatible mappings [REF-1EDTECH-CASE](../references/bibliography.en.md#ref-1edtech-case)

## Long-term vision

Open Syllabi should become an open, evidence-grounded, versioned standards graph that different institutions can map to, fork, extend, and publish against.

## References used in this document

- [REF-KARPATHY-LLM-WIKI](../references/bibliography.en.md#ref-karpathy-llm-wiki)
- [REF-1EDTECH-CASE](../references/bibliography.en.md#ref-1edtech-case)
