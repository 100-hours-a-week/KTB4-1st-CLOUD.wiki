# v2 스테이징 구축과 트래픽 전환

- 상위 문서: [v1 → v2 마이그레이션](Cloud-Dev-v2-Migration)

- v1 복제본: 기존 단일 EC2 환경을 복제한 시험용 서버
- 선행 작업: MySQL → 스테이징 RDS 이전 완료
- 전환 대상: v1 복제본 → v2 ECS
- DB: 전환과 롤백 모두 같은 스테이징 RDS 사용

## 1. 전환 구조

### 운영 환경 전환 계획

| 단계               | prod 요청 경로                                            | 작업                                      |
| ---------------- | ----------------------------------------------------- | --------------------------------------- |
| DB 이전 완료         | `bakkucca.com → v1 Nginx → v1 FE와 BE`                 | v1 BE의 읽기와 쓰기를 운영 RDS로 전환               |
| CloudFront 경유 설정 | `bakkucca.com → CloudFront → v1 Nginx → v1 FE와 BE`    | v1 원본을 먼저 검증한 뒤 서비스 DNS를 CloudFront로 변경 |
| v2 전환            | `bakkucca.com → 같은 CloudFront → v2 ALB → ECS FE와 BE`  | 동적 요청의 원본만 v2 ALB로 변경                   |
| 인프라 롤백           | `bakkucca.com → 같은 CloudFront → v1 Nginx → v1 FE와 BE` | 원본을 v1으로 복귀, 운영 RDS 유지                  |

- 운영 별칭 `www.bakkucca.com`도 같은 경로로 처리
- DNS 변경과 애플리케이션 전환을 별도 단계로 검증
- DNS 변경의 전파 중에는 v1 직접 요청과 CloudFront 경유 요청 모두 처리
- CloudFront 경유 준비 단계의 실패는 기존 DNS로 원복, v2 전환 후 실패는 CloudFront 원본을 v1으로 복귀
- 아래 스테이징 시험 통과 후 운영에 적용할 제안 계획

### 스테이징 재현

| 단계 | 스테이징 요청 경로 |
|---|---|
| 기준 측정 | `staging.bakkucca.com → CloudFront → v1 복제본 Nginx → v1 FE와 BE` |
| v2 전환 | `staging.bakkucca.com → 같은 CloudFront → v2 ALB → ECS FE와 BE` |
| 롤백 | `staging.bakkucca.com → 같은 CloudFront → v1 복제본 Nginx → v1 FE와 BE` |

| 운영에서 확인할 내용 | 스테이징 시험 목적 |
|---|---|
| 같은 도메인에서 v1 → v2 전환 | 기존 쿠키와 로그인 유지 확인 |
| 같은 RDS를 사용하는 구버전과 신버전 | 전환 후 쓰기 유지와 v1 복귀 가능 여부 확인 |
| CloudFront 설정 전파 중 양쪽 환경의 요청 처리 | HTTP 처리와 교차 채팅 확인 |
| 원본만 v1으로 복귀 | 지속 트래픽 중 롤백과 복구 시간 검증 |

- 본 시험 범위: CloudFront 경유 준비 이후의 원본 전환과 롤백
- DNS 전환 검증: v1 직접 접근 → CloudFront 경유를 별도 시험
- 운영 데이터와 분리된 스테이징 RDS 사용

### CloudFront 구성

| 설정 | 값 |
|---|---|
| v1 원본 | `v1-app`: 운영은 v1 Nginx, 스테이징은 v1 복제본 Nginx |
| v2 원본 | `alb`: 환경별 v2 ALB |
| 최초 요청 대상 | `v1-app` |
| 정적 파일 | 환경별 S3 제공, 양쪽 FE의 빌드 파일을 롤백 기간까지 보존 |

## 2. 배포 준비

- 기존 점검에서 확인: 스테이징 RDS, v1 복제본, 시험용 Kafka EC2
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

### Terraform 적용 전 확인

- 기존 `v1_network` 입력을 유지한다. 빠뜨리면 이미 생성한 피어링과 DB 접근 경로의 삭제가 계획될 수 있다.
- 준비 중에는 서비스 DNS가 v2로 먼저 연결되지 않도록 한다. v1 원본 설정을 검증한 뒤 CloudFront에 연결한다.
- 최초 이미지 기본값 대신 시험할 이미지 digest를 지정한다. BE는 DB 이전과 설정 준비를 마친 뒤 기동한다.
- 기존 시험용 Kafka를 양쪽에서 공유할지 정한다. IaC가 새로 생성하는 v2 Kafka로 주소만 바꾸면 기존 이벤트와 소비 위치가 이전되지 않는다.

## 3. 전환 전 확인

| 대상 | 통과 조건 |
|---|---|
| 데이터 | v1과 v2가 같은 RDS를 사용하고 서로 작성한 데이터를 처리할 수 있음. 구버전과 호환되지 않는 스키마 변경 없음 |
| 인증 | 같은 서명 키와 인증 상태를 사용하며 v1 로그인 후 v2 토큰 갱신, v1 복귀 후 갱신과 로그아웃 성공 |
| 채팅 | v1과 v2에 나뉜 사용자, 서로 다른 v2 BE에 연결된 사용자가 메시지를 주고받음 |
| Kafka | 같은 시험용 브로커에서 이벤트 처리 유지. 소비자 변경에 따른 누락과 중복 반영 없음 |
| 페이지와 파일 | 양쪽에서 페이지, BFF, 정적 파일과 업로드 이미지 조회 성공 |

- 채팅 선행 과제: 서버 간 메시지 중계 구현과 검증
- 근거: 확인한 BE main은 인스턴스 내부 브로커 사용
- RDS 공유만으로 다른 BE의 사용자에게 실시간 메시지 전달 불가

## 4. 지속 트래픽과 전환

1. v1에서 안정적으로 처리되는 요청 시작률과 채팅 연결 수를 정한다.
2. 같은 스테이징 도메인으로 HTTP 요청과 채팅을 계속 실행한다. 기존 부하 코드의 고정 IP 설정과 TLS 검증 생략은 제거한다.
3. v1 기준 구간을 측정한 뒤 CloudFront의 기본 원본을 `v1-app`에서 `alb`로 변경한다. 부하 발생기와 URL, 요청 시작률은 유지한다.
4. v2의 실제 요청 유입을 확인하고 로그인, 쓰기 결과와 채팅을 검증한다.
5. 같은 부하에서 v1으로 롤백한 뒤 같은 검증을 반복한다.

### 전환 구현

- 사전 준비: 원본 선택만 다른 전환용 설정과 원복용 설정
- 조회: CloudFront 전체 설정과 최신 ETag
- 변경 필드: 기본 behavior의 `TargetOriginId`
- 적용: 최신 ETag를 `--if-match`에 전달
- 중지 조건: 예상하지 않은 다른 설정 변경 발견

- CloudFront 전파 중 양쪽 환경 유지
- 실제 요청 로그로 원본별 유입 확인
- 참고: [CloudFront 설정 변경](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToUpdateDistribution.html), [설정 갱신 API](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_UpdateDistribution.html)

- 기존 WebSocket의 v2 자동 이동 불가
- 기존 연결과 새 연결 유지 후 순차 재연결
- 재구독과 누락 메시지 조회 확인

## 5. 검증과 롤백

- 사전 결정: 허용 오류율, 지연 상한, 채팅 복구 시간
- 비교 구간: 전환 전, 전환 후, 롤백 후

### 검증 항목

- 부하 발생기의 목표 시작률 유지와 `dropped_iterations` 0건
- HTTP 실패율과 p95 지연
- 성공 응답을 받은 쓰기의 유실과 중복 반영 0건
- 기존 사용자의 로그인 유지와 토큰 갱신 성공
- 채팅 재연결 후 메시지 누락 0건
- Kafka 미처리 이벤트 수가 계속 증가하지 않고 정상 범위로 복구

### 기준 초과 시 롤백 순서

1. 추가 배포와 설정 변경을 중지하고 v1이 같은 RDS와 인증 상태를 처리할 수 있는지 확인한다.
2. 최신 CloudFront 설정과 새 ETag를 조회해 기본 원본을 `v1-app`으로 복귀시킨다.
3. v1 요청 유입을 확인한다. 전파 중 v2로 오는 요청과 이미 수락한 작업은 계속 처리한다.
4. 남은 v2 연결을 순차 정리하고 v1 재연결과 메시지 복구를 확인한다.
5. v2에서 성공한 쓰기를 v1에서도 조회하고 수정할 수 있는지 검증한다.

- 데이터 손상 발생 시 잘못된 쓰기부터 차단
- 손상 데이터 복구는 원본 전환과 별도 처리

| 구분 | 처리 |
|---|---|
| DB | 스테이징 RDS 유지 |
| 서비스 버전 | CodeDeploy 롤백과 별도 관리 |
| 복구 시간 | CloudFront 전파 시간을 포함해 리허설에서 측정 |
