# Canonical Standard Graph Skeleton

## Recommendation in one sentence

Use a `performance-first canonical graph`, where the central node is a performance expectation or learning outcome, and content, practice, progression, and evidence are attached as structured components.

## Why this skeleton

Recent curriculum and instructional design directions converge on the idea that curriculum should not be represented as content lists alone.

- NGSS centers assessable `performance expectations` and connects them to disciplinary core ideas, practices, and crosscutting concepts. [REF-NGSS-STRUCTURE](../references/bibliography.en.md#ref-ngss-structure) [REF-NGSS-PE](../references/bibliography.en.md#ref-ngss-pe)
- Taiwan separates `Learning Performance` and `Learning Contents` under a shared competency structure. [REF-TW-NAER-GENERAL](../references/bibliography.en.md#ref-tw-naer-general) [REF-TW-NAER-ENGLISH-GUIDELINE](../references/bibliography.en.md#ref-tw-naer-english-guideline)
- Australia separates `Content Descriptions` and `Achievement Standards`. [REF-AU-CONTENT-ELEMENTS](../references/bibliography.en.md#ref-au-content-elements) [REF-AU-SHAPE](../references/bibliography.en.md#ref-au-shape)
- Korea often frames curriculum through `knowledge-understanding`, `process-skill`, and `value-attitude`, and commonly indexes subject materials around `content structure and achievement standards` plus `teaching-learning and assessment`. [REF-KR-MOE-2022](../references/bibliography.en.md#ref-kr-moe-2022) [REF-KR-NCIC-INVENTORY](../references/bibliography.en.md#ref-kr-ncic-inventory)
- UNESCO-IBE stresses alignment among curriculum, pedagogy, assessment, teacher development, and governance. [REF-UNESCO-IBE-ALIGNMENT](../references/bibliography.en.md#ref-unesco-ibe-alignment)
- UDL 3.0 reframes design around learner agency, identity, access, representation, and expression, but these are best treated as design overlays rather than the core canonical node. [REF-CAST-UDL-3](../references/bibliography.en.md#ref-cast-udl-3)
- OECD Learning Compass 2030 is also a useful background frame because it treats future learning in terms of knowledge, skills, attitudes, values, agency, and well-being. [REF-OECD-LEARNING-COMPASS](../references/bibliography.en.md#ref-oecd-learning-compass)

## Canonical graph backbone

### 1. Content Graph

Purpose:

- represent what the learning is about
- stabilize domain meaning across institutions

Recommended node types:

- `ContentDomain`
- `BigIdea`
- `Concept`
- `Topic`

### 2. Practice Graph

Purpose:

- represent what learners do
- capture transferable performance dimensions

Recommended node types:

- `PracticeCluster`
- `Practice`
- `Subskill`

Examples:

- interpret evidence
- model systems
- construct explanations
- communicate findings
- collaborate on production

### 3. Performance Graph

Purpose:

- serve as the central canonical unit
- bind content and practice into an assessable statement

Recommended node type:

- `PerformanceNode`

Canonical pattern:

`At [level], the learner can [practice] using [content] in [context], with evidence of [quality].`

### 4. Progression Graph

Purpose:

- describe increasingly sophisticated learning
- avoid grade-only representations

Recommended node types:

- `ProgressionFramework`
- `ProgressionLevel`

Suggested generic continuum:

- `emergent`
- `foundational`
- `applied`
- `strategic`
- `transfer`

### 5. Evidence and Assessment Graph

Purpose:

- define how the standard can be observed
- connect canonical statements to assessment design

Recommended node types:

- `EvidenceType`
- `AssessmentTask`
- `AssessmentCriterion`
- `ObservableIndicator`

## Overlay graphs

### 6. Disposition / Values Overlay

Recommended node types:

- `Disposition`
- `Value`
- `Attitude`

Examples:

- curiosity
- responsibility
- ethical awareness
- persistence
- collaboration disposition

### 7. Design Support Overlay

Recommended node types:

- `DesignSupport`
- `AccessibilitySupport`
- `UDLPattern`
- `LanguageSupport`

These should not define the canonical standard itself. They should support implementation of it.

## Minimum edge set

- `PART_OF`
- `PREREQUISITE_OF`
- `USES_PRACTICE`
- `ACTS_ON_CONCEPT`
- `AT_LEVEL`
- `EVIDENCED_BY`
- `ASSESSED_WITH`
- `CULTIVATES_DISPOSITION`
- `SUPPORTED_BY`
- `ALIGNED_TO_EXTERNAL_FRAMEWORK`
- `DERIVED_FROM_EVIDENCE`

## Practical interpretation

Do not make `Content` or `Competency` the top-level canonical unit.

Instead:

- Content graph = semantic base
- Practice graph = performance base
- Performance graph = canonical standard layer
- Progression graph = developmental structure
- Evidence graph = validation layer
- Overlay graphs = implementation support

This structure is expressive enough for school curriculum, higher education syllabi, corporate learning frameworks, and open learning communities.

## References used in this document

- [REF-NGSS-STRUCTURE](../references/bibliography.en.md#ref-ngss-structure)
- [REF-NGSS-PE](../references/bibliography.en.md#ref-ngss-pe)
- [REF-TW-NAER-GENERAL](../references/bibliography.en.md#ref-tw-naer-general)
- [REF-TW-NAER-ENGLISH-GUIDELINE](../references/bibliography.en.md#ref-tw-naer-english-guideline)
- [REF-AU-CONTENT-ELEMENTS](../references/bibliography.en.md#ref-au-content-elements)
- [REF-AU-SHAPE](../references/bibliography.en.md#ref-au-shape)
- [REF-KR-MOE-2022](../references/bibliography.en.md#ref-kr-moe-2022)
- [REF-KR-NCIC-INVENTORY](../references/bibliography.en.md#ref-kr-ncic-inventory)
- [REF-UNESCO-IBE-ALIGNMENT](../references/bibliography.en.md#ref-unesco-ibe-alignment)
- [REF-CAST-UDL-3](../references/bibliography.en.md#ref-cast-udl-3)
- [REF-OECD-LEARNING-COMPASS](../references/bibliography.en.md#ref-oecd-learning-compass)
