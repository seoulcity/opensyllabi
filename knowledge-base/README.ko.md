# Open Syllabi 지식베이스 작업공간

이 디렉토리는 에이전틱 인덱스를 운영하는 작업공간이다.

기본 철학은 Karpathy식 패턴을 따른다.

- raw source는 immutable하게 유지한다
- LLM이 raw source를 읽고 구조화된 지식을 컴파일한다
- markdown 기반의 지속적인 지식층을 유지한다
- 질의 때마다 다시 찾는 대신 지식을 누적한다 [REF-KARPATHY-LLM-WIKI](../docs/references/bibliography.ko.md#ref-karpathy-llm-wiki)

## 디렉토리 역할

- `raw/`: 변경하지 않는 원문 자료
- `schema/`: 추출 규칙, 온톨로지 메모, canonical 필드 정의
- `wiki/`: 에이전트가 작성/유지하는 compiled markdown 페이지
- `runs/`: 실행 로그, 리뷰 패킷, intermediate 산출물
- `exports/`: canonical decision 이후 외부 발행용 결과물

## 중요한 원칙

이 디렉토리는 authoritative canonical database가 아니다.

이곳은 다음을 지원하는 compiled and inspectable operational layer이다.

- extraction
- synthesis
- contradiction detection
- proposal generation
- review preparation
- publication packaging

## 이 문서에서 사용한 참고문헌

- [REF-KARPATHY-LLM-WIKI](../docs/references/bibliography.ko.md#ref-karpathy-llm-wiki)
