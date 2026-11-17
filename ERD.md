> 🏠 [Home](Home) › 🏗️ 설계 › **ERD**

# 🗄️ ERD

> 테이블 구조와 관계를 정리합니다.

> 마지막 갱신: 2026-11-17 (Flyway V2 기준)

## 목차
- [ERD](#erd)
- [스키마 관리](#스키마-관리)
- [테이블 목록](#테이블-목록)
- [관계 규칙](#관계-규칙)
- [테이블이 아닌 저장소 (Redis 등)](#테이블이-아닌-저장소-redis-등)

---

## ERD

<img width="100%" alt="ERD" src="https://github.com/user-attachments/assets/a8ea6589-f33b-4e32-aff4-ddc54c7fa40c" />

> 🔗 확대해서 보기: [dbdiagram](여기에-dbdiagram-공유-링크)

| 표시 | 뜻 |
|---|---|
| 실선·점선 연결 | 관계 (ID만 저장하는 관계도 그림에서는 선으로 표시) |
| 위쪽 줄 6개 테이블 | 다른 도메인을 ID로만 참조해서 선 없이 둔 테이블 |

---

## 스키마 관리

| 항목 | 내용 |
|---|---|
| 도구 | Flyway |
| 마이그레이션 | `V1__baseline.sql` (전체 스키마), `V2__add_product_search_trgm_index.sql` (상품명·브랜드 검색용 pg_trgm GIN 인덱스) |
| JPA 설정 | `ddl-auto: validate` (엔티티와 스키마가 다르면 앱이 뜨지 않음) |
| 이력 테이블 | `flyway_schema_history`는 Flyway가 자동으로 만들고 관리해서 ERD에서 뺐음 |

> 스키마를 바꿀 때는 엔티티만 고치지 말고 `V3__설명.sql`처럼 새 마이그레이션 파일을 추가한다. 이미 적용된 파일은 수정하지 않는다.

---

## 테이블 목록

### 👤 사용자

| 테이블 | 설명 |
|---|---|
| `users` | 회원 (이메일, 이름, 전화번호, 권한) |
| `social_accounts` | 소셜 로그인 연결 (google, kakao) |
| `user_addresses` | 배송지 (기본 배송지 표시) |
| `user_blocked_categories` | 견적에서 빼 달라고 막은 카테고리 (알레르기 등) |

### 💬 채팅

| 테이블 | 설명 |
|---|---|
| `chat_rooms` | 채팅방 |
| `chat_messages` | 메시지. 견적 카드·결제 카드는 `payload`(JSONB)에 저장 |

### 🛒 상품 · 재고

| 테이블 | 설명 |
|---|---|
| `categories` | 카테고리 트리 (`parent_id`로 자기 참조) |
| `ingredients` | 재료 (견적에서 상품을 고르는 기준) |
| `products` | 상품 |
| `product_keywords` | 상품 키워드 (국산, 유기농 등) |
| `inventories` | 재고 (실재고·선점·주문 가능 수량, `version`으로 낙관적 락) |

### 📦 주문

| 테이블 | 설명 |
|---|---|
| `orders` | 주문. 주문 시점 배송지를 복사해 둠 |
| `order_items` | 주문 상품. 주문 시점 상품명·단가를 복사해 둠, 부분 환불 수량(`canceled_quantity`) |
| `order_audit_logs` | 주문 상태 변경 이력 (누가, 언제, 무엇에서 무엇으로) |

### 💳 결제 · 환불 · 배송

| 테이블 | 설명 |
|---|---|
| `payments` | 결제 (포트원 결제 ID, 상태, 금액) |
| `payment_methods` | 등록한 카드 (빌링키) |
| `refunds` | 환불 (전체·부분, 진행 상태) |
| `refund_items` | 환불 상품 (주문 상품별 환불 수량, 당시 단가) |
| `deliveries` | 배송 (상태, 보류 여부, 배송지) |
| `webhook_events` | 포트원 웹훅 수신 기록 (`webhook_id` unique로 중복 처리 방지) |

### ⭐ 리뷰

| 테이블 | 설명 |
|---|---|
| `product_reviews` | 상품 리뷰 |
| `product_review_summaries` | LLM이 만든 리뷰 요약 (평균 평점, 리뷰 수) |
| `product_review_keywords` | 리뷰에서 뽑은 키워드와 언급 수 |

---

## 관계 규칙

| 규칙 | 적용 |
|---|---|
| **같은 도메인 안** | FK로 연결 (`orders` ↔ `order_items`, `refunds` ↔ `refund_items`, `products` ↔ `inventories` 등) |
| **다른 도메인** | FK 없이 ID만 저장 |

**ID만 저장하는 컬럼**

| 테이블.컬럼 | 가리키는 테이블 |
|---|---|
| `payments.order_id` | `orders` |
| `refunds.payment_id` | `payments` |
| `deliveries.order_id` | `orders` |
| `webhook_events.portone_id` | `payments.portone_id` |
| `payment_methods.user_id` | `users` |
| `chat_rooms.user_id` | `users` |
| `chat_messages.room_id` | `chat_rooms` |
| `product_reviews.user_id` | `users` |
| `order_audit_logs.order_id`, `user_id` | `orders`, `users` |

**주문 시점 값 복사 (스냅샷)**
- `orders`: 받는 사람, 전화번호, 우편번호, 주소
- `order_items`: 상품명, 단위, 단가
- 이후 배송지나 상품 가격이 바뀌어도 주문 내역은 그대로 남는다.

---

## 테이블이 아닌 저장소 (Redis 등)

### 인증 · 회원

| 데이터 | 키 | 용도 | 보관 기간 |
|---|---|---|---|
| 리프레시 토큰 | `refresh:{userId}` | 사용자별 현재 리프레시 토큰 (해시) | 2주 |
| 회전된 토큰 표시 | `refresh:rotated:{token}` | 동시 재발급 요청 구분 | 10초 |
| 밀려난 토큰 | `refresh:superseded:{token}` | 다른 기기 로그인으로 밀려난 토큰 구분 (탈취와 구별) | 2주 |
| 로그인 시도 횟수 | `LOGIN_ATTEMPT:{email}:{ip}` | 5분 동안 5회 실패하면 잠금 | 5분 (잠기면 10분) |
| 소셜 가입 티켓 | `social:signup:{ticket}` | 소셜 로그인 후 가입까지 프로필 임시 보관 | 30분 |

### 이메일 인증

| 데이터 | 키 | 용도 | 보관 기간 |
|---|---|---|---|
| 인증 코드 | `EMAIL_CODE:` | 6자리 코드 | 5분 |
| 코드 실패 횟수 | `EMAIL_CODE_FAILED:` | 5회 틀리면 코드 폐기 | 코드와 같음 |
| 인증 티켓 | `EMAIL_TICKET:` | 인증 완료 후 가입·비밀번호 재설정에 쓰는 티켓 | 30분 |
| 재발송 대기 | `EMAIL_COOLDOWN:` | 같은 이메일 재발송 간격 | 60초 |
| 이메일별 발송 횟수 | `EMAIL_SEND_COUNT:` | 1시간에 5회 | 1시간 (초과 시 10분 차단) |
| IP별 발송 횟수 | `EMAIL_IP_COUNT:` | 1시간에 20회 | 1시간 (초과 시 30분 차단) |
| 비밀번호 재설정 요청 횟수 | `EMAIL_PASSWORD_RESET_COUNT:` | IP별 60초에 5회 | 60초 (초과 시 5분 차단) |

### 채팅 · 견적 · 주문

| 데이터 | 키 | 용도 | 보관 기간 |
|---|---|---|---|
| 견적 | `quote:{roomId}` | 채팅방의 현재 견적 (발급·수정 때마다 덮어씀) | 10분 |
| 구매 확인 | `order:confirmation:` | 주문 전 견적·배송지 확인 정보 | 견적 만료 시각까지 |
| 메시지 멱등 키 | `chat:idempotency:` | 같은 `Idempotency-Key` 요청을 한 번만 처리 | 처리 중 2분 / 완료 후 10분 |
| 메시지 횟수 제한 | `chat:rate:{userId}` | 1분에 10건 | 1분 |

### 상품

| 데이터 | 키 | 용도 | 보관 기간 |
|---|---|---|---|
| 시간대별 검색어 | `search:keyword:{시간}` | 인기 검색어 집계 (최근 24시간) | 25시간 |
| 인기 검색어 결과 | `search:keyword:top` | 집계 결과 캐시 | 1분 |
| 날짜별 판매량 | `product:sales:{날짜}` | 인기 상품 집계 (최근 7일) | 8일 |
| 인기 상품 결과 | `product:sales:top` | 집계 결과 캐시 | 1분 |

### 분산 락 (Redisson)

| 락 키 | 막는 것 |
|---|---|
| `lock:user:create:{email}` | 같은 이메일 동시 가입 |
| `lock:user:address:{userId}` | 배송지 동시 등록·수정·삭제 |
| `lock:quote:{roomId}` | 같은 채팅방 견적 동시 수정 |
| `lock:order:create:{userId}` | 같은 사용자 주문 동시 생성 |
| `lock:payment:confirm:{portoneId}` | 결제 확인·웹훅·대사의 동시 처리 |
| `lock:payment:retry:{orderId}` | 재결제 연타 |
| `lock:refund:{orderId}` | 같은 주문 환불 동시 요청 |
| `lock:review:summary` | 리뷰 요약 일괄 생성 중복 실행 |

- 락 대기는 3초, 최대 보유 시간은 60초. 해제가 안 된 락도 60초 뒤 저절로 풀린다.

---
관련: [API 명세](API-명세) · [아키텍처](아키텍처)