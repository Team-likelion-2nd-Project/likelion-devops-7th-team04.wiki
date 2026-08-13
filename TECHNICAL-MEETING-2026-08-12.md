# [TECHNICAL MEETING] 2026-08-12

## Meeting Information

- **Issue:** #159
- **Category:** TECHNICAL MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-12T00:50:29Z
- **Closed:** 2026-08-13T00:51:22Z

---

## Meeting Notes

### 일시

2026-08-12 13:00 ~ 13:50

### 참석자

김좌형, 김태균, 장세훈, 주병호

### 안건

1. github wiki 관련 이슈
2. 회원탈퇴 이후 세션 및 토큰 관리
3. backend 호텔 정보 수정 API 


### 결정 사항

1. github wiki 관련 결정사항

- meeting issue마다 wiki에 기록하기
- mkdocs 사용 vs github pages 수가 많아지더라도 github wiki 사용 -> github wiki 유지, 추후 mkdocs도 활용할 여지 있으면 활용하는 방향

2. 회원탈퇴 이후 세션 및 토큰 관리

- 회원탈퇴 이후에 JWT access token이 유저측에 남아서 백엔드 요청을 할 수 있다는 문제점
- 해결안1: 마이크로서비스 DB 레벨 처리
- 해결안2: 회원탈퇴/특수 상황 전용 Redis 차단 키를 통해 관리
- 결정: 해결안2
- 근거: 만료된 access token으로 백엔드에 요청을 보낼 수 있다는 것 자체가 취약점으로 드러날 수 있으며 유지보수적인 측면에도 좋지 않아 보이기 때문

3. backend 호텔 정보 수정 API 
- 호텔 정보가 이미 DB에 기록이 된 상태여서 호텔을 추가하는(Create) API는 불필요하더라도 호텔 정보를 수정(Update)하는 API는 필요해 보임

## Comments

_No comments._
