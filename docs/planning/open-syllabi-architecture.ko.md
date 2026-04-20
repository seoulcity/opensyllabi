# Open Syllabi 아키텍처 계획

## 목적

Open Syllabi는 수집한 교육과정 문서를 쌓아두는 저장소가 아니라, 다양한 문서를 근거로 표준을 편집하고 발행하는 시스템을 목표로 한다.

지원 대상은 다음을 포함한다.

- 교육기관
- 기업
- 교육 커뮤니티
- 비영리 및 공공기관

초기에는 린하게 시작하되, 장기적으로는 개방형 표준 인프라로 확장될 수 있어야 한다.

## 제품의 기본 관점

프로젝트는 다음 네 개 층을 분리해야 한다.

1. `Evidence layer`
   원본 syllabus, curriculum, framework, course, policy, standards 문서
2. `Observation layer`
   원문에서 추출한 주장과 관찰값. 아직 출처 종속적임
3. `Canonical standard layer`
   내용, 수행, 학습성과, 발달, 평가를 편집적으로 관리하는 표준 그래프
4. `Publication layer`
   공개 표준 문서, export, API, 스냅샷, 매핑, 변경 이력

## 권장 리포지토리 구조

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

## 왜 최상위 공간을 둘로 나누는가

### `docs/`

사람이 읽고 합의하는 안정적인 설계 문서 공간이다.

- 제품 방향
- 온톨로지 결정
- 거버넌스
- 언어 정책
- 발행 모델

### `knowledge-base/`

Karpathy식 에이전틱 인덱스를 실제로 운영하는 공간이다.

- raw source 입력
- schema 및 추출 규칙
- compiled wiki 페이지
- 실행 로그 및 검토 산출물
- 외부 발행 결과물

이 구조는 Karpathy의 LLM Wiki 패턴을 Open Syllabi에 맞게 적용한 것이다. 핵심은 raw source는 바꾸지 않고, LLM이 구조화된 지식층을 계속 컴파일해 유지한다는 점이다. 매 질문 때마다 다시 찾는 방식이 아니라, 축적되는 지식 구조를 만든다. [REF-KARPATHY-LLM-WIKI](../references/bibliography.ko.md#ref-karpathy-llm-wiki)

## 캐노니컬 DB와의 연결

이 폴더 구조는 장차 시스템 아키텍처와 다음처럼 대응된다.

- `raw/` -> 원문 문서용 object storage
- `schema/` -> 추출 규칙과 온톨로지 정의
- `wiki/` -> 컴파일된 markdown 지식층
- `runs/` -> provenance 및 실행 기록
- `exports/` -> 공개용 산출물

단, 실제 권위 있는 캐노니컬 데이터는 여전히 관계형 DB에 두고, markdown wiki는 이를 사람이 읽고 검토할 수 있는 compiled surface로 두는 것이 좋다.

## 설계 원칙

- Evidence는 immutable해야 한다.
- Canonical standard는 editorial artifact여야 한다.
- 모든 canonical node는 provenance를 가져야 한다.
- 표준 그래프의 중심은 performance expectation이어야 한다.
- 내용과 수행은 basis set이지 최종 단위가 아니다.
- 발달과 평가는 처음부터 first-class여야 한다.
- 설계 지원 가이드는 canonical node 본체가 아니라 overlay에 둔다.

## 운영 루프

다음 순환 구조를 기본으로 한다.

1. Collect
2. Ingest
3. Extract
4. Normalize
5. Canonical proposal 생성
6. Review
7. Publish
8. 새 evidence를 canonical graph에 다시 매핑

이렇게 해야 답변만 생성하는 시스템이 아니라, 축적되고 검토 가능한 지식 기반이 된다.

## 단기 산출물

- 첫 canonical ontology 초안
- 첫 도메인 표준 그래프 초안
- 영문/국문 문서 정책
- agentic index 작업공간 구조
- compiled page용 markdown 규약

## 중기 산출물

- canonical graph database
- 구조화된 evidence extraction pipeline
- public standard publishing pipeline
- JSON, CSV, Parquet, CASE 호환 매핑 export [REF-1EDTECH-CASE](../references/bibliography.ko.md#ref-1edtech-case)

## 장기 비전

Open Syllabi는 여러 기관이 연결하고, 포크하고, 확장하고, 다시 발행할 수 있는 개방형 evidence-grounded versioned standards graph가 되어야 한다.

## 이 문서에서 사용한 참고문헌

- [REF-KARPATHY-LLM-WIKI](../references/bibliography.ko.md#ref-karpathy-llm-wiki)
- [REF-1EDTECH-CASE](../references/bibliography.ko.md#ref-1edtech-case)
