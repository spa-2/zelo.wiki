> 🏠 [Home](Home) › ✍️ [파트별 기술 블로그](기술-블로그) › [🛒 상품 · 견적](상품-견적) › **Redis가 멈추면 20초 걸리던 문제**

# Redis가 멈추면 20초 걸리던 문제

| 태그 | 작성자 | 작성일 | 관련 PR · 이슈 |
|---|---|---|---|
| `🐞 트러블슈팅` | 최정이 | 2026-11-11 | #482, #483 · PR #484, #486 |

## TL;DR
- Redis가 멈추면 DB로 대신 응답하는 처리는 있었지만, **실패하기까지 20초**가 걸렸다. 그동안 견적은 DB 커넥션까지 쥐고 있었다.
- Redis 응답 대기 **1초 · 재시도 1번**으로 줄이고, 견적 메서드 6개에서 Redis를 감싸던 트랜잭션을 걷어냈다.
- Redis 멈춤 시 카테고리 조회 **20.6s → 2.9s**, 분산 락 실패 **6.9s → 1.0s**, Redis 대기 중 잡은 DB 커넥션 **1 → 0**.

## 1. 증상
- Redis 컨테이너를 멈추자 카테고리 조회·견적 수정이 20초 넘게 걸렸다.
- 그동안 DB 커넥션을 잡고 있어서, 사람이 몰리면 결제처럼 Redis와 상관없는 요청까지 커넥션을 못 받을 수 있었다.

## 2. 원인
**① 실패가 늦다**
- Redisson 기본값은 응답 대기 3초 · 재시도 4번이다. 명령 하나가 실패하기까지 약 7초, 화면 하나가 Redis를 여러 번 부르면 20초가 넘는다.

**② 기다리는 동안 DB 커넥션을 잡는다**
- `QuoteCommandService`의 발급·수정 메서드 6개에 바깥 `@Transactional(readOnly = true)`가 있었다.
- 트랜잭션이 시작되면 커넥션을 잡고, Redis를 기다리는 동안에도 놓지 않았다.

## 3. 선택과 근거

| 결정 | 이유 |
|---|---|
| 응답 대기 3초 → **1초** | 정상일 때 Redis 응답은 수 ms. 1초면 충분히 "멈춤"으로 볼 수 있다 |
| 재시도 4번 → **1번** (0번 아님) | 순간적인 네트워크 끊김은 한 번 다시 보내면 대부분 살아난다. 0번이면 그 한 번에도 실패한다 (가용성 vs 빠른 실패) |
| 바깥 트랜잭션 제거 | DB 조회는 상품·재고·리뷰 서비스가 각자 짧은 트랜잭션으로 처리. Redis를 기다리는 구간에는 커넥션이 없다 |

## 4. 해결

```yaml
# application.yaml
spring:
  data:
    redis:
      # Redis가 멈추면 이 시간 안에 실패해서 캐시는 DB로, 락·견적은 빨리 실패
      timeout: 1s
```

```java
// RedissonConfig — 재시도 횟수는 yaml로 못 바꿔서 코드로 정함
@Bean
public RedissonAutoConfigurationCustomizer redissonRetryCustomizer() {
    return config -> config.useSingleServer().setRetryAttempts(1);
}
```

- 견적 발급·수정 메서드 6개의 바깥 `@Transactional`을 지웠다.
- 상품은 재료·카테고리까지 미리 fetch해서, 트랜잭션 밖에서 읽어도 지연 로딩 예외가 나지 않게 했다.

## 5. 검증

| 측정 (로컬, Redis 컨테이너 pause / stop) | 수정 전 | 수정 후 |
|---|---|---|
| 카테고리 조회 | 20.6s | **2.9s** |
| 견적 수정 | 약 21s | **3s 이내 실패** |
| 분산 락 실패까지 | 6.9s | **1.0s** |
| Redis 대기 중 잡은 DB 커넥션 | 1개 | **0개** |

- `QuoteCommandServiceConnectionTest`: 견적을 Redis에 저장·조회하는 순간 그 요청이 잡은 DB 커넥션이 0개인지 테스트로 고정했다.
- `RedissonConfigTest`: 재시도 횟수가 1인지 확인한다.
- 이후 팀의 AWS 장애 전환 테스트(ElastiCache 약 20초 전환)에서 요청 968건이 모두 성공했다. (팀원 진행)

## 6. 배운 점
- 대체 동작은 "있다"보다 **"제때 온다"** 가 중요하다. 장애를 직접 만들어 보기 전까지 20초가 걸린다는 걸 몰랐다.
- 외부 저장소를 기다리는 구간에 DB 커넥션을 잡으면, 한 저장소의 장애가 커넥션 풀을 통해 다른 기능으로 번진다.

## 참고
- 커밋 `e1fde99`, `d58afd4` · `RedissonConfig`, `QuoteCommandService`, `QuoteCommandServiceConnectionTest`
- [장애 전환 테스트 결과](https://github.com/spa-2/zelo/tree/dev/docs/failover-test/results)
