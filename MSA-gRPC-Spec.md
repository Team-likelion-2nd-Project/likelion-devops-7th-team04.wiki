# MSA 통신 (gRPG) 명세서

- proto 정의 위치: `backend/libs/common/src/proto/`
- 공통 gRPC 옵션 팩토리: `backend/libs/common/src/grpc/grpc-options.ts`

---

## 1. 전체 통신 아키텍처

```mermaid
flowchart LR
  FE["프론트엔드 (SPA)"] -->|"REST / HTTPS"| GW["api-gateway :3000"]

  GW -->|gRPC| USER["user-service :3001"]
  GW -->|gRPC| HOTEL["hotel-service :3002"]
  GW -->|gRPC| BOOKING["booking-service :3003"]
  GW -->|gRPC| PAYMENT["payment-service :3004"]
  GW -->|gRPC| CHATBOT["chat-bot-service :3005"]
  GW -->|gRPC| AUTH["auth-service :3006"]

  AUTH -->|gRPC| USER
  BOOKING -->|gRPC| HOTEL
  BOOKING -->|"gRPC RefundPayment"| PAYMENT
  PAYMENT -->|"gRPC GetBookingById / ConfirmBooking"| BOOKING

  PAYMENT -->|HTTP| PGMOCK["pg-mock-service :3007"]
  PGMOCK -->|"HTTP Webhook"| GW
  GW -->|"gRPC HandlePaymentWebhook"| PAYMENT
```

- **REST 진입점은 api-gateway 하나뿐**입니다. 프론트엔드는 gRPC를 전혀 알지 못하고, api-gateway가
REST 요청을 받아 해당 도메인 서비스에 gRPC로 위임한 뒤 응답을 REST JSON으로 변환합니다.
- **booking-service ↔︎ payment-service는 순환 의존**입니다. booking-service는 예약 취소 시 환불을
위해 payment-service를 호출하고, payment-service는 결제 요청 검증/확정을 위해 booking-service를
호출합니다. (docker-compose/k8s 모두 이 방향에는 시작 순서 의존을 걸지 않음 — gRPC 클라이언트가
연결을 지연 생성/재시도하기 때문)
- **pg-mock-service만 gRPC가 아니라 순수 HTTP**입니다. 실제 PG사(토스페이먼츠 등) 연동 방식(REST +
웹훅)을 그대로 모사하기 위함입니다. 웹훅 수신도 payment-service가 아니라 api-gateway
(`POST /api/payments/webhook`)가 받아 HMAC 서명을 검증한 뒤 gRPC로 payment-service에 전달합니다.

---

## 2. 서비스 레지스트리

| 서비스 | gRPC Port | proto 파일 | package | k8s Service DNS (backend ns) | api-gateway env var |
| --- | --- | --- | --- | --- | --- |
| user-service | 3001 | `user.proto` | `user` | `user-service:3001` | `USER_SERVICE_HOST` |
| hotel-service | 3002 | `hotel.proto` | `hotel` | `hotel-service:3002` | `HOTEL_SERVICE_HOST` |
| booking-service | 3003 | `booking.proto` | `booking` | `booking-service:3003` | `BOOKING_SERVICE_HOST` |
| payment-service | 3004 | `payment.proto` | `payment` | `payment-service:3004` | `PAYMENT_SERVICE_HOST` |
| chat-bot-service | 3005 | `chat-bot.proto` | `chatBot` | `chat-bot-service:3005` | `CHAT_BOT_SERVICE_HOST` |
| auth-service | 3006 | `auth.proto` | `auth` | `auth-service:3006` | `AUTH_SERVICE_HOST` |
| pg-mock-service | 3007 (HTTP) | - (Swagger `/api-docs`) | - | `pg-mock-service:3007` | (payment-service의 `PG_MOCK_SERVICE_URL`) |
| api-gateway | 3000 (HTTP/REST) | - | - | `api-gateway:3000` | - |

로컬 개발(docker-compose)에서는 위 host 값이 각 서비스의 env로 하드코딩되어 있고, k8s 배포에서는
`gitops/backend/base/*/deployment.yaml`의 env로 동일한 값이 주입됩니다. 코드의 기본값
(`process.env.X_SERVICE_HOST || 'localhost:PORT'`)은 로컬에서 서비스를 개별 실행할 때만 쓰입니다.

---

## 3. 공통 gRPC 클라이언트/서버 설정

모든 서비스가 `getGrpcOptions(packageName, protoFile, url)` 헬퍼로 동일한 옵션을 공유합니다.