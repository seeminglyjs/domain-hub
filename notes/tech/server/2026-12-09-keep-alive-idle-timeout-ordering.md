# 연결 재사용(Keep-Alive)과 유휴 타임아웃(Idle Timeout) 순서: 로드 밸런서 뒤에서 가끔 502 가 나는 이유

> 분류: 기술 › 서버 · 작성: 2026-12-09 · 실린 노트: [2026-12-09](../../../daily/2026-12-09.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 로드 밸런서와 서버가 같은 TCP 연결을 재사용할 때, 서버 쪽 유휴 타임아웃을 로드 밸런서보다 길게 두어야 이미 닫힌 연결로 요청을 보내는 일을 막을 수 있습니다.

**그날 소식과 연결**: Kueue 소식처럼 자원을 확보한 뒤에 일을 받는 설계와, 서버가 연결을 닫기 전에 앞단이 먼저 정리하게 하는 이 개념은 순서를 맞춘다는 점에서 이어집니다.

## 1. 왜 필요한가

로드 밸런서 뒤에서 도는 웹 서비스에서 하루에 몇 건씩 원인을 알 수 없는 502 Bad Gateway 가 나는 경우가 있습니다.

서버 로그에는 해당 요청이 아예 기록되지 않아서, 서버는 멀쩡하다고 판단하기 쉽습니다.

이 오류는 트래픽이 한산한 시간에 더 자주 보이고, 부하를 올려 재현하려 하면 오히려 사라집니다.

원인은 로드 밸런서와 서버가 같은 TCP 연결을 재사용하면서, 서버가 먼저 연결을 닫는 순간 로드 밸런서가 그 연결로 요청을 보내는 데 있습니다.

## 2. 동작 원리

HTTP/1.1 의 연결 재사용(Keep-Alive)은 요청 하나가 끝난 뒤에도 TCP 연결을 닫지 않고 다음 요청에 다시 쓰는 방식입니다.

연결을 새로 맺는 비용(TCP 핸드셰이크, TLS 협상)을 아끼려고 로드 밸런서는 서버 쪽 연결을 풀에 모아 두고 재사용합니다.

양쪽은 각자 유휴 타임아웃(Idle Timeout)을 갖고 있어서, 정해진 시간 동안 요청이 없으면 자기 쪽에서 연결을 닫습니다.

서버가 먼저 닫으면 FIN 패킷이 로드 밸런서에 도착하기 전의 아주 짧은 틈에 로드 밸런서가 그 연결로 요청을 보낼 수 있고, 서버는 RST 로 응답해 요청이 실패합니다.

로드 밸런서 쪽 타임아웃이 더 짧으면 연결을 닫는 쪽이 항상 로드 밸런서이므로, 로드 밸런서가 닫힌 연결을 재사용하는 일이 생기지 않습니다.

AWS 의 ALB(Application Load Balancer, AWS 의 HTTP 로드 밸런서) 문서는 유휴 타임아웃 기본값을 60초로 두고, 애플리케이션의 유휴 타임아웃을 로드 밸런서보다 길게 설정하라고 권고합니다.

## 3. 예시 장면

가상의 예약 서비스가 ALB 뒤에 Spring Boot 서버 세 대를 두고, 서버의 연결 재사용 대기 시간을 20초로 두었다고 가정합니다(예시 수치입니다).

새벽 3시 00분 00초에 요청 하나가 서버 A 와의 연결 1번으로 처리되고, 그 뒤로 이 연결에는 요청이 없습니다.

3시 00분 20초에 서버 A 가 연결 1번을 닫으려고 FIN 을 보내는데, 같은 순간 새 예약 조회 요청이 들어와 ALB 가 아직 열려 있다고 알고 있는 연결 1번을 선택합니다.

서버 A 는 이미 닫은 연결로 들어온 요청에 RST 로 응답하고, ALB 는 사용자에게 502 를 돌려줍니다.

서버의 대기 시간을 65초로 늘리면 ALB 가 60초에 먼저 연결을 정리하므로 같은 장면이 다시 생기지 않습니다.

## 4. 실무에서 확인할 점

Spring Boot 의 내장 Tomcat 은 server.tomcat.keep-alive-timeout 으로 다음 요청을 기다리는 시간을 정하고, 이 값을 지정하지 않으면 connectionTimeout 값을 씁니다.

Tomcat 문서에 따르면 connectionTimeout 의 코드 기본값은 60000ms 이고, Tomcat 배포판의 기본 server.xml 은 20000ms 로 둡니다. 실제로 쓰이는 값을 설정 파일에서 직접 확인합니다.

Node.js 로 띄운 Next.js 서버는 http 서버의 keepAliveTimeout 기본값이 5초라서, 로드 밸런서 뒤에 두면 이 값을 로드 밸런서보다 길게 올려야 합니다.

nginx 를 서버 앞의 리버스 프록시로 둘 때는 upstream 의 keepalive_timeout(기본 60초)이 뒤쪽 애플리케이션의 대기 시간보다 짧은지 확인합니다.

지표로는 로드 밸런서의 502 건수와 서버 접근 로그 건수를 같은 시간대로 비교합니다. 로드 밸런서에만 502 가 찍히고 서버에는 기록이 없다면 이 문제를 먼저 의심합니다.

규칙은 한 줄로 정리할 수 있습니다: 앞단으로 갈수록 유휴 타임아웃을 짧게, 뒷단으로 갈수록 길게 둡니다.

## 5. 흔한 함정

로드 밸런서의 유휴 타임아웃만 늘리고 서버 값은 그대로 두면, 서버가 먼저 닫는 틈이 오히려 넓어져 502 가 늘어납니다.

요청 처리 시간 제한(읽기 타임아웃)과 연결 재사용 대기 시간을 같은 설정으로 착각해, 엉뚱한 값을 늘리고 문제가 사라지지 않는 경우가 많습니다.

로드 밸런서와 서버 사이에 nginx · 서비스 메시 프록시가 한 단계 더 있으면 각 구간마다 순서를 맞춰야 하며, 한 구간만 맞추면 다른 구간에서 같은 오류가 납니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 연결 재사용(Keep-Alive) | HTTP 요청이 끝난 뒤에도 TCP 연결을 닫지 않고 다음 요청에 다시 쓰는 방식입니다. |
| 유휴 타임아웃(Idle Timeout) | 연결에 오가는 데이터가 없을 때 연결을 닫기 전까지 기다리는 시간입니다. |
| ALB | Application Load Balancer 의 약자로, AWS 가 제공하는 HTTP · HTTPS 로드 밸런서입니다. |
| FIN · RST | FIN 은 TCP 연결을 정상적으로 닫겠다는 신호이고, RST 는 연결을 즉시 끊는 신호입니다. |
| Tomcat | Spring Boot 가 기본으로 내장해 HTTP 요청을 받는 Java 서버입니다. |
| 리버스 프록시(Reverse Proxy) | 클라이언트 요청을 대신 받아 뒤쪽 서버로 넘겨 주는 서버입니다. |

## 더 읽을 자료

1. [AWS ELB 문서: Edit attributes for your Application Load Balancer (Connection idle timeout)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)
2. [Apache Tomcat 10.1 문서: The HTTP Connector (keepAliveTimeout · connectionTimeout)](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)
3. [Spring Boot 문서: Common Application Properties (server.tomcat.keep-alive-timeout)](https://docs.spring.io/spring-boot/appendix/application-properties/index.html)
4. [nginx 문서: ngx_http_upstream_module (keepalive_timeout)](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive)
5. [Node.js 문서: http server.keepAliveTimeout](https://nodejs.org/api/http.html#serverkeepalivetimeout)
