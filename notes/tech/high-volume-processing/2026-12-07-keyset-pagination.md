# 키셋 페이지네이션(Keyset Pagination): OFFSET 없이 큰 테이블을 끝까지 나눠 조회하기

> 분류: 기술 › 대용량 처리 · 작성: 2026-12-07 · 실린 노트: [2026-12-07](../../../daily/2026-12-07.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 마지막으로 조회한 행의 정렬 키 값보다 뒤에 오는 행만 조건으로 설정해 다음 페이지를 조회하는 방식입니다.

## 1. 왜 필요한가

주문 내역 1,000만 행을 100행씩 나눠 내보내는 정기 작업이 있다고 가정합니다.

LIMIT 100 OFFSET n 으로 조회하면 처음 몇 페이지는 빠르지만 뒤로 갈수록 한 페이지를 조회하는 시간이 계속 늘어납니다.

PostgreSQL 공식 문서는 OFFSET 으로 건너뛴 행도 서버 안에서 모두 계산해야 하므로 큰 OFFSET 은 비효율적일 수 있다고 적고 있습니다.

즉 900만 번째 행부터 100행을 조회하려면 DB 가 앞의 900만 행을 정렬 순서대로 읽은 뒤 버리게 됩니다.

조회하는 도중 새 행이 들어오거나 지워지면 같은 행이 두 번 나오거나 어떤 행은 한 번도 나오지 않는 문제도 함께 생깁니다.

## 2. 동작 원리

키셋 페이지네이션은 탐색 방식(Seek Method)이라고도 부르며, 위치 번호 대신 마지막으로 조회한 행의 정렬 키 값을 다음 요청의 조건으로 씁니다.

첫 페이지는 ORDER BY created_at, id LIMIT 100 으로 조회하고, 마지막 행의 (created_at, id) 값을 기억합니다.

다음 페이지는 WHERE (created_at, id) > (마지막 created_at, 마지막 id) 조건을 붙여 같은 정렬과 LIMIT 으로 조회합니다.

PostgreSQL 의 행 생성자 비교(Row Constructor Comparison)는 왼쪽 원소부터 비교하다가 처음 다른 쌍에서 결과를 정하므로, 이 조건은 created_at 이 더 큰 행, 또는 created_at 이 같으면서 id 가 더 큰 행을 뜻합니다.

(created_at, id) 순서의 B-트리 인덱스(B-tree Index)가 있으면 DB 는 인덱스에서 시작 위치를 바로 찾아 100행만 읽으므로, 몇 번째 페이지든 읽는 양이 거의 같습니다.

예시 수치로, 1,000만 행 테이블의 마지막 페이지를 OFFSET 으로 조회하면 약 1,000만 행을 거치지만 키셋으로 조회하면 인덱스 탐색 한 번과 100행만 거칩니다.

## 3. 예시 장면

가상의 쇼핑몰이 매일 새벽 2시에 전체 주문 내역을 데이터 창고로 내보내는 정기 작업을 돌립니다.

처음에는 OFFSET 방식으로 짰고, 주문이 300만 행일 때는 20분 만에 끝났습니다.

주문이 1,200만 행으로 늘자 뒤쪽 페이지 한 번이 수 초씩 걸리면서 작업이 오전 업무 시간까지 이어졌고, 그동안 DB CPU 가 높게 유지되었습니다.

작업을 (created_at, id) 키셋 방식으로 바꾸자 페이지마다 조회하는 시간이 처음부터 끝까지 거의 일정해졌습니다.

중간에 작업이 죽어도 마지막으로 처리한 (created_at, id) 를 저장해 두었기 때문에 그 지점부터 다시 시작할 수 있었습니다.

## 4. 실무에서 확인할 점

PostgreSQL 에서 EXPLAIN (ANALYZE, BUFFERS) 로 페이지 질의를 돌려, 뒤쪽 페이지에서 읽은 행 수와 버퍼 수가 앞쪽 페이지와 같은지 확인합니다.

pg_stat_statements 에서 OFFSET 이 들어간 질의의 평균 실행 시간이 테이블 크기에 따라 늘고 있는지 확인합니다.

정렬 키에 고유한 열(보통 기본 키 id)을 마지막 동점 해소 열(Tie-breaker Column)로 붙이고, 인덱스 열 순서를 ORDER BY 순서와 맞춥니다.

Spring Boot 의 배치나 API 에서는 다음 조회에 쓸 커서(Cursor)를 마지막 행의 정렬 키 값으로 만들고, API 라면 클라이언트에 페이지 번호 대신 이 커서를 돌려줍니다.

서버 여러 대가 같은 내보내기 작업을 나눠 맡는다면 키 범위로 구간을 나누고, 구간별 마지막 처리 키를 DB 나 Redis 같은 공유 저장소에 저장해 재시작 지점으로 씁니다.

## 5. 흔한 함정

created_at 처럼 값이 겹칠 수 있는 열 하나만 정렬 키로 쓰면, 같은 시각에 들어온 행이 페이지 경계에서 누락되거나 두 번 나옵니다.

정렬 방향이 섞인 경우(created_at DESC, id ASC)에는 행 생성자 비교를 그대로 쓸 수 없으므로 조건을 OR 로 풀어 쓰고 ORDER BY 와 같은 방향 조합(created_at DESC, id ASC)의 인덱스를 만들어야 합니다.

정렬 키에 NULL 이 들어 있으면 행 비교 결과가 알 수 없음(NULL)이 되어 그 행들이 조용히 누락될 수 있으므로, 정렬 키는 NOT NULL 열로 고릅니다.

키셋 방식은 임의의 페이지 번호로 바로 이동할 수 없으므로, 화면에 페이지 번호 목록이 꼭 필요한 곳에는 맞지 않습니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 키셋 페이지네이션(Keyset Pagination) | 마지막으로 조회한 행의 정렬 키 값보다 뒤에 오는 행만 조건으로 설정해 다음 페이지를 조회하는 방식입니다. |
| 오프셋(OFFSET) | 결과의 앞쪽 n개 행을 건너뛰라는 SQL 절이며, 건너뛴 행도 DB 가 정렬 순서대로 모두 읽어야 합니다. |
| 행 생성자 비교(Row Constructor Comparison) | (a, b) > (c, d) 처럼 여러 값을 왼쪽부터 차례로 비교하다가 처음으로 다른 쌍에서 결과를 정하는 PostgreSQL 의 비교 방식입니다. |
| 동점 해소 열(Tie-breaker Column) | 정렬 키 값이 같은 행들의 순서를 하나로 정하기 위해 정렬 끝에 붙이는 고유한 열입니다. |
| B-트리 인덱스(B-tree Index) | 값을 정렬된 상태로 저장해 특정 값의 위치를 빠르게 찾고 그 뒤를 순서대로 읽게 해 주는 인덱스 구조입니다. |
| 커서(Cursor) | API 에서 클라이언트가 다음 페이지를 요청할 때 전달하는 위치 표시 값이며, 키셋 방식에서는 직전 페이지 마지막 행의 정렬 키 값입니다. |
| pg_stat_statements | PostgreSQL 에서 질의별 실행 횟수와 평균 실행 시간을 모아 보여 주는 확장입니다. |

## 더 읽을 자료

1. [PostgreSQL 문서: LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
2. [PostgreSQL 문서: Row Constructor Comparison](https://www.postgresql.org/docs/current/functions-comparisons.html)
3. [Markus Winand, Use The Index, Luke: No Offset](https://use-the-index-luke.com/no-offset)
4. [GitLab 개발 문서: Pagination performance guidelines](https://docs.gitlab.com/development/database/pagination_performance_guidelines/)
