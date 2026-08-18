# [RETRO MEETING] 2026-08-18

## Meeting Information

- **Issue:** #289
- **Category:** RETRO MEETING
- **Author:** @rbsxo135
- **Created:** 2026-08-18T08:00:17Z
- **Closed:** 2026-08-18T08:48:14Z

---

## Meeting Notes

### 일시

2026-08-18

### 참석자

김좌형, 김태균, 장세훈, 주병호

### 안건

1. 오늘 한 일
2. 18시 이후 진행할 일


### 결정 사항

1. 오늘 한 일
- n8n S3 vector store 연결 및 RAG 로직 보강
#273 
- 예약/결제 서비스 개발 진행
#272
#274
#277
#285
#288
- EKS 접근 권한 확장
#282 
#287 

2. 18시 이후 진행할 일
- ALB controller 문제 해결, S3 - EKS 연결
#290
#291 
- 결제 취소 기능 구현 및 결제 페이지 프론트엔드
#61 
#64 
- 3tier 구성 보완 및 Neptune 제거 작업
#283
#294
- ACM SSL 등록
#295


### 액션 아이템

- [ ] @담당자 — 할 일 (기한: YYYY-MM-DD)
- [ ] @담당자 — 할 일 (기한: YYYY-MM-DD)


### 다음 회의

_No response_

## Comments

### @jack7051105

EKS 접근 권한 작업 정리

배경: ALB Controller가 ALB를 생성하지 않는 문제를 진단하던 중, team04-user04 계정으로 kubectl이 전부 "must be logged in to the server"로 막힘을 발견. 원인은 EKS 클러스터를 최초로 생성한(terraform apply를 실행한) IAM 계정 한 명에게만 AWS가 자동으로 클러스터 접근 권한을 부여하는 구조였고, IAM 그룹으로 한 번에 권한을 주는 것도 AWS 자체 제약상 불가능했음(Access Entry는 User/Role ARN만 허용).

1차 작업 — DEV-166 / PR #282 (merged)

- 팀원 4명(team04-user01~04)에게 각각 EKS Access Entry(AmazonEKSClusterAdminPolicy) 부여하는 Terraform 코드 작성
- 실제 IAM ARN은 git에 노출되지 않도록 gitignore된 terraform.tfvars에만 저장 (기존 alarm_email/db_root_password와 동일 패턴)
- 그룹 assume-role 간접 방식도 검토했으나, 개별 ARN 직접 지정 방식으로 최종 결정

2차 작업 — DEV-168 / PR #287 (merged)

- 팀원이 1차 코드로 terraform apply 시 authentication mode must be one of [API, API_AND_CONFIG_MAP] 에러 발생
- 원인: modules/eks/main.tf의 aws_eks_cluster.main에 access_config 블록이 없어 클러스터가 구식 CONFIG_MAP 인증 모드로 생성돼 있었음
- access_config { authentication_mode = "API_AND_CONFIG_MAP" } 추가해서 해결 (클러스터 재생성 없이 in-place 업데이트)
현재 상태

> Commented at: 2026-08-18T08:26:41Z

### @wkdtpgns5016

**결제시스템 개발 진행**
실제 PG 연동을 하기에는 일정에 무리가 있어 PG를 목업 형태의 가상 서버로 구축하여 결제 기능을 구현하기로 결정하였다.
기술미팅 이후, 오늘은 결제시스템에 대한 전반적인 기능 개발을 수행하였다.
해당 이슈를 개발하면서 새롭게 배운점은 PG사에 결제 요청을 보내는 과정은 동기로 수행하고 
PG사가 백엔드에게 결제결과를 통보하는 webhook 과정은 비동기로 수행된다는 것이다.
결제 요청은 사용자는 결제 버튼을 누르고 화면에서 바로 확인해야하는 UX 관련 부분과
결제승인 즉시 예약 상태가 변동되어야하기 때문에 동기로 진행하고
웹훅은 결제 이후 발생하는 상태 변화 통보 및 네트워크 유실 대비 안전장치 역할을 해야하기 때문에 
비동기로 통신을 한다는 것을 새롭게 알게 되었다.


**일정관리**
일정이 얼마 남지 않은 만큼 내일 안에는 기능 개발을 끝내야 이후 일정에 맞게 진행될 것 같다.

> Commented at: 2026-08-18T08:38:23Z

### @rbsxo135

**많은 수의 버그 해결**
ArgoCD 배포 및 Terraform 구축에 있어서 다양한 버그들이 발견되어 해당 버그들을 해결하는 시간을 가졌다.
Ollama pod를 위한 gpu 노드 그룹의 이미지 용량 부족 및 n8n pod의 너무 낮은 메모리 제한으로 발생하는 문제들은 해결은 했지만 실제 cluster에 띄워 보기 전까지는 pod나 node가 죽는지 아닌지 판단하기 어렵기 때문에 이러한 부분들은 추가적인 학습 및 예측하는 방법들을 익혀야 할 필요가 있을 것 같다.
뿐만 아니라 다른 팀원분들도 관련되어 발생한 여러 terraform을 통한 AWS 자원 구축에 관련된 버그 수정을 진행하게 되었다. terraform으로 자원 구축 자체는 쉽지만 빠진 부분들을 체크하는 것이 쉽지만은 않다는 것을 알 수 있었다.

**최대한 빠르게 Blocker 해결하기**
실제로 AWS에서 서비스가 돌아가는 것을 확인하고 HPA 테스트 설계를 위해서는 ALB controller 문제 해결 및 S3 - EKS 연결 작업이 진행되어야 한다. 이 부분이 나한테 배정되어 있는 만큼 최대한 빨리 해결해야 한다

> Commented at: 2026-08-18T08:46:14Z

### @kimjhn4188-ctrl

오늘은 외출로 수업시간에 작업을 진행하지 못했다.

18시 이후~ 내일 오전 중. 끝내야 할 일.
1. #283 
2. #294

**2번을 진행함에 앞서, 기존에 작성한 아키텍처에 결함이 있다는 점을 알았다.** 
terraform plan, terraform apply 진행 시,  ec2와 ebs 볼륨이 replace 되는 문제가 있다.
'user_data에 user_data_replace_on-change = true' 이 코드가 작성되어있고, 이 코드는 user_data에 변경 사항이 발생하면 apply시 ec2 삭제 후 재생성 되도록 하는 코드다. 
1. 현재 우리가 구성한 아키텍처에는 s3(자동 백업) 을 구성해 두었지만, 현재 작업중인 default branch 내부에는 s3(자동 백업) 이 구현 되어 있지 않다.
즉,  maria db의 데이터를 백업을 할 곳이 없어 user_data에 변경 사항이 있을때 terraform plan, terraform apply 할 때마다 데이터가 날아간다.
2. s3(자동 백업) 이 있다 하더라도, ec2의 생애주기( 삭제, 생성)과 분리되어 있지 않아, terraform plan 을 진행 할 때마다 replace가 발생하는 것은 막을 수가 없다.

현재 일정이 촉박하여, 이번 프로젝트에서는 개선 할 수 없을 듯 하다.
잊지 않고 다음 프로젝트에서는 개선해 보도록 하겠다.

> Commented at: 2026-08-18T08:47:49Z

