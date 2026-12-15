# 트랜잭션 전파(Transaction Propagation) REQUIRES_NEW 와 커넥션 풀 교착(Deadlock): 요청 하나가 커넥션 두 개를 잡을 때

> 분류: 기술 › 프레임워크 · 작성: 2026-12-14 · 실린 노트: [2026-12-14](../../../daily/2026-12-14.md) · [전체 색인](../../../README.md)

**한 줄 정의**: Spring 의 REQUIRES_NEW 는 바깥 트랜잭션의 커넥션을 쥔 채 커넥션을 하나 더 빌리므로, 동시 요청이 풀 크기에 닿으면 모든 요청이 서로를 기다리며 멈출 수 있습니다.

## 1. 왜 필요한가

주문을 저장하는 도중에 감사 로그(Audit Log)는 주문이 실패해도 남겨야 하는 경우가 있습니다.

이럴 때 로그 저장을 바깥 트랜잭션과 따로 커밋하려고 별도 트랜잭션을 엽니다.

평소에는 문제가 없다가, 트래픽이 몰린 순간 모든 요청이 30초씩 멈추고 커넥션을 얻지 못했다는 오류가 한꺼번에 쏟아집니다.

DB 는 한가하고 느린 쿼리도 없는데 서버가 멈춘 것처럼 보입니다.

원인은 요청 하나가 커넥션 풀(Connection Pool)에서 커넥션을 두 개 빌려야 끝나는 구조에 있습니다.

## 2. 동작 원리

트랜잭션 전파(Transaction Propagation)는 이미 트랜잭션이 열린 상태에서 다른 트랜잭션 메서드를 부를 때 어떻게 할지 정하는 규칙입니다.

기본값 REQUIRED 는 바깥 트랜잭션에 합류하므로 같은 커넥션 하나를 씁니다.

REQUIRES_NEW 는 바깥 트랜잭션을 잠시 멈추고 독립된 물리 트랜잭션을 새로 엽니다.

바깥 트랜잭션은 끝나지 않았으므로 그 커넥션을 풀에 돌려주지 않고, 안쪽 트랜잭션은 풀에서 커넥션을 하나 더 빌립니다.

예시 수치로 풀 크기가 10이고 동시 요청 10개가 모두 바깥 커넥션을 잡은 상태라면, 10개 모두 안쪽 커넥션을 기다리고 아무도 커넥션을 돌려주지 않습니다.

Spring 공식 문서는 이 경우 풀이 고갈되어 교착(Deadlock)이 날 수 있으니, 풀 크기가 동시 스레드 수보다 최소 1개 이상 크지 않으면 REQUIRES_NEW 를 쓰지 말라고 적어 두었습니다.

## 3. 예시 장면

가상의 예약 서비스가 예약 저장 메서드 안에서 REQUIRES_NEW 로 예약 시도 기록을 남긴다고 가정합니다.

예시 수치로 Tomcat 작업 스레드는 200개이고 HikariCP 풀은 기본값 10개입니다.

이벤트 오픈 직후 요청 10개가 동시에 들어와 각자 바깥 트랜잭션용 커넥션을 하나씩 가져가서 풀이 비게 됩니다.

10개 스레드가 모두 기록용 커넥션을 기다리는 동안 뒤따른 요청 190개도 바깥 커넥션을 기다리며 줄을 섭니다.

HikariCP 기본 대기 시간 30초가 지나면 안쪽 대기가 예외로 끝나고 바깥 트랜잭션이 롤백되면서 커넥션이 풀리지만, 곧 다음 요청이 같은 상태를 만듭니다.

HikariCP 위키는 스레드 하나가 동시에 잡는 커넥션 수를 Cm, 최대 스레드 수를 Tn 이라 할 때 교착을 피하는 최소 풀 크기를 Tn × (Cm - 1) + 1 로 설명합니다.

## 4. 실무에서 확인할 점

Spring Boot 코드에서 Propagation.REQUIRES_NEW 를 쓰는 곳을 모두 찾고, 바깥 트랜잭션 안에서 호출되는 경로인지 확인합니다.

Spring Boot Actuator 의 hikaricp.connections.pending(커넥션을 기다리는 스레드 수)과 hikaricp.connections.active 지표를 봅니다. active 가 풀 크기에 붙어 있고 pending 이 늘어나는데 DB CPU 가 낮다면 이 교착을 의심합니다.

PostgreSQL 에서는 pg_stat_activity 의 state 가 idle in transaction 인 세션이 풀 크기만큼 머무는지 확인합니다.

풀 크기는 서버 대수와 곱해 PostgreSQL max_connections 를 넘지 않도록 잡아야 하므로, 풀을 무작정 키우기보다 안쪽 작업을 바깥 트랜잭션이 커밋된 뒤로 옮길 수 있는지 먼저 봅니다.

바깥 작업이 실패해도 안쪽만 되돌리면 되는 경우에는 같은 커넥션에서 세이브포인트(Savepoint)를 쓰는 NESTED 전파가 대안이 될 수 있으며, 이 방식은 JDBC 기반 트랜잭션 관리자에서만 동작합니다.

## 5. 흔한 함정

같은 클래스 안에서 this 로 REQUIRES_NEW 메서드를 부르면 프록시를 거치지 않아 새 트랜잭션이 열리지 않습니다. 개발자는 따로 커밋된다고 믿지만 실제로는 바깥과 함께 롤백됩니다.

커밋 뒤 이벤트 리스너(@TransactionalEventListener, AFTER_COMMIT) 안에서 다시 REQUIRES_NEW 로 저장하는 구조도 바깥 커넥션이 아직 풀에 돌아가지 않은 시점에 커넥션을 하나 더 빌릴 수 있어 같은 문제가 납니다.

부하 시험을 풀 크기보다 적은 동시 요청으로만 돌리면 교착이 재현되지 않아, 운영에서 처음 트래픽이 몰린 날에야 드러납니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 트랜잭션 전파(Transaction Propagation) | 이미 열린 트랜잭션 안에서 다른 트랜잭션 메서드를 부를 때 합류할지, 새로 열지 등을 정하는 Spring 의 규칙입니다. |
| REQUIRES_NEW | 바깥 트랜잭션을 멈춰 두고 새 커넥션으로 독립된 트랜잭션을 여는 Spring 전파 설정입니다. |
| NESTED | 같은 커넥션과 물리 트랜잭션 안에 세이브포인트를 두어 안쪽 범위만 되돌릴 수 있게 하는 Spring 전파 설정입니다. |
| 세이브포인트(Savepoint) | 트랜잭션 중간에 표시해 두고 그 지점까지만 롤백할 수 있게 하는 DB 기능입니다. |
| 교착(Deadlock) | 둘 이상의 작업이 서로가 쥔 자원을 기다리느라 어느 쪽도 진행하지 못하는 상태입니다. |
| HikariCP | Spring Boot 가 기본으로 쓰는 JDBC 커넥션 풀 라이브러리입니다. |
| idle in transaction | 트랜잭션을 연 채 쿼리를 실행하지 않고 기다리는 PostgreSQL 세션 상태입니다. |

## 더 읽을 자료

1. [Spring Framework 문서: Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
2. [HikariCP 위키: About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
3. [Vlad Mihalcea: Spring Transaction and Connection Management](https://vladmihalcea.com/spring-transaction-connection-management/)
