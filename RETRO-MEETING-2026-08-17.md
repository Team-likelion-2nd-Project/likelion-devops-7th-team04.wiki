# [RETRO MEETING] 2026-08-17

## Meeting Information

- **Issue:** #264
- **Category:** RETRO MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-17T07:30:08Z
- **Closed:** 2026-08-18T07:59:19Z

---

## Meeting Notes

### 일시

2026-08-17

### 참석자

김좌형, 김태균, 장세훈, 주병호

### 안건

1. 오늘 한 일
2. 18시 이후 진행할 작업
3. 특이사항


### 결정 사항

1. 오늘 한 일
- ArgoCD 배포 파이프라인 80% 완성(S3 전용 VPC 게이트웨이, langchain&RAG 파트 제외)
#263 
#256 
#259 
- 프론트엔드 CI/CD 구축 완료
#250 
#251 
#255
- 예약 페이지 프론트엔드 구축
#262 

3. 18시 이후 진행할 작업
- 내 예약 페이지, 유저 객실 검색 기능
#51 
#238 
#260 
- gitops 관련 문서 작업

4. 특이사항
- gitops 관련 기술 미팅이 필요해 보임

## Comments

### @jack7051105

EKS 배포 트러블슈팅 정리
배경
terraform apply로 MariaDB 비밀번호 자동화 + Fargate 보안그룹 설정을 반영했는데도 backend 서비스들이 정상 동작하지 않는 문제 발생. kubectl 상태를 기반으로 원인을 하나씩 특정하고 해결.

발견된 원인 4가지

1. MariaDB user_data가 실행되지 않음

- aws_instance.mariadb가 in-place로 Modifying만 되고 재생성되지 않아, cloud-init(최초 1회만 실행)이 새 비밀번호 설정 스크립트를 못 돌림
- 해결: user_data_replace_on_change = true 추가 (재발 방지), 현재 인스턴스는 SSM으로 수동 SQL 실행

2.비밀번호 불일치 (2차 문제)

- SSM에서 수동으로 설정한 비밀번호와 backend-secrets K8s Secret의 값이 서로 달라 Access denied 지속
- 원인 추적 중 root@localhost 계정이 실제로 잠긴 상태(auth_socket → password 인증으로 전환된 후 값 불일치)까지 발견 → --skip-grant-tables로 복구 후 재설정
- 교훈: Kubernetes env var(secretKeyRef)는 Pod가 새로 생성될 때만 값을 다시 읽음 — 같은 Pod가 crash-restart만 반복해서는 Secret 변경이 반영 안 됨 (kubectl delete pod 필요)

3.GitOps 쪽 chatbot→backend 네임스페이스 통합 누락

- 이전 세션 요약엔 "완료됨"으로 기록돼 있었지만, 실제로는 원격 저장소 어디에도 커밋된 적 없었음 (직접 git diff로 확인)
- Terraform은 이미 chatbot_namespace = "backend"로 바뀌어 있었는데 GitOps manifest는 그대로라 Pod Identity 불일치 + Fargate profile이 chatbot 네임스페이스를 더 이상 선택 안 해서 Pending 지속
- 해결: manifest 전체를 backend 네임스페이스로 수정 + namespace-chatbot.yaml 삭제

4.kube-system pod(ALB controller/coredns)가 Fargate 전환 이전 pod라 Pending

- kubectl delete pod로 재생성 → admission webhook이 toleration 자동 주입하며 해결

부수적으로 발견/해결한 것
- .gitattributes의 eol=crlf 전역 설정 때문에 .sh 스크립트가 CRLF로 저장되어 실행 자체가 안 됨(env: bash\r: No such file) → *.sh eol=lf 예외 규칙 추가
- chatbot-secrets(N8N_WEBHOOK_URL) 시크릿이 애초에 어디에도 생성된 적 없었음 → 플레이스홀더로 생성

검증 실험 (destroy → apply 시 재발 여부)
- 위 수정들 덕분에 완전히 새로 만들면 root 비밀번호 문제는 재발 안 함(확인됨: tfvars ↔ .env.k8s 값 일치)
- 다만 destroy/apply 때마다 여전히 수동으로 필요한 것: sync-backend-secrets.sh 재실행(IP 바뀜), chatbot-secrets 재생성, addons/(ArgoCD 등) 별도 apply
- CoreDNS Fargate 어노테이션 patch는 실측 결과 불필요한 것으로 확인 (어노테이션 없이도 정상 스케줄됨 — Fargate 스케줄링은 네임스페이스 매칭 기반이지 어노테이션 기반이 아님)

현재 상태
7개 서비스(api-gateway/auth/booking/chat-bot/hotel/payment/user) + kube-system + argocd 전부 Running 확인 완료.

> Commented at: 2026-08-17T08:07:40Z

### @wkdtpgns5016

**프론트엔드 CI/CD 파이프라인 테스트**
CI/CD를 EC2 인스턴스에 self-hosted 된 깃허브 러너가 동작하기 때문에 EC2 Instance Profile로 ECR push 권한 직접 획득하므로
더이상 IAM, OIDC 권한 설정이 필요없어졌다. 따라서 해당 코드를 제거하고 CI/CD 파이프라인 테스트를 진행하였고, 
성공적으로 S3에 배포된 것을 확인할 수 있었다. 다만 백엔드로 요청을 보낼때 403 에러코드가 발생하였는데
로그를 살펴보니 백엔드 주소가 아닌 undefine으로 요청을 보내고 있었다. 백엔드 주소를 env 파일로 관리를 하고 있었기 때문에
환경변수에 백엔드 주소가 제대로 주입되지 않은 이유인 것 같았다. 시간이 없어 오늘 해결하지 못하였지만 내일 해당 부분을 수정해야 될 것 같다.

**휴무일에도 정상영업중**
휴무일에 다같이 모여서 평일처럼 회의하고 개발 협업을 진행한다는 것이 쉽지 않은 일인데, 
팀원 모두가 적극적으로 참가해주셔서 참 든든하다고 생각했다.

> Commented at: 2026-08-17T08:10:00Z

### @rbsxo135

**백엔드 ArgoCD 구현**
백엔드의 EKS 클러스터링 부분을 ArgoCD를 통해 배포하는 것을 구현하는 것이 쉽지 않았다. 테라폼을 통한 인프라 구축과 백엔드 개발이 병렬로 진행되다 보니 백엔드 작업이 테라폼에 반영되지 않은 부분이 존재하는 상황(특히 DB 부분). 이로 인해 ArgoCD를 통해 EKS 배포를 진행해도 별도의 EC2로 돌아가는 DB와의 연결이 실패해 health check가 정상적으로 되지 않는 상황이 발생했다. 이번 경험을 통해 EKS와 연동하는 ArgoCD 구축을 하며 클러스터링 배포 및 운영에만 집중하면 기존의 AWS 리소스에 대한 관리를 미처 못 할 수 있다는 것을 분명히 할 수 있었다

> Commented at: 2026-08-18T01:55:38Z

