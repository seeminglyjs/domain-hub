# 활성 검사와 준비 검사(Liveness Probe · Readiness Probe): 헬스 체크를 둘로 나눠 연쇄 재시작 막기

> 분류: 기술 › 서비스 운영 · 작성: 2026-12-21 · 실린 노트: [2026-12-21](../../../daily/2026-12-21.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 서버에게 '다시 켜야 할 만큼 고장 났는가'와 '지금 요청을 받을 수 있는가'를 따로 물어, 잠깐의 문제로 서버가 줄줄이 재시작되지 않게 하는 방법입니다.

**그날 소식과 연결**: Spring Cloud 2026.0.1 에 Consul 의 gRPC 헬스 체크 지원이 들어가는 등, 헬스 체크는 서버 여러 대를 운영할 때 트래픽과 재시작을 정하는 기본 장치입니다.

## 1. 왜 필요한가

배달 앱 서버 여섯 대가 컨테이너로 떠 있고, 모두 DB 하나를 함께 쓴다고 가정합니다.

이 DB 가 30초 동안 느려졌는데, 서버의 헬스 체크(Health Check, 서버가 정상인지 묻는 주소) 하나에 DB 확인까지 넣어 두었다면 여섯 대가 동시에 '아프다'고 답합니다.

컨테이너 관리 도구는 아픈 서버를 다시 시작하므로 여섯 대가 한꺼번에 재시작되고, 그동안 요청을 받을 서버가 한 대도 남지 않습니다.

다시 뜬 서버들은 동시에 DB 연결을 새로 열어 막 회복하려는 DB 를 더 누릅니다.

문제의 뿌리는 '다시 시작해야 하는 고장'과 '잠시 요청만 받지 말아야 하는 상태'를 한 질문으로 묻는 데 있습니다.

헬스 체크를 두 질문으로 나누면 두 상황을 다르게 처리할 수 있습니다.

## 2. 동작 원리

식당 매니저가 직원에게 '몸이 아파서 집에 가야 하나요'와 '지금 주문을 더 받을 수 있나요'를 따로 묻는 장면과 같습니다.

몸이 아프면 집에 보내 쉬게 하고(재시작), 재료가 잠시 떨어졌으면 주문만 다른 직원에게 넘깁니다(트래픽 제외).

비유와 다른 점은, 실제 검사는 짧은 주기로 HTTP 요청을 반복해 보내고 정한 횟수만큼 연속으로 실패해야 판정이 바뀐다는 것입니다.

첫째, 활성 검사(Liveness Probe)는 '프로세스를 다시 시작해야 하는가'를 묻습니다.

이 검사가 실패하면 kubelet(각 서버 노드에서 컨테이너를 실행하고 감시하는 Kubernetes 프로그램)이 컨테이너를 죽이고 다시 시작합니다.

둘째, 준비 검사(Readiness Probe)는 '지금 요청을 받아도 되는가'를 묻습니다.

이 검사가 실패하면 그 서버는 요청을 나눠 받는 목록에서만 빠지고, 재시작은 일어나지 않습니다.

셋째, 기동 검사(Startup Probe)는 느리게 뜨는 서버를 위한 검사이며, 이 검사가 성공하기 전에는 앞의 두 검사를 돌리지 않습니다.

Kubernetes 의 기본값은 검사 간격 10초 · 응답 대기 1초 · 연속 실패 3번이므로, 활성 검사가 실패로 바뀌기까지 약 30초가 걸립니다.

Spring Boot Actuator(Spring Boot 의 운영용 상태 · 지표 주소 모음)는 이 두 질문에 맞춰 /actuator/health/liveness 와 /actuator/health/readiness 두 주소를 따로 제공합니다.

Spring Boot 는 이 두 주소에 DB 같은 외부 시스템 검사를 기본으로 넣지 않습니다.

그레이스풀 셧다운(Graceful Shutdown, 처리 중인 요청을 마치고 서버를 내리는 방식)이 시작되면 준비 상태만 '요청 거부'로 바뀌고 활성 상태는 '정상'으로 남습니다.

## 3. 예시 장면

가상의 쇼핑몰 서비스가 서버 여섯 대를 Kubernetes 에서 운영하고, 검사 간격은 10초 · 연속 실패 3번(기본값)이라고 가정합니다(예시 수치).

09:00:00 에 공유 DB 의 디스크가 느려져 쿼리가 5초씩 걸리기 시작합니다.

헬스 체크를 하나로 둔 구성에서는 09:00:30 무렵 여섯 대의 활성 검사가 모두 실패로 바뀌고, 여섯 대가 동시에 재시작됩니다.

재시작에 서버 한 대당 40초가 걸린다면 09:01:10 까지 모든 요청이 오류로 끝나고, DB 가 09:00:40 에 회복되어도 장애는 더 길어집니다.

검사를 둘로 나눈 구성에서는 활성 검사가 서버 프로세스만 보므로 재시작이 일어나지 않습니다.

준비 검사에 DB 확인을 넣었다면 여섯 대가 잠시 요청 목록에서 빠졌다가, DB 가 회복된 뒤 다음 검사에서 바로 돌아옵니다.

Kubernetes 공식 문서도 활성 검사를 잘못 설정하면 연쇄 장애(Cascading Failure, 한 곳의 문제가 다른 곳으로 번지는 장애)로 이어질 수 있다고 경고합니다.

## 4. 실무에서 확인할 점

failureThreshold(연속 몇 번 실패해야 실패로 볼지, 기본 3): 올리면 잠깐의 지연에 덜 흔들리고, 실제로 멈춘 서버를 늦게 발견합니다.

periodSeconds(검사 간격, 기본 10초): 줄이면 고장을 빨리 발견하고, 서버마다 검사 요청이 그만큼 늘어납니다.

timeoutSeconds(검사 응답을 기다리는 시간, 기본 1초): 올리면 GC(가비지 컬렉션, 안 쓰는 메모리 정리) 멈춤이나 CPU 제한으로 응답이 늦을 때 생기는 잘못된 실패가 줄고, 진짜 멈춤을 늦게 발견합니다.

기동 검사의 failureThreshold × periodSeconds(서버가 뜨기까지 기다려 주는 최대 시간): 실제 기동 시간보다 넉넉하게 잡아야 기동 중 재시작이 반복되지 않습니다.

management.endpoint.health.group.readiness.include(Spring Boot 준비 검사에 넣을 검사 목록): 공유 DB 를 넣으면 DB 장애 때 망가진 서버로 요청이 가지 않고, 대신 모든 서버가 동시에 빠져 전체가 503 응답을 낼 수 있습니다.

검사 주소는 가볍게 만들어야 하며, Kubernetes 의 HTTP 검사는 응답 본문을 10KiB 까지만 읽습니다.

kubectl describe pod 의 Events 에서 'Liveness probe failed' 와 재시작 횟수(Restarts)가 늘어나는지 확인하면 검사 설정이 서버를 불필요하게 재시작시키는지 알 수 있습니다.

## 5. 흔한 함정

첫째, 활성 검사에 DB · Redis 같은 외부 시스템 확인을 넣는 경우입니다. 외부 시스템이 잠시 느려지기만 해도 모든 서버가 동시에 재시작되고, 재시작은 외부 시스템 문제를 고치지 못합니다.

둘째, 기동이 오래 걸리는 서버에 기동 검사 없이 짧은 활성 검사만 두는 경우입니다. 서버가 다 뜨기 전에 활성 검사가 실패해 재시작이 끝없이 반복됩니다.

셋째, 준비 검사 안에서 무거운 쿼리를 돌리는 경우입니다. 서버 스무 대가 10초마다 검사하면 쿼리가 1분에 120번 실행되고, DB 가 느려질수록 검사가 더 늦어져 실패가 늘어납니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 활성 검사(Liveness Probe) | 프로세스를 다시 시작해야 할 만큼 고장 났는지 묻는 검사이며, 실패하면 컨테이너가 재시작됩니다. |
| 준비 검사(Readiness Probe) | 지금 요청을 받아도 되는지 묻는 검사이며, 실패하면 재시작 없이 요청 목록에서만 빠집니다. |
| 기동 검사(Startup Probe) | 느리게 뜨는 서버가 다 뜰 때까지 다른 두 검사를 미뤄 주는 검사입니다. |
| kubelet | Kubernetes 의 각 노드에서 컨테이너를 실행하고 검사를 돌려 재시작 여부를 정하는 프로그램입니다. |
| Spring Boot Actuator | Spring Boot 애플리케이션의 상태 · 지표를 HTTP 주소로 보여 주는 운영용 모듈입니다. |
| 연쇄 장애(Cascading Failure) | 한 부품의 문제가 다른 부품의 장애를 불러 전체로 번지는 장애입니다. |
| 그레이스풀 셧다운(Graceful Shutdown) | 새 요청은 받지 않고 처리 중인 요청을 마친 뒤 서버를 내리는 방식입니다. |

## 더 읽을 자료

1. [Spring Boot 문서: Actuator Endpoints(Kubernetes Probes 절)](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
2. [Kubernetes 문서: Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
3. [Kubernetes 문서: Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
4. [Spring 블로그: Liveness and Readiness Probes with Spring Boot](https://spring.io/blog/2020/03/25/liveness-and-readiness-probes-with-spring-boot/)
