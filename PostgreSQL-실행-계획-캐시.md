> 🏠 [Home](Home) › ✍️ [파트별 기술 블로그](기술-블로그) › [🛒 상품 · 견적](상품-견적) › **PostgreSQL 실행 계획 캐시**

# PostgreSQL 실행 계획 캐시 (custom plan과 generic plan)

| 태그 | 작성자 | 작성일 | 관련 PR · 이슈 |
|---|---|---|---|
| `📖 개념 정리` | 최정이 | 2026-11-04 | #399 |

## 한 줄 요약
같은 쿼리를 반복하면 PostgreSQL은 **값을 보지 않고 짠 계획(generic plan)** 을 재사용할 수 있다. 값에 따라 최적 계획이 크게 달라지는 쿼리(검색어 `LIKE` 등)는 이때 갑자기 느려질 수 있다.

## 1. prepared statement
- 쿼리 모양은 고정하고 값만 `$1`, `$2`로 바꿔 끼우는 방식이다. 파싱과 계획 비용을 아끼려고 쓴다.
- PostgreSQL JDBC 드라이버는 같은 쿼리를 **5번** 쓰면 서버 쪽 prepared statement로 바꾼다 (`prepareThreshold`, 기본 5).

## 2. 두 가지 계획

| | custom plan | generic plan |
|---|---|---|
| 언제 짜나 | 실행할 때마다 **실제 값**을 보고 | 값을 **모르는 채로** 한 번 |
| 장점 | 값에 맞는 최적 계획 | 계획 비용이 없음 |
| 위험 | 매번 계획 비용 | 값에 따라 나쁜 계획이 될 수 있음 |

- PostgreSQL은 처음 5번은 custom plan으로 실행한다. 그 뒤에는 generic plan의 예상 비용이 custom plan 평균보다 크게 나쁘지 않으면 generic plan으로 바꾼다.
- 그래서 "앱에서 5번 + DB에서 5번" 뒤인 **10번째쯤부터** 느려지는 증상이 나온다.

## 3. 조절하는 방법

| 설정 | 범위 | 효과 |
|---|---|---|
| `plan_cache_mode = auto` | 기본값 | 위의 자동 전환 |
| `plan_cache_mode = force_custom_plan` | 세션 · 트랜잭션 · DB | 항상 실제 값으로 계획 |
| `plan_cache_mode = force_generic_plan` | 세션 · 트랜잭션 · DB | 항상 범용 계획 (재현할 때 유용) |
| JDBC `prepareThreshold=0` | 커넥션 전체 | 서버 쪽 prepared statement를 쓰지 않음 |

```sql
-- 세 번째 인자 true = 현재 트랜잭션에만 적용
select set_config('plan_cache_mode', 'force_custom_plan', true);
```

## 4. 확인하는 법
```sql
SET plan_cache_mode = force_generic_plan;
PREPARE q(text) AS select count(*) from products where name like $1;
EXPLAIN ANALYZE EXECUTE q('%김치%');
```
- 범용 계획을 강제해 느려지면, 증상의 원인이 계획 재사용이라는 뜻이다.

## 우리 코드에서는
- 상품 검색·자동완성 트랜잭션에서만 `force_custom_plan`을 건다. → [상품 검색이 10번째부터 느려진 이유](상품-검색이-10번째부터-느려진-이유)

## 참고
- [PostgreSQL 문서: PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL 문서: plan_cache_mode](https://www.postgresql.org/docs/current/runtime-config-query.html#GUC-PLAN-CACHE-MODE)
- [pgJDBC: prepareThreshold](https://jdbc.postgresql.org/documentation/server-prepare/)
