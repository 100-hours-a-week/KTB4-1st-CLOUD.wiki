# v1 인프라 IaC 도입 및 구성

[설계 1단계](Cloud-Design-1st)에서 정한 v1 인프라(기본 VPC, 최소 SG, EC2 + Docker Compose)를 [KTB4-1st-CLOUD](https://github.com/100-hours-a-week/KTB4-1st-CLOUD) 레포의 `infra/v1/`에 Terraform으로 구현하기 위해, 코드를 쓰기 전 도입 이유와 실제 구성을 먼저 정리한다.

- 대상 레포: `KTB4-1st-CLOUD`
- 코드 경로: `infra/v1/`
- 도구: Terraform (state: S3(`bakkucca-terraform-state`)

## 구성 요약

| 항목              | 결정                                    |
| --------------- | ------------------------------------- |
| 인스턴스            | EC2 `t4g.small` (ARM, 2 vCPU / 2 GiB) |
| 스토리지            | 루트 볼륨 30GB (DB 데이터 + 스왑, 별도 볼륨 없이 통합) |
| 도메인             | `bakkucca.com`, `www.bakkucca.com`(CNAME) |
| IAM (User)      | User + Group, 정책 직접 부여                |
| IAM (EC2)       | Instance Profile Role                 |
| S3              | 업로드 이미지 버킷 1개(`bakkucca-uploads`) + 그 버킷 전용 dev 테스트 계정(User) |
| HTTPS 인증서       | Let's Encrypt                         |
| Terraform state | S3                                    |

---

## 1) 왜 IaC인가

지난 프로젝트 부하테스트에서 인스턴스를 20대까지 띄운 적이 있다. 인프라 담당은 2명이었고, 구성 변경 사항은 최대한 노션에 기록하며 진행했다. 그런데 다음 문제가 반복됐다.

- 언제, 어떤 결정으로, 어떤 변화가 있었는지 노션만 보고는 바로 파악하기 어려웠다.
- 변경을 제때 문서에 반영하지 못하거나, 실제 구성과 문서 내용이 달랐다.
- 구조를 바꿀 때 수동 작업이 필요했다.

| IaC로 달라지는 점                                         |
| :-------------------------------------------------- |
| 코드 자체가 원하는 상태의 정의. `plan`으로 코드와 실제 상태의 차이를 항상 확인 가능 |
| 변경 이력이 git 커밋/PR로 남아 diff와 함께 추적됨                   |
| 코드를 고치고 `apply`하는 것으로 대체. 재현 가능                     |

## 2) 왜 v1부터 시작하는가

v1 규모(VPC·SG·EC2 각 1개)가 프로젝트 전체에서 인프라가 가장 작을 때다. 이 시점에 IaC를 익히는 비용이 가장 싸다.

v1에서 IaC 없이 콘솔로 수동 구성하면, v2에서 결국 이미 존재하는 리소스를 끌어와야 한다. 이는 새로 짜는 것보다 손이 많이 가고 상태 불일치 위험이 크다. 인스턴스가 여러 대로 늘어난 v2 시점에 배우면서 import까지 하는 것보다, 지금 배워서 적용하는 편이 낫다고 판단했다.

## 3) 도구 선택: Terraform

- state를 명시적으로 다루는 법을 배울 수 있다
- 학습 자료가 풍부하다

## 4) v1 실제 구성

### 컴포넌트 구성 (변경분)

| 컴포넌트             | v1 배포 형태       | 비고                               |
| :--------------- | :------------- | :------------------------------- |
| Nginx            | 컨테이너           | 리버스 프록시 + SSL 종료                 |
| Next.js (FE)     | 컨테이너           | Standalone 모드 (`node server.js`) |
| Spring Boot (BE) | 컨테이너           | -                                |
| FastAPI (AI)     | 컨테이너           | -                                |
| MySQL            | 컨테이너 + EBS 마운트 | -                                |

### 인스턴스 / 네트워크

- EC2: `t4g.small` (ARM, 2 vCPU / 2 GiB)
- 스토리지: 루트 볼륨 30GB 하나로 통합 (DB 데이터 + 스왑, 별도 EBS 없음)
- 도메인: `bakkucca.com` (Route53에서 관리)
- VPC/Subnet/SG: 기본 VPC, 인바운드 22 SSH/80/443

### IAM 방침

- **사람(tobby, janna) 권한**: IAM User + Group에 정책을 **직접** 부여한다.
- **EC2 인스턴스 자체**: Instance Profile Role 사용

## 5) Terraform으로 관리할 범위

| 항목                                     | 관리 방식     | 이유                                                               |
| :------------------------------------- | :-------- | :--------------------------------------------------------------- |
| VPC / Subnet                           | 테라폼에서 참조  | AWS 기본 VPC, 서브넷 사용 결정                                            |
| Security Group                         | Terraform | 보안 그룹을 문서화하여 관리                                                  |
| EC2 (t4g.small, 루트 볼륨 30GB) + Key Pair | Terraform | DB 데이터 + 스왑을 별도 EBS로 나누지 않고 루트 볼륨에 통합                            |
| Elastic IP                             | Terraform | -                                                                |
| Docker / Docker Compose 설치             | 수동(SSH)   | 인스턴스가 1대뿐이라 직접 설치도 빠르다                                           |
| S3 버킷                                  | Terraform | 정책을 문서화하여 관리                                                     |
| EC2 Instance Profile Role              | Terraform | 업로드 버킷에 대한 최소 권한만 부여                                             |
| HTTPS 인증서                              | Nginx     | v1은 Nginx가 직접 SSL을 종료한다. Let's Encrypt(Certbot)을 인스턴스에서 직접 발급한다. |

### Terraform 파일 구성

```
infra/v1/
├── main.tf                     # terraform/provider 블록, backend "s3"
├── variables.tf
├── network.tf                   # 기본 VPC/Subnet data source, SG(22/80/443)
├── iam.tf                        # Infra-Admin Group+User(정책 직접 부여), EC2 Instance Profile Role
├── s3.tf                          # 업로드 이미지 버킷 + 백엔드 로컬 테스트용 IAM User
├── compute.tf                   # AMI data source, Key Pair, EC2(t4g.small, EBS 30GB), EIP
├── dns.tf                         # Route53 zone data source, A 레코드(bakkucca.com → EIP), CNAME(www → bakkucca.com)
├── outputs.tf                 # terraform 실행 후 출력값 정의
├── terraform.tfvars.example   # git에 올린는 tfvar 예시값
└── terraform.tfvars            # 실제 값(IP, 키 경로), git에는 안 올라감
```

---

## 6) 설계 문서(1단계)와 달라진 점

| 항목                  | 설계 문서                                                                       | 실제 결정            | 사유                                  |
| :------------------ | :-------------------------------------------------------------------------- | :--------------- | :---------------------------------- |
| EC2 인스턴스            | 클라우드 비교는 `t3.medium` 기준                                                     | `t4g.small`(ARM) | v1 트래픽 규모에 맞춰 사양 재검토, ARM 계열로 비용 절감 |
| `Infra-Admin` 그룹 정책 | `ec2:InstanceType`이 `t3.*`가 아니면 `RunInstances`/`ModifyInstanceAttribute` 거부 | `t4g.*`로 수정 완료   | 위 인스턴스 패밀리 변경에 따른 조건 불일치 반영         |

## 개발 특이사항

- AWS 환경 설정(IAM Role, 보안 그룹, VPC 참조, EC2, EIP, DNS 연결)을 Terraform으로 구성 완료함
- DNS는 Elastic IP(고정 IP)에 연결함
- Terraform state를 S3(`bakkucca-terraform-state`)로 옮김. 파일에 락은 안 걸려 있어서, 동시에 apply하면 나중에 끝난 쪽이 먼저 쓴 걸 덮어쓸 수 있음 - 작업 시작 전 채팅으로 "지금 apply한다"고 알리는 규칙으로 문제 예방
- 백엔드 로컬 개발 중 S3 업로드 테스트용으로 `backend-dev-uploads` IAM User를 추가함

## 참고

- [Cloud-Design-1st](Cloud-Design-1st) — v1 EC2 + Docker Compose 배포 설계, VPC/SG/IAM 원안
- [Cloud-Design-4th-tobby](Cloud-Design-4th-tobby) — v1 컴포넌트 구성표
- [Cloud-Dev-v1-Dockerfile](Cloud-Dev-v1-Dockerfile) — 컨테이너 이미지 구성
- [Cloud 레포지토리](https://github.com/100-hours-a-week/KTB4-1st-CLOUD) - 테라폼 파일 등 배포 관련 코드
