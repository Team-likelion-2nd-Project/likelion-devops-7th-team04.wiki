# 🏨 호텔 예약 서비스 API 명세서

- **Authentication:** `Bearer JWT (Access Token)` / Refresh Token은 `HttpOnly Cookie` 사용
- 작성 완료 일자: 2026-08-19
- 변경사항
    - 예약 관련 추가 API 구현 : 2026-08-21
        - 객실 검색 API 구현 `GET /hotels/{hotelId}/rooms/search?checkIn=2026-09-01&checkOut=2026-09-03&guests=2`
    - 특정 유저 결제 정보 조회 API 엔드포인트 수정 : 2026-08-18
        - `GET /payments/users/{userId}`
    - 예약 서비스 관련 API 변동 사항 : 2026-08-18
        - `GET /bookings` 추가
        - `GET /bookings/me` 추가
    - 예약 편의시설 이용 내역 조회 : 2026-08-19
        - `GET bookings/{reservationId}/facilities`
    - 결제 서비스 관련 API 변동사항 : 2026-08-19
        - `GET /payments/me`
        - `GET /payments/users/{usersId}`
        - `GET /payments/{paymentsId}`

## 🔐 1. 인증 및 회원 서비스 (User & Auth)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `POST` | `/auth/signup` | 사용자 회원가입 | - |
| `POST` | `/auth/login` | 사용자 로그인 (JWT 발급) | - |
| `POST` | `/auth/admin/login` | 관리자 로그인 (JWT 발급) | - |
| `POST` | `/auth/logout` | 고객/관리자 로그아웃 (JWT 삭제) | - |
| `POST` | `/auth/refresh` | Refresh Token으로 Access Token 갱신 | - |
| `GET` | `/users/{userId}` | 회원 정보 조회 | User |
| `PUT` | `/users/{userId}` | 회원 정보 수정 | User |
| `DELETE` | `/users/{userId}` | 회원 정보 삭제 | User |

---

## 📅 2. 카탈로그 서비스 (Catalog)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/hotels/{hotelId}` | 호텔 기본 정보 및 부대시설 조회 | - |
| `GET` | `/hotels/{hotelId}/rules` | 호텔/객실 이용 규정 및 환불 규정 조회 | - |
| `PUT` | `/hotels/{hotelId}` | 호텔 정보 수정 | Admin |
| `POST` | `/hotels/{hotelId}/rooms` | 신규 객실 정보 및 요일별 요금 등록 | Admin |
| `PUT` | `/hotels/{hotelId}/rooms/{roomId}` | 기존 객실 정보 및 요금 수정 | Admin |
| `GET` | `/hotels/{hotelId}/roomSearch` | 객실 목록 및 요일별 기본 요금 조회 | - |
| `GET` | `/hotels/{hotelId}/rooms/{roomId}/availability` | 특정 기간(`?startDate=&endDate=`) 예약 가능 여부 조회 | - |
| `GET` | `/hotels/{hotelId}/rooms/search` | 특정 조건(`?checkIn=&checkOut=&guests=` ) 예약 가능 객실 검색 | - |
| `GET` | `/hotels/{hotelId}/rooms/occupancy`  | 객실 점유율 조회  | Admin |
| `GET` | `/hotels/{hotelId}/rooms/daily` | 오늘자 객실 체크인/체크아웃 건수 조회 | Admin |
| `DELETE` | `/hotels/{hotelId}/rooms/{roomId}` | 객실 삭제 | Admin |

---

## 💳 3. 예약 및 결제 서비스 (Booking & Payment)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/bookings` | 예약 정보 조회 | Admin |
| `POST` | `/bookings` | 객실 선점 및 예약 생성 (결제 대기 상태) | User |
| `GET` | `/bookings/daily`  | 오늘 예약 추가/취소 된 수 조회 |  |
| `GET` | `/bookings/me`  | 내 예약 내역 목록 조회 | User |
| `GET` | `/bookings/{userId}`  | 특정 유저 예약 내역 목록 조회 | Admin |
| `PUT` | `/bookings/{bookingId}` | 예약 취소 (내부적으로 환불 프로세스 호출) | User |
| `GET` | `/bookings/{reservationId}/facilities`  | 예약 편의시설 이용 내역 조회 | User |
| `POST` | `/payments` | 특정 예약 건에 대한 결제 승인 요청 | User |
| `POST` | `/payments/webhook` | PG사 서버 측 결제 결과 통보 (비동기 콜백) | PG 사 |
| `GET` | `/payments/me` | 내 결제 목록 조회 | User |
| `GET` | `/payments/users/{usersId}` | 특정 유저 결제 목록 조회 | Admin |
| `GET` | `/payments/{paymentId}` | 결제 상세 조회 | Admin |
|  |  |  |  |

---

## 🤖 4. 챗봇 및 알림 서비스 (Chatbot & Notification)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `POST` | `/chat-bots/messages` | 챗봇 메시지 전달 및 응답 요청 | Non-user, user 모두 가능 |
| `GET` | `/chat-bots/messages` | 이전 채팅 이력 조회 | 로그인 된 User만 가능 |
| `GET` | `/notices` | 호텔 전체 공지사항 목록 조회 | - |

---

## 🛠️ 5. 백오피스 관리자 서비스 (Admin)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `POST` | `notices` | 공지사항 생성 및 등록 | Admin |
| `PUT` | `notices/{noticeId}` | 등록된 공지사항 수정 | Admin |

---

## ☸️ 6. 인프라 헬스 체크 (AWS EKS Probes)

| Method | Endpoint | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/health/liveness` | Application 데드락 상태 확인 (Liveness Probe) | - |
| `GET` | `/health/readiness` | DB/Redis 연결 등 트래픽 수신 가능 상태 확인 (Readiness Probe) | - |