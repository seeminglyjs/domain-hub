# 부하 차단(Load Shedding)과 동시 처리 한도(Concurrency Limit): 일부 요청을 빨리 거절해 나머지를 제시간에 처리하기

> 분류: 기술 › 과부하 · 작성: 2026-12-23 · 실린 노트: [2026-12-23](../../../daily/2026-12-23.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 서버가 감당할 수 있는 만큼만 받고 넘치는 요청은 바로 거절해서, 받은 요청은 제시간에 끝내는 방법입니다.

**그날 소식과 연결**: Cloudflare 의 UDP 공격 방어 소식은 한도를 모두가 공유할 때 정상 사용자까지 막히는 문제를 보여 주며, 이 글의 '흔한 함정'과 이어집니다.

## 1. 왜 필요한가

예약 서비스에 손님이 몰려, 서버가 처리할 수 있는 양보다 1.5배 많은 요청이 들어온다고 가정합니다. 이때 서버가 모든 요청을 받아 두면 넘치는 요청은 줄을 서서 기다립니다. 줄이 길어지면 손님은 기다리다 화면을 닫거나 새로고침합니다.

문제는 서버가 이 사실을 모른다는 점입니다. 서버는 이미 떠난 손님의 요청을 끝까지 계산하고, 그 결과는 아무도 받지 않습니다. CPU 와 DB 는 최대로 일하는데 성공한 응답은 거의 없는 상태가 됩니다.

그래서 처리량(Throughput, 일정 시간에 끝낸 요청 수)과 유효 처리량(Goodput, 그중 오류 없이 제시간에 끝나 쓸모가 있었던 요청 수)을 나눠 봐야 합니다. 부하 차단은 넘치는 요청을 초기에 거절해 유효 처리량을 지키는 방법입니다.

## 2. 동작 원리

놀이기구 입구에서 직원이 '지금 줄을 서도 폐장 전에 못 탑니다'라고 미리 알려 주는 장면과 같습니다. 늦게 온 사람은 바로 다른 곳으로 가고, 이미 줄을 선 사람은 제시간에 탑니다. 다만 서버의 손님은 거절당하면 곧바로 다시 올 수 있으므로, 언제 다시 오라는 안내까지 필요합니다.

거절 기준으로는 동시 처리 수(지금 처리 중이거나 서버 안에서 기다리는 요청 수)가 알맞습니다. 리틀의 법칙(Little's Law)에 따르면 동시 처리 수는 초당 요청 수에 평균 처리 시간을 곱한 값입니다. 예시 수치로 초당 1,000건이 0.1초씩 걸리면 동시에 100건이 서버 안에 있습니다. DB 가 느려져 1초씩 걸리면 요청 수가 그대로여도 동시에 1,000건이 됩니다. 초당 요청 수만 보면 이 변화를 놓치지만, 동시 처리 수에는 바로 나타납니다.

구현은 숫자 하나로 시작합니다. 요청이 들어올 때 숫자를 1 올리고, 끝날 때 1 내립니다. 숫자가 한도에 닿아 있으면 일을 시작하지 않고 HTTP 503(서버가 지금은 요청을 처리할 수 없다는 응답)을 돌려줍니다. 거절은 스레드 · 메모리 · DB 커넥션을 오래 잡기 전에 해야 비용이 적습니다.

한도를 서버가 스스로 조절하게 할 수도 있으며, 이를 적응형 동시성 제한(Adaptive Concurrency Limit)이라고 합니다. 한가할 때의 응답 시간을 기준으로 두고, 최근 응답 시간이 그보다 길어지면 안쪽에 줄이 생겼다고 보고 한도를 내립니다. Envoy(서비스 앞에서 요청을 중계하는 프록시)는 '기준 응답 시간에 여유분을 더한 값 ÷ 최근 응답 시간'을 현재 한도에 곱하고, 한도의 제곱근만큼을 더해 다음 한도를 정합니다. 예시 수치로 기준이 50ms, 여유분이 5ms, 최근 값이 110ms 이면 비율은 0.5입니다. 이때 한도 40은 약 26으로 내려갑니다.

## 3. 예시 장면

가상의 예약 서비스를 예시 수치로 따라가 봅니다. 서버 한 대에 DB 커넥션이 10개 있고, 요청마다 커넥션을 0.05초 사용합니다. 이 서버는 초당 200건까지 처리할 수 있습니다. 손님의 화면은 3초 안에 답이 없으면 포기합니다.

10:00:00 에 이벤트가 열려 초당 300건이 들어옵니다. 한도가 없으면 1초마다 100건씩 밀립니다. 10:00:06 에는 밀린 요청이 600건이 되어, 새 요청은 앞 요청이 끝나기만 3초를 기다립니다. 이때부터 먼저 온 순서대로 처리하는 서버는 이미 포기한 손님의 요청만 계산하게 됩니다.

같은 상황에서 동시 처리 한도를 40으로 두면 결과가 달라집니다. 41번째 요청부터는 바로 503을 받습니다. 받아들인 요청은 길어도 약 0.2초(40건 ÷ 초당 200건) 안에 끝납니다. 초당 약 100건은 거절되지만 약 200건은 계속 성공합니다.

공개 사례도 있습니다. Uber 는 DB 앞단의 고정 할당량 방식을 동시 처리 수 기반의 부하 관리로 바꾼 과정을 공개했습니다. 과부하 때 처리량은 초당 평균 3,000건에서 5,400건으로 80% 늘었습니다. 쓰기 요청의 p99 지연(100건 중 가장 느린 1건이 걸리는 시간)은 평균 3.1초에서 1.0초로 줄었다고 밝혔습니다.

## 4. 실무에서 확인할 점

먼저 요청이 기다리는 자리를 모두 적어 봅니다. Spring Boot 서버에서는 보통 Tomcat 의 연결, 작업 스레드, DB 커넥션 풀(Connection Pool, 미리 만들어 둔 DB 연결 묶음)에서 차례로 기다립니다.

server.tomcat.threads.max(동시에 요청을 처리할 스레드 수, 기본 200): 올리면 외부 응답을 기다리는 요청을 더 많이 받습니다. 반면 DB 커넥션이 그대로이면 커넥션을 기다리는 스레드만 늘어납니다.

HikariCP(Spring Boot 의 기본 JDBC 커넥션 풀 라이브러리)의 connectionTimeout(커넥션을 기다리는 최대 시간, 기본 30초): 올리면 짧은 혼잡을 넘길 수 있습니다. 반면 손님이 포기한 뒤에도 스레드가 계속 기다립니다. 화면이 3초 만에 포기한다면 30초는 너무 깁니다.

Spring 의 @ConcurrencyLimit(메서드를 동시에 실행할 수 있는 수, Spring Framework 7.0 도입): 올리면 거절이 줄고, 너무 올리면 DB 앞의 줄이 다시 길어집니다. 한도에 닿으면 기본 동작은 거절이 아니라 무제한 대기입니다. 바로 거절하려면 policy 를 REJECT 로 정합니다.

첫 한도는 부하 시험으로 정합니다. 요청을 처리 능력보다 훨씬 많이 보내도 성공 응답 수가 유지되는지 봅니다. 운영 지표는 동시 처리 수, 커넥션 대기 시간, 거절 수를 함께 봅니다. 거절된 요청은 매우 빨리 끝나므로 성공한 요청의 응답 시간과 나눠 집계해야 합니다.

```java
@Configuration
@EnableResilientMethods
class ResilienceConfig {}

@Service
class ReservationService {

    // 서버 한 대에서 동시에 40건까지만 실행하고, 넘으면 바로 거절
    @ConcurrencyLimit(limit = 40,
            policy = ConcurrencyLimit.ThrottlePolicy.REJECT)
    public Reservation reserve(ReserveCommand command) {
        // ...
    }
}
```

*Spring Framework 의 Resilience Features 문서와 ConcurrencyLimit API 문서에 있는 속성으로 구성한 예입니다. 40은 예시 수치이고, policy 속성은 7.0.3 부터 있습니다.*

## 5. 흔한 함정

첫째, 헬스 체크(Health Check, 서버가 살아 있는지 묻는 요청)까지 거절하는 경우입니다. 로드 밸런서는 바쁜 서버를 고장 난 서버로 보고 제외합니다. 그러면 남은 서버에 요청이 더 몰려 차례로 무너집니다. 헬스 체크는 한도에서 제외하거나 가장 높은 우선순위를 줍니다.

둘째, 거절당한 쪽이 곧바로 다시 요청하는 경우입니다. 거절이 새 요청을 만들어 부하가 줄지 않습니다. 503 응답에 Retry-After(다시 요청하기 전에 기다릴 시간을 알리는 헤더)를 담고, 호출하는 쪽은 재시도 횟수를 제한해야 합니다.

셋째, 모든 요청이 한도 하나를 공유하는 경우입니다. 무거운 보고서 조회나 정기 작업이 한도를 전부 차지하면 결제 요청까지 거절됩니다. 중요한 요청에 자리를 따로 남기고, 덜 중요한 요청부터 거절합니다. 또한 서버마다 따로 적용하는 한도는 서버 수만큼 곱해지므로, 서버를 늘릴 때 DB 가 받는 전체 동시 요청 수를 다시 계산해야 합니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 부하 차단(Load Shedding) | 과부하에 가까워질 때 일부 요청을 일부러 거절해 나머지를 정상 처리하는 방법입니다. |
| 유효 처리량(Goodput) | 처리한 요청 가운데 오류 없이 제시간에 끝나 요청한 쪽이 실제로 쓸 수 있었던 양입니다. |
| 동시 처리 수(Concurrency) | 한 시점에 서버 안에서 처리 중이거나 기다리는 요청의 수입니다. |
| 리틀의 법칙(Little's Law) | 안정된 상태에서 안에 머무는 평균 요청 수는 초당 요청 수와 평균 머무는 시간의 곱과 같다는 법칙입니다. |
| 적응형 동시성 제한(Adaptive Concurrency Limit) | 응답 시간의 변화를 보고 동시 처리 한도를 자동으로 올리고 내리는 방법입니다. |
| 커넥션 풀(Connection Pool) | DB 연결을 미리 만들어 두고 요청들이 돌려 쓰게 하는 묶음입니다. |
| Envoy | 서비스 앞이나 서비스 사이에서 요청을 중계하는 오픈소스 프록시입니다. |

## 더 읽을 자료

1. [Amazon Builders' Library: Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
2. [Google SRE Book: Handling Overload](https://sre.google/sre-book/handling-overload/)
3. [Google SRE Book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
4. [Netflix concurrency-limits (Java 라이브러리)](https://github.com/Netflix/concurrency-limits)
5. [Envoy 문서: Adaptive Concurrency](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter)
6. [Spring Framework API: ConcurrencyLimit](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/resilience/annotation/ConcurrencyLimit.html)
7. [Spring Framework 문서: Resilience Features](https://docs.spring.io/spring-framework/reference/core/resilience.html)
8. [HikariCP README](https://github.com/brettwooldridge/HikariCP)
9. [Uber: From Static Rate Limiting to Intelligent Load Management](https://www.uber.com/kr/en/blog/from-static-rate-limiting-to-intelligent-load-management/)
