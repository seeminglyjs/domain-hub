# 트랜잭션 격리 수준(Transaction Isolation Level)과 갱신 손실(Lost Update): PostgreSQL Read Committed 에서 재고 숫자가 틀어지는 이유

> 분류: 기술 › DB · 작성: 2026-12-11 · 실린 노트: [2026-12-11](../../../daily/2026-12-11.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 트랜잭션 격리 수준은 동시에 도는 트랜잭션이 서로의 변경을 어디까지 보게 할지 정하는 규칙이며, 수준마다 막아 주는 이상 현상과 애플리케이션이 맡아야 할 일이 다릅니다.

**그날 소식과 연결**: 오늘 소식의 pg_repack_safe 는 REPEATABLE READ 같은 오래된 스냅샷 읽기를 직렬화 실패(Serialization Failure)로 바꿔 재시도하게 하므로, 격리 수준과 재시도 처리를 함께 알아야 이해할 수 있습니다.

## 1. 왜 필요한가

쇼핑몰에서 재고가 1개 남은 상품을 두 사람이 거의 동시에 주문하는 상황을 생각합니다.

두 요청은 각각 재고를 읽고 1이라는 값을 확인한 뒤, 애플리케이션에서 1을 차감한 0을 저장합니다.

두 요청 모두 오류 없이 끝나지만 실제로는 두 개가 팔렸고, 재고는 0으로 남아 한 건의 차감이 사라집니다.

이 현상을 갱신 손실(Lost Update)이라고 부르며, 트랜잭션을 썼는데도 생깁니다.

트랜잭션 격리 수준(Transaction Isolation Level)을 알아야 어떤 이상 현상을 DB 가 막아 주고 어떤 것을 코드가 막아야 하는지 판단할 수 있습니다.

## 2. 동작 원리

SQL 표준은 Read Uncommitted · Read Committed · Repeatable Read · Serializable 네 단계를 정의합니다.

PostgreSQL 의 기본 수준은 Read Committed 이며, Read Uncommitted 를 지정해도 Read Committed 와 똑같이 동작합니다.

Read Committed 에서는 문장(statement)마다 새 스냅샷을 잡으므로, 같은 트랜잭션 안에서 SELECT 를 두 번 하면 그 사이 커밋된 값이 보일 수 있습니다.

Read Committed 의 UPDATE 가 다른 트랜잭션이 먼저 고친 행을 만나면, 앞 트랜잭션이 끝날 때까지 기다린 뒤 새로 커밋된 행 버전에 WHERE 조건을 다시 평가하고 맞으면 그 버전에 갱신을 적용합니다.

Repeatable Read 는 트랜잭션 전체에 하나의 스냅샷을 쓰고, 시작 뒤 다른 트랜잭션이 바꾼 행을 고치려 하면 could not serialize access due to concurrent update 오류로 트랜잭션을 롤백합니다.

Serializable 은 직렬화 스냅샷 격리(SSI, Serializable Snapshot Isolation)로 동작하며, 읽기 의존 관계를 술어 잠금(Predicate Lock)으로 추적하다가 직렬 실행과 맞지 않는 조합이 생기면 직렬화 실패를 냅니다.

## 3. 예시 장면

가상의 예약 서비스에서 남은 좌석 수를 관리하는 장면이며, 수치는 예시입니다.

10:00:00.000 에 요청 A 와 요청 B 가 Read Committed 트랜잭션을 열고 각각 SELECT 로 남은 좌석 3을 읽습니다.

10:00:00.010 에 A 가 애플리케이션에서 계산한 2를 UPDATE seats SET remain = 2 로 저장하고 커밋합니다.

10:00:00.012 에 B 도 같은 방식으로 2를 저장하고 커밋하며, 두 건이 팔렸는데 남은 좌석은 2로 남습니다.

같은 장면에서 UPDATE seats SET remain = remain - 1 WHERE remain > 0 처럼 DB 안에서 계산하면, B 는 A 의 커밋을 기다린 뒤 새 값 2에 조건을 다시 평가해 1을 저장하므로 숫자가 맞습니다.

B 를 Repeatable Read 로 돌리면 B 의 UPDATE 는 직렬화 실패로 롤백되고, 애플리케이션이 트랜잭션 전체를 처음부터 다시 실행해야 합니다.

## 4. 실무에서 확인할 점

Spring 의 @Transactional 은 isolation 속성의 기본값이 Isolation.DEFAULT 이므로, PostgreSQL 에서는 따로 지정하지 않으면 Read Committed 로 동작합니다.

읽고 계산하고 쓰는 코드(JPA 엔티티를 읽어 값을 바꾸고 저장하는 흐름 포함)가 있으면, 원자적인 UPDATE 식 · SELECT ... FOR UPDATE 행 잠금 · 버전 컬럼을 이용한 낙관적 잠금(Optimistic Locking) 가운데 하나로 바꿨는지 확인합니다.

Repeatable Read 나 Serializable 을 쓰는 코드는 SQLSTATE 40001 직렬화 실패를 잡아 트랜잭션 전체를 다시 실행하는 재시도 경로가 있어야 하며, 재시도 횟수 상한과 지터(Jitter)를 함께 둡니다.

Serializable 을 쓰면 pg_locks 의 SIReadLock 행 수와 직렬화 실패 비율을 지표로 보고, 순차 스캔이 테이블 단위 술어 잠금을 만들어 실패율을 높이지 않는지 실행 계획을 확인합니다.

서버가 여러 대여도 격리는 DB 가 보장하므로, 애플리케이션 메모리의 락(synchronized 등)으로는 다른 서버의 요청을 막을 수 없다는 점을 확인합니다.

## 5. 흔한 함정

트랜잭션으로 감쌌으니 동시성이 안전하다고 여기고 Read Committed 에서 읽고 계산하고 쓰면, 오류 없이 갱신 손실이 생겨 숫자가 조용히 틀어집니다.

격리 수준만 Repeatable Read 나 Serializable 로 올리고 재시도 코드를 넣지 않으면, 부하가 오를 때 직렬화 실패가 그대로 사용자 오류로 나갑니다.

재시도를 트랜잭션 안의 마지막 문장만 다시 실행하는 식으로 짜면, 이미 롤백된 앞부분의 읽기 결과를 그대로 써서 잘못된 값을 저장하게 됩니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 트랜잭션 격리 수준(Transaction Isolation Level) | 동시에 실행되는 트랜잭션이 서로의 변경을 어느 시점까지 볼 수 있는지 정하는 규칙입니다. |
| 갱신 손실(Lost Update) | 두 트랜잭션이 같은 값을 읽고 각자 계산한 결과를 쓰면서 한쪽의 변경이 덮여 사라지는 현상입니다. |
| 스냅샷(Snapshot) | 어떤 시점에 커밋된 데이터만 보이도록 PostgreSQL 이 읽기 기준으로 잡는 데이터 상태입니다. |
| 직렬화 실패(Serialization Failure) | 격리 수준이 약속한 결과를 지킬 수 없을 때 PostgreSQL 이 트랜잭션을 롤백하며 내는 오류로, SQLSTATE 40001 로 돌려줍니다. |
| 직렬화 스냅샷 격리(SSI, Serializable Snapshot Isolation) | 스냅샷 위에서 트랜잭션 사이의 읽기·쓰기 의존을 추적해 직렬 실행과 어긋나는 조합을 실패시키는 방식입니다. |
| 술어 잠금(Predicate Lock) | Serializable 트랜잭션이 무엇을 읽었는지 기록하는 표시로, 다른 트랜잭션을 기다리게 하지 않고 의존 관계 판단에만 씁니다. |
| 낙관적 잠금(Optimistic Locking) | 행에 버전 값을 두고 저장할 때 버전이 그대로인지 확인해 그 사이 다른 변경이 있었으면 실패시키는 방식입니다. |

## 더 읽을 자료

1. [PostgreSQL 문서: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
2. [PostgreSQL 문서: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
3. [Spring Framework 문서: Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
