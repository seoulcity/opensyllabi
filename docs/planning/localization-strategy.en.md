# Documentation Localization Strategy

## Decision

Use separate files for English and Korean.

## Why not one bilingual file

Single-file bilingual specs are attractive early on, but they create long-term problems:

- large diffs
- hard review history
- unstable anchors
- more merge conflicts
- difficult machine processing
- translation drift hidden inside one document

## Recommended convention

- `filename.en.md`
- `filename.ko.md`

Examples:

- `canonical-standard-graph.en.md`
- `canonical-standard-graph.ko.md`

## Translation workflow

1. Write or update the primary source file.
2. Create a translation task.
3. Update the paired language file.
4. Add a short metadata block at the top when the system matures:

```md
---
doc_id: canonical-standard-graph
lang: en
source_of_truth: en
last_translation_review: 2026-04-20
---
```

## Source-of-truth rule

For planning documents, choose one language as the drafting source of truth per document revision. The paired language file is then updated intentionally.

Recommended starting rule:

- draft in English for architecture and ontology docs
- maintain Korean parity immediately after each major revision

If the primary working language of the team later becomes Korean, this can be flipped, but the paired-file strategy should remain.

## Exceptions

Short navigational files may be bilingual if they are intentionally concise, such as:

- repository landing pages
- quick-start notes
- one-paragraph directory descriptions

Long-form specifications should remain split by language.

## Reference status

This document is primarily a project operating policy, not a literature summary. It intentionally uses internal rationale rather than external research citations.
