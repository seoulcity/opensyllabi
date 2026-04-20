# Open Syllabi Docs

This repository uses two parallel documentation spaces:

- `docs/`: human-authored planning and architecture documents
- `knowledge-base/`: Karpathy-style agentic knowledge-base workspace for raw sources, compiled wiki pages, schemas, and run outputs

Reference policy:

- research-backed planning documents use stable reference keys such as `REF-NGSS-STRUCTURE`
- full source details live under `docs/references/`
- English and Korean documents reuse the same reference keys so citations remain stable across languages

Language policy:

- Canonical planning documents are maintained as separate files:
  - `*.en.md` for English
  - `*.ko.md` for Korean
- We do **not** mix both languages in a single long specification file.
- This keeps diffs smaller, review cleaner, links stable, and future automation easier.

Recommended reading order:

1. [Architecture EN](./planning/open-syllabi-architecture.en.md)
2. [Architecture KO](./planning/open-syllabi-architecture.ko.md)
3. [Canonical Graph EN](./planning/canonical-standard-graph.en.md)
4. [Canonical Graph KO](./planning/canonical-standard-graph.ko.md)
5. [Localization Strategy EN](./planning/localization-strategy.en.md)
6. [Localization Strategy KO](./planning/localization-strategy.ko.md)
7. [Licensing Policy EN](./legal/licensing-policy.en.md)
8. [Licensing Policy KO](./legal/licensing-policy.ko.md)
9. [Reference Guide](./references/README.md)
10. [Bibliography EN](./references/bibliography.en.md)
11. [Bibliography KO](./references/bibliography.ko.md)
12. [Current Reference Map EN](./references/current-doc-set.en.md)
13. [Current Reference Map KO](./references/current-doc-set.ko.md)
14. [Unused Research Archive EN](./references/unused-research-archive.en.md)
15. [Unused Research Archive KO](./references/unused-research-archive.ko.md)
16. [Knowledge Base EN](../knowledge-base/README.en.md)
17. [Knowledge Base KO](../knowledge-base/README.ko.md)
