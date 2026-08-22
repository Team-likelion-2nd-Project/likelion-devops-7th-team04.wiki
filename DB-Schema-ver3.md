# MariaDB Schema
- 작성 완료 일자: 2026-08-16
- 변경 사항
    - reservation 테이블 체크인/ 체크아웃(DATE), 인원수 칼럼 추가
- 고려 사항
    - 확장성을 위해 예약 정보 안에 편의시설 정보를 분리하여 facilities 테이블에 별도로 관리 필요 (**facilities, reservation_facilities)**
    - facilites 테이블이 생성됨에 따라 hotel_info의 시설 정보 칼럼 삭제


| 테이블 명 | 컬럼 (속성) |
| --- | --- |
| **users**<br>(회원/사용자) | - 유저ID(PK)<br>- 비밀번호<br>- 이름<br>- 이메일<br>- 전화번호<br>- 회원상태 |
| **deleted_user**<br>(탈퇴한 회원) | - 탈퇴유저ID(PK)<br>- 비밀번호<br>- 이름<br>- 이메일<br>- 전화번호<br>- 회원상태 |
| **admins**<br>(관리자) | - 관리자ID(PK)<br>- 비밀번호<br>- 이름<br>- 부서/권한 |
| **hotel_info**<br>(호텔 정보) | - 호텔ID(PK)<br>- 호텔 정보<br>- 시설 정보<br>- 레스토랑 정보<br>- description<br>- 영업시간 |
| **rooms**<br>(객실 기본 정보) | - 객실ID(PK)<br>- 객실명<br>- 최대인원<br>- 설명<br>- check_status(체크인 or 체크아웃)<br>- 호텔ID(FK) |
| **room_images**<br>(객실 사진 테이블) | - imageId(PK)<br>- roomId(FK)<br>- 이미지(Base64 encoded)<br>- mime_type(원본 파일 형식이 어떤건지 jpg, jpeg, png, ...)<br>- sort_order(대표 이미지 선정 관련 속성) |
| **reservation_available**<br>(예약 가능 일자 관리 테이블) | - 객실ID(FK)(PK)<br>- 날짜(PK)<br>- 가능 여부<br>- 가격 |
| **reservations**<br>(예약 내역) | - 예약번호(PK)<br>- 유저ID(FK)<br>- 객실ID(FK)<br>- 체크인 날짜<br>- 체크아웃 날짜<br>- 인원수<br>- 수영장 이용여부<br>- 라운지 이용여부<br>- 총 금액<br>- 예약상태(reserved, cancelled) |
| **payments**<br>(결제 내역) | - 결제내역ID(PK)<br>- 예약번호(FK)<br>- PG승인번호<br>- 결제금액<br>- 결제수단<br>- 결제상태(paid, refunded)<br>- 결제일시 |
| **facilities**<br>(편의 시설) | **- 편의시설ID(PK)**<br>**- 이름**<br>**- 가격** |
| **reservation_facilities**<br>(예약-편의시설) | **- ID(PK)**<br>**- 예약ID(FK)**<br>**- 편의시설ID(FK)**<br>**- 사용인원**<br>**- 총 금액** |