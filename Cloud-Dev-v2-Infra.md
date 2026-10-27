# v2 인프라 구성

- 목적: 단일 EC2의 Docker Compose 구성을 서비스별 ECS 배포 구조로 전환하고, 환경별 인프라를 Terraform으로 관리
- 주요 내용: 환경별 구성, 서비스 실행과 배포 방식, 요청 경로, 데이터 저장소, 설정과 권한 관리
- 실행 명령과 필수 입력: [Terraform README](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)
- v2 설계 문서: [v2 설계](Cloud-Design-4th)
- 데이터 이관과 트래픽 전환 절차: [마이그레이션 문서](Cloud-Dev-v2-Migration)

## 구성과 설계 이유

| 해결할 문제           | 구성                                                         | 동작                                               |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------------ |
| 서비스별 독립 배포       | BE, FE, AI별 ECS 클러스터와 배포 그룹                                | 다른 서비스의 태스크를 교체하지 않고 해당 서비스만 배포                  |
| 새 버전 검증과 롤백      | CodeDeploy 블루/그린 배포                                        | 기존 태스크를 유지한 채 새 EC2에서 새 버전을 실행하고, 헬스 체크 후 트래픽 전환 |
| 배포 중 EC2 용량 확보   | ASG와 ECS Capacity Provider                                 | 새 태스크에 필요한 EC2를 생성하고 구버전 태스크 종료 후 축소             |
| 정적 파일과 이미지 조회 분리 | CloudFront와 S3                                             | 정적 파일을 캐시하고 사용자 이미지의 서명 URL을 검증                  |
| 환경별 데이터 접근 분리    | 별도 VPC, state, SSM 경로와 접근 권한                               | 애플리케이션에 해당 환경의 저장소 주소와 인증 설정 전달                  |
| 개발 환경 비용 절감      | 개발 데이터 EC2 한 대에 MySQL, Valkey, Kafka 통합 및 개발 환경 인스턴스 성능 축소 | 운영 저장소와 분리된 개발용 컨테이너 실행                          |

## 환경과 관리 범위

- staging: prod와 같은 플랫폼과 서비스 용량을 사용하며, 네트워크와 데이터 저장소는 별도 생성

| 환경      | 목적              | 서비스별 EC2 수: 평상시 / 최대 | 데이터 저장소                                                        |
| ------- | --------------- | -------------------- | -------------------------------------------------------------- |
| prod    | 운영 서비스          | BE, FE, AI 각각 2 / 4  | RDS MySQL, ElastiCache Serverless Valkey, Kafka EC2, 운영 업로드 S3 |
| dev     | 개발 통합 검증과 비용 절감 | BE, FE, AI 각각 1 / 2  | 2GiB 데이터 EC2의 MySQL, Valkey, Kafka, 개발 업로드 S3                  |
| staging | DB 이관과 롤백 시험    | BE, FE, AI 각각 2 / 4  | prod와 동일 환경 복제 구성                                              |

- 환경별 VPC, state, SSM 경로와 접근 권한 분리, 애플리케이션 설정도 같은 환경의 데이터 저장소를 참조해야 함
- 애플리케이션 EC2 한 대에 해당 서비스 태스크 한 개 배치 (t4g.small)

<details>
<summary>Terraform 관리 범위와 DNS 변경 시 확인 사항</summary>

- prod 업로드 버킷은 v1 state에서 관리, v2는 참조와 CloudFront 접근 정책 관리
- dev와 staging 업로드 버킷은 각 환경에서 생성
- prod 서비스 DNS는 수동 관리, dev와 staging은 `publish_service_dns`로 생성 여부 결정

| 대상 | 관리 방식 | 변경 시 확인 |
|---|---|---|
| prod 서비스 도메인 `bakkucca.com`, `www.bakkucca.com` | 수동 전환, v2의 서비스 DNS 리소스에서 제외 | 실제 레코드와 대상 CloudFront 확인 |
| dev, staging 서비스 도메인 | Terraform, 모듈의 `publish_service_dns` 조건 사용 | A, AAAA Alias 대상 확인 |
| `origin.<서비스 도메인>` | 플랫폼의 ALB 원본 레코드로 관리 | 수동 변경이 있으면 plan의 원상 복구 여부 확인 |
| 모든 환경의 CloudFront 원본과 경로별 동작 | Terraform | 콘솔에서 변경한 원본, 동작도 plan과 대조 |

</details>

## 서비스 실행과 배포

- 두 AZ에 분산 배치하고 동일 서비스의 태스크를 EC2 한 대에 한 개씩 실행
- Terraform은 최초 서비스를 생성하고 이후 이미지와 태스크 정의 배포는 CI/CD가 관리
- Terraform 재적용 시 배포 결과와 자동 확장 대수를 유지하도록 해당 속성의 변경을 무시

- 운영, 스테이징: 서비스별 태스크 2개 유지, 배포 중 최대 4개 실행
- 개발: 서비스별 태스크 1개 유지, 배포 중 최대 2개 실행
- 운영 애플리케이션 EC2: 평상시 총 6대, 세 서비스 동시 배포 시 최대 12대, Kafka EC2는 별도
- 개발 애플리케이션 EC2: 평상시 총 3대, 데이터 EC2 1대는 별도
- GitHub Actions와 CodeDeploy: 이후 이미지 배포와 트래픽 전환

### 운영 배포 흐름

1. 이전 배포의 태스크 정리와 서비스 EC2 2대 복귀 확인
2. 기존 태스크 2개를 유지하면서 신버전 태스크 2개 요청
3. Capacity Provider가 EC2를 최대 4대로 증설하고 새 EC2에 신버전 배치
4. ALB 헬스 체크 통과 후 신버전 대상 그룹으로 트래픽 전환
5. 구버전 태스크를 10분 유지, 실패나 경보 발생 시 이전 버전으로 롤백
6. 구버전 태스크 종료 후 실행 중인 태스크가 없는 EC2를 축소해 2대로 복귀

- 실행 중인 태스크가 없는 기존 EC2에도 새 태스크 배치 가능
- 개발도 같은 방식으로 1대 → 최대 2대 → 1대, 구버전 유지 시간은 1분

<details>
<summary>ECS 배치 설정과 Terraform의 배포 관리 경계</summary>

|항목|설정과 동작|
|---|---|
|서비스 분리|서비스별 ECS 클러스터, ASG, Capacity Provider, CodeDeploy 그룹으로 배포와 EC2 용량 관리 분리|
|실행 환경|`t4g.small`, ECS 최적화 AL2023 ARM64, 두 AZ의 퍼블릭 서브넷|
|배치|`distinctInstance`로 EC2당 태스크 1개 배치, AZ `spread`로 AZ별 분산|
|EC2 증감|Capacity Provider가 태스크 실행에 필요한 EC2를 증감, `targetCapacity=100`으로 별도 여유 용량 미확보|
|네트워크|bridge로 컨테이너와 EC2의 고정 포트 연결, ALB는 EC2와 해당 포트로 요청 전달|
|트래픽 전환|`ECSAllAtOnce`로 신버전 헬스 체크 통과 후 전체 트래픽을 한 번에 전환|
|종료 보호|태스크 실행 중인 EC2의 자동 축소 방지, 종료 대상 EC2의 신규 배치 중단과 기존 태스크 정리|

- 리비전 번호는 AWS가 자동 증가시키며, CI/CD는 등록된 ARN을 배포 단계에 전달
- 배포 이력은 커밋, 서비스 버전, 이미지 digest, 태스크 정의 ARN, CodeDeploy 배포 ID로 기록
- Terraform은 ECS의 `task_definition`, `load_balancer`와 ASG의 `desired_capacity` 변경을 무시해 배포와 자동 확장 결과 유지 (ignore_changes 설정)
- 최초 이미지 참조는 배포마다 갱신하지 않으며, 태스크 설정 변경은 새 리비전 배포로 반영

</details>

## 요청 경로

- ALB는 BE 요청의 `/api` 접두사를 제거한 뒤 전달
- AI 내부 ALB는 BE 보안그룹에서 시작한 요청만 허용

- 정적 파일과 사용자 이미지는 CloudFront와 S3에서 제공
- 페이지, API, WebSocket은 ALB에서 FE와 BE로 분기
- BE의 AI 호출은 내부 ALB를 통해 전달

| 요청 | v1 | v2 |
|---|---|---|
| 정적 파일 | 브라우저 → Nginx → FE | 브라우저 → CloudFront → S3 |
| 사용자 이미지 조회 | 브라우저 → S3 presigned GET | 브라우저 → CloudFront signed URL 검증 → 업로드 S3 |
| 페이지와 BFF | 브라우저 → Nginx → FE | 브라우저 → CloudFront → ALB → FE |
| 브라우저 API | 브라우저 → Nginx → BE | 브라우저 → CloudFront → ALB → BE |
| FE 서버의 BE 호출 | Next.js → `springboot:8080` 직접 호출 | Next.js → `https://origin.bakkucca.com/api` → ALB → BE |
| BE의 AI 호출 | BE → `fastapi:8000` | BE → 내부 ALB HTTP 80 → AI |
| WebSocket | 브라우저 → Nginx → BE | 브라우저 → CloudFront → ALB → BE |

<details>
<summary>컨테이너 포트, 헬스 체크와 메모리</summary>

| 서비스 | 컨테이너 | 고정 포트 | 헬스 체크 | 메모리 예약 / 상한 |
|---|---|---|---|---|
| BE | `backend` | 8080 | `/actuator/health/readiness` | 512 / 1536MiB |
| FE | `frontend` | 3000 | `/api/health/readiness` | 256 / 1536MiB |
| AI | `ai` | 8000 | `/health/readiness` | 512 / 1536MiB |

</details>

<details>
<summary>CloudFront 경로별 원본과 캐시 정책</summary>

| 경로 | 원본 | 처리 |
|---|---|---|
| `/_next/static/*` | FE 정적 파일용 S3 | JS와 CSS 캐시, 기본 및 최대 1년 |
| `/icons/*`, `/figma/*` | FE 정적 파일용 S3 | 기존 FE URL로 제공, 공통 정책으로 기본 및 최대 5분 캐시 |
| `/kakao_login_large_wide.png` | FE 정적 파일용 S3 | 원본 직접 요청에 적용, public 파일과 동일한 5분 캐시 정책 |
| `/images/*` | 기존 업로드 이미지 S3 | 서명 검증 필수, 이미지 캐시 기본 및 최대 1시간 |
| 그 외 | ALB | 캐시 비활성화, 인증 헤더와 쿠키 및 쿼리 문자열 전달 |

- 서비스 도메인은 CloudFront로 연결, ALB 원본 도메인은 `origin.bakkucca.com`
- 정적 버킷은 OAC로 해당 CloudFront 배포의 읽기만 허용, 두 정적 캐시의 최소 TTL은 0
- 캐시 가능한 4xx와 5xx 오류의 최소 캐시도 0초, S3 오류는 CloudFront에서 최소 1초 캐시
- CloudFront ACM 인증서는 `us-east-1`, ALB 인증서는 서울 리전 사용
- `/_next/image`는 ALB를 통해 FE에서 처리, 카카오 이미지의 최적화 요청도 같은 경로 사용

</details>

<details>
<summary>ALB 라우팅과 보안그룹</summary>

| 경로 | 대상 | 처리 |
|---|---|---|
| `/api`, `/api/*` | BE | URL rewrite로 `/api` 접두사 제거 |
| `/ws`, `/ws/*` | BE | WebSocket 연결 전달 |
| `/bff/*` | FE | Next.js BFF로 전달 |
| 그 외 페이지 | FE | Next.js로 전달 |

- API와 WebSocket에 동일한 BE 블루/그린 대상 그룹 쌍 사용
- BE 헬스 체크 경로: `/actuator/health/readiness`
- BE와 FE 보안그룹: 공용 ALB SG에서 각각 8080과 3000 접근 허용, HTTPS 443 아웃바운드 허용
- AI 보안그룹: 내부 ALB SG에서 8000 접근 허용, 외부 API용 HTTPS 443 아웃바운드 허용
- AI 내부 ALB: BE SG에서만 HTTP 80 접근 허용
- HTTPS: CloudFront와 ALB의 각 접속 도메인에 맞는 ACM 인증서 사용
- URL rewrite는 요청 경로만 변경, 응답 쿠키 Path는 FE/BE에서 처리

</details>

## 데이터 저장소와 접근

| 항목 | prod | dev | staging |
|---|---|---|---|
| DB | RDS MySQL 8.4, Multi-AZ, `db.t4g.small` | MySQL 8.4 컨테이너 | prod와 동일 |
| RDS 저장소 | gp3 100GiB, 자동 확장 최대 500GiB, 백업 7일과 삭제 방지 | 해당 없음 | prod와 동일 |
| 캐시 | Serverless Valkey 8, TLS와 전용 사용자 인증 | Valkey 8 standalone, `default` 사용자와 TLS 미사용 | prod와 동일 사양, 별도 생성 |
| Kafka | 전용 EC2 | 데이터 EC2의 Kafka 컨테이너 | prod와 동일 사양, 별도 생성 |
| v1 연결 | 기존 피어링과 서비스별 접근 규칙 | 없음 | prod와 동일 |

- prod와 staging RDS: 같은 모듈과 기본 사양 사용, 환경별 별도 인스턴스와 네트워크
- 운영 DB: Multi-AZ, 백업과 삭제 방지 설정 사용
- v1과 v2 BE는 운영 Valkey를 공유해 인증 상태를 공유하도록 구성
- 운영 캐시: TLS와 전용 사용자 인증을 사용하는 Serverless Valkey
- 개발 저장소: 데이터 EC2에 통합

<details>
<summary>운영 Valkey 용량과 인증</summary>

- 목표 데이터량 200MB, 고정 예약 용량이 아니며 사용량에 따라 과금
- 상한: 저장량 1GB, 처리량 1,000 ECPU/초
- 스냅샷: 한국 시간 매일 오전 3시 생성, 1일 보관
- 위치: prod VPC의 기존 두 AZ 서브넷 재사용
- 인증 사용자 `bakkucca-prod-be`와 사용자 그룹을 연결해 인증된 사용자만 접근
- 비밀번호: BE SSM `SPRING_DATA_REDIS_PASSWORD`, ephemeral 조회와 write-only 인자로 state 저장 방지
- Redis OSS 호환 기능 사용, 키 규칙, 직렬화, TTL, 클러스터 연결과 세션, 토큰 호환은 BE에서 검증
- 데이터 삭제 방지: `prevent_destroy=true`

- 변경 절차: [Terraform README](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

</details>

<details>
<summary>v1과 캐시를 공유할 때의 접속 설정</summary>

- 기존 피어링 재사용, 캐시 SG에서 v1 SG의 TCP 6379, 6380 접근 허용
- 연결을 시작하는 v1 SG에 캐시용 인바운드 추가 불필요
- v1은 기존 GitHub Secret `ENV_FILE` → `.env.shared` → Compose 경로 사용, 별도 조회 스크립트 불필요
- 접속값: `SPRING_DATA_REDIS_CLUSTER_NODES`, `SPRING_DATA_REDIS_SSL_ENABLED`, `SPRING_DATA_REDIS_USERNAME`, `SPRING_DATA_REDIS_PASSWORD`
- 엔드포인트, 사용자는 Terraform 출력 사용, TLS는 `true`, 비밀번호는 prod SSM과 일치

</details>

<details>
<summary>개발 데이터 EC2 사양과 기동 설정</summary>

| 컨테이너 | 메모리 상한 | 주요 설정 |
|---|---|---|
| MySQL | 640MiB | InnoDB 128MiB, 최대 연결 40 |
| Valkey | 192MiB | maxmemory 64MiB, AOF, noeviction |
| Kafka | 768MiB | 힙 128~256MiB, 보관 24시간과 파티션별 512MiB |

- 2GiB 한 대에 통합해 개발 비용 절감, 운영 수준의 부하와 가용성 검증 환경과 구분
- 부팅 시 볼륨 마운트와 Docker Compose 설치 및 컨테이너 기동 자동화
- SSM Session Manager로 관리, 재부팅 시 `bakkucca-data.service` 실행
- Compose 파일은 root 전용 권한, 비밀값은 user data와 Terraform state에 기록하지 않음

- 변경 절차: [Terraform README](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

</details>

- Valkey 비용 산정 근거: [백엔드 확장 설계](Cloud-Design-4th-BE)

## 실행 설정과 배포 권한

| 값 | 관리 위치와 이유 |
|---|---|
| 일반 실행 설정 | 환경, 서비스별 SSM `String`, 이미지 재빌드 없이 설정 관리 |
| 앱 비밀값 | SSM `SecureString`, 태스크 시작 시 조회 |
| 운영 DB 비밀번호 | RDS 관리 Secrets Manager, ECS가 JSON의 `password` 직접 참조 |
| GHCR 인증 | Secrets Manager `bakkucca/ghcr` |
| 빌드, CI/CD 비밀값 | GitHub Secrets |
| 빌드, CI/CD 일반 설정과 `NEXT_PUBLIC_*` | GitHub Variables 또는 기존 빌드 설정, 공개 값은 비밀값으로 취급하지 않음 |
| AWS 배포 인증 | 서비스별 GitHub OIDC 역할, 장기 AWS Access Key 사용 불필요 |

- SSM 경로: `/bakkucca-v2-<환경>/<서비스>/<환경변수 이름>`
- 인프라 주소는 Terraform이 등록, 그 외 설정은 SSM에서 관리
- ECS 태스크 정의에는 실제 값 대신 SSM, Secrets Manager ARN 기록
- ECS 실행 역할은 해당 서비스의 설정만 조회, GitHub Actions가 런타임 비밀값을 읽을 필요 없음
- 값 변경 후 새 태스크 배포 필요, `NEXT_PUBLIC_*` 변경은 FE 재빌드도 필요
- 실제 비밀값은 문서, 코드, tfvars, 이미지, 로그, 배포 artifact에 저장하지 않음
- 평상시 SSM 편집은 [SSM 편집 스크립트](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/scripts/ssm-env.README.md) 사용

<details>
<summary>서비스별 런타임 설정과 비밀값</summary>

- 이름 규칙: `/bakkucca-v2-<prod/dev/staging>/<be/fe/ai>/<환경변수 이름>`
- 파라미터 유형: `String`, 서비스별 전체 이름은 `terraform output services`의 `runtime_parameter_names`로 확인
- 수동 설정은 AWS에서 관리하고 인프라에서 결정되는 값은 Terraform으로 등록
- 아래 도메인과 버킷 및 계정은 운영 예시, 다른 환경은 해당 환경의 값으로 등록
- BE의 `prod` 프로필은 환경 이름이 아니라 애플리케이션 설정 선택값, 다른 프로필을 사용하면 DB 환경변수 이름도 개발팀과 맞출 필요

| 서비스 | 환경변수 이름 | 설정값 |
|---|---|---|
| 공통 | `TZ` | 서비스마다 `Asia/Seoul` 등록 |
| BE | `SPRING_PROFILES_ACTIVE` | `prod` |
| BE | `AWS_REGION` | `ap-northeast-2` |
| BE | `AWS_S3_BUCKET` | 운영은 `bakkucca-uploads` 입력, 개발과 staging은 Terraform 자동 등록 |
| BE | `CORS_ALLOWED_ORIGINS` | `https://bakkucca.com,https://www.bakkucca.com` |
| BE | `JAVA_TOOL_OPTIONS` | 힙과 메타스페이스 상한을 SSM에서 관리, 컨테이너 메모리 상한과 별도로 조절 |
| BE | `SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE` | `60s` |
| BE | `DB_URL` | 운영 RDS 또는 개발 데이터 EC2의 JDBC URL, Terraform 자동 등록 |
| BE | `DB_USERNAME` | 운영은 Terraform 등록, 개발은 SSM 수동 관리 |
| BE | `KAKAO_CLIENT_ID` | 카카오 client ID |
| BE | `KAKAO_REDIRECT_URI` | 카카오에 등록한 운영 콜백 URL |
| BE | `FRONTEND_REDIRECT_URI` | 로그인 완료 후 이동할 FE URL |
| BE | `PROMETHEUS_AUTH_USERNAME` | Prometheus 인증 계정 |
| BE | `CLOUDFRONT_SIGNED_URL_DURATION_SECONDS` | BE 실행 전 등록, 기존 유효 시간 유지 시 `3600` |
| FE | `NODE_ENV` | `production` |
| FE | `PORT` | `3000`, 태스크와 ALB의 고정 포트와 일치 필요 |
| FE | `HOSTNAME` | `0.0.0.0` |
| FE | `NODE_OPTIONS` | 앱 메모리 상한에 맞춰 SSM에서 관리, 기존 예시 값을 그대로 덮어쓰지 않음 |

- 인프라가 관리하는 일반 설정은 Terraform이 같은 이름 규칙으로 SSM에 자동 등록

| 서비스 | 환경변수 이름 | 저장값 |
|---|---|---|
| FE | `BACKEND_API_BASE_URL` | `https://origin.bakkucca.com/api` |
| BE | `AI_BASE_URL` | `http://<AI 내부 ALB DNS>` |
| BE | `AI_IMAGE_ANALYSIS_URL` | `http://<AI 내부 ALB DNS>/api/vision/analyze-item` |
| BE | `AI_TEXT_MODERATION_URL` | `http://<AI 내부 ALB DNS>/api/moderation/check-text` |
| BE | `AI_ITEM_PRICE_URL` | `http://<AI 내부 ALB DNS>/value/estimate-price` |
| BE | `AI_SMART_SEARCH_URL` | `http://<AI 내부 ALB DNS>/api/search/rank-candidates` |
| BE | `CLOUDFRONT_BASE_URL` | `https://bakkucca.com` |
| BE | `CLOUDFRONT_KEY_PAIR_ID` | CloudFront 이미지 서명 공개키 ID |
| BE | `KAFKA_BOOTSTRAP_SERVERS` | 운영 Kafka EC2 또는 개발 데이터 EC2의 사설 IP와 9092 |
| 개발 BE | `DB_URL` | 생성한 개발 데이터 EC2 주소와 SSM의 DB 이름으로 만든 JDBC URL |
| 개발 BE | `SPRING_DATA_REDIS_HOST`, `SPRING_DATA_REDIS_PORT` | 개발 데이터 EC2 주소와 6379 |
| 운영 BE | `SPRING_DATA_REDIS_CLUSTER_NODES` | `<Valkey 엔드포인트>:6379` |
| 운영 BE | `SPRING_DATA_REDIS_USERNAME` | `bakkucca-prod-be` |
| 운영 BE | `SPRING_DATA_REDIS_SSL_ENABLED` | `true` |

- 위 표의 값은 `parameters.tf`에서 함께 관리, 그 외 일반 설정값은 AWS에서 관리
- `executionRoleArn`에 해당 서비스의 파라미터 ARN에 대한 `ssm:GetParameters`만 허용
- ECS의 `secrets` 필드에서 일반 SSM 파라미터도 함께 참조해 컨테이너 환경변수로 전달

### 런타임 비밀값

| 서비스 | SSM 경로 | 필수 SecureString 항목 |
|---|---|---|
| BE | `/bakkucca-v2-<환경>/be/<항목>` | 개발 `DB_PASSWORD`, `JWT_SECRET`, `KAKAO_CLIENT_SECRET`, `PROMETHEUS_AUTH_PASSWORD`, `CLOUDFRONT_PRIVATE_KEY_PEM`, `SPRING_DATA_REDIS_PASSWORD` |
| FE | `/bakkucca-v2-<환경>/fe/<항목>` | `KAKAO_REST_API_KEY`, `DISCORD_WEBHOOK_URL`, `GOOGLE_OAUTH_CLIENT_SECRET`, `GOOGLE_OAUTH_REFRESH_TOKEN` |
| AI | `/bakkucca-v2-<환경>/ai/<항목>` | `ANTHROPIC_API_KEY` |
| 개발 데이터 EC2 | `/bakkucca-v2-dev/data/<항목>` | `MYSQL_ROOT_PASSWORD`, ECS BE에는 주입하지 않음 |

- SSM 비밀값은 항목별 `SecureString`으로 등록
- 운영 `DB_PASSWORD`는 RDS가 관리하는 Secrets Manager JSON의 `password` 항목을 직접 참조, SSM에 복사하지 않음
- GHCR 인증정보는 Secrets Manager `bakkucca/ghcr` 사용
- KMS 키는 기본 `alias/aws/ssm` 사용, 사용자 관리 키 도입 시 별도 복호화 권한 필요
- 수동 관리할 파라미터는 AWS 콘솔이나 CLI에서 먼저 생성, 별도 저장 공간 생성용 `-target` 불필요
- 앱에 전달할 비밀값을 Terraform이 읽어 태스크 정의에 기록하지 않음, 개발 데이터 EC2는 기동 시 SSM 조회
- Valkey 인증 비밀번호는 ephemeral 조회 후 write-only 인자로 전달
- 과거 앱 Secret의 SSM 이전과 운영 RDS, GHCR Secret은 구분, RDS, GHCR Secret은 계속 사용

- FE 일반 설정에는 `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_EVENT_SPREADSHEET_ID`, `GOOGLE_EVENT_DRIVE_FOLDER_ID`, `GOOGLE_EVENT_SHEET_NAME`도 포함
- 전체 필수 키와 ARN은 `parameters.tf`와 `terraform output services`에서 확인

</details>

- 기존 환경변수 이전: [마이그레이션 문서](Cloud-Dev-v2-Migration)

## 코드 구조와 Terraform 관리

- 일반 apply는 DB dump, 복원, binlog 복제와 서비스 트래픽 전환을 수행하지 않음
- 구축과 변경 전 점검: [Terraform README](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

| 위치 | 역할 |
|---|---|
| `environments/prod` | 운영 플랫폼, RDS, Valkey, v1 연결, GitHub 배포 역할 |
| `environments/dev` | 개발 플랫폼, 데이터 EC2, GitHub OIDC 공급자와 배포 역할 |
| `environments/staging` | prod와 같은 플랫폼, RDS, Valkey, Kafka, 시험용 v1 연결과 GitHub 배포 역할 |
| `modules/platform` | 네트워크, 서비스별 ECS, ASG, ALB, CloudFront, IAM, SSM, 배포, 로그 |
| `modules/rds` | MySQL과 파라미터 그룹, 서브넷 그룹, 접근 규칙 |
| `modules/serverless-valkey` | 캐시, 사용자, 사용자 그룹, SG와 접속 설정 출력 |
| `modules/migration-network` | DB 네트워크 분리용 모듈, staging 복원 시 platform으로 인계 |

- Terraform `>= 1.16, < 2.0`, AWS provider는 `.terraform.lock.hcl`로 고정
- state: S3 `bakkucca-terraform-state`, 환경별 `v2/<환경>/terraform.tfstate`
- 동시 작업 잠금: `use_lockfile=true`, S3 `.tflock` 객체
- Terraform은 환경 폴더에서 실행, `infra/v2` 루트에서는 실행하지 않음

<details>
<summary>플랫폼 구현 파일</summary>

| 파일 | 역할 |
|---|---|
| `locals.tf` | 서비스별 이름, 포트, 헬스 체크와 대상 그룹 설정 |
| `asg.tf` | Launch Template과 환경별 ASG 대수 |
| `ecs.tf` | 클러스터, Capacity Provider, 서비스와 배치 제약 |
| `task-definitions.tf`, `*-task-definition.json.tftpl` | 최초 이미지 등록, 실행 설정, 메모리와 AWS 설정 참조 |
| `parameters.tf` | 서비스별 SSM 이름과 ARN, 인프라 주소 등록 |
| `alb.tf` | 공용, AI 내부 ALB와 헬스 체크, URL rewrite, 원본 DNS |
| `cloudfront.tf`, `cloudfront-images.tf` | 정적 파일, 이미지 원본, OAC, 캐시, 서명 검증 |
| `kafka.tf` | 기존 운영 Kafka EC2와 SSH 공개키 등록 |
| `iam.tf` | EC2, ECS 실행, 앱, CodeDeploy 역할 |
| `codedeploy.tf` | 블루/그린 전환, 구버전 보존, 자동 롤백 |
| `logs.tf` | 로그 보관과 대상 그룹별 5xx 경보 |

</details>

### 실행 권한과 로그

| 역할 | 사용 주체와 목적 |
|---|---|
| EC2 역할 | ECS와 SSM 에이전트의 인스턴스 관리 통신 |
| 실행 역할 | ECS 에이전트의 설정 조회와 컨테이너 로그 전송 |
| 태스크 역할 | 애플리케이션의 AWS API 호출, BE의 업로드 S3 접근 |
| 배포 역할 | CodeDeploy의 태스크 세트와 ALB 트래픽 전환 |

- 컨테이너 표준 출력과 표준 오류는 CloudWatch Logs로 수집
- 배포 중 대상 그룹의 5xx 경보 발생 시 CodeDeploy가 배포를 중지하고 자동 롤백

<details>
<summary>IAM 역할과 접근 권한</summary>

- `iam.tf`에서 서비스별 EC2 관리, 로그 전송, 애플리케이션 실행, 배포 역할 생성

| 역할 | 사용 주체 | 허용 작업 | 연결 위치 |
|---|---|---|---|
| `instance` | 서비스별 EC2의 ECS 에이전트와 SSM 에이전트 | ECS 클러스터 등록과 상태 보고, SSM 관리 통신 | Launch Template의 Instance Profile |
| `execution` | ECS 에이전트 | 해당 서비스 로그 전송, SSM 일반 설정과 비밀값, 운영 RDS 및 GHCR Secret 조회 | 태스크 정의의 `executionRoleArn` |
| `task` | 서비스별 애플리케이션 | BE에만 `bakkucca-uploads` 객체 접근 권한 부여, FE와 AI는 추가 AWS 권한 없음 | 태스크 정의의 `taskRoleArn` |
| `codedeploy` | CodeDeploy | 해당 서비스의 ECS 태스크 세트와 ALB 트래픽 전환 | Deployment Group의 `service_role_arn` |

- 애플리케이션 EC2 관리는 SSM 사용, Kafka의 SSH 설정은 별도 유지

#### 코드 구성

- `aws_iam_role`: 역할 생성, `assume_role_policy`로 역할을 사용할 주체 지정
- `aws_iam_role_policy`: 로그 그룹과 S3 객체처럼 접근 대상을 제한한 권한 직접 작성
- `aws_iam_role_policy_attachment`: AWS 관리형 정책을 역할에 연결
- `aws_iam_instance_profile`: EC2에 해당 서비스의 `instance` 역할을 연결하기 위한 리소스

#### 권한 설정

- EC2: `AmazonEC2ContainerServiceforEC2Role`, `AmazonSSMManagedInstanceCore` 연결
- ECS 실행: 해당 서비스 로그 그룹에 `logs:CreateLogStream`, `logs:PutLogEvents`만 허용, 로그 그룹은 Terraform으로 생성
- 비밀값 조회: 해당 서비스의 `execution` 역할에 비밀값 파라미터 ARN의 `ssm:GetParameters` 허용
- 일반 설정 조회: 해당 서비스의 `execution` 역할에 명시된 파라미터 ARN의 `ssm:GetParameters`만 허용
- BE 태스크: `bakkucca-uploads/*` 객체에 필요한 S3 권한만 부여
- CodeDeploy: `AWSCodeDeployRoleForECS` 연결
- 실행 역할은 로그와 비밀값 조회, 태스크 역할은 애플리케이션의 AWS API 호출에 사용

</details>

<details>
<summary>컨테이너 로그와 배포 롤백 경보</summary>

#### 컨테이너 로그

- `logs.tf`에서 BE, FE, AI별 CloudWatch 로그 그룹 생성, 로그 보관 기간 14일
- 태스크 정의의 `awslogs` 설정으로 컨테이너 표준 출력과 표준 오류 전송
- 태스크별 로그 스트림 생성, 전송 권한은 해당 서비스의 `execution` 역할에 부여

#### 배포 롤백 경보

- ALB의 `HTTPCode_Target_5XX_Count` 지표로 서비스가 반환한 5xx 응답 수 감지
- 서비스별 blue와 green 대상 그룹 경보 생성
- 조건: 연속된 두 1분 구간에서 각각 5xx가 5건 이상 발생, 데이터가 없으면 정상으로 처리
- 예시: 두 구간이 각각 10건과 0건이면 미충족, 5건과 5건이면 충족
- CodeDeploy에 경보를 연결해 배포 중 경보 발생 시 배포 중지와 자동 롤백

</details>

<details>
<summary>ASG의 EC2 생성과 종료 설정</summary>

- `asg.tf`에서 서비스별 EC2의 생성 설정과 최소, 최대 대수 정의

#### EC2 생성 설정

| 항목              | 설정                                               |
| --------------- | ------------------------------------------------ |
| Launch Template | ASG가 EC2를 생성할 때 사용할 설정                           |
| AMI             | AWS 공개 SSM 파라미터에서 ECS 최적화 AL2023 ARM64 이미지 ID 조회 |
| 사양              | `t4g.small`, 암호화 gp3 30GiB (AMI 최소요구값)           |
| 네트워크            | 퍼블릭 IP 할당, 해당 서비스 보안그룹 적용 |
| IAM             | Instance Profile로 해당 서비스의 `instance` 역할 연결 |
| 메타데이터           | IMDSv2 토큰 필수, 응답 홉 제한 1                      |
| 종료 시 정리         | 루트 디스크와 네트워크 인터페이스 삭제                            |

- 최초 실행 시 ECS 클러스터 등록 설정을 작성하고 ECS 에이전트 시작
- OS와 에이전트용 메모리 380MiB를 태스크 배치 가능 용량에서 제외
- 컨테이너 로그 전송에 ECS 실행 역할 사용, 호스트 포트는 서비스별 태스크 정의에서 지정
- EC2와 디스크에 이름, 프로젝트, 환경 등의 공통 태그 적용

#### 대수와 종료 관리

- 두 AZ의 퍼블릭 서브넷 사용, EC2 상태 검사와 기동 유예, 워밍업 각 180초 설정
- 실제 증설과 축소는 `ecs.tf`의 Capacity Provider가 담당
- `ignore_changes = [desired_capacity]`로 Terraform 재적용 시 대수가 코드의 최초 대수로 되돌아가는 것 방지
- 축소 시 종료 보호와 ECS managed termination protection을 함께 사용해 실행 중인 태스크 보호

</details>

## 애플리케이션 연동 조건

- 인증: 쿠키 Path와 Domain을 요청 경로에 맞추고 BFF가 Cookie와 Set-Cookie 전달
- AI: BE가 SSM의 내부 ALB 주소로 호출
- 환경 설정: DB, 캐시, Kafka, S3와 인증 설정을 환경별로 분리
- FE 정적 파일: 컨테이너 이미지와 동일한 빌드의 파일을 S3에 배포
- 사용자 이미지: BE가 CloudFront signed URL을 발급하고 FE가 서명 쿼리를 유지
- 아래 항목은 연동에 필요한 동작이며, 구현과 실행 결과의 증거는 각 서비스와 배포 검증 문서에서 관리

<details>
<summary>인증과 BE 호출</summary>

| 담당    | 필요한 동작                                                                          | 이유                                                                               |
| ----- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| BE    | OAuth state 쿠키 `Path`를 `/auth` → `/api/auth`로 변경                               | Nginx의 쿠키 경로 변환 제거 후에도 카카오 콜백에 쿠키 전달 필요                                          |
| FE/BE | Refresh Token의 `/bff/auth` 경로를 기준으로 갱신과 로그아웃 요청 경로 통일                          | 쿠키 Path 밖의 요청에는 브라우저가 토큰을 보내지 않음                                                 |
| BE    | 쿠키 삭제 시 발급과 동일한 Path와 Domain 사용                                                | 다른 Path나 Domain으로 삭제하면 기존 쿠키가 남음                                                 |
| FE    | BFF에서 Cookie를 BE로 전달하고, BE가 반환하는 Set-Cookie를 브라우저 응답에 반영                       | 토큰 갱신과 삭제 결과를 브라우저에도 반영할 필요                                                      |
| FE    | `BACKEND_API_BASE_URL=https://origin.bakkucca.com/api` 설정, 서버 측 BE 호출에 공통 사용 | `springboot:8080`은 Compose 내부 주소, 서비스 도메인은 CloudFront를 경유하므로 직접 ALB 호출 주소와 구분 필요 |

</details>

<details>
<summary>환경별 애플리케이션 설정</summary>

| 담당 | 필요한 동작 | 이유 |
|---|---|---|
| BE | 개발은 Redis standalone의 `SPRING_DATA_REDIS_HOST`와 `SPRING_DATA_REDIS_PORT`, 운영은 `SPRING_DATA_REDIS_CLUSTER_NODES` 사용 | 개발 Valkey 컨테이너와 Serverless의 연결 방식이 다름 |
| BE | 캐시 사용자와 비밀번호, TLS 설정도 환경변수로 반영 | 개발은 `default` 사용자와 TLS 미사용, Serverless는 전용 사용자와 TLS 사용 |
| BE/FE | 도메인, OAuth 콜백과 이동 주소, CORS와 쿠키 Domain 및 이미지 서명 설정을 해당 환경으로 분리 | 개발과 시험 환경에서 운영 주소나 인증 설정을 사용하는 문제 방지 |
| BE | 운영 도메인을 CORS 목록에 강제로 추가하는 설정 제거 | `application-prod.yaml`을 다른 환경에서 사용할 때 해당 환경의 허용 Origin만 적용할 필요 |
| BE/Cloud | 각 환경의 DB와 Kafka 및 업로드 S3 주소 확인 | state 분리만으로 애플리케이션의 데이터 접근 대상이 분리되지는 않음 |

</details>

<details>
<summary>CloudFront 정적 파일 연동</summary>

| 담당       | 필요한 동작                                                                                              | 이유                                                                                       |
| -------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Cloud | FE의 `/_next/static/*`, `/icons/*`, `/figma/*`, `/kakao_login_large_wide.png` 요청을 S3로 전달 | 기존 FE URL과 Next.js의 public 경로 규칙 유지 |
| FE/Cloud | 기존 URL에서 이미지와 아이콘 로딩 확인, `next/image` 최적화 요청은 FE에서 처리 | 직접 요청과 최적화 요청의 처리 경로 구분 필요 |
| FE       | 컨테이너 이미지와 동일한 빌드의 `.next/static`과 `public` 산출물을 배포 작업에서 사용할 수 있도록 제공                               | HTML이 참조하는 JS와 CSS 및 이미지가 S3 파일과 일치해야 함                                                  |

- FE의 기존 URL 유지, `/public/*` URL 변경은 요청하지 않음
- Cloud 담당은 기존 FE 요청 URL에 맞춰 S3 객체 경로와 CloudFront 라우팅 구성
- `next/image`의 원본 조회를 위해 FE 이미지에도 `public` 파일 유지
- 같은 서비스 도메인에서 제공하므로 CloudFront 도입만을 위해 별도 CDN 도메인이나 `assetPrefix` 설정을 추가할 필요 없음

- 배포 순서: [Terraform README의 서비스 배포 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

</details>

<details>
<summary>업로드 이미지 조회</summary>

| 담당 | 필요한 동작 | 이유 |
|---|---|---|
| Cloud | 기존 CloudFront의 `/images/*`를 `bakkucca-uploads`에 연결하고 trusted key group과 OAC 구성 | 서명을 검증한 요청만 캐시나 S3에서 조회 |
| Cloud | SSM 공개키를 Terraform으로 CloudFront에 등록하고 대응하는 개인키는 BE용 SSM `SecureString`에 저장 | 개인키를 코드와 Terraform state에 저장하지 않고 BE에 전달 |
| BE | `S3ImageObjectService.presignedReadUrl()`에서 S3 GET 대신 CloudFront signed URL 발급 | 물품과 채팅 응답의 이미지 조회를 CDN으로 전환 |
| BE | SSM의 CloudFront 주소와 공개키 ID 및 URL 유효 시간과 개인키 사용 | 인프라 설정과 발급 키를 AWS에서 관리 |
| FE | 기존 `imageUrl`의 서명 쿼리를 포함한 URL을 그대로 사용 | 서명 문자열 변경 시 조회 실패 |

- 조회 URL: `https://bakkucca.com/<objectKey>`, 기존 `images/<사용자 ID>/<UUID>` 키 유지
- S3 업로드용 presigned PUT URL과 객체 검증, AI 분석용 `presignedAnalysisUrl()`은 유지
- 사용자 이미지 경로에만 서명 요구, FE 빌드 정적 파일의 접근 방식 유지
- 캐시 키에는 서명 값과 쿠키를 넣지 않으며 캐시 응답에도 서명과 만료 시간 검증
- 이미지 캐시는 기본 및 최대 1시간, 삭제 즉시 반영이 필요하면 캐시 무효화 연동 필요
- BE 조회 URL 발급은 개인키로 로컬 서명, CloudFront API 호출 권한 추가 불필요

- 키 등록과 적용 순서: [Terraform README](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

</details>
