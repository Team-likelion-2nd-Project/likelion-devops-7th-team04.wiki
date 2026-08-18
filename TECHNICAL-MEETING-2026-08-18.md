# [TECHNICAL MEETING] 2026-08-18

## Meeting Information

- **Issue:** #268
- **Category:** TECHNICAL MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-18T01:01:26Z
- **Closed:** 2026-08-18T02:28:22Z

---

## Meeting Notes

### 일시

2026-08-18 10:00 ~ 10:30

### 참석자

김태균, 장세훈

### 안건

1. S3 프론트엔드 EKS 백엔드 통신 구축 방법 논의
2. 결제 시스템 구축 방식


### 결정 사항

1. 단일 도메인 or 도메인 분리
- 현재 MSA 채택한 + CORS 설정 및 NestJS api controller가 구축된 상황
- 도메인 분리를 통해 운영 및 설정의 복잡성을 낮출 수 있기 때문에 **도메인 분리** 방식 채택

2. Internet facing ALB or internal ALB
- 추후 PG 사 결제 정보 받기, OAuth 2.0 도입 시 EKS가 단순 S3 front의 요청 뿐만이 아닌 외부 인터넷 요소와 통신이 가능해야 한다
- **Internet facing ALB** 채택

3. 결제 시스템 구축 방식에 있어서 PG사의 결제요청을 받는 부분은 **완전 목업 처리**

## Comments

_No comments._
