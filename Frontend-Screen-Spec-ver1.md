# 🖥️ 프론트엔드 화면 명세서

본 문서는 **RAG 기반 챗봇 호텔 예약 서비스** 프론트엔드(React + react-router)의 화면 구조와 각 화면의
목적/구성요소/연동 API를 정리한 명세서입니다.

- 소스 위치: `frontend/src/`
- 라우팅 정의: `frontend/src/App.tsx`(고객), `frontend/src/admin/AdminApp.tsx`(관리자)
- 백엔드 연동 방식(REST 엔드포인트, gRPC 위임 구조)은 [gRPC 통신 명세서](MSA-gRPC-Spec)참고
- 프론트는 **고객용 SPA**와 **관리자 콘솔**로 완전히 분리되어 있으며, 관리자 콘솔은 `React.lazy`로 별도
  청크 분할되어 `/admin/*` 네임스페이스에서만 로드됩니다.

---

## 1. 사이트맵

### 1.1 고객 프론트 (`/`)

```mermaid
flowchart TD
  Root["RootLayout\n(Header + Footer + MobileDock + ChatWidget)"]

  Root --> Main["/ 메인"]
  Root --> Philo["/philosophy/:slug 브랜드 가치"]
  Root --> Hotels["/hotels 호텔 목록"]
  Root --> HotelLayout["HotelLayout\n/hotels/:hotelId"]
  Root --> Notices["/notices 공지사항"]
  Root --> Login["/login 로그인"]
  Root --> Signup["/signup 회원가입"]

  HotelLayout --> HotelDetail["index 호텔 상세"]
  HotelLayout --> HotelStay["/stay 객실 소개(STAY)"]
  HotelLayout --> RoomDetail["/rooms/:roomId 객실 상세"]
  HotelLayout --> HotelWaters["/waters 부대시설(WATERS)"]

  Root --> Resv1["/reservation 1단계: 호텔/날짜/인원"]
  Resv1 --> Resv2["/reservation/rooms 2단계: 객실 선택"]
  Resv2 --> Resv3["/reservation/options 3단계: 옵션 선택"]
  Resv3 --> Resv4["/reservation/complete/:reservationId 4단계: 예약 완료"]

  Root --> AccountLayout["AccountLayout\n(마이페이지 좌측 사이드바)"]
  AccountLayout --> MyPage["/mypage 내 정보"]
  AccountLayout --> ChangePw["/mypage/password 비밀번호 변경"]
  AccountLayout --> Withdraw["/mypage/withdraw 회원 탈퇴"]
  AccountLayout --> ResvHistory["/mypage/reservations 예약 내역"]
  ResvHistory --> ResvDetail["/mypage/reservations/:id 예약 상세"]
  AccountLayout --> PayPending["/mypage/payments/pending 결제 대기"]
  AccountLayout --> Payments["/mypage/payments 결제 내역"]
  Payments --> PayDetail["/mypage/payments/:id 결제 상세"]
```

### 1.2 관리자 콘솔 (`/admin/*`)

```mermaid
flowchart TD
  AdminLogin["/admin/login 관리자 로그인"]
  AdminGuard["AdminGuard\n(비로그인/비관리자 → /admin/login 리다이렉트)"]
  AdminLayout["AdminLayout\n(좌측 GNB: 대시보드/유저/호텔)"]

  AdminLogin -.로그인 성공.-> AdminLayout
  AdminGuard --> AdminLayout

  AdminLayout --> Dashboard["index 대시보드"]
  AdminLayout --> Users["/admin/users 유저 목록"]
  Users --> UserDetail["/admin/users/:userId 유저 상세"]
  AdminLayout --> AHotels["/admin/hotels 호텔 목록"]
  AHotels --> AHotelDetail["/admin/hotels/:hotelId 호텔 상세(+객실 관리)"]
  AHotelDetail --> ARoomDetail["/admin/hotels/:hotelId/rooms/:roomId 객실 상세(수정/삭제/가용달력)"]
```

- 고객 프론트와 관리자 콘솔은 **레이아웃·인증(tokenStore)·라우트 네임스페이스가 완전히 분리**되어
  있습니다. 관리자 로그인은 `admins` 테이블만 조회하므로 고객 계정으로는 로그인 자체가 되지 않습니다.

---

## 2. 공통 레이아웃 & 전역 컴포넌트

| 컴포넌트 | 적용 범위 | 설명 |
|---|---|---|
| `RootLayout` | 고객 전 화면 | `Header` + `<Outlet/>` + `Footer` + `MobileDock` + `ChatWidget` 조합. 폭 제약은 각 페이지가 직접 소유(히어로 등 풀블리드 섹션 대응) |
| `Header` | 고객 전 화면 | 로고, "브랜드 가치"/"호텔" 드롭다운, 공지사항 링크, 우측 "예약하기" CTA(비로그인 시 `/login`으로), 로그인 시 프로필 드롭다운(마이페이지/로그아웃) |
| `Footer` | 고객 전 화면 | 약관/개인정보처리방침/고객센터 링크, 사업자 정보, SNS 링크 (플레이스홀더) |
| `MobileDock` | 고객 전 화면(모바일) | 하단 고정 바 — 홈/예약/마이페이지 3개 빠른 이동 |
| `ChatWidget` | 고객 전 화면 | 우하단 플로팅 채팅 위젯. "자주묻는질문"(고정 시나리오 아코디언) / "대화하기"(챗봇 API 실시간 응답) 탭 |
| `HotelLayout` | `/hotels/:hotelId/*` | slug로 `HOTELS`(정적 데이터)에서 호텔을 찾아 `useOutletContext`로 하위 페이지에 전달. 존재하지 않으면 `PlaceholderPage` |
| `AccountLayout` | `/mypage/*` | 좌측 사이드바(내정보 관리/예약 현황/결제)로 마이페이지 그룹 내 즉시 이동. "결제대기" 항목에 미결제 건수 뱃지 표시(`GET /api/bookings/me` 기반 집계, 조회 실패 시 조용히 숨김) |
| `AdminLayout` | `/admin/*`(로그인 제외) | 좌측 GNB(대시보드/유저 관리/호텔 관리) + 상단바(관리자명 + 로그아웃). 고객용 Header/Footer/MobileDock 없음 |
| `AdminGuard` | `/admin/*`(로그인 제외) | 라우트 가드(UX용). 액세스 토큰이 없으면 리프레시 쿠키로 재발급 시도 → 실패 시 `/admin/login`으로 리다이렉트. 실제 권한 제어는 서버 `RolesGuard`가 담당 |
| `PlaceholderPage` | 미구현/예외 화면 공용 | 제목 + 설명만 있는 placeholder (예: 존재하지 않는 호텔/객실, 공지사항 미구현) |

---

## 3. 화면 명세 — 고객 프론트

각 화면은 **라우트 / 목적 / 주요 구성 / 연동 API / 상태 처리**로 정리합니다. "연동 API"는
api-gateway REST 엔드포인트 기준이며, 실제 내부 gRPC 위임은 [gRPC 통신 명세서](./grpc-communication-spec.md) 5장을 따릅니다.

### 3.1 메인 & 콘텐츠

#### 메인 (`/`, `MainPage`)
- **목적**: 브랜드 히어로 + 전체 호텔 소개 진입점
- **구성**: 히어로 섹션(카피 + "예약하기" CTA, 비로그인 시 `/login`), 호텔 소개 그리드(`HotelCard` × N, `data/hotels.ts` 정적 데이터)
- **연동 API**: 없음(정적 데이터)
- **비고**: 히어로 배경은 TODO(그라디언트 → 실사진 예정)

#### 브랜드 가치 (`/philosophy/:slug`, `PhilosophyPage`)
- **목적**: 건축/디자인/자연/에코 4개 슬러그별 브랜드 소개
- **구성**: `PlaceholderPage`만 렌더 — **미구현**, 라우팅 골격만 존재

#### 호텔 목록 (`/hotels`, `HotelsPage`)
- **목적**: 전체 호텔 카드 그리드
- **구성**: `HotelCard` × N (정적 데이터)
- **연동 API**: 없음

#### 호텔 상세 (`/hotels/:hotelId`, `HotelDetailPage`, index)
- **목적**: 호텔 히어로 + STAY/WATERS 진입 타일
- **구성**: 풀블리드 히어로(실사진 또는 accent 그라디언트), STAY/WATERS 카드 링크
- **연동 API**: 없음 (호텔 자체 정보는 `HotelLayout`이 정적 데이터에서 조회)

#### STAY (`/hotels/:hotelId/stay`, `HotelStayPage`)
- **목적**: 해당 호텔의 전체 객실 종류 소개
- **구성**: `RoomCard` 그리드
- **연동 API**: `GET /api/hotels/:hotelId/rooms`
- **상태**: 로딩(`"불러오는 중"`) / 에러(메시지 노출) / 빈 목록(`"현재 등록된 객실이 없습니다"`)

#### 객실 상세 (`/hotels/:hotelId/rooms/:roomId`, `RoomDetailPage`)
- **목적**: 객실 단건 상세(사진 갤러리 + 기준 인원 + 설명)
- **연동 API**: `GET /api/hotels/:hotelId/rooms/:roomId`
- **상태**: `roomId` 형식 오류 또는 404 → `PlaceholderPage`("객실을 찾을 수 없습니다") / 그 외 에러 → 인라인 메시지(재시도 가능성 안내) / 로딩

#### WATERS (`/hotels/:hotelId/waters`, `HotelWatersPage`)
- **목적**: 수영장(부대시설) 이용 안내
- **구성**: 히어로 이미지 + 크기/이용시간/이용대상/회원혜택/이용요금/대여용품/이용규정(안내·안전·위생)/문의처 — **전부 프론트 고정 텍스트**
- **연동 API**: 없음 (백엔드에 amenities 데이터가 없어 정적 콘텐츠로 구성)

#### 공지사항 (`/notices`, `NoticesPage`)
- **구성**: `PlaceholderPage`만 렌더 — **미구현**

### 3.2 예약 플로우 (4단계, 사이드바 없는 독립 페이지)

상단에 `ReservationSteps`(4단계 진행 표시: 호텔/날짜/투숙인원 선택 → 객실 선택 → 옵션 선택 → 예약 완료)를 공통으로 표시합니다. 각 단계는 검색조건을 쿼리스트링(`utils/reservationQuery.ts`)으로 이어받습니다.

#### 1단계 — 호텔/날짜/인원 선택 (`/reservation`, `ReservationPage`)
- **목적**: 예약 검색 조건 입력
- **구성**: 호텔/지역·체크인체크아웃·이용인원 3개 필드(클릭 시 패널 토글) + "객실 검색" 버튼
  - 호텔 패널: `HOTELS` 목록에서 단일 선택
  - 날짜 패널: `DateRangeCalendar`(2개월 동시 표시, 오늘~11개월 후까지 선택 가능)
  - 인원 패널: `GuestSelector`(객실별 성인 1~4/어린이 0~3/유아 0~2 스텝퍼)
- **연동 API**: 없음(검색 자체는 다음 단계에서 수행)
- **네비게이션**: "객실 검색" → `/reservation/rooms?...`으로 조건을 쿼리스트링에 실어 이동

#### 2단계 — 객실 선택 (`/reservation/rooms`, `RoomSelectionPage`)
- **목적**: 조건에 맞는 예약 가능 객실 목록 + 최저가 노출
- **구성**: 좌측 객실 리스트(정렬: 낮은/높은 가격순, "상세보기"→`RoomDetailModal`, "선택"→다음 단계), 우측 검색 조건 요약 사이드바(+ "재검색" 링크)
- **연동 API**: `GET /api/hotels/:hotelId/rooms/search?checkIn&checkOut&guests` (구간 최저가 포함)
- **상태**: 검색조건/호텔 없음 → `/reservation`으로 리다이렉트 / 로딩 / 에러 / "예약 가능한 객실이 없습니다"
- **네비게이션**: "선택" → `/reservation/options?...&room=:roomId`

#### 3단계 — 옵션 선택 (`/reservation/options`, `ReservationOptionsPage`)
- **목적**: 수영장/라운지 이용 옵션 선택 + 요금 확인 + 예약 생성
- **구성**: 좌측 옵션 스테퍼(수영장 30,000원/라운지 50,000원, 1인 1회 기준·VAT 포함, 투숙인원 상한) + 유의사항, 우측 요금 요약(일자별 숙박료 + 옵션 요금 + 합계) + "예약하기" 버튼
- **연동 API**: `GET /api/hotels/:hotelId/rooms/:roomId`, `GET /api/hotels/:hotelId/rooms/:roomId/availability?start&end`(일자별 가격), `POST /api/bookings`(예약 생성 — `roomId, hotelId, checkInDate, checkOutDate, guestCount, poolGuestCount, loungeGuestCount`)
- **상태**: 필수 조건(검색조건/호텔/객실) 누락 → 이전 단계로 리다이렉트 / 비로그인 상태로 "예약하기" 클릭 시 에러 메시지("로그인이 필요합니다") / 제출 중("예약 생성 중…")
- **비고**: 이 시점에는 **결제 없이 예약만 생성**되며(`PENDING_PAYMENT` 상태), 결제는 다음 화면 또는 마이페이지에서 별도 진행
- **네비게이션**: 성공 시 `/reservation/complete/:reservationId`로 이동(방금 만든 booking/hotel/room 데이터를 history state로 함께 전달)

#### 4단계 — 예약 완료 (`/reservation/complete/:reservationId`, `ReservationCompletePage`)
- **목적**: 예약 확정 안내 + 즉시 결제 유도
- **구성**: 완료 배너(예약번호), 예약 상세(호텔/기간/인원/선택 옵션/상태), 이용 안내, 우측 결제 금액 + "결제하기"(`PENDING_PAYMENT`일 때만)/"예약 내역 보기"/"홈으로" 버튼
- **연동 API**: history state로 전달받은 정보가 없을 때만(새로고침/직접 접근) `GET /api/bookings/me`로 재조회, 편의시설 이용 내역은 `GET /api/bookings/:reservationId/facilities`
- **모달 연동**: "결제하기" → `PaymentModal`(`POST /api/payments`) → 성공 시 `PaymentCompleteModal`

### 3.3 마이페이지 (`AccountLayout` 하위, 좌측 사이드바 공유)

#### 내 정보 (`/mypage`, `MyPage`)
- **구성**: 프로필 조회(이메일/이름/휴대폰번호) ↔ 수정 폼 토글
- **연동 API**: `GET /api/users/me`, `PATCH /api/users/me`
- **상태**: 로딩/에러(재시도 버튼)/저장 중

#### 비밀번호 변경 (`/mypage/password`, `ChangePasswordPage`)
- **구성**: 현재/새/새 비밀번호 확인 3필드 폼
- **클라이언트 검증**: 새 비밀번호 8자 이상, 확인값 일치
- **연동 API**: `PATCH /api/auth/password`
- **비고**: 성공 시 서버가 전체 세션(리프레시 토큰)을 무효화하므로 **자동 로그아웃 후 `/login`으로 이동**(안내 메시지 포함)

#### 회원 탈퇴 (`/mypage/withdraw`, `WithdrawPage`)
- **구성**: 안내 문구 + "회원 탈퇴" 버튼 → 확인 모달(경고 문구)
- **연동 API**: `DELETE /api/users/me`
- **비고**: 성공 시 `/login`으로 이동(탈퇴 완료 안내 메시지 포함)

#### 예약 내역 (`/mypage/reservations`, `ReservationHistoryPage`)
- **구성**: 내 예약 카드 목록(상태 배지/예약번호/썸네일/호텔·객실명/기간/인원/금액)
- **연동 API**: `GET /api/bookings/me`, 호텔·객실 매칭용 `fetchRoomLookup()`(등록된 호텔들의 객실을 순회 조회)
- **상태**: 로딩/에러(재시도)/빈 목록("아직 예약 내역이 없습니다")
- **네비게이션**: 카드 클릭 → `/mypage/reservations/:reservationId` (booking을 history state로 함께 전달해 재조회 생략)

#### 예약 상세 (`/mypage/reservations/:reservationId`, `ReservationDetailPage`)
- **구성**: 객실 정보, 호텔/기간/인원/옵션/결제금액/상태, 이용 안내, 상태별 액션 버튼(`PENDING_PAYMENT`→결제하기/예약취소, `RESERVED`→예약취소)
- **연동 API**: (state 없을 때) `GET /api/bookings/me`에서 조회, `GET /api/bookings/:reservationId/facilities`, 취소 `PATCH /api/bookings/:reservationId/cancel`(확인 모달 경유), 결제 `POST /api/payments`(모달 경유)
- **상태**: 로딩/에러(재시도)/찾을 수 없음

#### 결제 대기 (`/mypage/payments/pending`, `PaymentsPendingPage`)
- **목적**: `PENDING_PAYMENT` 상태 예약만 모아 바로 결제
- **구성**: `ReservationHistoryPage`와 유사한 카드 + "상세보기"/"결제하기" 액션
- **연동 API**: `GET /api/bookings/me`(클라이언트에서 상태 필터링), 결제 `POST /api/payments`
- **비고**: 결제 완료 시 목록에서 즉시 제거(자연히 조건에서 벗어남), 결제완료 모달 "확인" → `/mypage/payments`

#### 결제 내역 (`/mypage/payments`, `PaymentsPage`)
- **구성**: 결제 카드 목록(상태/예약번호/결제수단/승인번호/결제일시/금액)
- **연동 API**: `GET /api/payments/me`
- **네비게이션**: 카드 클릭 → `/mypage/payments/:paymentId`(payment를 state로 전달)

#### 결제 상세 (`/mypage/payments/:paymentId`, `PaymentDetailPage`)
- **구성**: 결제 상태/수단/승인번호/결제일시/이용기간/금액/예약번호 + "예약 상세보기" 링크
- **연동 API**: (state 없을 때) `GET /api/payments/me`, 연결된 예약/객실 조회는 `GET /api/bookings/me` + `fetchRoomLookup()`(참고용 — 실패해도 결제 정보 자체는 그대로 표시)

### 3.4 인증

#### 로그인 (`/login`, `LoginPage`)
- **구성**: 이메일/비밀번호 폼, 다른 화면에서 전달된 안내 메시지(예: 비밀번호 변경 후) 표시 영역
- **연동 API**: `POST /api/auth/login`
- **비고**: 실패 사유(계정 없음/비밀번호 불일치)를 구분하지 않고 통일된 메시지로 노출(계정 존재 여부 추측 방지)

#### 회원가입 (`/signup`, `SignupPage`)
- **구성**: 이름/이메일/휴대폰번호/비밀번호/비밀번호 확인 폼
- **클라이언트 검증**: 비밀번호 8자 이상, 확인값 일치
- **연동 API**: `POST /api/auth/register`(가입과 동시 로그인 처리)

---

## 4. 화면 명세 — 관리자 콘솔 (`/admin/*`)

#### 관리자 로그인 (`/admin/login`, `AdminLoginPage`)
- **연동 API**: `POST /api/auth/admin/login` (고객과 별도 `admins` 테이블 조회)
- **비고**: 로그인 성공 시 `AdminGuard`가 리다이렉트로 넘긴 원래 목적지(`location.state.from`) 또는 `/admin`으로 이동

#### 대시보드 (`/admin`, `AdminDashboardPage`)
- **목적**: 호텔별 운영 지표를 한 테이블에서 비교(전역 합산 대신 호텔별 행 — 총 객실수가 달라 단순 합산이 의미 없음)
- **구성**: 호텔별 요약 테이블(오늘 체크인/체크아웃 예정, 오늘 객실 점유율, 오늘 매출, 신규예약/취소 건수) + 유저 관리·호텔 관리 바로가기 카드
- **연동 API**: `GET /api/hotels`, 호텔별 `GET /api/bookings/hotels/:hotelId/stats`, `GET /api/hotels/:hotelId/rooms`(전체 객실 수 계산용)
- **네비게이션**: 행 클릭 → `/admin/hotels/:hotelId`

#### 유저 관리 (`/admin/users`, `AdminUsersPage`)
- **구성**: 전체 회원 테이블(ID/이메일/이름/전화번호/등급/상태)
- **연동 API**: `GET /api/users`
- **네비게이션**: 행 클릭 → `/admin/users/:userId`

#### 유저 상세 (`/admin/users/:userId`, `AdminUserDetailPage`)
- **구성**: 회원 정보 카드 + 예약 내역 테이블
- **연동 API**: `GET /api/users/:userId`
- **비고**: 예약 내역 섹션은 **미구현 플레이스홀더**(booking-service 연동용 `fetchAdminUserReservations` 추가 예정, TODO 주석 존재)

#### 호텔 관리 (`/admin/hotels`, `AdminHotelsPage`)
- **구성**: 전체 호텔 테이블(ID/이름/주소/전화번호)
- **연동 API**: `GET /api/hotels`
- **네비게이션**: 행 클릭 → `/admin/hotels/:hotelId`

#### 호텔 상세 (`/admin/hotels/:hotelId`, `AdminHotelDetailPage`)
- **구성**: 호텔 정보 카드, 통계 타일 4종(체크인/체크아웃, 점유율, 매출, 신규/취소), 객실 목록 테이블 + "객실 추가" 폼(이름/정원/설명/이미지 업로드 — Base64 변환, 5MB/장 제한)
- **연동 API**: `GET /api/hotels/:hotelId`, `GET /api/hotels/:hotelId/rooms`, `GET /api/bookings/hotels/:hotelId/stats`, 객실 등록 `POST /api/hotels/:hotelId/rooms`
- **네비게이션**: 객실 행 클릭 → `/admin/hotels/:hotelId/rooms/:roomId`

#### 객실 상세 (`/admin/hotels/:hotelId/rooms/:roomId`, `AdminRoomDetailPage`)
- **구성**:
  - 객실 정보 카드: 조회 ↔ 수정 폼(이름/정원/설명/이미지 — 기존 이미지 유지/삭제 + 신규 추가, 저장 시 항상 전체 교체) + 삭제 버튼(확인창)
  - 예약 가능 달력: 월 단위 그리드(이번 달~1년 후까지 이동), 일자별 예약 가능/불가/데이터없음 색상 구분 + 가능일은 가격 표시
- **연동 API**: `GET /api/hotels/:hotelId/rooms/:roomId`, `GET /api/hotels/:hotelId/rooms/:roomId/availability?start&end`(월별 재조회), 수정 `PUT /api/hotels/:hotelId/rooms/:roomId`, 삭제 `DELETE /api/hotels/:hotelId/rooms/:roomId`

---

## 5. 공통 모달 / 위젯 컴포넌트

| 컴포넌트 | 사용처 | 설명 |
|---|---|---|
| `PaymentModal` | `ReservationCompletePage`, `ReservationDetailPage`, `PaymentsPendingPage` | 모의(mock) 결제창. 카드/간편결제(카카오페이·네이버페이·토스페이) 선택 UI는 화면 입력만 받고, `POST /api/payments`로 `reservationId`+`paymentMethod`만 전송해 실제 결제 처리(mock PG)는 서버가 수행. `TEST` 배지로 목업임을 명시. ESC/닫기 버튼으로만 닫힘(오버레이 클릭 무시) |
| `PaymentCompleteModal` | 위와 동일 | 결제 성공 직후 승인번호/결제수단/일시/금액 요약. "확인" → `/mypage/payments`로 이동 |
| `RoomDetailModal` | `RoomSelectionPage` | 객실 선택 목록에서 "상세보기" 클릭 시 이미 받아온 `Room` 데이터로 갤러리+설명을 모달로 표시(추가 API 호출 없음) |
| `DateRangeCalendar` | `ReservationPage` | 체크인/체크아웃 2개월 동시 달력. 오늘~11개월 후 범위 제한 |
| `GuestSelector` | `ReservationPage` | 객실별 성인/어린이/유아 스테퍼(성인 1~4, 어린이 0~3, 유아 0~2). 객실 추가/삭제 미지원(1개 객실 고정) |
| `ReservationSteps` | 예약 플로우 4페이지 공통 | 4단계 진행 표시 바 (`reservationStepsData.ts`) |
| `ServiceHealthCheck` | (개발/점검용) | 각 백엔드 서비스 헬스체크 표시 컴포넌트 |

---

## 6. 상태 값 ↔ 표시 라벨 매핑

프론트가 서버 enum을 그대로 노출하지 않고 한글 라벨로 변환하는 지점입니다. 신규 상태 추가 시 아래 매핑도 함께 갱신해야 합니다.

**예약 상태** (`pages/reservationHistoryUtils.ts` `STATUS_LABEL`)

| 서버 값 | 표시 라벨 |
|---|---|
| PENDING_PAYMENT | 결제 대기 |
| RESERVED | 예약 확정 |
| CANCELLED | 취소됨 |
| COMPLETED | 이용 완료 |

**결제 상태 / 결제 수단** (`utils/payment.ts`)

| 결제 상태(서버, 소문자) | 라벨 | 결제 수단(서버) | 라벨 |
|---|---|---|---|
| paid | 결제완료 | CARD | 신용·체크카드 |
| refunded | 환불됨 | KAKAOPAY | 카카오페이 |
| | | NAVERPAY | 네이버페이 |
| | | TOSSPAY | 토스페이 |

---

## 7. 인증/가드 규칙 요약

- **고객(`customerAuth`) / 관리자(`adminAuth`) 토큰은 완전히 분리된 스토어**(`api/tokenStore.ts`)이며, 액세스 토큰은 메모리에만 보관합니다(새로고침 시 소실 → 앱 부팅 시 httpOnly 리프레시 쿠키로 조용히 재발급 시도, `App.tsx`/`AdminGuard.tsx`).
- 마이페이지 하위 화면들은 자체적으로 401을 감지해 리프레시 → 재조회를 한 번 더 시도하고, 그래도 실패하면 `/login`으로 보냅니다(가드 컴포넌트가 아니라 **각 페이지가 개별적으로 처리**).
- 관리자 라우트는 `AdminGuard`가 진입 시점에 한 번 세션을 확인해 UX 레벨로 걸러주며, 실제 인가는 서버 `RolesGuard(@Roles('ADMIN'))`가 최종 담당합니다.

---

## 8. 신규 화면 추가 시 체크리스트

- [ ] `App.tsx`(고객) 또는 `admin/AdminApp.tsx`(관리자)에 라우트를 추가했는가? 사이드바 그룹(AccountLayout/AdminLayout)에 속한다면 해당 `Route` 그룹 안에 넣었는가?
- [ ] 로딩/에러/빈 상태 3가지를 모두 처리했는가? (본 문서의 기존 화면들이 따르는 공통 패턴: `status: 'loading' | 'success' | 'error'` + 별도 빈 배열 체크)
- [ ] 인증이 필요한 화면이라면 401 → 리프레시 재시도 → 그래도 실패 시 로그인 페이지 이동 패턴을 따랐는가? (`isUnauthorized`, `refreshAccessToken` 활용)
- [ ] 새 화면에서 쓰는 REST 엔드포인트가 [gRPC 통신 명세서](./grpc-communication-spec.md)의 api-gateway 라우트와 실제로 매핑되는지 확인했는가?
- [ ] 상태 값을 화면에 노출한다면 6장의 라벨 매핑 테이블을 갱신했는가?
- [ ] 본 명세서(3장/4장)에 화면 설명을 추가했는가?
