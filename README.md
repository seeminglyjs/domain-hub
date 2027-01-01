# domain-hub

의사결정 지원 · 데이터 플랫폼 도메인 지식과 서버 · DB · 아키텍처 · 운영 기술을 평일마다 정리한 지식 노트입니다. 모든 글에 출처 링크가 붙어 있으며, 정확한 내용은 출처 원문에서 확인해야 합니다. 저장소를 내려받은 뒤 `index.html` 을 브라우저로 열면 분야별 색인 화면(찾기 · 펼치기 · 용어 색인)으로 볼 수 있습니다.

개념 풀이 40편 · 용어 261개 · 2027-01-01 갱신 · [용어 색인](glossary.md) · [날짜별 노트](#날짜별-노트)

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
| 기술 | 서버 | 3 |
| 기술 | DB | 2 |
| 기술 | 프레임워크 | 2 |
| 기술 | 시스템 | 2 |
| 기술 | 아키텍처 | 3 |
| 기술 | 언어 | 2 |
| 기술 | 서비스 운영 | 2 |
| 기술 | 대용량 처리 | 3 |
| 기술 | 과부하 | 3 |
| 기술 | 장애 대응 | 3 |
| 기술 | AI·머신러닝 | 11 |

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

- [임시 포트 고갈(Ephemeral Port Exhaustion)과 TIME_WAIT: 외부 API 를 부를 때마다 새로 연결하면 포트가 바닥나는 이유](notes/tech/server/2027-01-01-ephemeral-port-exhaustion-time-wait.md) · 2027-01-01  
  다른 서버를 부를 때마다 연결을 새로 만들면, 이미 끝난 연결이 번호를 1분씩 붙잡고 있어서 어느 순간 새 연결을 만들지 못합니다.
- [연결 재사용(Keep-Alive)과 유휴 타임아웃(Idle Timeout) 순서: 로드 밸런서 뒤에서 가끔 502 가 나는 이유](notes/tech/server/2026-12-09-keep-alive-idle-timeout-ordering.md) · 2026-12-09  
  로드 밸런서와 서버가 같은 TCP 연결을 재사용할 때, 서버 쪽 유휴 타임아웃을 로드 밸런서보다 길게 두어야 이미 닫힌 연결로 요청을 보내는 일을 막을 수 있습니다.
- [작업 스레드 풀과 연결 대기열(Worker Thread Pool · Accept Queue): Tomcat 이 요청을 받아 처리하기까지](notes/tech/server/2026-11-19-tomcat-thread-pool-accept-queue.md) · 2026-11-19  
  웹 서버가 요청을 처리하는 작업 스레드 수와, 처리를 기다리는 연결을 담아 두는 대기 자리(Tomcat 안의 연결 수 · 운영체제 연결 대기열)의 크기를 정하는 설정입니다. 작업 스레드가 모두 바쁘면 새 연결은 이 대기 자리에서 기다리고, 대기 자리도 차면 거절되거나 시간 초과됩니다.

### DB

- [트랜잭션 격리 수준(Transaction Isolation Level)과 갱신 손실(Lost Update): PostgreSQL Read Committed 에서 재고 숫자가 틀어지는 이유](notes/tech/database/2026-12-11-transaction-isolation-lost-update.md) · 2026-12-11  
  트랜잭션 격리 수준은 동시에 도는 트랜잭션이 서로의 변경을 어디까지 보게 할지 정하는 규칙이며, 수준마다 막아 주는 이상 현상과 애플리케이션이 맡아야 할 일이 다릅니다.
- [다중 버전 동시성 제어(MVCC, Multi-Version Concurrency Control) 와 VACUUM: PostgreSQL 에 죽은 튜플(Dead Tuple)이 쌓이는 이유](notes/tech/database/2026-11-20-postgresql-mvcc-vacuum-dead-tuples.md) · 2026-11-20  
  PostgreSQL 은 UPDATE · DELETE 때 옛 행 버전을 바로 지우지 않고 남겨 둡니다. VACUUM 이 이 공간을 제때 회수해 다시 쓰게 해야 테이블과 인덱스가 계속 커지지 않습니다.

### 프레임워크

- [트랜잭션 전파(Transaction Propagation) REQUIRES_NEW 와 커넥션 풀 교착(Deadlock): 요청 하나가 커넥션 두 개를 잡을 때](notes/tech/framework/2026-12-14-transaction-propagation-requires-new-pool-deadlock.md) · 2026-12-14  
  Spring 의 REQUIRES_NEW 는 바깥 트랜잭션의 커넥션을 쥔 채 커넥션을 하나 더 빌리므로, 동시 요청이 풀 크기에 닿으면 모든 요청이 서로를 기다리며 멈출 수 있습니다.
- [요청 끝까지 열린 영속성 컨텍스트(OSIV, Open Session in View): Spring 이 DB 커넥션을 오래 잡는 이유](notes/tech/framework/2026-11-23-open-session-in-view.md) · 2026-11-23  
  OSIV 는 HTTP 요청 처리 전체 동안 JPA 영속성 컨텍스트를 열어 두는 방식이며, 그만큼 DB 커넥션을 오래 붙잡아 커넥션 풀을 빨리 고갈시킬 수 있습니다.

### 시스템

- [CPU 스로틀링(CPU Throttling)과 CFS 대역폭 제어(CFS Bandwidth Control): 컨테이너 CPU 한도에서 p99 지연이 튀는 이유](notes/tech/system/2026-12-16-cfs-cpu-throttling-container-cpu-limit.md) · 2026-12-16  
  리눅스는 컨테이너의 CPU 한도를 기간마다 쓸 수 있는 CPU 시간으로 강제하므로, 스레드가 많은 서버는 평균 사용률이 낮아도 기간 안에서 시간을 다 써 버리고 남은 기간 동안 멈춥니다.
- [컨테이너 메모리 제한(Container Memory Limit)과 JVM: 힙 밖 메모리(Off-Heap Memory)까지 계산해야 OOM Kill 을 피한다](notes/tech/system/2026-11-24-container-memory-limit-jvm-off-heap.md) · 2026-11-24  
  컨테이너 안의 JVM 은 힙 말고도 스레드 스택 · Metaspace · 코드 캐시 · 직접 버퍼에 메모리를 씁니다. 리눅스 커널은 이 전부를 합친 사용량이 컨테이너 메모리 제한에 닿으면 프로세스를 강제로 종료하므로, 힙 크기는 제한에서 힙 밖 메모리와 여유분을 제외한 나머지로 정해야 합니다.

### 아키텍처

- [멱등 키(Idempotency Key): 응답을 못 받아 다시 보낸 요청이 두 번 처리되지 않게 하기](notes/tech/architecture/2026-12-25-idempotency-key.md) · 2026-12-25  
  요청마다 고유한 번호를 붙여, 같은 번호의 요청이 여러 번 와도 실제 처리는 한 번만 하고 같은 결과를 돌려주는 방법입니다.
- [트랜잭셔널 아웃박스(Transactional Outbox): DB 저장과 발행할 메시지 기록을 한 트랜잭션으로 묶기](notes/tech/architecture/2026-12-02-transactional-outbox.md) · 2026-12-02  
  보낼 메시지를 업무 데이터와 같은 DB 트랜잭션 안에서 아웃박스 테이블에 저장하고, 별도 전달 프로세스가 그 행을 메시지 브로커로 보내는 설계입니다.
- [펜싱 토큰(Fencing Token) — 락이 만료된 뒤 늦게 도착한 쓰기 막기](notes/tech/architecture/2026-11-12-fencing-token.md) · 2026-11-12  
  락을 내줄 때마다 이전보다 큰 번호를 함께 내주는 방법입니다. 쓰기를 받는 저장소는 지금까지 처리한 가장 큰 번호보다 작은 번호의 쓰기를 거절해, 락이 만료된 줄 모르는 옛 소유자의 쓰기를 막습니다.

### 언어

- [이벤트 루프 블로킹(Event Loop Blocking): Node.js 서버에서 무거운 작업 하나가 모든 요청을 멈추게 하는 이유](notes/tech/language/2026-12-18-event-loop-blocking-nodejs.md) · 2026-12-18  
  요청을 하나의 실행 줄에서 번갈아 처리하는 서버에서, 오래 걸리는 계산 하나가 그 줄을 붙잡아 다른 요청이 모두 기다리게 되는 현상입니다.
- [가상 스레드(Virtual Thread)와 고정(Pinning): 적은 OS 스레드로 많은 요청을 기다리게 하기](notes/tech/language/2026-11-25-virtual-threads-and-pinning.md) · 2026-11-25  
  가상 스레드(Virtual Thread)는 JDK 가 관리하는 가벼운 스레드이며, 실제 실행은 캐리어 스레드(Carrier Thread)라는 OS 스레드 위에서 합니다. 블로킹 대기 중에는 캐리어 스레드를 다른 가상 스레드에 내주지만, 고정(Pinning)되면 캐리어 스레드를 붙잡은 채 기다립니다.

### 서비스 운영

- [활성 검사와 준비 검사(Liveness Probe · Readiness Probe): 헬스 체크를 둘로 나눠 연쇄 재시작 막기](notes/tech/service-operations/2026-12-21-liveness-readiness-probes.md) · 2026-12-21  
  서버에게 '다시 켜야 할 만큼 고장 났는가'와 '지금 요청을 받을 수 있는가'를 따로 물어, 잠깐의 문제로 서버가 줄줄이 재시작되지 않게 하는 방법입니다.
- [그레이스풀 셧다운(Graceful Shutdown): 배포 중에 처리 중인 요청을 끊지 않고 서버 내리기](notes/tech/service-operations/2026-11-27-graceful-shutdown.md) · 2026-11-27  
  서버를 내리기 전에 새 요청은 받지 않고, 이미 받은 요청이 끝나기를 정해진 시간까지 기다린 뒤 프로세스를 종료하는 방법입니다. 정해진 시간이 지나면 남은 요청이 있어도 종료합니다.

### 대용량 처리

- [잠긴 행 건너뛰기(SKIP LOCKED)와 작업 큐(Job Queue): 서버 여러 대가 밀린 작업을 겹치지 않게 나눠 처리하기](notes/tech/high-volume-processing/2026-12-30-skip-locked-job-queue.md) · 2026-12-30  
  다른 서버가 이미 맡은 일은 기다리지 않고 지나쳐서, 여러 서버가 서로 다른 일을 동시에 처리하게 하는 방법입니다.
- [키셋 페이지네이션(Keyset Pagination): OFFSET 없이 큰 테이블을 끝까지 나눠 조회하기](notes/tech/high-volume-processing/2026-12-07-keyset-pagination.md) · 2026-12-07  
  마지막으로 조회한 행의 정렬 키 값보다 뒤에 오는 행만 조건으로 설정해 다음 페이지를 조회하는 방식입니다.
- [대량 적재(Bulk Loading) — PostgreSQL 에 수백만 행을 빠르게 넣기](notes/tech/high-volume-processing/2026-11-18-bulk-loading.md) · 2026-11-18  
  많은 행을 DB 에 한꺼번에 넣을 때 쓰기 비용을 줄이는 방법입니다. 행마다 INSERT 와 커밋을 반복하지 않고 COPY 같은 전용 명령으로 넣으며, 커밋은 한 번으로 묶고 인덱스 · 외래 키 생성과 통계 수집은 적재 뒤로 미룹니다.

### 과부하

- [부하 차단(Load Shedding)과 동시 처리 한도(Concurrency Limit): 일부 요청을 빨리 거절해 나머지를 제시간에 처리하기](notes/tech/overload/2026-12-23-load-shedding-concurrency-limit.md) · 2026-12-23  
  서버가 감당할 수 있는 만큼만 받고 넘치는 요청은 바로 거절해서, 받은 요청은 제시간에 끝내는 방법입니다.
- [재시도 폭풍(Retry Storm): 지수 백오프(Exponential Backoff) · 지터(Jitter) · 재시도 예산(Retry Budget)으로 과부하를 키우지 않기](notes/tech/overload/2026-11-30-retry-storm-backoff-jitter-budget.md) · 2026-11-30  
  서버가 느려져 요청이 실패하면 클라이언트는 같은 요청을 다시 보내는데, 이 재시도가 서버 부하를 크게 키우지 않도록 제어하는 설계입니다. 재시도 간격을 점점 늘리고(지수 백오프), 간격을 무작위로 흩뜨리며(지터), 재시도 총량을 제한합니다(재시도 예산).
- [캐시 스탬피드(Cache Stampede) — 만료 순간 몰리는 재계산 막기](notes/tech/overload/2026-11-10-cache-stampede.md) · 2026-11-10  
  캐시 항목이 만료되는 순간 많은 요청이 동시에 같은 값을 다시 계산하면서 DB 같은 공유 자원이 과부하에 빠지는 현상입니다. 도그파일링(dog-piling)이라고도 부릅니다.

### 장애 대응

- [서킷 브레이커(Circuit Breaker): 고장 난 외부 서비스 호출을 잠시 끊어 내 서버까지 멈추지 않게 하기](notes/tech/incident-response/2026-12-28-circuit-breaker.md) · 2026-12-28  
  계속 실패하거나 느린 상대에게는 한동안 요청을 보내지 않고 바로 실패로 처리해, 기다리느라 내 서버가 함께 멈추는 일을 막는 장치입니다.
- [카나리 배포(Canary Release)와 자동 롤백(Automated Rollback): 새 버전의 장애를 일부 트래픽에서 먼저 잡기](notes/tech/incident-response/2026-12-04-canary-release-automated-rollback.md) · 2026-12-04  
  새 버전을 배포할 때 트래픽의 일부만 먼저 새 버전으로 보냅니다. 새 버전과 기존 버전의 지표를 비교해 나쁘면 자동으로 되돌려, 장애가 영향을 주는 범위를 줄이는 배포 방식입니다.
- [복구 시간 목표 · 복구 시점 목표(RTO · RPO, Recovery Time · Point Objective) — 얼마나 빨리, 어디까지 되살릴지 정하기](notes/tech/incident-response/2026-11-16-rto-rpo.md) · 2026-11-16  
  장애가 났을 때 서비스를 몇 시간 안에 다시 열어야 하는지(RTO)와 장애 직전 몇 분어치 데이터까지 잃어도 되는지(RPO)를 미리 정해, 백업 주기 · 복제 구성 · 예비 서버 규모를 고르는 기준으로 삼는 두 값입니다.

### AI·머신러닝

- [청크 단위 프리필(Chunked Prefill): 긴 입력 하나가 다른 사용자의 답변을 멈추지 않게 나눠 읽기](notes/tech/ai-ml/2026-12-31-chunked-prefill.md) · 2026-12-31  
  AI 모델이 긴 글을 한 번에 다 읽지 않고 조각으로 나눠 읽어서, 그동안 다른 사람의 답변이 멈추지 않게 하는 방법입니다.
- [하이브리드 검색(Hybrid Search)과 순위 결합(Reciprocal Rank Fusion): 글자로 찾은 결과와 뜻으로 찾은 결과를 한 목록으로 합치기](notes/tech/ai-ml/2026-12-29-hybrid-search-reciprocal-rank-fusion.md) · 2026-12-29  
  글자가 같은 문서와 뜻이 가까운 문서를 따로 찾은 뒤, 점수가 아니라 등수로 합쳐 한 목록을 만드는 방법입니다.
- [제약 디코딩(Constrained Decoding): 모델이 정해진 JSON 모양을 벗어나지 못하게 하기](notes/tech/ai-ml/2026-12-24-constrained-decoding.md) · 2026-12-24  
  모델이 다음 글자를 쓸 때마다 정해진 모양에 어긋나는 후보를 미리 막아, 끝까지 쓴 답이 항상 그 모양을 지키게 하는 방법입니다.
- [재순위화(Reranking)와 교차 인코더(Cross-Encoder): 빠르게 찾은 후보를 정확하게 다시 채점하기](notes/tech/ai-ml/2026-12-22-cross-encoder-reranking.md) · 2026-12-22  
  먼저 빠른 방법으로 후보를 넉넉히 찾고, 그 후보만 질문과 함께 꼼꼼히 읽어 순서를 다시 정하는 방법입니다.
- [HNSW(Hierarchical Navigable Small World) 인덱스와 근사 최근접 이웃 검색(Approximate Nearest Neighbor Search): 수백만 개 데이터에서 뜻이 가까운 것을 빠르게 찾기](notes/tech/ai-ml/2026-12-17-hnsw-approximate-nearest-neighbor-search.md) · 2026-12-17  
  데이터를 여러 층의 연결망으로 이어 두고 위층에서 큰 방향을 잡은 뒤 아래층으로 내려가며 가까운 것만 따라가서, 전부 비교하지 않고도 뜻이 가까운 데이터를 빨리 찾는 인덱스입니다.
- [연속 배칭(Continuous Batching): 매 토큰 단계마다 묶음을 다시 짜서 GPU 를 쉬지 않게 하기](notes/tech/ai-ml/2026-12-15-continuous-batching.md) · 2026-12-15  
  연속 배칭은 LLM 추론 서버가 요청 묶음의 구성을 요청 단위가 아니라 토큰 생성 단계마다 바꿔, 먼저 끝난 요청의 자리에 대기 요청을 바로 넣는 스케줄링 방식입니다.
- [양자화(Quantization): 가중치를 적은 비트로 저장해 GPU 메모리와 메모리 대역폭을 줄이기](notes/tech/ai-ml/2026-12-10-quantization.md) · 2026-12-10  
  모델 가중치를 16비트 실수 대신 8비트나 4비트 정수로 저장해, 같은 GPU 에 더 큰 모델이나 더 많은 동시 요청을 올리는 기법입니다.
- [프롬프트 캐싱(Prompt Caching): 같은 앞부분을 가진 요청의 계산을 다시 하지 않기](notes/tech/ai-ml/2026-12-08-prompt-caching-prefix-reuse.md) · 2026-12-08  
  요청의 앞부분(접두사, Prefix)이 이전 요청과 똑같으면 그 부분에서 만든 KV 캐시를 다시 써서 입력 토큰 비용과 첫 토큰 지연을 줄이는 방법입니다.
- [추측 디코딩(Speculative Decoding): 작은 모델이 초안을 쓰고 큰 모델이 한 번에 검증하기](notes/tech/ai-ml/2026-12-03-speculative-decoding.md) · 2026-12-03  
  작은 초안 모델이 여러 토큰을 먼저 제안하고 큰 모델이 한 번의 계산으로 검증해, 출력 분포를 바꾸지 않고 생성 속도를 높이는 추론 기법입니다.
- [전문가 혼합(Mixture of Experts): 파라미터는 많이 두고 토큰마다 일부만 계산하는 모델 구조](notes/tech/ai-ml/2026-12-01-mixture-of-experts.md) · 2026-12-01  
  라우터(Router)가 토큰마다 여러 전문가(Expert) 가운데 몇 개만 골라 계산하게 해서, 연산량은 작은 모델 수준으로 두고 전체 파라미터 수를 늘리는 구조입니다.
- [KV 캐시(KV Cache): 문맥이 길어질수록 GPU 메모리를 더 많이 차지하는 이유](notes/tech/ai-ml/2026-11-26-kv-cache-gpu-memory.md) · 2026-11-26  
  언어 모델이 앞 토큰의 키(Key)와 값(Value)을 저장해 두고, 다음 토큰을 만들 때 다시 계산하지 않게 하는 저장 공간입니다. 그 대신 문맥 길이와 동시 요청 수에 비례해 GPU 메모리를 차지합니다.

## 날짜별 노트

- [2027-01-01](daily/2027-01-01.md)
- [2026-12-31](daily/2026-12-31.md)
- [2026-12-30](daily/2026-12-30.md)
- [2026-12-29](daily/2026-12-29.md)
- [2026-12-28](daily/2026-12-28.md)
- [2026-12-25](daily/2026-12-25.md)
- [2026-12-24](daily/2026-12-24.md)
- [2026-12-23](daily/2026-12-23.md)
- [2026-12-22](daily/2026-12-22.md)
- [2026-12-21](daily/2026-12-21.md)
- [2026-12-18](daily/2026-12-18.md)
- [2026-12-17](daily/2026-12-17.md)
- [2026-12-16](daily/2026-12-16.md)
- [2026-12-15](daily/2026-12-15.md)
- [2026-12-14](daily/2026-12-14.md)
- [2026-12-11](daily/2026-12-11.md)
- [2026-12-10](daily/2026-12-10.md)
- [2026-12-09](daily/2026-12-09.md)
- [2026-12-08](daily/2026-12-08.md)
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
