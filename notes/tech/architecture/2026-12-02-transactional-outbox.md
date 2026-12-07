# 트랜잭셔널 아웃박스(Transactional Outbox): DB 저장과 발행할 메시지 기록을 한 트랜잭션으로 묶기

> 분류: 기술 › 아키텍처 · 작성: 2026-12-02 · 실린 노트: [2026-12-02](../../../daily/2026-12-02.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 보낼 메시지를 업무 데이터와 같은 DB 트랜잭션 안에서 아웃박스 테이블에 저장하고, 별도 전달 프로세스가 그 행을 메시지 브로커로 보내는 설계입니다.

**그날 소식과 연결**: Spring 의 stream-source 처럼 서버 사이 데이터 흐름을 다루는 도구가 늘수록, DB 저장이 성공하면 메시지도 빠짐없이 발행되도록 하는 설계가 먼저 정해져 있어야 합니다.

## 1. 왜 필요한가

주문을 DB 에 저장한 뒤 결제 서버와 알림 서버가 알 수 있도록 Kafka 같은 메시지 브로커(Message Broker)에 이벤트를 보내는 서비스를 생각해 봅니다.

주문 저장이 커밋된 직후 서버가 죽으면 주문은 남았는데 이벤트는 사라집니다.

반대로 이벤트를 먼저 보내고 커밋이 실패하면 없는 주문에 대한 이벤트가 퍼집니다.

이처럼 두 저장소에 따로 쓰면서 둘 다 성공하기를 기대하는 문제를 이중 쓰기(Dual Write) 문제라고 부릅니다.

DB 와 브로커를 2단계 커밋(2PC, Two-Phase Commit)으로 묶는 방법은 지원하지 않는 브로커가 많고 두 시스템을 강하게 묶습니다.

## 2. 동작 원리

첫째, 서비스는 업무 테이블을 바꾸는 같은 트랜잭션 안에서 아웃박스(Outbox) 테이블에 보낼 메시지 한 행을 INSERT 합니다.

둘째, 트랜잭션이 커밋되면 업무 데이터와 메시지가 함께 남고, 롤백되면 둘 다 사라집니다.

셋째, 메시지 전달기(Message Relay)라는 별도 프로세스가 아웃박스의 새 행을 읽어 브로커로 보냅니다.

전달기는 테이블을 주기적으로 조회하는 폴링 발행자(Polling Publisher) 방식이나, PostgreSQL 의 WAL(Write-Ahead Log, 변경 기록 로그)을 읽는 트랜잭션 로그 테일링(Transaction Log Tailing) 방식으로 만듭니다.

넷째, 전달기가 브로커에 보낸 뒤 '보냄' 기록을 남기기 전에 죽으면 다시 시작할 때 같은 메시지를 또 보냅니다.

따라서 이 설계가 보장하는 것은 최소 한 번 전달(At-Least-Once Delivery)이며, 받는 쪽은 같은 메시지를 두 번 받아도 결과가 같도록 멱등(Idempotent)하게 만들어야 합니다.

## 3. 예시 장면

가상의 쇼핑몰에서 사용자가 주문 버튼을 누르면 주문 서버가 orders 테이블과 outbox 테이블에 한 트랜잭션으로 행을 씁니다.

1초 뒤 폴링 전달기가 아직 보내지 않은 outbox 행을 조회해 브로커의 주문 생성 토픽으로 보냅니다(1초는 예시 수치입니다).

이때 전달기 서버가 배포로 재시작되어 '보냄' 표시를 남기지 못합니다.

재시작한 전달기는 같은 행을 다시 보내고, 알림 서버는 같은 이벤트 ID 를 두 번 받습니다.

알림 서버는 처리한 이벤트 ID 를 저장해 두었으므로 두 번째 메시지를 무시하고, 사용자는 알림을 한 번만 받습니다.

AWS 의 처방 안내서도 Spring 의 @Transactional 안에서 주문과 아웃박스를 함께 저장하고 @Scheduled 작업이 Amazon SQS(AWS 의 관리형 메시지 큐 서비스)로 보낸 뒤 행을 지우는 예시를 같은 흐름으로 듭니다.

## 4. 실무에서 확인할 점

Spring Boot 에서는 업무 테이블 저장과 아웃박스 INSERT 가 같은 @Transactional 메서드 안에서, 같은 DataSource 로 실행되는지 확인합니다.

서버를 여러 대 띄우고 폴링 전달기를 각 서버에서 돌리면 같은 행을 두 서버가 동시에 집을 수 있으므로, PostgreSQL 의 SELECT ... FOR UPDATE SKIP LOCKED 로 다른 서버가 잠근 행을 건너뛰게 하거나 정기 작업을 한 서버만 돌도록 분산 락(Distributed Lock)을 겁니다.

아웃박스 테이블은 쓰기마다 한 행씩 늘어나므로, 보낸 행을 지우거나 오래된 행을 정리하는 정기 작업과 VACUUM 상태를 함께 봅니다.

순서가 중요한 이벤트라면 주문 ID 처럼 같은 대상을 가리키는 키(애그리거트 ID)를 브로커의 파티션 키로 써서 같은 대상의 이벤트가 같은 파티션에 들어가게 합니다.

지표로는 '보내지 않은 행 수'와 '가장 오래된 미발송 행의 나이'를 모니터링해 전달기가 멈춘 것을 알아챕니다.

## 5. 흔한 함정

첫째, 커밋 직후 애플리케이션 코드에서 브로커로 바로 보내고 아웃박스는 '실패하면 다시 보내는 용도'로만 쓰면, 커밋과 발송 사이에 서버가 죽는 경우를 여전히 놓칩니다.

둘째, 받는 쪽을 멱등하게 만들지 않으면 메시지 전달기(아웃박스 행을 브로커로 보내는 프로세스)가 재시작될 때 결제나 포인트 적립이 두 번 처리될 수 있습니다.

셋째, 미발송 행을 순서 없이 여러 스레드로 병렬 발송하면 '주문 취소'가 '주문 생성'보다 먼저 도착해 받는 쪽 상태가 어긋날 수 있습니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 이중 쓰기(Dual Write) | DB 와 메시지 브로커처럼 서로 다른 두 저장소에 따로 쓰면서 둘 다 성공하기를 기대하는 방식입니다. |
| 메시지 전달기(Message Relay) | 아웃박스 테이블의 새 행을 읽어 메시지 브로커로 보내는 별도 프로세스입니다. |
| 폴링 발행자(Polling Publisher) | 아웃박스 테이블을 주기적으로 조회해 보내지 않은 행을 발행하는 전달 방식입니다. |
| 트랜잭션 로그 테일링(Transaction Log Tailing) | DB 의 변경 기록 로그를 읽어 아웃박스에 들어온 행을 발행하는 전달 방식입니다. |
| 최소 한 번 전달(At-Least-Once Delivery) | 메시지가 사라지지는 않지만 같은 메시지가 두 번 이상 전달될 수 있는 보장 수준입니다. |
| 멱등(Idempotent) | 같은 요청이나 메시지를 여러 번 처리해도 한 번 처리한 것과 결과가 같은 성질입니다. |
| Debezium | DB 변경 로그를 읽어 Kafka 로 보내는 오픈소스 변경 데이터 캡처(CDC, Change Data Capture) 도구입니다. |

## 더 읽을 자료

1. [microservices.io: Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
2. [AWS Prescriptive Guidance: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
3. [Debezium 문서: Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
4. [microservices.io: Pattern: Polling publisher](https://microservices.io/patterns/data/polling-publisher.html)
5. [microservices.io: Pattern: Transaction log tailing](https://microservices.io/patterns/data/transaction-log-tailing.html)
