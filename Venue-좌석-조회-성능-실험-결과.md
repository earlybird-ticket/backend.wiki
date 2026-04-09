# 1000명 동시 예매 시나리오 부하 테스트 결과

## 1. 개요

1000명이 동시에 예매를 시작하는 시나리오에서 전체 플로우의 성공률과 지연시간 그리고 병목 구간을 파악하기 위해 수행한 테스트입니다. 핵심 질문은 두 가지였습니다.
최종 예매 성공률은 충분한가, 그리고 전체 지연은 어느 구간에서 만들어지는가.

## 2. 테스트 환경 및 조건



- 동시 진입 사용자: 1000명
- 부하 모델: `shared-iterations`
- 실행 방식: 1000 VU가 동시에 진입해 각자 1회의 예매 플로우 수행
- 사용자 구성: 각 VU에 서로 다른 사전 발급 토큰 주입
- 좌석 조회 방식: C-2A 기반 시나리오 적용
  - 좌석 가용 인덱스는 API 조회
  - 정적 좌석 정보는 CDN 직접 조회
- 재시도 정책:
  - 좌석 확보 플로우 최대 5회 재시도
  - 결제 생성/확정 단계 최대 5회 재시도
- 실행 환경: NCP
- 데이터 저장소: NCP 관리형 자원 사용
- 부하 발생기 상태: K6 CPU 4.13%, 메모리 19%, RX 2.28 Mb/s, TX 202 Kb/s
  - 부하 발생기 자원 한계로 인한 결과 왜곡은 없다고 판단

구성 요소 | 역할 | 스펙
-- | -- | --
Server | 공통 서버/기반 서비스 | c2-g3a (vCPU 2, Memory 4GB)
Auth | 인증 서비스 | c2-g3a (vCPU 2, Memory 4GB)
Gateway | 전체 요청 진입점 | c4-g3a (vCPU 4, Memory 8GB)
Venue | 좌석 조회·확인·선점 | c4-g3a (vCPU 4, Memory 8GB)
Venue PostgreSQL | Venue 전용 DB | 2 vCPU, Memory 8GB
Payment | 결제 생성·확정 | c4-g3a (vCPU 4, Memory 8GB)
Payment PostgreSQL | Payment 전용 DB | 2 vCPU, Memory 8GB
Reservation | 예약 처리 | c4-g3a (vCPU 4, Memory 8GB)
Reservation PostgreSQL | Reservation 전용 DB | 2 vCPU, Memory 8GB
Redis | 캐시·좌석 선점 데이터 | G3-1.5GB
Kafka Manager | Kafka 관리 노드 | STAND, vCPU 2, Memory 8GB, SSD 50GB
Kafka Broker | 메시지 브로커 | STAND, vCPU 2, Memory 8GB, SSD 50GB × 3
k6 | 부하 발생기 | c4-g3a (vCPU 4, Memory 8GB)
Prometheus | 메트릭 수집 | c2-g3a (vCPU 2, Memory 4GB)
Grafana | 메트릭 시각화 | c2-g3a (vCPU 2, Memory 4GB)

각 서비스는 독립 인스턴스로 분리했고, Venue·Payment·Reservation은 각각 별도 PostgreSQL 인스턴스를 사용했습니다.

## 3. 전체 예매 플로우 요약

최종 예매 성공률은 98.9%, 최종 예매 성공 처리량은 초당 51건이었다. 성공한 전체 예매 플로우의 지연시간은 중앙값 3.36초, P95 4.23초로 흐름은 안정적으로 완료됐지만, 절대 지연은 여전히 큰 편이었다.

전체 플로우를 좌석 확보와 결제 단계로 나누어 보면 병목은 결제보다 좌석 확보 단계에 집중됐다.

## 4. 단계별 분석

### 4.1 좌석 확보 단계

좌석 확보 성공률은 98.9%였고, 전체 사용자 중 65%는 첫 시도에 바로 좌석을 확보했다. 좌석 획득 시도 횟수는 중앙값 1회, P95 4회였으며 좌석 확보 플로우 지연시간은 중앙값 2.22초, P95 3.83초였다. 즉 대부분의 사용자는 한 번에 좌석 확보에 성공했지만, 일부 요청은 경쟁 상황으로 인해 재시도를 거치며 tail latency를 키웠다.

좌석 확보 단계는 좌석 조회, 좌석 확인, 좌석 선점의 세 단계로 구성된다.

- **좌석 조회**: 성공률 100%, 처리량 83.1건/s, 총 실행 건수 1,599건. 지연 시간은 중앙값 571ms, P95는 1.44s였다. 조회 자체는 안정적으로 수행됐다.
- **좌석 확인**: 성공률 85.3%, 처리량 70.9건/s, 총 실행 건수 1,613건. 지연 시간은 중앙값 467ms, P95는 874ms였다. 조회 대비 성공률이 떨어지기 시작했다.
- **좌석 선점**: 성공률 71.87%, 처리량 50.9건/s, 총 실행 건수 1,376건. 지연 시간은 중앙값 463ms, P95는 809ms였다. 확인 단계에서 살아남은 요청이 최종 선점 단계에서 다시 경쟁하며 성공률이 추가로 감소했다.

좌석 조회 성공률과 CDN 조회 성공률이 100%, seat lookup empty rate도 0%였다. 즉 좌석이 소진되어 실패한 것이 아니라, 좌석 확인·선점 단계에서의 경쟁 충돌이 전체 성공률 저하와 지연 증가의 주된 원인으로 해석된다. 실제로 좌석 선점 단계의 409 비율은 28.12%로 나타났고, 이는 경쟁 상황에서 동일 좌석에 대한 동시 선점 시도가 집중됐음을 보여준다.

한편 좌석 조회는 실패 없이 안정적으로 수행됐지만, 지연시간 P95는 1.44초로 상대적으로 높게 나타났다. 좌석 확인·선점 단계에서 Redis Lua 스크립트를 사용하고 동일 Redis 인스턴스를 공유하는 구조를 고려하면, 경쟁이 심한 구간에서 Lua 실행이 Redis 자원 경합을 유발해 좌석 조회 요청의 tail latency를 일부 증가시켰을 가능성이 있다.

### 4.2 결제 단계

결제 단계에 진입한 요청 기준으로 결제 성공률은 100%였다. 결제 플로우 지연시간은 중앙값 958ms, P95 1.49초였다.
- **결제 생성**: 성공률 100%, 처리량 50.9건/s, 실행 989건. 지연시간은 중앙값 461ms, P95는 810ms였다.
- **결제 확정**: 성공률 100%, 처리량 50.9건/s, 실행 989건. 지연시간은 중앙값 425ms, P95는 925ms였다.

결제 단계는 실패를 유발하는 구간은 아니었지만, 전체 지연에 일정 부분 기여했다. 다만 전체 흐름 관점에서는 좌석 확보 단계보다 우선순위가 높은 병목으로 보이지 않았다.

## 5. 인프라 지표

### 5.1 Gateway

Gateway 요청량은 초당 143~146건 수준이었고, HTTP 4XX 비율은 9.3~9.65%였다. 응답 시간은 P95 690~830ms, P99 912~971ms, CPU 사용률은 13.8~17% 수준이었다.

4XX는 좌석 확인·선점 경쟁에 따른 도메인 실패 응답으로 해석하는 것이 타당하며, CPU 포화나 5XX 급증 패턴은 관측되지 않았다. 따라서, Gateway는 전체 흐름의 1차 병목으로 판단하긴 어렵다.

### 5.2 Payment — Hikari 커넥션 풀

Payment 내부 처리시간과 Gateway에서 Payment route를 통과하는 지연시간 대비, Hikari acquire 대기가 일부 회차에서 관측됐다. acquire 대기는 P95 약 170~360ms, 최대 768ms 수준이었고, active connections는 약 26, TPS는 38~40대 수준이었다. DB CPU·active connections·deadlock/conflict 기준으로는 포화 징후가 뚜렷하지 않았으므로, 결제 구간 지연은 Payment 내부 비즈니스 로직 자체보다 커넥션 획득 대기의 영향을 일부 받았을 가능성이 있으며 후속 확인 대상으로 판단했다.

### 5.3 부하발생기 (K6)

K6 호스트 CPU는 4.13%, 메모리는 19%, RX는 2.28Mb/s, TX는 202Kb/s수준이었다. 따라서 부하발생기 자원 부족으로 인해 결과가 왜곡됐다고 볼 근거는 없었다.

## 6. 종합 수치 요약

단계 | 성공률 | 처리량(건/s) | 실행 건수 | 중앙값 | P95
-- | -- | -- | -- | -- | --
전체 예매 플로우 | 98.9% | 51.0 | 1,000 | 3.36s | 4.23s
좌석 확보 플로우 | 98.9% | 51.0 | 1,000 | 2.22s | 3.83s
좌석 조회 | 100% | 83.1 | 1,591 ~ 1,613 | 571ms | 1.44s
좌석 확인 | 85.3% | 70.9 | 1,591 ~ 1,613 | 467ms | 874ms
좌석 선점 | 71.87% | 50.9 | 1,270 ~ 1,377 | 463ms | 809ms
결제 플로우 | 100%* | 50.9 | 984 ~ 989 | 958ms | 1.49s
결제 생성 | 100%* | 50.9 | 984 ~ 989 | 461ms | 810ms
결제 확정 | 100%* | 50.9 | 984 ~ 989 | 425ms | 925ms

**\* 결제 단계에 진입한 요청 기준**

## 7. 결론 및 후속 과제

이번 테스트에서 최종 성공률은 98.9%로 높게 유지됐지만, 성공 플로우 P95가 4.23초로 절대 지연은 여전히 큰 편이었다. 좌석 조회 단계는 안정적이었고, 핵심 병목은 좌석 확인·선점 경쟁 구간에 집중됐다. 조회와 CDN 단계는 충분히 안정적이었고, 최종 실패와 tail latency는 경쟁 충돌에서 주로 발생했다.

결제 단계는 안정적으로 완료됐지만, 전체 지연에 일정 부분 기여했다. 다만 이번 라운드 기준 결제는 실패를 유발하는 구간이 아니었고, 전체 흐름의 1차 병목으로 보이진 않았다.

후속 과제는 다음과 같다.
- 좌석 확인·선점 경쟁 충돌 감소 전략 검토
- 좌석 조회·확인·선점 구간의 Redis 자원 경합 영향 추가 검증
- Payment 커넥션 풀 대기 구간에 대한 추가 확인

## Appendix

<details>
<summary> A. K6 원본 결과 (1·2·4회)</summary>

```bash
  █ TOTAL RESULTS 

    checks_total.......: 8011   410.652979/s
    checks_succeeded...: 92.42% 7404 out of 8011
    checks_failed......: 7.57%  607 out of 8011

    ✓ seat lookup status is 200
    ✓ cdn lookup status is 200
    ✗ seat check passed with 200
      ↳  79% — ✓ 1270 / ✗ 321
    ✗ seat preempt status is 2xx
      ↳  77% — ✓ 984 / ✗ 286
    ✓ payment creation status is 2xx
    ✓ payment confirm status is 2xx

    CUSTOM
    cdn_lookup_duration...................: avg=51.23ms  min=1ms    med=10ms     max=558ms p(90)=184ms    p(95)=205ms   
    cdn_lookup_http_success_rate..........: 100.00% 1591 out of 1591
    cdn_lookup_success_count..............: 1591    81.556471/s
    end_to_end_flow_duration..............: avg=3.34s    min=1.55s  med=3.39s    max=4.47s p(90)=4.24s    p(95)=4.32s   
    final_booking_success_count...........: 984     50.44096/s
    final_booking_success_rate............: 98.40%  984 out of 1000
    payment_confirm_duration..............: avg=454.62ms min=52ms   med=425ms    max=1.06s p(90)=779ms    p(95)=850.09ms
    payment_confirm_flow_duration.........: avg=454.64ms min=52ms   med=425ms    max=1.06s p(90)=779ms    p(95)=850.09ms
    payment_confirm_http_success_rate.....: 100.00% 984 out of 984
    payment_confirm_retry_count...........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_confirm_success_count.........: 984     50.44096/s
    payment_confirm_success_rate..........: 100.00% 984 out of 984
    payment_creation_duration.............: avg=508.97ms min=14ms   med=534ms    max=961ms p(90)=764ms    p(95)=810.54ms
    payment_creation_flow_duration........: avg=509ms    min=14ms   med=534ms    max=961ms p(90)=764ms    p(95)=810.54ms
    payment_creation_http_success_rate....: 100.00% 984 out of 984
    payment_creation_retry_count..........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_creation_success_count........: 984     50.44096/s
    payment_creation_success_rate.........: 100.00% 984 out of 984
    payment_flow_duration.................: avg=963.65ms min=78ms   med=957ms    max=1.85s p(90)=1.44s    p(95)=1.53s   
    seat_acquire_first_try_success_rate...: 67.60%  676 out of 1000
    seat_acquire_flow_duration............: avg=2.39s    min=752ms  med=2.29s    max=4.08s p(90)=3.73s    p(95)=3.89s   
    seat_acquire_retry_count..............: avg=607µs    min=0s     med=0s       max=5ms   p(90)=2ms      p(95)=3ms     
    seat_acquire_success_count............: 984     50.44096/s
    seat_acquire_success_rate.............: 98.40%  984 out of 1000
    seat_check_duration...................: avg=450.72ms min=6ms    med=422ms    max=1.16s p(90)=807ms    p(95)=874.5ms 
    seat_check_http_success_rate..........: 79.82%  1270 out of 1591
    seat_check_success_count..............: 1270    65.101646/s
    seat_lookup_duration..................: avg=639.29ms min=7ms    med=571ms    max=2.11s p(90)=1.74s    p(95)=1.89s   
    seat_lookup_empty_rate................: 0.00%   0 out of 1591
    seat_lookup_http_success_rate.........: 100.00% 1591 out of 1591
    seat_lookup_success_count.............: 1591    81.556471/s
    seat_preempt_duration.................: avg=455.6ms  min=6ms    med=463ms    max=1.18s p(90)=784ms    p(95)=855.55ms
    seat_preempt_http_success_rate........: 77.48%  984 out of 1270
    seat_preempt_rejected_rate............: 22.51%  286 out of 1270
    seat_preempt_success_count............: 984     50.44096/s
    successful_end_to_end_flow_duration...: avg=3.33s    min=1.55s  med=3.37s    max=4.47s p(90)=4.24s    p(95)=4.32s   

    HTTP
    http_req_duration.....................: avg=379.74ms min=1.44ms med=371.11ms max=1.18s p(90)=755.69ms p(95)=833.64ms
      { expected_response:true }..........: avg=369.5ms  min=1.44ms med=361.29ms max=1.18s p(90)=748.08ms p(95)=819.94ms
    http_req_failed.......................: 7.57%   607 out of 8013
    http_reqs.............................: 8013    410.755501/s

    EXECUTION
    iteration_duration....................: avg=3.34s    min=1.55s  med=3.39s    max=4.46s p(90)=4.24s    p(95)=4.32s   
    iterations............................: 1000    51.261138/s
    vus...................................: 0       min=0            max=1000
    vus_max...............................: 1000    min=1000         max=1000

    NETWORK
    data_received.........................: 95 MB   4.9 MB/s
    data_sent.............................: 6.0 MB  309 kB/s
```

```bash
  █ TOTAL RESULTS 

    checks_total.......: 8152   425.545711/s
    checks_succeeded...: 92.51% 7542 out of 8152
    checks_failed......: 7.48%  610 out of 8152

    ✓ seat lookup status is 200
    ✓ cdn lookup status is 200
    ✗ seat check passed with 200
      ↳  86% — ✓ 1377 / ✗ 222
    ✗ seat preempt status is 2xx
      ↳  71% — ✓ 989 / ✗ 388
    ✓ payment creation status is 2xx
    ✓ payment confirm status is 2xx

    CUSTOM
    cdn_lookup_duration...................: avg=18.59ms  min=1ms    med=10ms     max=148ms p(90)=48ms     p(95)=67ms    
    cdn_lookup_http_success_rate..........: 100.00% 1599 out of 1599
    cdn_lookup_success_count..............: 1599    83.470019/s
    end_to_end_flow_duration..............: avg=3.01s    min=1.58s  med=2.99s    max=4.1s  p(90)=3.85s    p(95)=3.96s   
    final_booking_success_count...........: 989     51.627172/s
    final_booking_success_rate............: 98.90%  989 out of 1000
    payment_confirm_duration..............: avg=510.1ms  min=52ms   med=488ms    max=1.2s  p(90)=820ms    p(95)=937.59ms
    payment_confirm_flow_duration.........: avg=510.12ms min=52ms   med=488ms    max=1.2s  p(90)=820ms    p(95)=937.59ms
    payment_confirm_http_success_rate.....: 100.00% 989 out of 989
    payment_confirm_retry_count...........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_confirm_success_count.........: 989     51.627172/s
    payment_confirm_success_rate..........: 100.00% 989 out of 989
    payment_creation_duration.............: avg=456.17ms min=45ms   med=461ms    max=1.22s p(90)=592.4ms  p(95)=660.59ms
    payment_creation_flow_duration........: avg=456.19ms min=45ms   med=461ms    max=1.22s p(90)=592.4ms  p(95)=661.19ms
    payment_creation_http_success_rate....: 100.00% 989 out of 989
    payment_creation_retry_count..........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_creation_success_count........: 989     51.627172/s
    payment_creation_success_rate.........: 100.00% 989 out of 989
    payment_flow_duration.................: avg=966.32ms min=285ms  med=985ms    max=1.71s p(90)=1.31s    p(95)=1.41s   
    seat_acquire_first_try_success_rate...: 65.00%  650 out of 1000
    seat_acquire_flow_duration............: avg=2.06s    min=839ms  med=1.78s    max=3.59s p(90)=3.11s    p(95)=3.43s   
    seat_acquire_retry_count..............: avg=610µs    min=0s     med=0s       max=5ms   p(90)=2ms      p(95)=3ms     
    seat_acquire_success_count............: 989     51.627172/s
    seat_acquire_success_rate.............: 98.90%  989 out of 1000
    seat_check_duration...................: avg=422.82ms min=8ms    med=467ms    max=835ms p(90)=609ms    p(95)=639.09ms
    seat_check_http_success_rate..........: 86.11%  1377 out of 1599
    seat_check_success_count..............: 1377    71.881311/s
    seat_lookup_duration..................: avg=497.81ms min=6ms    med=464ms    max=1.78s p(90)=834.2ms  p(95)=1.44s   
    seat_lookup_empty_rate................: 0.00%   0 out of 1599
    seat_lookup_http_success_rate.........: 100.00% 1599 out of 1599
    seat_lookup_success_count.............: 1599    83.470019/s
    seat_preempt_duration.................: avg=404.18ms min=9ms    med=445ms    max=811ms p(90)=646.4ms  p(95)=673ms   
    seat_preempt_http_success_rate........: 71.82%  989 out of 1377
    seat_preempt_rejected_rate............: 28.17%  388 out of 1377
    seat_preempt_success_count............: 989     51.627172/s
    successful_end_to_end_flow_duration...: avg=3.01s    min=1.58s  med=2.97s    max=4.1s  p(90)=3.86s    p(95)=3.96s   

    HTTP
    http_req_duration.....................: avg=348.98ms min=1.47ms med=406.73ms max=1.22s p(90)=627.85ms p(95)=702.76ms
      { expected_response:true }..........: avg=343.66ms min=1.47ms med=402.91ms max=1.22s p(90)=623.94ms p(95)=708.76ms
    http_req_failed.......................: 7.48%   610 out of 8154
    http_reqs.............................: 8154    425.650114/s

    EXECUTION
    iteration_duration....................: avg=3.01s    min=1.58s  med=2.99s    max=4.1s  p(90)=3.85s    p(95)=3.96s   
    iterations............................: 1000    52.201388/s
    vus...................................: 0       min=0            max=1000
    vus_max...............................: 1000    min=1000         max=1000

    NETWORK
    data_received.........................: 95 MB   5.0 MB/s
    data_sent.............................: 6.2 MB  322 kB/s
```

```bash
  █ TOTAL RESULTS 

    checks_total.......: 8193   422.440647/s
    checks_succeeded...: 92.38% 7569 out of 8193
    checks_failed......: 7.61%  624 out of 8193

    ✓ seat lookup status is 200
    ✓ cdn lookup status is 200
    ✗ seat check passed with 200
      ↳  85% — ✓ 1376 / ✗ 237
    ✗ seat preempt status is 2xx
      ↳  71% — ✓ 989 / ✗ 387
    ✓ payment creation status is 2xx
    ✓ payment confirm status is 2xx

    CUSTOM
    cdn_lookup_duration...................: avg=12.81ms  min=1ms    med=10ms     max=141ms p(90)=27ms     p(95)=34ms    
    cdn_lookup_http_success_rate..........: 100.00% 1613 out of 1613
    cdn_lookup_success_count..............: 1613    83.168163/s
    end_to_end_flow_duration..............: avg=3.36s    min=1.9s   med=3.37s    max=4.35s p(90)=4.12s    p(95)=4.23s   
    final_booking_success_count...........: 989     50.993995/s
    final_booking_success_rate............: 98.90%  989 out of 1000
    payment_confirm_duration..............: avg=441.63ms min=59ms   med=374ms    max=1.17s p(90)=770ms    p(95)=924.59ms
    payment_confirm_flow_duration.........: avg=441.67ms min=59ms   med=374ms    max=1.17s p(90)=770ms    p(95)=925ms   
    payment_confirm_http_success_rate.....: 100.00% 989 out of 989
    payment_confirm_retry_count...........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_confirm_success_count.........: 989     50.993995/s
    payment_confirm_success_rate..........: 100.00% 989 out of 989
    payment_creation_duration.............: avg=444.58ms min=38ms   med=428ms    max=1.15s p(90)=707.2ms  p(95)=842.39ms
    payment_creation_flow_duration........: avg=444.61ms min=38ms   med=428ms    max=1.15s p(90)=707.2ms  p(95)=842.39ms
    payment_creation_http_success_rate....: 100.00% 989 out of 989
    payment_creation_retry_count..........: avg=0s       min=0s     med=0s       max=0s    p(90)=0s       p(95)=0s      
    payment_creation_success_count........: 989     50.993995/s
    payment_creation_success_rate.........: 100.00% 989 out of 989
    payment_flow_duration.................: avg=886.28ms min=202ms  med=898ms    max=1.8s  p(90)=1.37s    p(95)=1.49s   
    seat_acquire_first_try_success_rate...: 62.00%  620 out of 1000
    seat_acquire_flow_duration............: avg=2.49s    min=1.18s  med=2.22s    max=4.04s p(90)=3.7s     p(95)=3.83s   
    seat_acquire_retry_count..............: avg=624µs    min=0s     med=0s       max=5ms   p(90)=2ms      p(95)=3ms     
    seat_acquire_success_count............: 989     50.993995/s
    seat_acquire_success_rate.............: 98.90%  989 out of 1000
    seat_check_duration...................: avg=540.04ms min=11ms   med=571ms    max=1.21s p(90)=911.8ms  p(95)=959.39ms
    seat_check_http_success_rate..........: 85.30%  1376 out of 1613
    seat_check_success_count..............: 1376    70.948167/s
    seat_lookup_duration..................: avg=612.78ms min=10ms   med=582ms    max=1.54s p(90)=1.18s    p(95)=1.26s   
    seat_lookup_empty_rate................: 0.00%   0 out of 1613
    seat_lookup_http_success_rate.........: 100.00% 1613 out of 1613
    seat_lookup_success_count.............: 1613    83.168163/s
    seat_preempt_duration.................: avg=442ms    min=12ms   med=477ms    max=979ms p(90)=747ms    p(95)=809ms   
    seat_preempt_http_success_rate........: 71.87%  989 out of 1376
    seat_preempt_rejected_rate............: 28.12%  387 out of 1376
    seat_preempt_success_count............: 989     50.993995/s
    successful_end_to_end_flow_duration...: avg=3.36s    min=1.9s   med=3.36s    max=4.35s p(90)=4.12s    p(95)=4.23s   

    HTTP
    http_req_duration.....................: avg=405.82ms min=1.53ms med=365.67ms max=1.51s p(90)=881.93ms p(95)=1.01s   
      { expected_response:true }..........: avg=397.28ms min=1.53ms med=350.8ms  max=1.51s p(90)=897.56ms p(95)=1.02s   
    http_req_failed.......................: 7.61%   624 out of 8195
    http_reqs.............................: 8195    422.543769/s

    EXECUTION
    iteration_duration....................: avg=3.36s    min=1.9s   med=3.37s    max=4.35s p(90)=4.12s    p(95)=4.23s   
    iterations............................: 1000    51.561168/s
    vus...................................: 0       min=0            max=1000
    vus_max...............................: 1000    min=1000         max=1000

    NETWORK
    data_received.........................: 96 MB   5.0 MB/s
    data_sent.............................: 6.2 MB  319 kB/s

```

</details>
