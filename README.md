# domain-hub

의사결정 지원 · 데이터 플랫폼 도메인 지식과 서버 · DB · 아키텍처 · 운영 기술을 평일마다 정리한 지식 노트입니다. 모든 글에 출처 링크가 붙어 있으며, 정확한 내용은 출처 원문에서 확인해야 합니다. 저장소를 내려받은 뒤 `index.html` 을 브라우저로 열면 분야별 색인 화면(찾기 · 펼치기 · 용어 색인)으로 볼 수 있습니다.

개념 풀이 21편 · 용어 151개 · 2026-12-07 갱신 · [용어 색인](glossary.md) · [날짜별 노트](#날짜별-노트)

## 분야별 편수

| 갈래 | 분야 | 편수 |
|---|---|---|
| 도메인 | 온톨로지·지식 그래프 | 0 |
| 도메인 | 시맨틱 레이어 | 1 |
| 도메인 | 데이터 객체화 | 0 |
| 도메인 | 의사결정 지능 | 0 |
| 도메인 | 추천·제안 시스템 | 1 |
| 도메인 | 데이터 품질·계보 | 1 |
| 도메인 | 데이터 계약 | 1 |
| 도메인 | 사람 검토 자동화 | 0 |
| 기술 | 서버 | 1 |
| 기술 | DB | 1 |
| 기술 | 프레임워크 | 1 |
| 기술 | 시스템 | 1 |
| 기술 | 아키텍처 | 2 |
| 기술 | 언어 | 1 |
| 기술 | 서비스 운영 | 1 |
| 기술 | 대용량 처리 | 2 |
| 기술 | 과부하 | 2 |
| 기술 | 장애 대응 | 2 |
| 기술 | AI·머신러닝 | 3 |

## 도메인

### 시맨틱 레이어

- [시맨틱 레이어(Semantic Layer) — 지표 정의를 한 곳에 두기](notes/domain/semantic-layer/2026-11-10-semantic-layer.md) · 2026-11-10  
  매출 같은 업무 지표를 어떤 테이블에서 어떻게 조인 · 집계하는지 한 곳에 정의하고, 화면 · 보고서 · AI 에이전트가 모두 그 정의를 불러 쓰게 하는 계층입니다.

### 추천·제안 시스템

- [다음 최선 행동(Next Best Action) — 걸러내기와 점수 매기기로 지금 할 제안 하나 고르기](notes/domain/recommendation-systems/2026-11-17-next-best-action.md) · 2026-11-17  
  고객에게 할 수 있는 여러 행동 후보를 자격 · 적용성 · 적합성 조건과 접촉 횟수 제한으로 먼저 걸러 낸 뒤, 수락 확률 · 가치 · 사업 가중치를 곱한 점수로 순위를 매겨 지금 할 행동 하나를 고르는 방식입니다.

### 데이터 품질·계보

- [데이터 계보(Data Lineage) — 숫자가 어디서 왔는지 거슬러 찾기](notes/domain/data-quality-lineage/2026-11-13-data-lineage.md) · 2026-11-13  
  데이터가 어느 원천에서 출발해 어떤 작업과 변환을 거쳐 지금의 테이블 · 컬럼 · 화면 숫자가 되었는지 기록한 연결 정보로, 숫자의 원인을 거슬러 찾거나 변경의 영향을 미리 알아보는 데 씁니다.

### 데이터 계약

- [데이터 계약(Data Contract) — 데이터를 넘기는 쪽과 받는 쪽의 약속](notes/domain/data-contracts/2026-11-11-data-contract.md) · 2026-11-11  
  데이터를 만드는 쪽이 그 데이터를 쓰는 쪽에게 컬럼 이름 · 자료형 · 품질 · 갱신 주기 · 책임자 같은 조건을 문서로 약속하고, 그 약속을 기계가 검사하게 하는 방식입니다.

## 기술

### 서버

- [작업 스레드 풀과 연결 대기열(Worker Thread Pool · Accept Queue): Tomcat 이 요청을 받아 처리하기까지](notes/tech/server/2026-11-19-tomcat-thread-pool-accept-queue.md) · 2026-11-19  
  웹 서버가 동시에 처리할 요청 수(작업 스레드)와 기다리게 할 연결 수(연결 대기열)를 어떻게 나누어 정하는지 설명합니다.

### DB

- [다중 버전 동시성 제어(MVCC, Multi-Version Concurrency Control) 와 VACUUM: PostgreSQL 에 죽은 튜플(Dead Tuple)이 쌓이는 이유](notes/tech/database/2026-11-20-postgresql-mvcc-vacuum-dead-tuples.md) · 2026-11-20  
  PostgreSQL 은 UPDATE · DELETE 때 옛 행을 바로 지우지 않으므로, VACUUM 이 그 공간을 제때 회수해야 테이블과 인덱스가 커지지 않습니다.

### 프레임워크

- [요청 끝까지 열린 영속성 컨텍스트(OSIV, Open Session in View): Spring 이 DB 커넥션을 오래 잡는 이유](notes/tech/framework/2026-11-23-open-session-in-view.md) · 2026-11-23  
  OSIV 는 HTTP 요청 처리 전체 동안 JPA 영속성 컨텍스트를 열어 두는 방식이며, 그만큼 DB 커넥션을 오래 붙잡아 커넥션 풀을 빨리 고갈시킬 수 있습니다.

### 시스템

- [컨테이너 메모리 제한(Container Memory Limit)과 JVM: 힙 밖 메모리(Off-Heap Memory)까지 계산해야 OOM Kill 을 피한다](notes/tech/system/2026-11-24-container-memory-limit-jvm-off-heap.md) · 2026-11-24  
  컨테이너는 JVM 프로세스 전체가 쓰는 메모리로 종료 여부를 판단하므로, 힙 크기는 스레드 스택 · Metaspace · 코드 캐시 · 직접 버퍼를 제외한 나머지로 정해야 합니다.

### 아키텍처

- [트랜잭셔널 아웃박스(Transactional Outbox): DB 저장과 메시지 발행을 한 트랜잭션으로 묶기](notes/tech/architecture/2026-12-02-transactional-outbox.md) · 2026-12-02  
  보낼 메시지를 업무 데이터와 같은 DB 트랜잭션 안에서 아웃박스 테이블에 저장하고, 별도 전달 프로세스가 그 행을 메시지 브로커로 보내는 설계입니다.
- [펜싱 토큰(Fencing Token) — 락이 만료된 뒤 늦게 도착한 쓰기 막기](notes/tech/architecture/2026-11-12-fencing-token.md) · 2026-11-12  
  락을 내줄 때마다 이전보다 큰 번호를 함께 내주고, 쓰기를 받는 저장소가 이미 본 번호보다 작은 번호의 쓰기를 거절하게 해서, 락이 만료된 줄 모르는 옛 소유자의 쓰기를 막는 방법입니다.

### 언어

- [가상 스레드(Virtual Thread)와 고정(Pinning): 적은 OS 스레드로 많은 요청을 기다리게 하기](notes/tech/language/2026-11-25-virtual-threads-and-pinning.md) · 2026-11-25  
  가상 스레드(Virtual Thread)는 JDK 가 관리하는 가벼운 스레드이며, 블로킹 대기 중에는 OS 스레드를 내려놓지만 고정(Pinning)되면 OS 스레드를 붙잡은 채 기다립니다.

### 서비스 운영

- [그레이스풀 셧다운(Graceful Shutdown): 배포 중에 처리 중인 요청을 끊지 않고 서버 내리기](notes/tech/service-operations/2026-11-27-graceful-shutdown.md) · 2026-11-27  
  서버를 내리기 전에 새 요청을 받지 않고, 이미 받은 요청은 정해진 시간 안에 끝낸 뒤 프로세스를 종료하는 방법입니다.

### 대용량 처리

- [키셋 페이지네이션(Keyset Pagination): OFFSET 없이 큰 테이블을 끝까지 나눠 읽기](notes/tech/high-volume-processing/2026-12-07-keyset-pagination.md) · 2026-12-07  
  마지막으로 읽은 행의 정렬 키 값을 기억해 두고, 다음 페이지는 그 값보다 뒤의 행만 인덱스로 바로 찾아 읽는 방식입니다.
- [대량 적재(Bulk Loading) — PostgreSQL 에 수백만 행을 빠르게 넣기](notes/tech/high-volume-processing/2026-11-18-bulk-loading.md) · 2026-11-18  
  많은 행을 DB 에 한꺼번에 넣을 때 행마다 INSERT 와 커밋을 반복하지 않고, COPY 같은 전용 명령을 쓰고 커밋 · 인덱스 · 제약 조건 · 통계 처리 순서를 바꿔 쓰기 비용을 줄이는 방법입니다.

### 과부하

- [재시도 폭풍(Retry Storm): 지수 백오프(Exponential Backoff) · 지터(Jitter) · 재시도 예산(Retry Budget)으로 과부하를 키우지 않기](notes/tech/overload/2026-11-30-retry-storm-backoff-jitter-budget.md) · 2026-11-30  
  실패한 요청을 다시 보내는 재시도가 느려진 서버에 부하를 더 얹지 않도록 대기 시간을 늘리고 흩뜨리며 재시도 총량을 제한하는 설계입니다.
- [캐시 스탬피드(Cache Stampede) — 만료 순간 몰리는 재계산 막기](notes/tech/overload/2026-11-10-cache-stampede.md) · 2026-11-10  
  캐시 항목이 만료되는 순간 많은 요청이 동시에 같은 값을 다시 계산하면서 DB 같은 공유 자원이 과부하에 빠지는 현상입니다. 도그파일링(dog-piling)이라고도 부릅니다.

### 장애 대응

- [카나리 배포(Canary Release)와 자동 롤백(Automated Rollback): 새 버전의 장애를 일부 트래픽에서 먼저 잡기](notes/tech/incident-response/2026-12-04-canary-release-automated-rollback.md) · 2026-12-04  
  새 버전을 일부 트래픽에만 먼저 보내고, 기존 버전과 지표를 비교해 나쁘면 자동으로 되돌려 장애가 닿는 범위를 줄이는 배포 방식입니다.
- [복구 시간 목표 · 복구 시점 목표(RTO · RPO, Recovery Time · Point Objective) — 얼마나 빨리, 어디까지 되살릴지 정하기](notes/tech/incident-response/2026-11-16-rto-rpo.md) · 2026-11-16  
  장애가 났을 때 서비스를 몇 시간 안에 다시 열어야 하는지(RTO)와 장애 직전 몇 분어치 데이터까지 잃어도 되는지(RPO)를 미리 정해, 백업 주기 · 복제 구성 · 예비 서버 규모를 고르는 기준으로 삼는 두 값입니다.

### AI·머신러닝

- [추측 디코딩(Speculative Decoding): 작은 모델이 초안을 쓰고 큰 모델이 한 번에 검증하기](notes/tech/ai-ml/2026-12-03-speculative-decoding.md) · 2026-12-03  
  작은 초안 모델이 여러 토큰을 먼저 제안하고 큰 모델이 한 번의 계산으로 검증해, 출력 분포를 바꾸지 않고 생성 속도를 높이는 추론 기법입니다.
- [전문가 혼합(Mixture of Experts): 파라미터는 많이 두고 토큰마다 일부만 계산하는 모델 구조](notes/tech/ai-ml/2026-12-01-mixture-of-experts.md) · 2026-12-01  
  라우터(Router)가 토큰마다 여러 전문가(Expert) 가운데 몇 개만 골라 계산하게 해서, 연산량은 작은 모델 수준으로 두고 전체 파라미터 수를 늘리는 구조입니다.
- [KV 캐시(KV Cache): 문맥이 길어질수록 GPU 메모리가 줄어드는 이유](notes/tech/ai-ml/2026-11-26-kv-cache-gpu-memory.md) · 2026-11-26  
  언어 모델이 앞 토큰의 키(Key)와 값(Value) 계산 결과를 저장해 다음 토큰을 빠르게 만드는 대신, 문맥 길이와 동시 요청 수에 비례해 GPU 메모리를 차지하는 저장 공간입니다.

## 날짜별 노트

- [2026-12-07](daily/2026-12-07.md)
- [2026-12-04](daily/2026-12-04.md)
- [2026-12-03](daily/2026-12-03.md)
- [2026-12-02](daily/2026-12-02.md)
- [2026-12-01](daily/2026-12-01.md)
- [2026-11-30](daily/2026-11-30.md)
- [2026-11-27](daily/2026-11-27.md)
- [2026-11-26](daily/2026-11-26.md)
- [2026-11-25](daily/2026-11-25.md)
- [2026-11-24](daily/2026-11-24.md)
- [2026-11-23](daily/2026-11-23.md)
- [2026-11-20](daily/2026-11-20.md)
- [2026-11-19](daily/2026-11-19.md)
- [2026-11-18](daily/2026-11-18.md)
- [2026-11-17](daily/2026-11-17.md)
- [2026-11-16](daily/2026-11-16.md)
- [2026-11-13](daily/2026-11-13.md)
- [2026-11-12](daily/2026-11-12.md)
- [2026-11-11](daily/2026-11-11.md)
- [2026-11-10](weekly/2026-11-10.md)
