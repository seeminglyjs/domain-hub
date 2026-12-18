# 이벤트 루프 블로킹(Event Loop Blocking): Node.js 서버에서 무거운 작업 하나가 모든 요청을 멈추게 하는 이유

> 분류: 기술 › 언어 · 작성: 2026-12-18 · 실린 노트: [2026-12-18](../../../daily/2026-12-18.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 요청을 하나의 실행 줄에서 번갈아 처리하는 서버에서, 오래 걸리는 계산 하나가 그 줄을 붙잡아 다른 요청이 모두 기다리게 되는 현상입니다.

**그날 소식과 연결**: 같은 날 소식은 Spring 의 프록시 헤더 처리 변경이라 직접 이어지지 않습니다. Next.js 처럼 Node.js 위에서 화면을 서버에서 그리는 서비스라면 이 개념이 응답 지연과 바로 이어집니다.

## 1. 왜 필요한가

쇼핑몰 서버가 평소에는 요청 하나를 20ms 안에 돌려준다고 가정합니다.

어느 날 한 사용자가 50MB 짜리 주문 내역 파일을 올리고, 서버가 그 파일을 한 번에 JSON 으로 해석합니다.

그 1초 남짓한 시간 동안 같은 서버로 들어온 다른 사용자 수백 명의 요청은 전혀 처리되지 않습니다.

CPU 사용률은 한 코어만 바쁘고, 메모리와 DB 는 여유가 있는데도 응답 지연 p99 가 1초를 넘습니다.

이런 일이 생기는 이유는 Node.js 가 JavaScript 코드를 실행 줄 하나에서만 돌리기 때문입니다.

이 구조를 모르면 원인을 DB 나 네트워크에서 찾다가 시간을 보내게 됩니다.

## 2. 동작 원리

이벤트 루프(Event Loop, 할 일 목록을 돌며 준비된 작업의 콜백을 하나씩 실행하는 반복문)는 계산대가 하나뿐인 가게와 같습니다. 손님 한 명이 계산대에서 물건 수백 개를 하나씩 찍으면 뒤에 선 손님은 아무리 간단한 계산이라도 기다립니다. 다만 실제 Node.js 에는 뒤편에 따로 일하는 직원(워커 풀)이 있어, 파일 읽기 같은 일은 계산대 밖으로 넘길 수 있다는 점이 비유와 다릅니다.

Node.js 공식 문서는 스레드를 두 종류로 나눕니다. 하나는 JavaScript 콜백과 네트워크 입출력을 처리하는 이벤트 루프 하나이고, 다른 하나는 libuv(Node.js 의 비동기 입출력 라이브러리)가 만든 워커 풀(Worker Pool, 오래 걸리는 작업을 대신 처리하는 스레드 묶음)입니다.

이벤트 루프는 단계(Phase)를 순서대로 돕니다. 타이머(setTimeout) 콜백을 실행하는 timers 단계, 새 입출력 이벤트를 받는 poll 단계, setImmediate 콜백을 실행하는 check 단계, 연결 종료 콜백을 실행하는 close callbacks 단계가 주요 단계입니다.

네트워크 요청을 기다리는 동안에는 이벤트 루프가 OS 의 대기 기능(예: Linux 의 epoll)에 맡기고 다른 콜백을 처리하므로, 연결 수천 개를 스레드 하나로 다룰 수 있습니다.

문제는 콜백 하나가 CPU 를 오래 쓸 때입니다. 그 콜백이 끝날 때까지 루프가 다음 단계로 넘어가지 못하므로, 새 요청 수신 · 타이머 · 다른 응답 전송이 모두 멈춥니다.

공식 문서가 드는 예는 세 가지입니다. 큰 입력의 JSON.parse · JSON.stringify(예시 수치: 약 50MB 문자열에서 parse 1.3초), 입력에 따라 시간이 폭증하는 정규식(ReDoS, Regular expression Denial of Service), 그리고 이름 끝에 Sync 가 붙은 동기 API(예: fs.readFileSync, crypto.pbkdf2Sync, zlib.inflateSync)입니다.

워커 풀도 무한하지 않습니다. 파일 시스템 API 와 crypto.pbkdf2 · crypto.scrypt · zlib 같은 비동기 API, dns.lookup 이 워커 풀을 쓰므로, 긴 작업 몇 개가 워커를 모두 차지하면 그 뒤의 파일 읽기와 DNS 조회까지 줄을 섭니다.

## 3. 예시 장면

가상의 예약 서비스가 Next.js 로 예약 목록 화면을 서버에서 그려 보낸다고 가정합니다(시각과 수치는 예시입니다).

10:00:00 에 관리자가 1년 치 예약 20만 건을 한 화면에 그리는 요청을 보냅니다. 서버는 DB 결과를 받은 뒤 큰 배열을 정렬하고 HTML 을 만드는 데 CPU 를 2초 동안 씁니다.

10:00:00 부터 10:00:02 사이에 같은 서버로 들어온 일반 사용자 요청 300건은 연결만 맺어진 채 대기합니다. 로드 밸런서의 헬스 체크(서버가 살아 있는지 주기적으로 묻는 요청)도 응답을 받지 못합니다.

10:00:02 에 루프가 풀리면서 밀린 요청이 한꺼번에 처리되고, 지연 그래프에 2초짜리 봉 모양이 생깁니다. 헬스 체크 기준이 1초였다면 로드 밸런서가 이 서버를 잠시 대상에서 제외하는 일도 생깁니다.

해결은 두 갈래입니다. 하나는 계산을 잘게 나눠 중간중간 setImmediate 로 루프에 차례를 돌려주는 분할(Partitioning)이고, 다른 하나는 그 계산을 워커 스레드나 별도 프로세스로 넘기는 위임(Offloading)입니다. 이 장면에서는 20만 건을 한 화면에 그리지 않고 페이지 단위로 나누는 것이 가장 간단한 해결입니다.

## 4. 실무에서 확인할 점

이벤트 루프 지연(Event Loop Delay, 루프가 예정보다 늦게 도는 시간): Node.js 의 perf_hooks.monitorEventLoopDelay 로 히스토그램을 받아 p99 를 지표로 내보내면, 값이 오를 때 루프를 막는 코드가 있다고 판단할 수 있습니다.

이벤트 루프 사용률(ELU, Event Loop Utilization, 루프가 쉬지 않고 일한 시간의 비율): performance.eventLoopUtilization 이 돌려주는 utilization 이 1 에 가까우면 루프가 포화된 것이며, 이 값은 CPU 사용률과 다른 지표라 함께 봐야 합니다.

monitorEventLoopDelay 의 resolution(측정 간격, 기본 10ms): 값을 낮추면 짧은 막힘까지 잡히지만 측정 자체의 부담이 조금 늘어납니다.

워커 풀 크기(UV_THREADPOOL_SIZE 환경 변수): 값을 올리면 파일 · 암호 연산이 덜 기다리지만, 컨테이너 CPU 한도보다 크게 잡으면 스레드끼리 CPU 를 다투어 오히려 느려집니다.

코드 검토에서는 요청 처리 경로에 Sync 로 끝나는 API, 크기 제한 없는 JSON.parse, 사용자 입력을 받는 정규식이 있는지 확인합니다.

컨테이너 여러 개로 띄우는 서비스라면 루프 지연이 오른 인스턴스만 응답이 느려지므로, 인스턴스별로 지표를 나눠 봐야 원인을 찾을 수 있습니다.

```javascript
import { monitorEventLoopDelay } from 'node:perf_hooks';
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
// Do something.
h.disable();
console.log(h.min);
console.log(h.max);
console.log(h.mean);
console.log(h.percentile(99));
```

*Node.js API 문서 perf_hooks 의 monitorEventLoopDelay 예제를 줄여 옮겼습니다. 값의 단위는 나노초입니다.*

## 5. 흔한 함정

async 함수로 감싸면 막히지 않는다고 오해하는 경우가 많습니다. async 안에서도 JSON.parse 나 반복문 같은 계산은 같은 실행 줄에서 돌므로, 결과는 똑같이 모든 요청이 기다리는 것입니다.

CPU 사용률만 보고 서버가 여유롭다고 판단하는 경우도 있습니다. Node.js 프로세스는 JavaScript 를 코어 하나에서만 돌리므로, 4코어 서버의 CPU 가 25% 로 보여도 루프는 이미 꽉 찼을 수 있습니다.

무거운 계산을 요청마다 새 자식 프로세스로 넘기는 경우도 함정입니다. 공식 문서도 요청마다 프로세스를 만들지 말라고 하며, 프로세스를 띄우는 비용이 계산 비용보다 커지고 요청이 몰리면 프로세스 수가 폭증합니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| 이벤트 루프(Event Loop) | 준비된 작업의 콜백을 하나씩 꺼내 실행하는 반복문이며, Node.js 는 JavaScript 를 이 루프 하나에서 실행합니다. |
| 워커 풀(Worker Pool) | libuv 가 만든 스레드 묶음으로, 파일 시스템 · 일부 암호 연산 · 압축처럼 오래 걸리는 작업을 이벤트 루프 대신 처리합니다. |
| libuv | Node.js 가 쓰는 C 라이브러리로, 이벤트 루프와 워커 풀 같은 비동기 입출력 기능을 제공합니다. |
| 이벤트 루프 사용률(Event Loop Utilization) | 이벤트 루프가 OS 의 대기 상태 밖에서 일한 시간의 비율로, 1 에 가까울수록 루프가 쉬지 못하고 있다는 뜻입니다. |
| 정규식 서비스 거부(ReDoS) | 특정 입력에서 처리 시간이 폭증하는 정규식을 이용해 서버를 멈추게 만드는 공격이나 현상입니다. |
| 분할(Partitioning) | 긴 계산을 작은 조각으로 나누고 조각 사이마다 이벤트 루프에 차례를 돌려주는 방법입니다. |
| 위임(Offloading) | 무거운 계산을 워커 스레드나 별도 프로세스로 넘겨 이벤트 루프가 계속 요청을 받게 하는 방법입니다. |

## 더 읽을 자료

1. [Node.js 공식 안내: Don't Block the Event Loop (or the Worker Pool)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
2. [Node.js 공식 안내: The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
3. [Node.js API 문서: Performance measurement APIs(perf_hooks)](https://nodejs.org/api/perf_hooks.html)
