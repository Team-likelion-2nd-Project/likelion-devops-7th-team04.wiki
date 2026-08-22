# MariaDB Schema

| 테이블 명 | 컬럼 (속성) |
| --- | --- |
| **users**<br>(회원/사용자) | - 유저ID(PK)<br>- 비밀번호<br>- 이름<br>- 이메일<br>- 전화번호<br>- 회원상태 |
| **deleted_user**<br>(탈퇴한 회원) | - 탈퇴유저ID(PK)<br>- 비밀번호<br>- 이름<br>- 이메일<br>- 전화번호<br>- 회원상태 |
| **admins**<br>(관리자) | - 관리자ID(PK)<br>- 비밀번호<br>- 이름<br>- 부서/권한 |
| **hotel_info**<br>(호텔 정보) | - 호텔ID(PK)<br>- 호텔 정보<br>- 레스토랑 정보<br>- 시설 정보<br>- description<br>- 영업시간 |
| **room_types**<br>(객실 기본 정보) | - 객실ID(PK)<br>- 객실명<br>- 최대인원<br>- 설명<br>- 이미지 경로<br>- 호텔ID(FK) |
| **reservation_available**<br>(예약 가능 일자 관리) | - 객실ID(FK)(PK)<br>- 날짜(PK)<br>- 가능 여부<br>- 가격 |
| **reservation**<br>(예약 내역) | - 예약번호(PK)<br>- 유저ID(FK)<br>- 객실ID(FK)<br>- 체크인 날짜<br>- 체크아웃 날짜<br>- 실내 수영장 여부<br>- 라운지 여부<br>- 총 금액<br>- 예약상태(reserved, cancelled) |
| **payments**<br>(결제 내역) | - 결제내역ID(PK)<br>- 예약번호(FK)<br>- PG승인번호<br>- 결제금액<br>- 결제수단<br>- 결제상태(paid, refunded)<br>- 결제일시 |