# v1 인프라 구성

- 목적: 단일 EC2에서 Docker Compose로 서비스를 실행하고, AWS 리소스를 Terraform으로 관리
- 주요 내용: 구성과 설계 이유, 요청 경로, Terraform 관리 범위, 권한과 state 관리
- 코드 위치: [CLOUD 저장소의 infra/v1](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/tree/main/infra/v1)
- 설계 근거: [v1 배포 설계](Cloud-Design-1st)

## 구성과 설계 이유

- 도입 배경: 이전 프로젝트에서 EC2 최대 20대의 변경을 문서로 관리하면서 실제 구성과 기록의 불일치 발생
- 적용 방향: 리소스 수가 적은 v1부터 Terraform으로 관리해 이후 확장 시 수동 리소스의 import 작업 감소

| 해결할 문제 | 구성 | 동작 |
|---|---|---|
| 초기 배포의 관리 대상 최소화 | EC2 한 대와 Docker Compose | Nginx, FE, BE, AI, MySQL을 같은 인스턴스에서 실행 |
| 수동 구성과 문서 간 불일치 | Terraform | AWS 리소스를 코드로 정의하고 plan에서 변경 사항 확인 |
| 인프라 변경 이력 추적 | Git 커밋과 PR | 설정 변경과 검토 내용을 코드 diff로 확인 |
| 인스턴스 사양에 따른 비용 | ARM64 `t4g.small` | 초기 비교 기준인 `t3.medium`에서 v1 규모에 맞춰 사양 조정, ARM64 이미지 실행 |
| 서비스 접속 주소 유지 | Elastic IP와 Route 53 | v1 도메인 레코드가 EC2에 연결된 고정 IP 참조 |
| 업로드 이미지 저장 분리 | S3와 EC2 IAM 역할 | 애플리케이션이 업로드 버킷에 접근 |

## 서비스 실행과 요청 경로

| 항목 | 구성 |
|---|---|
| EC2 | `t4g.small`, ARM64, 2 vCPU, 2GiB 메모리 |
| 네트워크 | AWS 기본 VPC와 기존 서브넷 사용 |
| 저장소 | gp3 루트 EBS 한 개, 기본 입력 30GiB, DB 데이터와 스왑 저장, 인스턴스 종료 후 볼륨 보존 |
| 컨테이너 실행 | Docker Compose |
| 외부 요청 | Nginx에서 HTTPS 종료 후 FE와 BE로 전달 |
| 인증서 | EC2에서 Let's Encrypt와 Certbot으로 발급하고 Nginx에 적용 |
| 서비스 DNS 정의 | `bakkucca.com` A → Elastic IP, `www.bakkucca.com` CNAME → 루트 도메인 |
| 기본 서비스 인바운드 | TCP 22, 80, 443 |
| 업로드 이미지 | S3 `bakkucca-uploads` |

| 요청 | 경로 |
|---|---|
| 페이지와 정적 파일 | 브라우저 → Nginx → Next.js |
| API와 WebSocket | 브라우저 → Nginx → Spring Boot |
| FE 서버의 BE 호출 | Next.js → Compose 내부 주소 `springboot:8080` |
| BE의 AI 호출 | Spring Boot → Compose 내부 주소 `fastapi:8000` |
| 사용자 이미지 조회 | 브라우저 → S3 presigned GET |

- Nginx, FE, BE, AI, MySQL은 각각 컨테이너로 실행하고 MySQL 데이터는 EBS에 마운트
- 단일 EC2의 CPU, 메모리와 디스크를 모든 컨테이너가 공유
- 컨테이너 이미지와 실행 방식: [Dockerfile 문서](Cloud-Dev-v1-Dockerfile)
- 인스턴스 장애와 서비스별 확장 제약: [v1 한계 분석](Cloud-Dev-v1-Limitations)

## Terraform 관리 범위

| 대상 | 관리 방식 |
|---|---|
| 기본 VPC와 서브넷, Route 53 Hosted Zone | 기존 AWS 리소스 참조 |
| 보안그룹, EC2, Key Pair, Elastic IP | `infra/v1`에서 관리 |
| 업로드 S3와 접근 정책 | `infra/v1`에서 관리, v2에서도 기존 버킷 참조 |
| EC2 IAM 역할과 Instance Profile | `infra/v1`에서 관리 |
| 인프라 담당자 IAM 사용자와 그룹 | 별도 `infra/iam`과 독립 state에서 관리 |
| Docker와 Docker Compose 설치 | SSH를 통한 수동 작업 |
| HTTPS 인증서 | EC2의 Certbot과 Nginx에서 관리 |
| DB 데이터와 백업, 복원 | Terraform 리소스 생성과 별도 작업 |

- plan 확인 범위: Terraform 관리 리소스의 변경. 수동 설치한 소프트웨어와 DB 데이터는 별도 확인
- 실제 서비스 DNS가 수동 전환된 경우, v1 DNS 정의와 실제 트래픽 대상이 다를 수 있으므로 apply 전 레코드 변경 확인

<details>
<summary>v2 전환을 위한 피어링과 DB 복제 연결</summary>

- v2 연결: 기존 VPC 피어링을 참조하고 v1 라우트 테이블에 v2 운영 서브넷 경로 정의
- DB 복제: v2 운영 RDS 서브넷에서 v1 TCP 3306으로 접근하는 규칙 정의
- 데이터 이관과 트래픽 전환: [마이그레이션 문서](Cloud-Dev-v2-Migration)

</details>

<details>
<summary>EC2와 데이터 볼륨 변경 시 확인 사항</summary>

- AMI와 서브넷은 기존 인스턴스에 맞는 입력값 사용
- AMI 변경은 `ignore_changes = [ami]`로 무시
- 루트 EBS 보존 설정: `delete_on_termination = false`
- 볼륨 보존 설정과 별개로 DB 백업과 복원 절차 필요
- EC2 교체, 서브넷 변경, 디스크 변경 전 plan에서 데이터 손실과 접속 주소 변경 여부 확인

</details>

## 권한과 Terraform state

- EC2: Instance Profile로 업로드 S3 접근 권한 부여
- 인프라 담당자: `infra/iam`에서 사용자와 그룹 권한 관리
- state: S3 `bakkucca-terraform-state`의 `v1/terraform.tfstate`
- 동시 적용: v1 backend에 잠금 설정이 없으므로 작업자를 조율하고 한 번에 한 명만 apply

<details>
<summary>IAM 역할과 개발용 S3 접근</summary>

- EC2 IAM 역할: 업로드 버킷의 객체 접근과 CloudWatch Agent 정책 연결
- `backend-dev-uploads` IAM 사용자: 백엔드 로컬 개발의 S3 업로드 시험용, 업로드 버킷에 한정된 권한 부여
- 인프라 담당자 계정과 그룹의 관리 위치: [IAM 관리 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/iam/README.md)
- IAM 사용자와 그룹의 state는 v1 서비스 리소스의 state와 분리

</details>

<details>
<summary>Terraform 파일 구성</summary>

| 파일 | 역할 |
|---|---|
| `main.tf` | Terraform과 AWS provider, S3 backend |
| `variables.tf` | 도메인, 볼륨 크기, 기존 AMI와 서브넷 등 입력 정의 |
| `network.tf` | 기본 VPC 참조, 보안그룹, v2 피어링 참조와 라우트 |
| `compute.tf` | Key Pair, EC2, 루트 EBS, Elastic IP |
| `dns.tf` | Route 53 Hosted Zone 참조, A와 CNAME 레코드 |
| `iam.tf` | EC2 IAM 역할과 Instance Profile |
| `s3.tf` | 업로드 버킷과 개발 시험용 IAM 사용자 |
| `logs.tf` | 로그 수집 관련 리소스 |
| `alert.tf` | 장애 감지와 알림 관련 리소스 |
| `outputs.tf` | 생성한 리소스의 출력값 |
| `terraform.tfvars.example` | 입력 파일 작성 예시 |
| `terraform.tfvars` | 환경별 실제 입력, Git 관리 제외 |

</details>
