# 요구사항 명세서 - cache-stampede-lab 첫 설계 문서

1. 목표, 대상: 새 저장소 cache-labs/cache-stampede-lab 의 README.md(출발점, 문제를 둘로 나누기, 처음 생각, 베이스라인, 견줄 방식, 잴 것, 시나리오, 진행 순서)를 쓴다. 코드와 측정은 이번 범위가 아니다.
2. 경계, 불변식: 측정하지 않은 것을 결과처럼 적지 않는다. 가설은 가설로, 저장소 밖 개념은 [일반 지식 - 확인 필요]로 표시한다. 합격 기준 수치는 ADR에서 정한다. 금지문자 0.
3. 기준소스: cache-consistency-lab README(부하 값의 출처), cache-labs의 spring-cache-lab과 cache-split-lab README(겹치지 않게), 2026-11-30 사용자 진술.
4. 금지영역: 다른 저장소의 파일(cache-consistency-lab의 README와 브랜치 포함), lab/README.md. 회사 이름과 면접관에 관한 내용을 공개 문서에 적지 않는다.
5. 검증 방법: 금지문자 grep, 부하 값(핫 키 만료 순간 10,000건, 전체 키의 30% 동시 만료)을 cache-consistency-lab README와 대조.
6. stakes: 낮음(새 문서, 실행물 없음).

자율성: auto
load-bearing 가정: 조회 API 하나와 Redis 한 대로 만료 순간의 DB 조회 봉우리를 재현할 수 있다(첫 구현에서 확인한다).
기본으로 정한 것: 저장소 이름 cache-stampede-lab, 묶음은 cache-labs. 스택은 Kotlin, Spring Boot, Redis, Caffeine, PostgreSQL 16, k6. 부하 값은 cache-consistency-lab이 제안한 값을 출발 값으로 가져오고 ADR-000에서 다시 정한다. 첫 커밋은 main에 README와 작업 기록만. GitHub 저장소 생성과 push는 사용자 확인 뒤.
