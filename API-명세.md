> 🏠 [Home](Home) › 🏗️ 설계 › **API 명세**

# 🔌 API 명세

> 요청 · 응답 형식과 엔드포인트를 정리합니다.

## 공통 응답 형식

모든 응답은 `ApiResponse<T>`로 감쌉니다. (`204 No Content` 응답만 본문이 없음)

**성공**
```json
{ "success": true, "code": null, "message": null, "data": { } }
```

**실패**
```json
{ "success": false, "code": "ORDER_001", "message": "주문을 찾을 수 없습니다.", "data": null }
```

**페이지 응답** (`data`가 `PageResponse<T>`)
```json
{ "content": [ ], "page": 0, "size": 20, "totalElements": 35, "totalPages": 2 }
```

**모든 API에 공통으로 날 수 있는 에러**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | COMMON_001 | `@Valid` 검증 실패, 본문 누락, 타입 변환 실패 (`message`에 `필드명: 이유`) |
| 401 | AUTH_001 | 토큰 없이 인증이 필요한 API 호출 |
| 401 | AUTH_002 | 토큰 형식 오류, 만료, 리프레시 토큰으로 호출 |
| 403 | AUTH_003 | ADMIN 전용 API를 일반 회원이 호출 |
| 404 | COMMON_005 | 없는 경로 |
| 405 | COMMON_006 | 지원하지 않는 HTTP 메서드 (`Allow` 헤더 포함) |
| 409 | COMMON_003 | 분산 락을 3초 안에 못 얻음 (같은 요청이 처리 중) |
| 429 | (API별) | 요청 횟수 제한. `Retry-After` 헤더로 재시도 가능 시간(초) 전달 |
| 500 | COMMON_002 | 처리하지 못한 서버 오류 |
| 503 | COMMON_004 | Redis 연결 실패·타임아웃 |

## 인증

| 항목 | 내용 |
|---|---|
| 방식 | JWT, 세션 없음 (STATELESS) |
| Access Token | `Authorization: Bearer {accessToken}` 헤더. 유효기간 **10분** |
| Refresh Token | `refreshToken` 쿠키 (HttpOnly, Secure, SameSite=Strict, Path=`/api/auth/reissue`). 유효기간 **2주**. 재발급 때마다 새로 바꿈(회전) |
| 권한 | `BASIC`, `ADMIN`. `/api/admin/**`는 ADMIN만 |
| 인증 없이 호출 가능 | 회원가입, 로그인, `/api/auth/**`, 비밀번호 재설정, 카테고리·상품 조회, 포트원 웹훅, actuator(health, prometheus, info) |

## 엔드포인트 목록

| 도메인 | Method | URL | 설명 | 인증 | 성공 |
|---|---|---|---|:---:|:---:|
| 회원 | POST | `/api/users` | 이메일 회원가입 (+ 기본 배송지) | ❌ | 201 |
| 회원 | POST | `/api/users/login` | 이메일 로그인 | ❌ | 200 |
| 회원 | POST | `/api/users/password-reset` | 비밀번호 재설정 | ❌ | 200 |
| 인증 | POST | `/api/auth/email-verifications` | 인증 메일 발송 | ❌ | 200 |
| 인증 | POST | `/api/auth/email-verifications/confirm` | 인증 코드 확인 | ❌ | 200 |
| 인증 | POST | `/api/auth/reissue` | 토큰 재발급 | 🍪 | 200 |
| 인증 | POST | `/api/auth/logout` | 로그아웃 | ✅ | 204 |
| 인증 | POST | `/api/auth/social/{provider}/login` | 소셜 로그인 (google, kakao) | ❌ | 200 |
| 인증 | POST | `/api/auth/social/signup` | 소셜 회원가입 | ❌ | 201 |
| 배송지 | POST | `/api/users/me/addresses` | 배송지 등록 | ✅ | 201 |
| 배송지 | GET | `/api/users/me/addresses` | 배송지 목록 | ✅ | 200 |
| 배송지 | PUT/PATCH | `/api/users/me/addresses/{addressId}` | 배송지 수정 | ✅ | 200 |
| 배송지 | DELETE | `/api/users/me/addresses/{addressId}` | 배송지 삭제 | ✅ | 204 |
| 차단 카테고리 | GET | `/api/users/me/blocked-categories` | 차단 카테고리 목록 | ✅ | 200 |
| 차단 카테고리 | POST | `/api/users/me/blocked-categories` | 카테고리 차단 | ✅ | 201 |
| 차단 카테고리 | DELETE | `/api/users/me/blocked-categories/{categoryId}` | 차단 해제 | ✅ | 204 |
| 카테고리 | GET | `/api/categories` | 카테고리 트리 | ❌ | 200 |
| 상품 | GET | `/api/products` | 상품 검색 (페이지) | ❌ | 200 |
| 상품 | GET | `/api/products/popular-keywords` | 인기 검색어 10개 (24시간) | ❌ | 200 |
| 상품 | GET | `/api/products/autocomplete` | 상품명 자동완성 10개 | ❌ | 200 |
| 상품 | GET | `/api/products/popular` | 인기 상품 10개 (7일 판매) | ❌ | 200 |
| 상품 | GET | `/api/products/{productCode}` | 상품 상세 | ❌ | 200 |
| 관리자-상품 | POST | `/api/admin/products` | 상품 등록 | 👑 | 201 |
| 관리자-상품 | POST | `/api/admin/products/{productCode}/stock` | 입고 (재고 추가) | 👑 | 200 |
| 관리자-상품 | PATCH | `/api/admin/products/{productCode}` | 상품 수정 (가격, 설명) | 👑 | 200 |
| 관리자-상품 | PATCH | `/api/admin/products/{productCode}/stop` | 판매 중지 | 👑 | 200 |
| 관리자-상품 | PATCH | `/api/admin/products/{productCode}/resume` | 판매 재개 | 👑 | 200 |
| 관리자-리뷰 | POST | `/api/admin/reviews/summaries` | 리뷰 요약 일괄 생성 (LLM) | 👑 | 200 |
| 채팅 | POST | `/api/chat/rooms` | 빈 채팅방 생성 | ✅ | 201 |
| 채팅 | GET | `/api/chat/rooms` | 내 채팅방 목록 | ✅ | 200 |
| 채팅 | POST | `/api/chat/messages` | 첫 메시지로 채팅 시작 (방 생성 + 답변) | ✅ | 201 |
| 채팅 | GET | `/api/chat/rooms/{roomId}/messages` | 메시지 목록 (커서) | ✅ | 200 |
| 채팅 | POST | `/api/chat/rooms/{roomId}/messages` | 메시지 보내기 | ✅ | 201 |
| 채팅 | POST | `/api/chat/rooms/{roomId}/messages/{messageId}/retry` | 실패한 AI 답변 다시 시도 | ✅ | 201 |
| 견적 | POST | `/api/chat/rooms/{roomId}/quote-items` | 견적 상품 수량 변경·삭제 | ✅ | 201 |
| 견적 | POST | `/api/chat/rooms/{roomId}/quote-substitutes` | 대체 후보 수락·제외 | ✅ | 201 |
| 견적 | POST | `/api/chat/rooms/{roomId}/quote-budget-options` | 예산 초과 시 더 싼 후보로 교체 | ✅ | 201 |
| 주문 | POST | `/api/orders/confirmations` | 구매 확인 생성 | ✅ | 201 |
| 주문 | POST | `/api/orders` | 주문 생성 (재고 선점 + 결제 준비) | ✅ | 201 / 200 |
| 주문 | GET | `/api/orders` | 내 주문 목록 (페이지) | ✅ | 200 |
| 주문 | GET | `/api/orders/{orderId}` | 주문 상세 | ✅ | 200 |
| 주문 | POST | `/api/orders/{orderId}/cancellations` | 결제 전 주문 취소 | ✅ | 200 |
| 결제 | POST | `/api/payments/{portoneId}/confirm` | 결제창 결제 확인 | ✅ | 200 |
| 결제 | POST | `/api/payments/{portoneId}/payment-method` | 등록 카드로 결제 | ✅ | 200 |
| 결제 | POST | `/api/payments` | 재결제용 결제 ID 발급 | ✅ | 200 |
| 결제 | POST | `/api/payments/webhook` | 포트원 웹훅 수신 (real 모드만) | 🔏 | 200 |
| 결제수단 | POST | `/api/payment-methods` | 카드 등록 (빌링키) | ✅ | 201 |
| 결제수단 | GET | `/api/payment-methods` | 등록 카드 목록 | ✅ | 200 |
| 결제수단 | DELETE | `/api/payment-methods/{paymentMethodId}` | 카드 삭제 | ✅ | 204 |
| 환불 | POST | `/api/orders/{orderId}/refund` | 환불 요청 (전체·부분) | ✅ | 200 |
| 테스트 | POST | `/api/fake/llm/mode` | fake LLM 모드 변경 (fake 모드만) | ✅ | 200 |

> 인증: ✅ Access Token · ❌ 불필요 · 🍪 Refresh Token 쿠키 · 👑 ADMIN · 🔏 포트원 웹훅 서명

---

## 상세

### 👤 회원 · 인증

<details>
<summary><b>POST /api/users</b> · 이메일 회원가입</summary>

이메일 인증(`SIGNUP`)으로 받은 티켓이 필요합니다. 가입과 함께 기본 배송지를 등록합니다.

**Request**
```json
{
  "email": "user@example.com",
  "emailVerificationTicket": "43자 티켓",
  "password": "abcd1234!",
  "passwordConfirm": "abcd1234!",
  "name": "홍길동",
  "phoneNumber": "010-1234-5678",
  "place": "집",
  "addresses": "서울시 강남구 테헤란로 1",
  "zipCode": "06234"
}
```
- password: 8~72자, 영문·숫자·특수문자 포함
- phoneNumber: `01012345678`도 허용 (하이픈 붙여 저장)

**Response** `201`
```json
{
  "userId": 1, "email": "user@example.com", "name": "홍길동",
  "place": "집", "addresses": "서울시 강남구 테헤란로 1", "zipCode": "06234",
  "createdAt": "2026-11-17T10:00:00"
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_004 | 비밀번호와 확인 비밀번호가 다름 |
| 400 | MAIL_006 | 이메일 인증 티켓이 없거나 만료 |
| 409 | MEMBER_002 | 이미 가입된 이메일 |

</details>

<details>
<summary><b>POST /api/users/login</b> · 이메일 로그인</summary>

**Request**
```json
{ "email": "user@example.com", "password": "abcd1234!" }
```

**Response** `200` + `Set-Cookie: refreshToken=...`
```json
{ "accessToken": "eyJhbGciOi..." }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_010 | 소셜 가입 계정 (소셜 로그인 필요) |
| 401 | MEMBER_003 | 이메일 또는 비밀번호 불일치 |
| 429 | AUTH_014 | 로그인 시도 횟수 초과 (`Retry-After`) |

</details>

<details>
<summary><b>POST /api/users/password-reset</b> · 비밀번호 재설정</summary>

이메일 인증(`PASSWORD_RESET`)으로 받은 티켓이 필요합니다.

**Request**
```json
{
  "email": "user@example.com",
  "emailVerificationTicket": "43자 티켓",
  "password": "newPass123!",
  "passwordConfirm": "newPass123!"
}
```

**Response** `200`
```json
null
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_004 | 비밀번호와 확인 비밀번호가 다름 |
| 400 | MEMBER_010 | 소셜 가입 계정 |
| 400 | MAIL_006 | 이메일 인증 티켓이 없거나 만료 |
| 404 | MEMBER_001 | 회원 없음 |

</details>

<details>
<summary><b>POST /api/auth/email-verifications</b> · 인증 메일 발송</summary>

**Request**
```json
{ "email": "user@example.com", "purpose": "SIGNUP" }
```
- purpose: `SIGNUP`, `PASSWORD_RESET`

**Response** `200`
```json
null
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_010 | 소셜 가입 계정으로 비밀번호 재설정 요청 |
| 429 | MAIL_001 | 메일 발송 횟수 초과 (`Retry-After`) |
| 429 | AUTH_015 | 비밀번호 재설정 요청 횟수 초과 |
| 502 | MAIL_005 | 메일 전송 실패 |

</details>

<details>
<summary><b>POST /api/auth/email-verifications/confirm</b> · 인증 코드 확인</summary>

**Request**
```json
{ "email": "user@example.com", "purpose": "SIGNUP", "code": "123456" }
```
- code: 숫자 6자리

**Response** `200`
```json
{ "emailVerificationTicket": "43자 티켓" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MAIL_002 | 인증 코드 불일치 |
| 400 | MAIL_003 | 코드 만료 또는 요청 이력 없음 |
| 429 | MAIL_004 | 코드 실패 횟수 초과 (재발송 필요) |

</details>

<details>
<summary><b>POST /api/auth/reissue</b> · 토큰 재발급</summary>

`refreshToken` 쿠키로 Access·Refresh 토큰을 모두 새로 받습니다. 인증 실패(401)면 쿠키를 지우는 `Set-Cookie`도 같이 내려갑니다.

**Request**
```
Cookie: refreshToken=...
```

**Response** `200` + `Set-Cookie: refreshToken=...`
```json
{ "accessToken": "eyJhbGciOi..." }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 401 | AUTH_002 | 쿠키 없음, 형식 오류, 만료 |
| 401 | AUTH_005 | 다른 기기에서 로그인함 |
| 401 | AUTH_006 | 이미 쓴 리프레시 토큰 재사용 (탈취 의심) |
| 409 | AUTH_007 | 동시에 재발급 요청해 이미 회전됨 |

</details>

<details>
<summary><b>POST /api/auth/logout</b> · 로그아웃</summary>

**Request**
```
Authorization: Bearer {accessToken}
```

**Response** `204` + 쿠키 만료 `Set-Cookie`

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 503 | AUTH_004 | 리프레시 토큰 삭제 실패 |

</details>

<details>
<summary><b>POST /api/auth/social/{provider}/login</b> · 소셜 로그인</summary>

- provider: `google`, `kakao`
- 기존 회원이면 토큰을 발급하고, 처음이면 가입용 티켓을 줍니다.

**Request**
```json
{ "code": "인가 코드", "redirectUri": "https://.../auth/google/callback", "codeVerifier": "선택(PKCE, 43~128자)" }
```

**Response** `200` (기존 회원, `Set-Cookie: refreshToken=...`)
```json
{ "signupRequired": false, "accessToken": "eyJhbGciOi..." }
```

**Response** `200` (신규 회원)
```json
{ "signupRequired": true, "signupTicket": "티켓", "email": "user@gmail.com", "name": "홍길동" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | AUTH_010 | 인증된 이메일을 주지 않는 소셜 계정 |
| 400 | AUTH_012 | 지원하지 않는 provider |
| 401 | AUTH_009 | 소셜 인증 실패 (코드 만료 등) |
| 409 | AUTH_011 | 같은 이메일로 이메일 가입한 회원이 있음 |
| 503 | AUTH_013 | 소셜 서비스 장애 |

</details>

<details>
<summary><b>POST /api/auth/social/signup</b> · 소셜 회원가입</summary>

소셜 로그인에서 받은 `signupTicket`으로 가입하고 바로 로그인합니다.

**Request**
```json
{
  "signupTicket": "티켓",
  "phoneNumber": "010-1234-5678",
  "place": "집",
  "addresses": "서울시 강남구 테헤란로 1",
  "zipCode": "06234"
}
```

**Response** `201` + `Set-Cookie: refreshToken=...`
```json
{ "accessToken": "eyJhbGciOi..." }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 401 | AUTH_008 | 가입 티켓 만료 (소셜 로그인 다시) |
| 409 | MEMBER_002 | 이미 가입된 이메일 |

</details>

### 🏠 배송지 · 차단 카테고리

<details>
<summary><b>POST /api/users/me/addresses</b> · 배송지 등록</summary>

**Request**
```json
{
  "place": "회사",
  "recipientName": "홍길동",
  "recipientPhone": "010-1234-5678",
  "zipCode": "06234",
  "address": "서울시 강남구 테헤란로 2",
  "isDefault": false
}
```

**Response** `201`
```json
{
  "addressId": 2, "place": "회사", "recipientName": "홍길동",
  "recipientPhone": "010-1234-5678", "zipCode": "06234",
  "address": "서울시 강남구 테헤란로 2", "isDefault": false
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 409 | MEMBER_009 | 같은 장소명(place)의 배송지가 있음 |

</details>

<details>
<summary><b>GET /api/users/me/addresses</b> · 배송지 목록</summary>

**Request** 없음

**Response** `200`
```json
[
  { "addressId": 1, "place": "집", "recipientName": "홍길동", "recipientPhone": "010-1234-5678",
    "zipCode": "06234", "address": "서울시 강남구 테헤란로 1", "isDefault": true }
]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>PUT·PATCH /api/users/me/addresses/{addressId}</b> · 배송지 수정</summary>

**Request** 등록과 같음 (모든 필드 필수)

**Response** `200` 등록 응답과 같음

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_008 | 기본 배송지의 기본 해제 (다른 배송지를 먼저 기본으로) |
| 404 | MEMBER_007 | 배송지 없음 또는 남의 배송지 |
| 409 | MEMBER_009 | 같은 장소명의 배송지가 있음 |

</details>

<details>
<summary><b>DELETE /api/users/me/addresses/{addressId}</b> · 배송지 삭제</summary>

**Request** 없음

**Response** `204`

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | MEMBER_008 | 기본 배송지 삭제 |
| 404 | MEMBER_007 | 배송지 없음 또는 남의 배송지 |

</details>

<details>
<summary><b>GET /api/users/me/blocked-categories</b> · 차단 카테고리 목록</summary>

견적에서 빼 달라고 막은 카테고리입니다 (알레르기 등).

**Response** `200`
```json
[ { "categoryId": 12, "name": "견과류" } ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>POST /api/users/me/blocked-categories</b> · 카테고리 차단</summary>

**Request**
```json
{ "categoryId": 12 }
```

**Response** `201`
```json
{ "categoryId": 12, "name": "견과류" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PRODUCT_009 | 카테고리 없음 |
| 409 | MEMBER_011 | 이미 차단한 카테고리 |

</details>

<details>
<summary><b>DELETE /api/users/me/blocked-categories/{categoryId}</b> · 차단 해제</summary>

**Response** `204`

**Errors** 공통 에러만

</details>

### 🛒 카테고리 · 상품

<details>
<summary><b>GET /api/categories</b> · 카테고리 트리</summary>

**Response** `200`
```json
[
  { "categoryId": 1, "name": "채소", "children": [ { "categoryId": 11, "name": "잎채소" } ] }
]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/products</b> · 상품 검색</summary>

**Request** (Query)

| 이름 | 타입 | 설명 |
|---|---|---|
| keyword | String | 최대 50자. 상품명·브랜드 검색 |
| categoryId | Long | 카테고리 필터 |
| inStock | Boolean | true면 재고 있는 상품만 |
| sort | Enum | `SALES`, `PRICE_ASC`, `PRICE_DESC`, `LATEST` |
| page | Integer | 0부터 |
| size | Integer | 1~100 |

**Response** `200` (PageResponse)
```json
{
  "content": [
    { "productCode": "SAU-0021", "brand": "청정원", "name": "된장", "price": 4500,
      "unitLabel": "500g", "categoryName": "장류", "availableQuantity": 37 }
  ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1
}
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/products/popular-keywords</b> · 인기 검색어</summary>

최근 24시간 검색 수 순 10개.

**Response** `200`
```json
[ { "rank": 1, "keyword": "두부", "count": 152 } ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/products/autocomplete</b> · 자동완성</summary>

**Request** (Query) `keyword` (최대 50자)

**Response** `200`
```json
[ "국산 두부", "부침 두부" ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/products/popular</b> · 인기 상품</summary>

최근 7일 판매량 순 10개.

**Response** `200`
```json
[ { "rank": 1, "recentSalesCount": 87, "product": { "productCode": "TOF-0001", "brand": "풀무원", "name": "국산 두부", "price": 2500, "unitLabel": "300g", "categoryName": "두부", "availableQuantity": 120 } } ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/products/{productCode}</b> · 상품 상세</summary>

**Response** `200`
```json
{
  "productCode": "TOF-0001", "brand": "풀무원", "name": "국산 두부",
  "description": "국산 콩 100%", "price": 2500, "unitLabel": "300g",
  "categoryName": "두부", "keywords": ["DOMESTIC", "SOFT"],
  "availableQuantity": 120, "status": "ON_SALE"
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PRODUCT_001 | 상품 없음 |

</details>

### 👑 관리자

<details>
<summary><b>POST /api/admin/products</b> · 상품 등록</summary>

**Request**
```json
{
  "productCode": "TOF-0002", "ingredientId": 5, "brand": "CJ", "name": "찌개 두부",
  "description": "찌개용", "price": 2200, "contentAmount": 300, "unitLabel": "300g", "stockQuantity": 100
}
```

**Response** `201`
```json
{
  "productCode": "TOF-0002", "brand": "CJ", "name": "찌개 두부", "description": "찌개용",
  "price": 2200, "contentAmount": 300, "unitLabel": "300g", "categoryName": "두부",
  "status": "ON_SALE", "stockQuantity": 100
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | PRODUCT_003 | 가격이 음수 |
| 404 | PRODUCT_007 | 재료 없음 |
| 409 | PRODUCT_006 | 상품 코드 중복 |

</details>

<details>
<summary><b>POST /api/admin/products/{productCode}/stock</b> · 입고</summary>

보낸 수량만큼 실재고를 **더합니다** (덮어쓰지 않음).

**Request**
```json
{ "quantity": 50 }
```

**Response** `200`
```json
{ "productCode": "TOF-0002", "stockQuantity": 150, "reservedQuantity": 3, "availableQuantity": 147 }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PRODUCT_001 | 상품 없음 |

</details>

<details>
<summary><b>PATCH /api/admin/products/{productCode}</b> · 상품 수정</summary>

**Request**
```json
{ "price": 2400, "description": "찌개용 단단한 두부" }
```

**Response** `200`
```json
{ "productCode": "TOF-0002", "name": "찌개 두부", "description": "찌개용 단단한 두부", "price": 2400, "status": "ON_SALE" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | PRODUCT_003 | 가격이 음수 |
| 404 | PRODUCT_001 | 상품 없음 |

</details>

<details>
<summary><b>PATCH /api/admin/products/{productCode}/stop · /resume</b> · 판매 중지 · 재개</summary>

**Response** `200` 상품 수정 응답과 같음 (`status`: `STOP_SALE` / `ON_SALE`)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PRODUCT_001 | 상품 없음 |
| 409 | PRODUCT_008 | 이미 그 상태임 |

</details>

<details>
<summary><b>POST /api/admin/reviews/summaries</b> · 리뷰 요약 일괄 생성</summary>

대상 상품마다 LLM을 한 번씩 호출하고, 끝날 때까지 기다린 뒤 결과 수를 돌려줍니다.

**Request** (Query) `overwrite` (기본 false. true면 이미 있는 요약도 다시 생성)

**Response** `200`
```json
{ "targetCount": 120, "createdCount": 118, "failedCount": 2 }
```

**Errors** 공통 에러만 (상품별 실패는 `failedCount`로 집계)

</details>

### 💬 채팅 · 견적

> 채팅 메시지 응답(`ChatMessageResponse`) 공통 형식
> ```json
> { "messageId": 10, "sender": "ASSISTANT", "content": "된장찌개 재료를 담았어요.", "payload": { "type": "QUOTE_CARD", "...": "..." }, "createdAt": "2026-11-17T10:00:00" }
> ```
> - sender: `USER`, `ASSISTANT`, `SYSTEM_EVENT`
> - payload: 견적 카드·결제 카드 등 JSON 원본 (없으면 null). 견적 카드 상태는 조회할 때 계산(`ACTIVE`, `REPLACED`, `EXPIRED`, `ORDERED`)

<details>
<summary><b>POST /api/chat/rooms</b> · 빈 채팅방 생성</summary>

**Response** `201`
```json
{ "roomId": 3, "title": null, "lastMessageAt": "2026-11-17T10:00:00", "createdAt": "2026-11-17T10:00:00" }
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/chat/rooms</b> · 내 채팅방 목록</summary>

**Response** `200` 최근 메시지 순
```json
[ { "roomId": 3, "title": "된장찌개 4인분", "lastMessageAt": "2026-11-17T10:05:00", "createdAt": "2026-11-17T10:00:00" } ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>POST /api/chat/messages</b> · 첫 메시지로 채팅 시작</summary>

메인 화면에서 첫 메시지를 보내면 방을 만들고 AI 답변까지 돌려줍니다.

**Request**
```
Idempotency-Key: {UUID}   (선택. 재전송 시 같은 값을 보내면 한 번만 처리)
```
```json
{ "text": "4인분 된장찌개 재료 2만 원 이하로" }
```
- text: 최대 1000자

**Response** `201`
```json
{ "roomId": 3, "message": { "messageId": 2, "sender": "ASSISTANT", "content": "...", "payload": { }, "createdAt": "..." } }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 409 | CHAT_003 | 같은 Idempotency-Key로 다른 내용 전송 |
| 429 | CHAT_005 | 메시지 요청 횟수 초과 |
| 502·503·504 | AI_001~AI_010 | AI 응답 실패 (일부는 FALLBACK 메시지로 대신 응답) |

</details>

<details>
<summary><b>GET /api/chat/rooms/{roomId}/messages</b> · 메시지 목록</summary>

**Request** (Query)

| 이름 | 타입 | 설명 |
|---|---|---|
| before | Long | 이 메시지 ID보다 이전 것 (커서). 없으면 최신부터 |
| size | Integer | 1~100 |

**Response** `200`
```json
{ "messages": [ { "messageId": 9, "sender": "USER", "content": "...", "payload": null, "createdAt": "..." } ], "nextCursor": 9, "hasNext": true }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | CHAT_002 | 남의 채팅방 |
| 404 | CHAT_001 | 채팅방 없음 |

</details>

<details>
<summary><b>POST /api/chat/rooms/{roomId}/messages</b> · 메시지 보내기</summary>

**Request** `Idempotency-Key` 헤더(선택) +
```json
{ "text": "두부는 빼 줘" }
```

**Response** `201` ChatMessageResponse (AI 답변)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | CHAT_002 | 남의 채팅방 |
| 404 | CHAT_001 | 채팅방 없음 |
| 409 | CHAT_003 | 같은 Idempotency-Key로 다른 내용 전송 |
| 409 | QUOTE_001 | 견적이 만료됨 |
| 429 | CHAT_005 | 메시지 요청 횟수 초과 |
| 502·503·504 | AI_001~AI_010 | AI 응답 실패 |

</details>

<details>
<summary><b>POST /api/chat/rooms/{roomId}/messages/{messageId}/retry</b> · AI 답변 다시 시도</summary>

FALLBACK 메시지의 [다시 시도]. 바로 앞 사용자 메시지로 답변을 다시 만듭니다.

**Response** `201` ChatMessageResponse (새 AI 메시지)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | CHAT_002 | 남의 채팅방 |
| 409 | CHAT_004 | 다시 시도할 수 없는 메시지 |
| 502·503·504 | AI_001~AI_010 | AI 응답 실패 |

</details>

<details>
<summary><b>POST /api/chat/rooms/{roomId}/quote-items</b> · 견적 수량 변경·삭제</summary>

견적 카드의 ✕, −/+ 버튼. `quantity`는 **바꾼 뒤의 최종 수량**이고, 0이면 뺍니다. 같은 요청이 두 번 와도 결과가 같습니다.

**Request**
```json
{ "quoteId": "q_abc123", "productId": 42, "quantity": 2 }
```
- quantity: 0~10

**Response** `201` ChatMessageResponse (새 견적 카드 또는 안내 문장)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PRODUCT_001 | 상품 없음 |
| 409 | QUOTE_001 | 견적 만료 |
| 409 | QUOTE_002 | 보고 있던 카드가 최신 견적이 아님 |
| 409 | PRODUCT_002 | 재고 부족 |

</details>

<details>
<summary><b>POST /api/chat/rooms/{roomId}/quote-substitutes</b> · 대체 후보 수락·제외</summary>

**Request**
```json
{ "quoteId": "q_abc123", "ingredientName": "애호박", "accept": true }
```
- accept: true면 [좋아요], false면 [빼기]

**Response** `201` ChatMessageResponse

**Errors** quote-items와 같음

</details>

<details>
<summary><b>POST /api/chat/rooms/{roomId}/quote-budget-options</b> · 더 싼 후보로 교체</summary>

예산을 넘은 견적 카드에서 상품 하나를 더 싼 후보로 바꿉니다.

**Request**
```json
{ "quoteId": "q_abc123", "productId": 42 }
```
- productId: 지금 담긴 상품 (카드의 `budgetOptions[].productId`)

**Response** `201` ChatMessageResponse

**Errors** quote-items와 같음

</details>

### 📦 주문

<details>
<summary><b>POST /api/orders/confirmations</b> · 구매 확인 생성</summary>

주문 전에 견적과 배송지를 확인받는 단계입니다. 받은 `confirmationId`로 주문을 만듭니다.

**Request**
```json
{ "roomId": 3, "quoteId": "q_abc123" }
```

**Response** `201`
```json
{
  "confirmationId": "uuid", "roomId": 3, "quoteId": "q_abc123", "totalAmount": 18700,
  "addressSummary": "집 · 서울시 강남구 테헤란로 1", "expiresAt": "2026-11-17T10:10:00"
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | CHAT_002 | 남의 채팅방 |
| 404 | DELIVERY_004 | 기본 배송지 없음 |
| 409 | QUOTE_001 | 견적 만료 |
| 409 | QUOTE_002 | 최신 견적이 아님 |

</details>

<details>
<summary><b>POST /api/orders</b> · 주문 생성</summary>

주문 저장 + 재고 선점 + 결제(READY) 생성을 한 트랜잭션으로 합니다. 같은 사용자 요청은 분산 락으로 차례로 처리하고, 같은 견적으로 다시 요청하면 **기존 주문을 200으로** 돌려줍니다.

**Request**
```json
{ "quoteId": "q_abc123", "confirmationId": "uuid" }
```

**Response** `201` (새 주문) / `200` (같은 견적의 기존 주문)
```json
{
  "orderId": 101, "quoteId": "q_abc123", "orderName": "된장찌개 재료", "actorType": "USER",
  "chatRoomId": 3, "status": "PAYMENT_PENDING",
  "items": [ { "productId": 42, "productName": "국산 두부", "productUnit": "300g", "quantity": 1, "unitPrice": 2500, "lineAmount": 2500 } ],
  "totalAmount": 18700, "portoneId": "payment-...", "createdAt": "2026-11-17T10:01:00"
}
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | COMMON_001 | 구매 확인 정보 없음·만료·불일치, 기본 배송지 없음 |
| 409 | QUOTE_001 / QUOTE_002 | 견적 만료 / 최신 아님 |
| 409 | QUOTE_003 | 견적 이후 가격 변경 |
| 409 | PRODUCT_010 | 판매 중지 상품 포함 |
| 409 | PRODUCT_002 | 재고 부족 |
| 409 | ORDER_004 | 결제 대기 주문이 이미 있음 |
| 409 | ORDER_007 | 취소·결제 실패한 주문의 견적 (새 견적 필요) |
| 409 | COMMON_003 | 같은 사용자 주문이 처리 중 (락 대기 3초 초과) |

</details>

<details>
<summary><b>GET /api/orders</b> · 내 주문 목록</summary>

**Request** (Query) `status`(선택, OrderStatus), `page`(0~), `size`(1~100)

**Response** `200` (PageResponse)
```json
{
  "content": [ { "orderId": 101, "status": "PAID", "orderName": "된장찌개 재료", "totalAmount": 18700, "paidAmount": 16200, "createdAt": "..." } ],
  "page": 0, "size": 20, "totalElements": 1, "totalPages": 1
}
```
- paidAmount: 결제 금액 - 환불 금액

**Errors** 공통 에러만

</details>

<details>
<summary><b>GET /api/orders/{orderId}</b> · 주문 상세</summary>

**Response** `200`
```json
{
  "orderId": 101, "quoteId": "q_abc123", "orderName": "된장찌개 재료", "status": "PAID",
  "totalAmount": 18700, "createdAt": "...",
  "shippingAddress": { "recipientName": "홍길동", "recipientPhone": "010-1234-5678", "zipCode": "06234", "address": "..." },
  "items": [ { "orderItemId": 501, "productId": 42, "productName": "국산 두부", "productUnit": "300g", "unitPrice": 2500,
               "quantity": 2, "canceledQuantity": 1, "cancelableQuantity": 1, "lineAmount": 5000, "stockState": "DEDUCTED" } ],
  "payment": { "paymentId": 77, "portoneId": "payment-...", "paymentStatus": "PAID", "amount": 18700,
               "paymentMethodName": "신한카드", "paidAt": "...", "failureReason": null },
  "delivery": { "deliveryId": 31, "deliveryStatus": "READY", "shippedAt": null, "deliveredAt": null },
  "refund": { "refundId": 9, "refundStatus": "COMPLETED", "refundType": "PARTIAL", "itemsAmount": 2500, "refundedAt": "...", "reason": "단순 변심" },
  "refundedAmount": 2500, "paidAmount": 16200
}
```
- payment·delivery·refund는 없으면 null (refund는 최근 1건)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | ORDER_003 | 남의 주문 |
| 404 | ORDER_001 | 주문 없음 |

</details>

<details>
<summary><b>POST /api/orders/{orderId}/cancellations</b> · 결제 전 주문 취소</summary>

결제 대기 주문만 취소하고 선점 재고를 풀어 줍니다. 사유는 감사 로그에 남깁니다.

**Request**
```json
{ "reason": "다시 고를게요" }
```

**Response** `200`
```json
{ "orderId": 101, "orderStatus": "CANCELED" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | ORDER_002 | 결제 대기가 아닌 주문 |
| 403 | ORDER_003 | 남의 주문 |
| 404 | ORDER_001 | 주문 없음 |

</details>

### 💳 결제 · 결제수단

<details>
<summary><b>POST /api/payments/{portoneId}/confirm</b> · 결제창 결제 확인</summary>

프론트가 받은 결제 결과는 믿지 않고 **포트원에 다시 조회**해 상태와 금액을 확인합니다. 웹훅·대사 스케줄러와 같은 결제 단위 락을 씁니다.

**Request** 없음

**Response** `200`
```json
{ "portoneId": "payment-...", "status": "PAID", "message": "결제가 완료됐습니다." }
```

| status | message | 프론트 처리 |
|---|---|---|
| PAID | 결제가 완료됐습니다. | 완료 |
| CONFIRM_PENDING | 결제를 확인하고 있어요. | 완료로 넘김 (웹훅·대사가 확정) |
| FAILED | 결제에 실패했어요. 결제 수단을 다시 골라 주세요. | 재결제 |
| CANCELED | 결제가 취소됐어요. | 금액 불일치 등으로 환불·취소됨 |

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | ORDER_003 | 남의 결제 |
| 404 | PAYMENT_001 | 결제 없음 |
| 409 | ORDER_006 | 결제 가능 시간(30분) 초과 |

</details>

<details>
<summary><b>POST /api/payments/{portoneId}/payment-method</b> · 등록 카드로 결제</summary>

**Request**
```json
{ "paymentMethodId": 5 }
```

**Response** `200` 결제 확인과 같은 형식

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 403 | ORDER_003 | 남의 결제 |
| 404 | PAYMENT_010 | 결제수단 없음 |
| 409 | ORDER_006 | 결제 가능 시간 초과 |
| 502 | PAYMENT_009 | 카드사 거절 |

</details>

<details>
<summary><b>POST /api/payments</b> · 재결제용 결제 ID 발급</summary>

결제 실패한 주문에 새 결제 ID를 발급합니다. 이미 결제됐으면 `PAID`를 돌려줍니다. 확인 대기 결제가 있으면 포트원에 먼저 다시 조회합니다.

**Request**
```json
{ "orderId": 101 }
```

**Response** `200`
```json
{ "orderId": 101, "portoneId": "payment-...", "status": "READY", "orderName": "된장찌개 재료", "totalAmount": 18700 }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | ORDER_002 | 재결제할 수 없는 주문 상태 |
| 403 | ORDER_003 | 남의 주문 |
| 409 | ORDER_006 | 결제 가능 시간 초과 |
| 409 | PAYMENT_013 | 확인 대기 결제의 결과를 아직 모름 (새 결제 안 만듦) |
| 409 | COMMON_003 | 재결제 연타 (주문 단위 락) |

</details>

<details>
<summary><b>POST /api/payments/webhook</b> · 포트원 웹훅 수신</summary>

`zelo.portone.mode=real`일 때만 열립니다. 본문 원문으로 서명을 검증하고, 본문 내용은 믿지 않고 포트원에 다시 조회합니다. 같은 `webhook-id`는 한 번만 처리합니다.

**Request**
```
webhook-id: ...
webhook-timestamp: ...
webhook-signature: ...
```
```json
{ "type": "Transaction.Paid", "data": { "paymentId": "payment-..." } }
```
- 처리 대상: `Transaction.Paid`, `Failed`, `Cancelled`, `PartialCancelled`

**Response** `200`
```json
null
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 401 | WEBHOOK_001 | 서명 검증 실패 |
| 5xx | (처리 오류) | 실패로 응답해 포트원이 재전송 (0→1→4→16→64→256분) |

</details>

<details>
<summary><b>POST /api/payment-methods</b> · 카드 등록</summary>

포트원 카드 등록창에서 받은 빌링키를 등록합니다. 발급 고객이 로그인 사용자인지 포트원에 확인합니다.

**Request**
```json
{ "billingKey": "billing-key-..." }
```

**Response** `201`
```json
{ "paymentMethodId": 5, "type": "CARD", "displayName": "신한카드 1234" }
```

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | PAYMENT_012 | 유효하지 않은 빌링키, 다른 고객의 빌링키 |
| 409 | PAYMENT_011 | 이미 등록된 빌링키 |
| 502·504 | PAYMENT_006 / 007 / 009 | 포트원 요청 실패·시간 초과·거절 |

</details>

<details>
<summary><b>GET /api/payment-methods</b> · 등록 카드 목록</summary>

**Response** `200` (등록 순)
```json
[ { "paymentMethodId": 5, "type": "CARD", "displayName": "신한카드 1234" } ]
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>DELETE /api/payment-methods/{paymentMethodId}</b> · 카드 삭제</summary>

포트원 빌링키를 먼저 삭제하고 DB를 지웁니다. 포트원이 실패하면 DB를 남겨 다시 시도할 수 있게 합니다.

**Response** `204`

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 404 | PAYMENT_010 | 결제수단 없음 또는 남의 결제수단 |
| 502·504 | PAYMENT_006 / 007 | 포트원 요청 실패·시간 초과 |

</details>

### 💸 환불

<details>
<summary><b>POST /api/orders/{orderId}/refund</b> · 환불 요청</summary>

출고 전(배송 READY)만 가능합니다. ① 요청 저장 + 배송 보류 → ② 트랜잭션 밖에서 포트원 취소 → ③ 재고 복원·상태 반영 순서로 처리합니다. 포트원 응답을 못 받으면 `REQUESTED`로 남기고 대사 스케줄러가 마무리합니다.

**Request**
```json
{
  "reason": "단순 변심",
  "items": [ { "orderItemId": 501, "quantity": 1 } ]
}
```
- items가 비어 있거나 없으면 **남은 상품 전부** 환불 (FULL)
- 같은 orderItemId를 두 번 넣으면 400

**Response** `200`
```json
{ "refundId": 9, "status": "COMPLETED", "message": "환불이 완료됐어요." }
```
- status: `COMPLETED`, `REQUESTED`(결과 확인 중), `FAILED`(포트원 거절)

**Errors**

| HTTP | code | 상황 |
|---:|---|---|
| 400 | REFUND_002 | 환불 수량이 1 미만이거나 남은 수량 초과 |
| 403 | ORDER_003 | 남의 주문 |
| 404 | ORDER_001 / PAYMENT_001 | 주문·결제 없음 |
| 409 | PAYMENT_008 | 결제 완료 주문이 아님 |
| 409 | DELIVERY_002 | 이미 출고됐거나 취소된 주문 |
| 409 | REFUND_003 | 진행 중인 환불이 있음 |
| 409 | COMMON_003 | 같은 주문 환불이 처리 중 (주문 단위 락) |

</details>

### 🧪 테스트 전용

<details>
<summary><b>POST /api/fake/llm/mode</b> · fake LLM 모드 변경</summary>

`zelo.llm.mode=fake`일 때만 열립니다. 장애 테스트에서 OpenAI 지연·복구를 흉내 낼 때 씁니다. 운영(real)에는 없습니다.

**Request**
```json
{ "mode": "DELAY", "delayMillis": 15000, "delayMaxMillis": 15000 }
```

**Response** `200`
```json
null
```

**Errors** 공통 에러만

</details>

<details>
<summary><b>📄 엔드포인트 템플릿</b> (복사해서 쓰기)</summary>

```markdown
<details>
<summary><b>METHOD /api/...</b> · 설명</summary>

**Request**

**Response**

**Errors**
| HTTP | code | 상황 |
|---:|---|---|

</details>
```

</details>

---
관련: [에러 코드](에러-코드)