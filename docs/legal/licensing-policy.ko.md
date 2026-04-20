# Open Syllabi 라이선싱 정책

## 목적

이 문서는 Open Syllabi를 기술 기반의 글로벌 교육재단으로 성장시키기 위한 권장 라이선스 구조를 설명한다.

핵심 목표는 다음과 같다.

- 교육기관의 채택 용이성
- 기업 및 비영리 조직과의 협업 가능성
- 캐노니컬 표준 레이어의 개방성
- 재단 정체성과 신뢰의 보호
- 제3자 원천자료에 대한 법적 경계의 명확화

## 권장 라이선스 스택

### 1. 코드

- 라이선스: `Apache-2.0`
- 이유: 상업적 활용과 확산에 유리하고, 특허 조항을 포함하며, 오픈 인프라 프로젝트에 적합하다.

### 2. 문서와 표준 명세

- 라이선스: `CC BY 4.0`
- 이유: 출처표시를 전제로 폭넓은 재사용을 허용하며, 정책 문서, 스펙, 교육 참조 문서에 잘 맞는다.

### 3. 캐노니컬 데이터셋과 export

- 라이선스: `CC BY 4.0`
- 이유: 데이터베이스 share-alike 계열보다 채택 장벽이 낮아 글로벌 기관 협업에 유리하다.

### 4. 선택적 퍼블릭 도메인 서브셋

- 라이선스: 명시적으로 선언한 경우에만 `CC0`
- 예시: 공개 식별자, 아주 작은 상호운용 코드표, 제한된 기계 활용 필드

### 5. 상표와 재단 정체성

- 상태: 별도 보유
- 방식: 기본 오픈 라이선스와 분리된 상표 정책으로 관리

### 6. 제3자 원천자료

- 상태: 원 라이선스 유지
- 원칙: Open Syllabi가 참조, 색인, 정규화했다고 해서 원문이 자동 재라이선스되는 것으로 보지 않는다.

## 왜 이 조합이 프로젝트에 맞는가

Open Syllabi는 단순한 소프트웨어 저장소가 아니라 앞으로 다음을 함께 가질 가능성이 높다.

- 오픈소스 소프트웨어 스택
- 공개 표준 발행 주체
- 구조화된 데이터 플랫폼
- 신뢰와 브랜드를 가진 재단

그래서 모든 자산에 하나의 라이선스를 쓰는 방식은 오히려 불필요한 혼선을 만든다.

## 기본적으로 채택하지 않는 것

### `AGPL`을 기본으로 쓰지 않음

AGPL은 서버에서 수정본을 운영할 때도 소스 공개를 요구하는 강점이 있지만, 학교·기관·기업의 채택 장벽을 높일 수 있다.

### `CC BY-NC`를 기본으로 쓰지 않음

비영리 제한은 학교, 출판사, 연수기관, 파트너 생태계에서 해석이 불명확해지는 경우가 많다.

### 원천자료의 포괄 재라이선스를 하지 않음

공식 교육과정 문서, 대학 syllabus, 민간 교육자료는 각기 다른 저작권과 이용조건을 가질 수 있으므로 출처별로 다루어야 한다.

## 운영 원칙

- 코드, 문서, 데이터, 원천자료를 명확히 분리한다
- source-derived record에는 provenance와 rights metadata를 붙인다
- 이름, 로고, 향후 인증 체계는 별도로 보호한다
- 어떤 subset이 `CC0`인지 반드시 명시한다
- 릴리스 시점에 데이터셋별 예외를 문서화한다

## 저장소 반영 파일

이 정책은 다음 파일들로 구현된다.

- [/Users/eunkyolee/Documents/syllabi/LICENSE-CODE](/Users/eunkyolee/Documents/syllabi/LICENSE-CODE)
- [/Users/eunkyolee/Documents/syllabi/LICENSE-DOCS](/Users/eunkyolee/Documents/syllabi/LICENSE-DOCS)
- [/Users/eunkyolee/Documents/syllabi/LICENSE-DATA](/Users/eunkyolee/Documents/syllabi/LICENSE-DATA)
- [/Users/eunkyolee/Documents/syllabi/NOTICE](/Users/eunkyolee/Documents/syllabi/NOTICE)
- [/Users/eunkyolee/Documents/syllabi/TRADEMARKS.md](/Users/eunkyolee/Documents/syllabi/TRADEMARKS.md)
- [/Users/eunkyolee/Documents/syllabi/THIRD_PARTY_SOURCES.md](/Users/eunkyolee/Documents/syllabi/THIRD_PARTY_SOURCES.md)

## 공개 저장소 적용 범위

이 문서는 공개된 Open Syllabi 저장소에 적용되는 기본 라이선스와 권리 경계를 정의한다.
