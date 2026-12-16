# CPU 스로틀링(CPU Throttling)과 CFS 대역폭 제어(CFS Bandwidth Control): 컨테이너 CPU 한도에서 p99 지연이 튀는 이유

> 분류: 기술 › 시스템 · 작성: 2026-12-16 · 실린 노트: [2026-12-16](../../../daily/2026-12-16.md) · [전체 색인](../../../README.md)

**한 줄 정의**: 리눅스는 컨테이너의 CPU 한도를 기간마다 쓸 수 있는 CPU 시간으로 강제하므로, 스레드가 많은 서버는 평균 사용률이 낮아도 기간 안에서 시간을 다 써 버리고 남은 기간 동안 멈춥니다.

**그날 소식과 연결**: 같은 기간 PostgreSQL 운영 도구(Patroni · pgmetrics)가 새 버전을 냈지만, 이 주제는 그 소식과 직접 이어지지 않는 시스템 분야 개념입니다.

## 1. 왜 필요한가

예약 서비스의 API 서버 컨테이너에 CPU 한도 1개를 걸었고, 모니터링 화면의 CPU 사용률은 평균 40% 입니다.

그런데 응답 시간 p99 가 가끔 100ms 이상 튀고, 그 순간에도 CPU 사용률 그래프에는 이상이 보이지 않습니다.

원인은 CPU 한도가 '평균 사용률 상한'이 아니라 '짧은 기간마다 쓸 수 있는 CPU 시간 상한'으로 강제된다는 데 있습니다.

이 동작을 모르면 지연의 원인을 GC 나 DB 에서 찾느라 시간을 허비하게 됩니다.

## 2. 동작 원리

리눅스 CFS(Completely Fair Scheduler, 리눅스 기본 프로세스 스케줄러)의 대역폭 제어는 cgroup(Control Group, 프로세스 묶음별 자원 제한 장치)마다 기간(period)과 할당량(quota)을 둡니다.

cgroup v2 에서는 cpu.max 파일에 "$MAX $PERIOD" 형식으로 적고, 기본값은 "max 100000" 이며 단위는 마이크로초입니다.

그룹 안의 모든 스레드가 한 기간 동안 쓴 CPU 시간의 합이 할당량에 닿으면, 그 그룹의 스레드는 다음 기간이 시작될 때까지 실행되지 못합니다.

예시 수치로, 할당량 100ms · 기간 100ms(CPU 1개)인 컨테이너에서 스레드 8개가 코어 8개에 동시에 올라 일하면 할당량을 12.5ms 만에 다 쓰고 나머지 87.5ms 동안 멈춥니다.

할당량은 전역 풀에서 CPU 별로 slice 단위(기본 5ms)로 나눠 주며, 그 크기는 /proc/sys/kernel/sched_cfs_bandwidth_slice_us 로 정합니다.

cpu.max.burst 는 쓰지 않은 대역폭을 [0, $MAX] 범위 안에서 다음 기간으로 모아 둘 수 있게 하고, 기본값은 0 입니다.

## 3. 예시 장면

가상의 배달 앱 주문 API 가 노드 코어 16개 위 CPU 한도 2개 컨테이너에서 돈다고 가정합니다(예시 수치).

점심 시간에 요청이 몰리자 요청 처리 스레드와 GC 스레드가 여러 코어에서 동시에 돌아 100ms 기간의 할당량 200ms 를 약 15ms 만에 소진합니다.

그 순간 들어와 처리 중이던 요청은 약 85ms 동안 멈췄다가 다음 기간에 이어서 실행되어, CPU 계산이 5ms 인 요청도 응답이 90ms 넘게 걸립니다.

공개 사례로 Indeed 엔지니어링 블로그는 CPU 를 4.1개 할당받고 실제로 0.5개도 쓰지 않던 앱에서 스로틀링이 많이 일어났다고 보고했습니다.

같은 글은 원인 중 하나로 리눅스 4.18 에 들어간 커널 변경을 지목했고, 이 문제는 5.4 메인라인과 여러 배포판 커널의 백포트로 고쳐졌습니다.

그 사례에서 커널 수정과 설정 조정 뒤 최악 응답 지연이 2초 이상에서 30ms 로 줄었다고 합니다.

## 4. 실무에서 확인할 점

컨테이너 안에서 /sys/fs/cgroup/cpu.max 를 읽어 할당량과 기간을 확인하고, /sys/fs/cgroup/cpu.stat 의 nr_periods · nr_throttled · throttled_usec 가 늘어나는 속도를 봅니다.

nr_throttled 를 nr_periods 로 나눈 비율이 높은 시간대가 p99 지연이 튀는 시간대와 겹치는지 대조합니다.

Kubernetes 에서 CPU limit 은 스로틀링으로 강제되고, CPU request 는 노드 배치와 경쟁 시 CPU 시간 가중치에 쓰이므로 두 값의 역할을 나눠 정합니다.

Spring Boot 서버의 JVM 은 UseContainerSupport(리눅스 기본값 true)로 컨테이너의 프로세서 수를 판단하고, 이 값으로 GC · ForkJoinPool 스레드 수를 정합니다.

JVM 이 보는 프로세서 수를 바꿔야 하면 -XX:ActiveProcessorCount 로 덮어쓸 수 있습니다.

노드 커널 버전이 Indeed 글이 밝힌 수정 버전(5.4 이상 또는 해당 배포판 백포트) 이후인지도 확인합니다.

## 5. 흔한 함정

평균 CPU 사용률만 보고 여유가 있다고 판단하면, 100ms 기간 안의 순간 소진으로 생기는 지연을 놓칩니다.

요청 처리 스레드 풀 · GC 스레드 · 비동기 작업 스레드를 노드 코어 수에 맞춰 크게 잡으면, 같은 할당량을 더 짧은 시간에 소진해 멈추는 시간이 길어집니다.

스로틀링을 줄이려고 기간을 아주 짧게 바꾸면 커널 문서가 설명하듯 순간 처리 여유(burst capacity)가 줄어듭니다.

## 용어 풀이

| 용어 | 뜻 |
|---|---|
| CPU 스로틀링(CPU Throttling) | 그룹이 기간 안의 CPU 할당량을 다 써서 다음 기간까지 실행이 멈추는 상태입니다. |
| CFS 대역폭 제어(CFS Bandwidth Control) | 리눅스 스케줄러가 cgroup 마다 기간과 할당량으로 CPU 시간을 제한하는 기능입니다. |
| 컨트롤 그룹(Control Group, cgroup) | 리눅스에서 프로세스 묶음별로 CPU · 메모리 같은 자원 사용을 제한하고 집계하는 장치입니다. |
| cpu.max | cgroup v2 에서 기간마다 쓸 수 있는 최대 CPU 시간과 기간 길이를 정하는 파일입니다. |
| cpu.stat | cgroup v2 에서 CPU 사용 시간과 스로틀링 횟수 · 시간을 보여 주는 읽기 전용 파일입니다. |
| 슬라이스(Slice) | 전역 할당량을 CPU 별로 나눠 줄 때 한 번에 옮기는 CPU 시간 단위입니다. |
| UseContainerSupport | JVM 이 컨테이너 안에서 쓸 수 있는 메모리와 프로세서 수를 자동으로 판단하게 하는 옵션입니다. |
| ActiveProcessorCount | JVM 이 스레드 풀 크기를 계산할 때 쓰는 CPU 개수를 덮어쓰는 옵션입니다. |

## 더 읽을 자료

1. [Linux 커널 문서: CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html)
2. [Linux 커널 문서: Control Group v2 (CPU 절)](https://docs.kernel.org/admin-guide/cgroup-v2.html)
3. [Kubernetes 문서: Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
4. [Indeed Engineering: Unthrottled: Fixing CPU Limits in the Cloud](https://engineering.indeedblog.com/blog/2019/12/unthrottled-fixing-cpu-limits-in-the-cloud/)
5. [Indeed Engineering: CPU Throttling Regression Fix](https://engineering.indeedblog.com/blog/2019/12/cpu-throttling-regression-fix/)
6. [Oracle JDK 21 java 명령 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)
