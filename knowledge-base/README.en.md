# Open Syllabi Knowledge Base

This directory is the operational workspace for the agentic index.

It follows a Karpathy-style pattern:

- keep raw sources immutable
- let the LLM compile structured knowledge from them
- maintain a persistent markdown knowledge layer
- accumulate knowledge over time instead of rediscovering it for every query [REF-KARPATHY-LLM-WIKI](../docs/references/bibliography.en.md#ref-karpathy-llm-wiki)

## Directory roles

- `raw/`: immutable source materials
- `schema/`: extraction rules, ontology notes, canonical field specs
- `wiki/`: compiled markdown pages written and maintained by agents
- `runs/`: execution logs, review packets, intermediate outputs
- `exports/`: publishable outputs derived from canonical decisions

## Important rule

This directory is not the authoritative canonical database.

It is the compiled and inspectable operational layer that supports:

- extraction
- synthesis
- contradiction detection
- proposal generation
- review preparation
- publication packaging

## Reference used in this document

- [REF-KARPATHY-LLM-WIKI](../docs/references/bibliography.en.md#ref-karpathy-llm-wiki)
