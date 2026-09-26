# v1 CD 워크플로우 구현

- 대상 레포: `KTB4-1st-CLOUD`
- 워크플로우 파일: `create-release-manifest.yml`, `deploy.yml`
- 스크립트: `script/deploy.sh`(EC2에서 실행), `script/ghcr-inspect.sh`(GHCR 이미지 조회)
- 함께 바뀐 파일: `docker-compose.yml`, `nginx/default.conf`, `infra/v1/`

## 변경 요약

| 내용 |
| --- |
| IAM: Infra-Admin의 MFA 디바이스 이름 제한 해제 |
| SG: GitHub Actions가 SSH로 배포하도록 22번 전체 허용, `allowed_ssh_cidrs` 변수 삭제 |
| compose: 헬스체크를 readiness 경로로 변경, AI 키 변수명(`ANTHROPIC_API_KEY`)과 `JWT_SECRET` 반영 |
| CD 워크플로우 2개와 스크립트 2개 추가 |
| 첫 Release Bundle `v0.0.0` 병합(PR #8) |
| compose와 nginx 설정을 BE/FE/AI dev 브랜치 기준으로 정리 |

---

## 1) 배포 흐름

배포 버전은 사람이 정하고, 그 뒤 과정은 워크플로우가 처리한다.

```text
[각 레포] GitHub Release로 v태그 생성 → CI가 시맨틱 버전 이미지를 GHCR에 push
   ↓
[Cloud] create-release-manifest 실행 (FE/BE/AI 태그 + 번들 버전 입력)
   → release/<버전> 브랜치에 releases/<버전>.yaml push
   ↓
[Cloud] main 대상 PR 생성 → 승인 → 병합
   ↓
[Cloud] Deploy Production 실행 (번들 버전 입력)
   → EC2에 SSH 접속 → 배포 → 검증 → 실패 시 이전 번들로 롤백
```

## 2) Release Bundle 생성: `create-release-manifest.yml`

입력한 태그가 GHCR에 실제로 있는지 Registry API로 확인하고, 사람이 옮겨 적으면 틀리기 쉬운 값(digest, 커밋 SHA, 빌드 시각)은 자동으로 채운다.

| 항목 | 내용 |
| --- | --- |
| 트리거 | `workflow_dispatch` |
| 입력 | `release_version`(예: `v1.0.0`), `frontend_tag`, `backend_tag`, `ai_tag`, `description` |
| 입력 검증 | 번들 버전은 `vMAJOR.MINOR.PATCH`, 이미지 태그는 시맨틱 버전만 허용(`latest`, `dev-*` 거부). main에 같은 번들이 있거나 `release/<버전>` 브랜치가 이미 있으면 중단 |
| 이미지 확인 | `script/ghcr-inspect.sh`가 태그로 manifest를 조회. 없으면 중단. 멀티 아키텍처면 linux/arm64 이미지를 골라 OCI 라벨(`revision`, `created`)을 읽음 |
| 결과 | `releases/<버전>.yaml`을 `release/<버전>` 브랜치에 커밋해 push. PR은 사람이 연다 |
| 인증 | `GITHUB_TOKEN`. FE/BE/AI 패키지에 Cloud 레포의 Actions 읽기 권한을 부여해 두었다 |

번들 파일은 설계 문서의 스키마를 따른다. `ci_workflow_run_id`, `git_ref`는 이미지에서 확실하게 읽을 수 없어 넣지 않았다.

```yaml
services:
  backend:
    service_name: springboot        # docker-compose.yml의 서비스 이름. 배포 시 SPRINGBOOT_IMAGE 변수를 만드는 데 쓴다
    image_uri: ghcr.io/100-hours-a-week/ktb4-1st-be
    image_tag: v0.0.0
    image_digest: sha256:c9c3cc...  # 배포 시 태그가 아니라 이 digest로 pull한다
    git_commit_sha: a7d455ca...
    built_at: "2026-09-26T20:23:10.718Z"
```

## 3) 배포: `deploy.yml` + `script/deploy.sh`

main에 병합된 번들만 배포한다. 운영 서버가 1대이므로 배포는 한 번에 하나만 돌고, 진행 중에 다시 실행하면 앞 배포가 끝날 때까지 기다린다.

### GitHub 러너에서 하는 일

1. `releases/<버전>.yaml`을 읽어 이미지 변수 파일을 만든다(`NEXTJS_IMAGE=<uri>:<tag>@<digest>` 형태).
2. 배포 버전보다 낮은 번들을 내림차순으로 최대 4개 골라 롤백 후보로 둔다.
3. 배포할 이미지가 GHCR에 아직 있는지 다시 확인한다(이미지 보존 정책으로 지워졌을 수 있음).
4. `docker-compose.yml`, `nginx/default.conf`, `deploy.sh`, `ENV_FILE` 내용을 `ec2-user@<EC2_HOST>:~/bakkucca`에 올린다.
5. 이번 실행의 `GITHUB_TOKEN`으로 EC2에서 `docker login ghcr.io`를 한다. 토큰은 작업이 끝나면 만료되므로 EC2에 PAT를 둘 필요가 없다.
6. SSH로 `deploy.sh <버전> <롤백 후보...>`를 실행하고 종료 코드로 결과를 판정한다.

### EC2에서 하는 일 (`deploy.sh`)

1. `ENV_FILE` 내용과 해당 버전의 이미지 변수를 합쳐 `.env`를 만들고 이미지를 먼저 pull한다. pull이 실패하면 운영 컨테이너는 건드리지 않고 끝낸다.
2. `docker compose up -d --wait`로 교체한다. 설정이 바뀐 컨테이너만 다시 만들어지고, 모든 컨테이너 헬스체크가 통과할 때까지 기다린다(BE는 actuator readiness).
3. nginx 컨테이너를 다시 만든다. 설정 파일 내용이 바뀌어도 compose가 알아채지 못하기 때문이다.
4. `https://127.0.0.1`로 FE(`/`)와 BE(`/api/actuator/health/readiness`)를 호출해 nginx를 거친 실제 경로를 확인한다. 연결 실패나 5XX면 실패다.
5. 실패하면 롤백 후보를 순서대로 같은 방식으로 시도한다.

| 종료 코드 | 의미 |
| --- | --- |
| 0 | 배포 성공 |
| 1 | 배포 실패, 이전 번들로 롤백 성공 |
| 2 | 배포 실패, 롤백도 모두 실패. 수동 대응 필요 |
| 3 | 배포할 이미지 pull 실패. 운영 변경 없음 |

EC2의 GHCR 로그인이 실패하면 `deploy.sh`를 실행하기 전에 워크플로우가 오류로 끝나며, 이때도 운영 변경은 없다.

수동 롤백은 `Deploy Production`에 이전 번들 버전을 넣어 실행하면 된다.

---

## 4) 설계와 달라진 점

| 항목 | 설계(3단계) | 구현 | 이유 |
| --- | --- | --- | --- |
| PR 생성 | 워크플로우가 브랜치 생성 후 PR 자동 생성 | 브랜치 push까지. PR은 결과 화면 링크로 사람이 생성 | CD를 먼저 동작시키기 위해 나중으로 미룸 |
| 번들 수정 | 워크플로우 재실행 또는 `update-release-manifest` | `create`는 생성만. 같은 버전 브랜치가 있으면 중단 | 수정 흐름은 나중에 추가 |
| 비밀값 | GitHub Secrets | `ENV_FILE` 시크릿 하나에 운영 `.env` 전체 | 값을 추가하거나 바꿀 때 워크플로우를 고치지 않아도 된다 |
| 이미지 지정 | 태그 | 태그 + digest 고정 | 태그를 누가 옮겨도 번들 리뷰 때 본 이미지가 배포된다 |
| 배포 검증 | 컨테이너 헬스체크, Actuator, Nginx 443 경유 5XX | 같음. nginx 컨테이너 헬스체크만 제거 | 80번이 전부 HTTPS로 리다이렉트되어 컨테이너 내부 확인이 항상 실패했다. nginx는 443 경유 요청으로 검증한다 |
| 배포 알림 | Discord 웹훅 | 없음 | 테스트 중이라 제외. `deploy.yml`에 자리만 표시 |
| Hotfix 즉시 배포 | main 병합 직후 배포 | 미구현 |  |

## 5) 설정

### GitHub (Cloud 레포)

| 종류 | 이름 | 내용 |
| --- | --- | --- |
| Secret | `ENV_FILE` | 운영 `.env` 전체 |
| Secret | `EC2_SSH_KEY` | 배포 전용 개인키(ed25519, 암호 없음) |
| Variable | `EC2_HOST` | EC2 탄력적 IP |
| 패키지 권한 | FE/BE/AI 패키지 | Manage Actions access에 Cloud 레포 읽기 권한 |

ENV_FILE에 들어가는 값

| 변수 | 쓰는 곳 | 비고 |
| --- | --- | --- |
| `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | MySQL, BE | BE에는 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`로 전달 -> BE README의 값과 달라서 이렇게 됐는데, ENV 이름을 수정해야 합니다. |
| `JWT_SECRET` | BE | 32바이트 이상 |
| `AWS_S3_BUCKET` | BE | `bakkucca-uploads` |
| `KAKAO_CLIENT_ID`, `KAKAO_CLIENT_SECRET` | BE | ID는 앱 REST API 키, Secret은 카카오 로그인 보안 메뉴의 Client Secret |
| `KAKAO_REDIRECT_URI` | BE | `https://bakkucca.com/api/auth/kakao/callback`. 카카오 콘솔에도 등록 |
| `FRONTEND_REDIRECT_URI` | BE | `https://bakkucca.com/auth/callback`(FE 콜백 페이지) |
| `ANTHROPIC_API_KEY` | AI | 없으면 AI 서버 기동 실패 |
| `KAKAO_REST_API_KEY` | FE | 주소 검색 서버 라우트용. `KAKAO_CLIENT_ID`와 같은 값 |

### EC2 (최초)

| 작업 | 방법 |
| --- | --- |
| Docker, Compose 플러그인 설치 | `dnf install docker`, Compose는 GitHub 릴리즈의 `docker-compose-linux-aarch64`를 `/usr/local/lib/docker/cli-plugins/`에 설치 |
| `ec2-user`를 docker 그룹에 추가 | `sudo usermod -aG docker ec2-user`. 배포는 `ec2-user` 권한으로 실행된다 |
| 배포 전용 공개키 등록 | `~/.ssh/authorized_keys`에 추가. Terraform의 Key Pair는 인스턴스 교체 없이 바꿀 수 없어서 Terraform 밖에서 등록한다 |
| SSL 인증서 최초 발급 | 첫 배포 전에 아래 두 명령 실행 |

```bash
docker volume create --label com.docker.compose.project=bakkucca --label com.docker.compose.volume=certbot-certs bakkucca_certbot-certs
docker run --rm -p 80:80 -v bakkucca_certbot-certs:/etc/letsencrypt certbot/certbot certonly --standalone -d bakkucca.com -d www.bakkucca.com --email <이메일> --agree-tos --no-eff-email
```

- 배포 폴더(`~/bakkucca`)의 이름이 compose 프로젝트 이름이 되고, 볼륨 이름(`bakkucca_mysql-data`, `bakkucca_certbot-certs`)도 여기서 정해진다. 폴더 이름을 바꾸면 DB와 인증서가 빈 볼륨으로 새로 만들어진다.
- 볼륨에 compose 라벨을 붙여 두면 compose가 "직접 만든 볼륨이 아니다"라는 경고 없이 그대로 쓴다. 발급한 인증서가 nginx에 그대로 마운트되는 것은 테스트로 확인했다.
- 운영에서는 `docker compose down -v`를 쓰지 않는다. DB와 인증서 볼륨이 함께 지워진다.

## 6) docker-compose.yml, nginx 정리 내용

BE/FE/AI의 dev 브랜치 코드와 대조해, 운영에서 실제로 읽는 값과 compose가 넘기는 값을 맞췄다.

| 대상 | 변경 | 이유 |
| --- | --- | --- |
| BE | `SPRING_DATASOURCE_*` → `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | BE 운영 설정(`application-prod.yaml`)이 요구하는 이름 |
| BE | `CORS_ALLOWED_ORIGINS` 추가 | 운영 필수값. 없으면 기동 실패. WebSocket 허용 Origin에도 쓰인다 |
| BE | `AWS_S3_BUCKET` 추가 | 운영 필수값. 없으면 기동 실패 |
| BE | `AI_IMAGE_ANALYSIS_URL`, `AI_TEXT_MODERATION_URL` 추가, `FASTAPI_BASE_URL` 제거 | BE가 실제로 읽는 이름. 엔드포인트 전체 URL을 받는다 |
| BE | `SPRING_FLYWAY_ENABLED=false`, `JPA_DDL_AUTO=update` 임시 적용 | 빈 DB 첫 배포용(7장 참고) |
| FE | `KAKAO_REST_API_KEY` 추가, `INTERNAL_API_URL` 제거 | 주소 검색 서버 라우트가 읽는 키. `INTERNAL_API_URL`은 FE 코드에서 쓰지 않음 |
| AI | 헬스체크를 `/health/readiness`로 변경 | API 키가 없으면 503을 준다 |
| nginx | 컨테이너 헬스체크 제거 | 위 4장 참고 |
| nginx | `location /ws/` → `/ws` | BE STOMP 엔드포인트가 `/ws`(끝 슬래시 없음) |
| nginx | `/api/`에 `proxy_cookie_path /auth /api/auth` | BE는 `/api`를 뗀 경로 기준으로 쿠키(`Path=/auth`)를 발급한다. 브라우저가 보는 경로(`/api/auth`)로 바꿔야 로그인 쿠키가 전송된다 |

라우팅 규칙은 기존 설계대로 `/` → FE, `/api`와 WebSocket → BE다. 가짜 FE/BE를 붙여 경로 분기와 쿠키 경로 변환을 확인했다.

## 7) 남은 일

| 담당 | 내용 |
| --- | --- |
| Cloud | SSL 인증서 자동 갱신(90일 만료) 미구현 |
| Cloud | nginx 응답 대기 기본값(60초)이 BE의 AI 호출 대기(최대 90초)보다 짧다. AI를 부르는 요청이 504로 끊길 수 있어 `/api/`의 `proxy_read_timeout` 조정 검토 |
| Cloud | 컨테이너가 EC2 인스턴스 역할로 S3에 접근하려면 IMDSv2 hop limit이 2 이상이어야 한다. EC2에서 컨테이너로 메타데이터 토큰 요청이 되는지 확인 |
| Cloud | 추후: Discord 알림, PR 자동 생성, `update-release-manifest`, Hotfix 배포, EC2의 오래된 이미지 정리 |
| BE | Flyway 마이그레이션이 `V1`(교환, 채팅 테이블)뿐이고 `users`, `items`를 참조한다. 빈 DB에서 시작할 수 있는 기본 스키마 마이그레이션 필요 |
| BE | 이미지 태그에 `v`가 붙는다(`v0.0.0`) |
| FE | API 주소가 `http://127.0.0.1:8080`으로 하드코딩되어 있어 운영에서 모든 API 호출이 실패한다. 상대 경로 `/api/...`로 변경 필요 |
| FE | `NEXT_PUBLIC_KAKAO_CLIENT_ID`, `NEXT_PUBLIC_KAKAO_REDIRECT_URI`는 빌드할 때 코드에 새겨지는 값이라 compose로 넣을 수 없다. 이미지 빌드 시 주입 필요 |
| FE | BFF 방향은 정했지만 경로 규칙이 없다. 서버 라우트 `/api/group`이 `/api` → BE 규칙과 충돌하므로, 브라우저의 요청 경로와 BFF 라우트 위치를 정해야 한다 |
