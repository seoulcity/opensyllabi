# 캐노니컬 표준 그래프 핵심 골격

## 한 문장 제안

캐노니컬 표준 그래프는 `performance-first canonical graph`로 설계하고, 중심 노드는 `학습성과 또는 수행기대(Performance Expectation)`로 두며, 내용, 수행, 발달, 평가를 그 주변에 구조적으로 연결하는 방식이 가장 적합하다.

## 왜 이 골격이 좋은가

최근 교육과정 및 교수학습 설계 흐름은 단순한 내용 목록 중심 구조에서 벗어나고 있다.

- NGSS는 assessable unit으로 `performance expectation`을 두고, 이를 core ideas, practices, crosscutting concepts와 결합한다. [REF-NGSS-STRUCTURE](../references/bibliography.ko.md#ref-ngss-structure) [REF-NGSS-PE](../references/bibliography.ko.md#ref-ngss-pe)
- 대만은 하나의 역량 구조 아래 `Learning Performance`와 `Learning Contents`를 분리한다. [REF-TW-NAER-GENERAL](../references/bibliography.ko.md#ref-tw-naer-general) [REF-TW-NAER-ENGLISH-GUIDELINE](../references/bibliography.ko.md#ref-tw-naer-english-guideline)
- 호주는 `Content Descriptions`와 `Achievement Standards`를 구분한다. [REF-AU-CONTENT-ELEMENTS](../references/bibliography.ko.md#ref-au-content-elements) [REF-AU-SHAPE](../references/bibliography.ko.md#ref-au-shape)
- 한국은 `지식·이해`, `과정·기능`, `가치·태도` 틀을 자주 사용하고, 교과 문서를 `내용 체계 및 성취기준`, `교수·학습 및 평가` 축으로 색인하는 경우가 많다. [REF-KR-MOE-2022](../references/bibliography.ko.md#ref-kr-moe-2022) [REF-KR-NCIC-INVENTORY](../references/bibliography.ko.md#ref-kr-ncic-inventory)
- UNESCO-IBE는 curriculum, pedagogy, assessment, teacher development, governance의 정렬을 강조한다. [REF-UNESCO-IBE-ALIGNMENT](../references/bibliography.ko.md#ref-unesco-ibe-alignment)
- UDL 3.0은 learner agency, identity, access, representation, action-expression을 강조하지만, 이것은 canonical 표준 본체보다 design overlay로 두는 것이 적절하다. [REF-CAST-UDL-3](../references/bibliography.ko.md#ref-cast-udl-3)
- OECD Learning Compass 2030은 미래 학습을 knowledge, skills, attitudes, values, agency, well-being 축으로 본다는 점에서 배경 프레임으로 유용하다. [REF-OECD-LEARNING-COMPASS](../references/bibliography.ko.md#ref-oecd-learning-compass)

## 캐노니컬 그래프의 중심 뼈대

### 1. Content Graph

목적:

- 학습이 무엇에 관한 것인지 표현
- 기관 간 의미를 안정적으로 유지

권장 노드 타입:

- `ContentDomain`
- `BigIdea`
- `Concept`
- `Topic`

### 2. Practice Graph

목적:

- 학습자가 무엇을 하는지 표현
- 전이 가능한 수행 차원을 구조화

권장 노드 타입:

- `PracticeCluster`
- `Practice`
- `Subskill`

예시:

- 근거 해석하기
- 시스템 모델링하기
- 설명 구성하기
- 결과 소통하기
- 협업 산출물 만들기

### 3. Performance Graph

목적:

- 캐노니컬 표준의 중심 단위
- 내용과 수행을 평가 가능한 진술로 결합

권장 노드 타입:

- `PerformanceNode`

표준 문장 패턴:

`At [level], the learner can [practice] using [content] in [context], with evidence of [quality].`

### 4. Progression Graph

목적:

- 학습이 더 정교해지는 경로를 설명
- 단순 학년 표기를 넘는 발달 구조 제공

권장 노드 타입:

- `ProgressionFramework`
- `ProgressionLevel`

권장 공통 단계 예시:

- `emergent`
- `foundational`
- `applied`
- `strategic`
- `transfer`

### 5. Evidence / Assessment Graph

목적:

- 표준이 어떤 증거로 관찰되는지 정의
- 평가 설계와 연결

권장 노드 타입:

- `EvidenceType`
- `AssessmentTask`
- `AssessmentCriterion`
- `ObservableIndicator`

## 오버레이 그래프

### 6. Disposition / Values Overlay

권장 노드 타입:

- `Disposition`
- `Value`
- `Attitude`

예시:

- 호기심
- 책임감
- 윤리 의식
- 지속성
- 협업 성향

### 7. Design Support Overlay

권장 노드 타입:

- `DesignSupport`
- `AccessibilitySupport`
- `UDLPattern`
- `LanguageSupport`

이 레이어는 canonical standard 자체를 정의하는 것이 아니라, 그 구현을 지원하는 역할을 한다.

## 최소 엣지 세트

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

## 실무적 해석

`Content`나 `Competency`를 최상위 캐노니컬 단위로 두지 않는다.

대신:

- Content graph = 의미론적 기반
- Practice graph = 수행 기반
- Performance graph = 캐노니컬 표준 레이어
- Progression graph = 발달 구조
- Evidence graph = 검증 레이어
- Overlay graphs = 구현 지원 레이어

이 구조는 학교 교육과정, 대학 syllabus, 기업 러닝 프레임워크, 개방형 학습 커뮤니티를 모두 수용할 수 있을 정도로 충분히 유연하다.

## 이 문서에서 사용한 참고문헌

- [REF-NGSS-STRUCTURE](../references/bibliography.ko.md#ref-ngss-structure)
- [REF-NGSS-PE](../references/bibliography.ko.md#ref-ngss-pe)
- [REF-TW-NAER-GENERAL](../references/bibliography.ko.md#ref-tw-naer-general)
- [REF-TW-NAER-ENGLISH-GUIDELINE](../references/bibliography.ko.md#ref-tw-naer-english-guideline)
- [REF-AU-CONTENT-ELEMENTS](../references/bibliography.ko.md#ref-au-content-elements)
- [REF-AU-SHAPE](../references/bibliography.ko.md#ref-au-shape)
- [REF-KR-MOE-2022](../references/bibliography.ko.md#ref-kr-moe-2022)
- [REF-KR-NCIC-INVENTORY](../references/bibliography.ko.md#ref-kr-ncic-inventory)
- [REF-UNESCO-IBE-ALIGNMENT](../references/bibliography.ko.md#ref-unesco-ibe-alignment)
- [REF-CAST-UDL-3](../references/bibliography.ko.md#ref-cast-udl-3)
- [REF-OECD-LEARNING-COMPASS](../references/bibliography.ko.md#ref-oecd-learning-compass)
