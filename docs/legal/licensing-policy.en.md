# Open Syllabi Licensing Policy

## Purpose

This document explains the recommended licensing structure for Open Syllabi as an open, technology-based global education foundation.

The goal is to maximize:

- adoption by institutions
- collaboration with companies and nonprofits
- openness of the canonical standard layer
- protection of foundation identity and trust
- legal clarity around third-party source materials

## Recommended license stack

### 1. Code

- License: `Apache-2.0`
- Why: permissive, commercial-friendly, patent-aware, and well suited to open infrastructure projects

### 2. Documentation and standards specifications

- License: `CC BY 4.0`
- Why: broad reuse with attribution, good fit for policy, specifications, and educational reference materials

### 3. Canonical datasets and exports

- License: `CC BY 4.0`
- Why: open reuse with attribution, lower friction than database share-alike licenses for global institutional adoption

### 4. Optional public-domain subset

- License: `CC0`, only when explicitly declared for limited low-risk metadata
- Examples: public identifiers, tiny interoperability code lists, narrow machine utility fields

### 5. Trademarks and foundation identity

- Status: reserved
- Mechanism: separate trademark policy, not open-licensed by default

### 6. Third-party source materials

- Status: retain original terms
- Rule: never imply that source documents are relicensed just because they are referenced, indexed, or normalized in Open Syllabi

## Why this combination fits the project

Open Syllabi is not only a software repository. It is likely to become:

- an open-source software stack
- a public standards body or standards publisher
- a structured data platform
- a foundation with reputation and trust obligations

Because of that, a single license for everything would create avoidable ambiguity.

## What we are deliberately not doing by default

### No `AGPL` by default

AGPL can be useful for forcing network-deployed software modifications to remain open, but it can also raise adoption barriers for institutions and companies that might otherwise participate.

### No `CC BY-NC` by default

Noncommercial restrictions are often too ambiguous for schools, publishers, training companies, and partner ecosystems.

### No blanket relicensing of source materials

The project may ingest or reference official curriculum documents and private or public educational materials with mixed terms. Those rights remain source-specific.

## Operating guidance

- keep authored code, docs, data, and source materials clearly separated
- attach provenance and rights metadata to source-derived records
- reserve marks, logos, and future certification signals
- use explicit exceptions when a subset is `CC0`
- document any dataset-specific deviations at release time

## Repository files

This policy is implemented through:

- `/Users/eunkyolee/Documents/syllabi/LICENSE-CODE`
- `/Users/eunkyolee/Documents/syllabi/LICENSE-DOCS`
- `/Users/eunkyolee/Documents/syllabi/LICENSE-DATA`
- `/Users/eunkyolee/Documents/syllabi/NOTICE`
- `/Users/eunkyolee/Documents/syllabi/TRADEMARKS.md`
- `/Users/eunkyolee/Documents/syllabi/THIRD_PARTY_SOURCES.md`

## Public repository use

This policy defines the default licensing and rights boundaries for the public Open Syllabi repository.
