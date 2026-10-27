# v1 → v2 마이그레이션

- 목적: 사용자 요청과 데이터를 보존하면서 단일 EC2의 서비스를 ECS와 RDS로 전환
- 핵심 순서: DB 이전 → v1의 RDS 사용 확인 → 같은 CloudFront에서 v2 전환 → 관찰 후 v1 종료
- 관련 문서: [인프라 구성](Cloud-Dev-v2-Infra), [Terraform 실행 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md), [리허설 실행 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/loadtest/cutover/README.md)

## 전환 방식과 선택 이유

| 결정 항목 | 이유 |
|---|---|
| DB 이전과 인프라 전환을 별도 단계로 수행 | DB 연결과 데이터 문제를 요청 경로 변경 문제와 분리해 검증 |
| DB 이전 후 v1과 v2가 같은 RDS 사용 | 인프라 롤백 시 DB를 다시 복사하지 않고 v2에서 성공한 쓰기 유지 |
| DNS를 CloudFront로 먼저 연결한 뒤 원본 전환 | DNS 전파와 애플리케이션 전환을 분리하고, 같은 도메인에서 쿠키와 로그인 유지 확인 |
| 같은 도메인과 지속 트래픽으로 전환 및 롤백 | 부하 조건을 바꾸지 않고 전환 중 오류와 복귀 후 데이터 보존 비교 |
| 기존 DB 시험 환경과 별도인 v1 복제본 사용 | DB 이관 재현 환경과 데이터를 보존하면서 인프라 전환 시험 수행 |
| v1 BE를 즉시 종료하지 않고 기존 연결과 작업 종료 대기 | 기존 WebSocket 연결이 자동 이전되지 않으므로 연결 종료 시 메시지 전송 실패 최소화 |

## 변경 범위와 선행 조건

| 대상 | v1 | v2 |
|---|---|---|
| 애플리케이션 | 단일 EC2의 Docker Compose | 서비스별 ECS on EC2 |
| 외부 요청 | Nginx → FE 또는 BE | CloudFront → ALB → FE 또는 BE |
| DB | EC2 MySQL | RDS MySQL |
| 인증 상태 | v1의 인증 상태 저장소 | v1과 v2가 공유하는 Valkey |
| 채팅 중계 | 같은 BE에 연결된 사용자 사이 전달 | Redis Pub/Sub으로 다른 BE에 연결된 사용자에게 전달 |

- 인프라 전환 전 공유 인증 상태와 서버 간 채팅 중계 구현 및 검증
- 롤백 기간에는 v1과 v2가 모두 처리할 수 있는 스키마, 토큰, 데이터 형식 유지
- 시험 이미지 digest와 설정 고정, 전환 중 자동 배포와 호환되지 않는 스키마 변경 중지
- DB 이관 실행과 데이터 대조는 DB 담당자와 수행, 인프라 원본 전환과 별도 관리

## 스테이징 구성

| 구성 | 역할 |
|---|---|
| v1 복제본 | 운영의 단일 EC2와 Compose를 재현한 인프라 전환용 서버 |
| v2 staging | prod와 같은 서비스 배치와 플랫폼, 환경별 데이터 저장소 분리 |
| staging RDS | DB 이전 시험에 사용한 RDS 재사용, 전환과 롤백 모두 같은 DB 유지 |
| Valkey와 Kafka | 양쪽 BE가 같은 시험용 저장소와 브로커 사용 |
| CloudFront | `staging.bakkucca.com` 유지, v1 Nginx와 v2 ALB 사이 원본 전환 |
| 시험 데이터 | DB 이관용 데이터와 분리된 사용자, 그룹, 물품과 채팅 데이터 |

- 개발: 다중 BE의 인증, 채팅과 서비스별 배포 검증
- 스테이징: 운영과 분리된 데이터로 전환과 롤백 리허설
- 운영: 검증한 절차로 실제 서비스 전환

<details>
<summary>스테이징 배포 준비와 이미지 고정</summary>

- 재사용 대상: DB 이전용 staging RDS와 v1 복제본
- 전체 전환 시험에서는 v2 staging Kafka를 양쪽 BE가 공유하도록 설정
- 별도 검증: DB 이전 완료와 실제 RDS 읽기 및 쓰기

| 구분 | 필요한 작업 |
|---|---|
| 인프라 | ECS, ALB, CloudFront, Valkey와 배포 역할 구성 |
| DB 연결 | v1 복제본과 v2 BE가 같은 RDS에 읽고 쓰는지 확인 |
| 런타임 설정 | SSM에 DB, 캐시, Kafka와 서비스 주소 등록. DB 비밀번호는 ECS에서 RDS Secrets Manager 참조로 주입 |
| CD | CLOUD의 BE, FE, AI 스테이징 워크플로를 main에 반영하고 실제 배포 확인 |
| GitHub | CLOUD에 `staging` Environment 생성 후 아래 설정 등록 |
| HTTPS | 스테이징 도메인과 두 원본의 인증서 준비. v1에서도 같은 로그인 콜백과 요청 경로 처리 |

- GitHub 배포 위치: CLOUD의 `staging` Environment
- 허용 브랜치: `main`

| 종류 | 이름 |
|---|---|
| Variables | `BE_AWS_ROLE_ARN`, `FE_AWS_ROLE_ARN`, `AI_AWS_ROLE_ARN`, `FE_STATIC_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID` |
| Secret | FE 빌드 설정인 `FE_ENV_STAGING` |
| GHCR 권한 | CLOUD Actions에 BE와 AI 이미지 읽기, FE 이미지 쓰기 허용 |

| 서비스 | 배포 이미지 |
|---|---|
| BE와 AI | 지정한 릴리즈 이미지의 digest 고정 |
| FE | 지정한 릴리즈 소스를 스테이징 설정으로 빌드 |
| v1과 v2 FE | 가능하면 같은 스테이징 빌드 사용 |

</details>

## DB 이전과 인프라 전환 순서

| 순서 | 작업 | 확인 |
|---|---|---|
| 1 | MySQL 초기 복사와 binlog 변경분 반영 | 최종 복제 위치와 성공한 쓰기 데이터 대조 |
| 2 | v1의 읽기와 쓰기 대상을 RDS로 변경 | 재기동 후에도 RDS 사용, 핵심 데이터 일치 |
| 3 | CloudFront의 최초 원본을 v1으로 준비 | 페이지, API, 정적 파일, 쿠키와 HTTPS 동작 |
| 4 | 서비스 DNS를 CloudFront로 연결 | v1 직접 접근과 CloudFront 경유 요청 모두 처리 |
| 5 | v2 앱과 파일 준비 | 같은 RDS, Valkey와 Kafka 연결, 대상 그룹 healthy |
| 6 | 지속 트래픽에서 v2로 원본 전환 | 동적 요청은 ALB, FE 정적 파일은 같은 빌드의 S3 산출물 |
| 7 | 지속 트래픽에서 v1 롤백 리허설 | DNS와 RDS 유지, v2에서 성공한 쓰기를 v1에서 조회 및 수정 |
| 8 | 운영 전환 후 관찰과 v1 종료 | 기존 연결, 처리 중 요청과 비동기 작업 정리 |

- 원본 전환과 롤백 시 DNS와 RDS는 변경하지 않음
- CloudFront 설정 전파 중 v1과 v2 모두 요청 처리
- 운영 `www.bakkucca.com`도 같은 전환 경로 사용

<details>
<summary>DB 이전의 확인 범위와 롤백 제한</summary>

| 단계 | 작업 |
|---|---|
| 초기 복사 | 기존 MySQL 데이터를 RDS에 복원 |
| 변경분 반영 | binlog 복제로 이후 변경분 동기화 |
| 최종 동기화 | 새 쓰기를 제어하고 처리 중 쓰기 완료 후 최종 커밋 위치까지 반영 |
| DB 전환 | v1 BE의 읽기와 쓰기 대상을 RDS로 변경 |
| 검증 | 실제 읽기와 쓰기, 핵심 데이터, 재기동 후 RDS 사용 확인 |

- 복제 지연 0초만으로 이전 완료 판단 금지
- 최종 복제 위치와 성공한 쓰기 데이터 대조
- RDS 쓰기 시작 후 기존 MySQL로 주소만 되돌리는 롤백 금지
- DB 롤백이 필요하면 RDS 변경분의 역방향 반영과 모든 쓰기 주체의 제어를 별도 수행
- 상세 실행: [MySQL → RDS 이전 가이드](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/docs/v1-db-migration-guide.md)

</details>

<details>
<summary>CloudFront 원본과 정적 파일 전환</summary>

| 요청 | v1 기준 구간 | v2 전환 | v1 롤백 |
|---|---|---|---|
| 페이지, API, WebSocket 신규 연결 | `v1-app` → v1 Nginx | `alb` → v2 ALB | `v1-app` |
| FE 정적 파일 | v1 FE | `fe-static` → S3 | v1 FE |
| 업로드 이미지 | 별도 이미지 경로 유지 | 같은 경로 유지 | 같은 경로 유지 |

- v1 원본: 원본 전용 DNS와 신뢰할 수 있는 HTTPS 인증서 준비
- 최초 DNS 연결 전 v1 원본 경유 요청 검증, prod 서비스 DNS는 수동 전환
- 최신 CloudFront 설정과 ETag 조회 후 원본 선택만 변경
- 변경 외 설정 차이가 있으면 적용 중지, 롤백도 최신 ETag 사용
- 양쪽 FE의 정적 파일은 롤백 기간까지 보존
- Terraform plan이 수동 원본 설정을 되돌리는지 적용 전 확인
- 실행 명령: [리허설 실행 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/loadtest/cutover/README.md)

</details>

## 리허설 방법과 통과 조건

1. 새 fixture를 준비하고 같은 도메인에서 HTTP와 채팅 트래픽 시작
2. v1 기준 구간 측정 후 부하를 유지하며 v2로 전환
3. v2 실제 유입과 쓰기, 인증, 채팅 확인
4. 같은 부하에서 v1으로 롤백하고 데이터와 기능 재확인
5. 성공 응답의 ID와 DB 저장 결과 대조

| 대상 | 통과 조건 |
|---|---|
| HTTP | 사전에 정한 실패율과 지연 상한 충족, 목표 시작률 유지와 `dropped_iterations` 0건 |
| 데이터 | 성공한 쓰기의 유실과 중복 반영 0건, 롤백 후 조회 및 수정 가능 |
| 인증 | 기존 로그인 유지, 토큰 갱신과 로그아웃 성공 |
| 채팅 | v1과 v2, 서로 다른 v2 BE 사이 전달, 재연결과 이력 복구 후 누락 0건 |
| Kafka | 이벤트 누락과 중복 부작용 없음, 미처리 이벤트 정상 범위 복구 |
| 페이지와 파일 | 페이지, BFF, 정적 파일과 업로드 이미지 조회 정상 |

- HTTP 실패율 0%만으로 무중단 전환이나 전체 리허설 통과 판단 금지

<details>
<summary>시험 데이터와 판정 시 주의 사항</summary>

- 삭제와 교환으로 상태가 변경된 fixture는 재사용하지 않음. RUN_ID 변경만으로 데이터가 복구되지 않음
- SQL 반영 전 미사용 ID, 실제 staging DB 주소와 데이터 격리 범위를 확인
- HTTP 자동 재시도로 오류를 숨기지 않고 계획 대비 시작과 완료 횟수 비교
- 성공 응답 ID로 DB 추출 범위를 제한해 이전 시험 데이터 혼입 방지
- 전환과 롤백은 트래픽 실행 중 수행. 부하 종료 후 복귀는 부하 중 롤백 검증에서 제외
- 진행 중 긴 요청과 교환의 완료 보장은 요청 시작 및 완료와 전환 시점이 겹친 증거로 확인
- HTTP 러너의 CHAT_ENABLED=false 실행 결과는 HTTP와 데이터 검증에 사용하고, 채팅 전달과 전환 연속성은 별도 Pub/Sub 시험 결과로 판정
- OAuth, AI 기능과 Kafka 소비는 HTTP 러너 결과와 별도 확인
- Kafka 주소 변경만으로 기존 메시지와 소비자 offset이 이전되지 않음

</details>

## 리허설 결과와 한계

- 확인: 같은 도메인의 v1 → v2 → v1 전환, HTTP 처리, 성공한 쓰기 보존, 브라우저 로그인 유지
- 별도 수기 확인: v2 신규 연결의 메시지 송수신과 저장, 새로고침 후 이력 복구
- 미검증: 실제 OAuth와 토큰 갱신, 전환 순간 진행 중인 모든 요청의 완료 보장

<details>
<summary>리허설 구성과 측정 결과</summary>

- 시험 구성: 기본 VPC의 별도 v1 복제 EC2에서 BE, FE, AI, Nginx 실행. v2는 staging ECS 사용
- 공통 저장소: VPC 피어링으로 같은 staging RDS에 접근, 같은 Valkey 사용
- 시험 이미지: 양쪽 BE에 2.0.2 기반 Redis Pub/Sub 변경을 반영한 동일 이미지 적용
- 시험 데이터: DB 이관용 데이터를 재사용하지 않고 별도 사용자, 그룹, 물품 준비
- 실행: HTTP와 채팅 트래픽을 유지하며 v1 → v2 → v1 전환, 브라우저에서 조회 → 교환 요청 → 취소 수행
- 추가 시험: 다시 v2로 전환한 뒤 인프라 전환용 v1 BE만 종료하고 채팅 재연결과 이력 복구 확인
- 러너 보완: 종료 경계에서 fixture보다 많은 세션이 시작되지 않도록 실행 상한 적용

| 대상 | 확인 결과 |
|---|---|
| HTTP와 DB | 15분간 1,116건, 실패율 0%, p95 72.5ms, 최대 1.34초. API 세션 6개, 조회 900회, 수정 150회 완료. 계획 횟수 차이, 응답 누락, DB 불일치 없음 |
| 롤백 후 HTTP | 롤백 완료 후 BE 종료 전 응답 205건 오류 없음 |
| 브라우저 | 재로그인 없이 조회, 교환 요청과 취소 완료. 제공과 대상 물품 수량은 각각 99개 유지 |
| 채팅 | 송신 344건, 수신 688건, DB 저장 344건 일치 |
| v2 신규 연결 | peer 메시지 5건과 브라우저 메시지의 송수신과 저장, 새로고침 후 이력 복구 확인 |
| v2 관측 지표 | ALB 요청 640건, 1분 단위 대상 응답 시간 p95 2.3 - 362.5ms |

- 자동 검증 보완: 로그인 상태의 브라우저에서 전환 전후 재로그인 없이 물품 조회, 교환 요청과 취소 확인
- 미검증: 실제 OAuth 로그인과 토큰 갱신, 전환 순간 진행 중인 긴 요청과 교환의 완료 보장

</details>

## 기존 WebSocket 연결과 v1 종료

- CloudFront 원본 변경은 신규 연결에 적용되며 기존 WebSocket을 v2로 이동시키지 않음
- 신규 연결은 v2로 전달하고 v1은 같은 RDS, Valkey와 Redis Pub/Sub으로 기존 연결 계속 처리
- v1 종료는 고정 대기 시간만으로 결정하지 않고 활성 WebSocket, 처리 중 요청과 비동기 작업이 모두 없는지 확인
- 연결 종료가 필요한 경우 재연결, 재구독과 저장 이력 조회를 검증

<details>
<summary>교차 채팅과 종료 조건 확인</summary>

1. 계정 A가 전환 전에 채팅방에 접속하고 v1 연결 유지
2. 원본 전환과 전파 완료 후 계정 B가 같은 방에 접속, v2 로그로 연결 확인
3. A → B와 B → A의 즉시 수신과 DB 저장 대조
4. 양쪽 새로고침 후 이력 복구 확인

- Spring WebSocket 통계 로그는 가장 최근 기록 시각과 `0 current WS(0)`를 함께 확인
- 오래된 통계 로그 한 줄만으로 연결 종료 판정 금지
- WebSocket 0건과 별개로 HTTP 요청 및 비동기 작업 종료 확인

</details>

## 실패 시 복귀와 자원 정리

| 실패 단계 | 복귀 |
|---|---|
| DB 이전 | 승격 여부와 복제 위치에 따른 DB 이전 가이드 적용 |
| CloudFront 경유 준비 | 이전 DNS로 복귀, DNS 캐시 만료 중 직접 접근 유지 |
| v2 인프라 전환 | CloudFront 원본을 v1으로 복귀, RDS 유지 |
| 서비스 버전 배포 | CodeDeploy로 이전 정상 리비전 배포 |
| 데이터 손상 | 잘못된 쓰기 차단 후 별도 데이터 복구 |

- 추가 배포 중지 → v1 호환성 확인 → 실패 단계별 복귀 → 남은 연결과 작업 처리 → 데이터 보존 확인
- 복구 시간에는 설정 전파와 기존 연결 정리 시간 포함
- v1 종료 후에도 공유 RDS, Valkey, Kafka와 업로드 S3는 유지
- 이미지 digest, 설정, 전환 로그, 검증 결과와 백업 보존. 비밀값과 전체 토큰은 제외

<details>
<summary>시험 환경 정리 범위</summary>

- DB 이관과 인프라 전환 재현 완료 후 시험 자원 정리
- 순서: 인프라 전환용 v1 복제본(`infra/cutover-staging`) → DB 이관용 복제본(`infra/migration-staging`) → v2 staging
- v2 staging의 RDS, 피어링과 네트워크는 의존하는 복제본을 정리한 뒤 처리
- destroy plan에서 기본 VPC와 공유 자원의 포함 여부 확인
- 삭제를 확정한 리소스만 Terraform 보호와 RDS 삭제 보호를 해제
- 환경별 실행: [Terraform 안내](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/infra/v2/README.md)

</details>

## 운영 CloudFront 진입점 구성 기록

- 서비스 도메인을 유지한 채 CloudFront → v1 Nginx 경로를 먼저 구성
- 페이지, JS와 헬스 응답, 비인증 API 응답과 WebSocket 101 확인
- 이 확인은 실제 OAuth, 메시지 송수신과 쓰기 검증을 포함하지 않음

<details>
<summary>v1 원본과 DNS 연결 세부 기록</summary>

- `v1-origin.bakkucca.com`을 v1 공인 IP로 연결하고 HTTPS 원본 `v1-app` 추가
- 기존 Host, 인증 헤더, 쿠키와 쿼리 전달, 페이지와 정적 파일 캐시 비활성화
- `/.well-known/acme-challenge/*`는 HTTP 원본 `v1-acme`로 전달해 Certbot HTTP-01 갱신 경로 유지
- CloudFront `Deployed` 후 서비스 Host로 사전 응답 확인
- 루트 도메인 A 레코드를 CloudFront 별칭으로 변경, `www` CNAME 유지
- Route 53 `INSYNC`와 CloudFront `Deployed` 확인. 모든 클라이언트의 DNS 캐시 만료를 확인한 결과는 아님
- 이전 A 레코드 TTL은 300초, 전파 중 v1 직접 접근 유지
- ALB는 Nginx의 응답 쿠키 Path 변환을 수행하지 않으므로 OAuth state 쿠키를 브라우저 콜백 경로 `/api/auth`에 맞춰 발급해야 함

</details>

<details>
<summary>v1 환경변수의 v2 저장 위치</summary>

- v1의 GitHub Secret `ENV_FILE`과 Compose는 v1 종료 전까지 유지, v2용 값을 환경별 AWS 저장소에 별도 등록
- 실제 `.env` 비밀값은 문서와 Terraform 코드 및 tfvars로 복사하지 않음

- 개발 원본은 CLOUD 루트의 `.env`, 운영 원본은 `.env.prod`, 서로 다른 환경의 값을 섞지 않음
- 과거 env를 이전할 때 환경별 원본을 구분, 원본 파일은 수정하지 않고 해당 환경의 SSM에 등록
- 콜백과 프론트 주소는 기존 경로를 유지하고 해당 환경의 HTTPS 도메인으로 변경
- `MYSQL_USER`와 `MYSQL_PASSWORD`는 v2의 `DB_USERNAME`과 `DB_PASSWORD`로 변환
- S3 접근 키와 이미지 태그 및 빌드용 값은 제외, 인프라 주소는 Terraform에서 등록
- 운영 DB 주소와 계정은 Terraform이 등록, 비밀번호는 RDS Secrets Manager 참조 사용

| 기존 항목 | v2 관리 위치와 처리 |
|---|---|
| 개발 `MYSQL_PASSWORD` | BE SSM `SecureString`의 `DB_PASSWORD`로 이름 변경, 개발 MySQL 계정과 BE가 같은 값 사용 |
| 개발 `MYSQL_USER` | BE SSM의 `DB_USERNAME`으로 이름 변경 |
| `MYSQL_DATABASE` | 개발은 SSM `/bakkucca-v2-dev/data/MYSQL_DATABASE`, 운영은 DB 이름을 JDBC URL에 반영 |
| `MYSQL_ROOT_PASSWORD` | 개발 SSM `/bakkucca-v2-dev/data/MYSQL_ROOT_PASSWORD`에 `SecureString`으로 저장, 데이터 EC2에서만 조회 |
| `JWT_SECRET`, `KAKAO_CLIENT_SECRET`, `PROMETHEUS_AUTH_PASSWORD` | 환경별 BE SSM `SecureString` |
| `SPRING_DATA_REDIS_PASSWORD`, `CLOUDFRONT_PRIVATE_KEY_PEM` | 환경별 BE SSM `SecureString` |
| `KAKAO_REST_API_KEY`, `DISCORD_WEBHOOK_URL` | 환경별 FE SSM `SecureString` |
| `ANTHROPIC_API_KEY` | 환경별 AI SSM `SecureString`, `.env.example`의 과거 `CLAUDE_API_KEY` 대신 실제 앱이 사용하는 이름 적용 |
| `AWS_REGION`, `AWS_S3_BUCKET`, `SPRING_PROFILES_ACTIVE` | BE SSM, 개발 버킷 이름은 Terraform 자동 등록, 운영은 기존 버킷 이름 입력 |
| `KAKAO_CLIENT_ID`, `KAKAO_REDIRECT_URI`, `FRONTEND_REDIRECT_URI`, `PROMETHEUS_AUTH_USERNAME` | BE SSM, 콜백과 이동 주소는 해당 환경 도메인 사용 |
| `AI_BASE_URL` | 내부 ALB의 기본 주소로 자동 등록, 개별 AI API URL도 함께 등록 |
| `KAFKA_BOOTSTRAP_SERVERS`, Redis 접속 주소 | Terraform이 환경별 SSM에 자동 등록 |
| `FASTAPI_IMAGE`, `SPRINGBOOT_IMAGE`, `NEXTJS_IMAGE` | 최초 태스크의 이미지 입력과 이후 CD의 이미지 참조로 대체 |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | ECS 태스크 IAM 역할로 대체, GitHub 배포 인증은 OIDC 역할 사용 |
| `SENTRY_AUTH_TOKEN_BE` | Sentry 빌드 업로드에 사용하면 GitHub Secrets, 실행 시 사용하지 않으면 ECS에 전달하지 않음 |
| `SENTRY_DSN_BE` | 유효한 DSN을 확인한 뒤 BE SSM의 `SENTRY_DSN`으로 등록 여부 결정 |
| `NEXT_PUBLIC_*` | 환경별 GitHub Variables와 FE 빌드 설정, 이미 빌드한 이미지에서 런타임 변경 불가 |

</details>

## 마이그레이션 한계와 v1 종료 조건

- 관측 결과: v1 BE에 WebSocket 연결을 유지한 상태에서 해당 BE를 종료하자, 시험 러너가 닫힌 연결로 메시지를 전송하면서 InvalidStateError 발생
- 제약사항: v2로 트래픽을 전환해도 기존 WebSocket 연결은 v1에 유지됨
- 종료 조건: v2 전환 후 기존 연결이 종료될 때까지 v1 BE 유지. v1의 활성 WebSocket 연결 수가 0이고 처리 중인 HTTP 요청과 비동기 작업이 없음을 확인한 뒤 정상 종료
- 기대 효과: v1 BE 종료로 인한 기존 채팅 연결의 강제 단절 방지. 사용자는 마이그레이션 도중 중단을 체감하지 않음
