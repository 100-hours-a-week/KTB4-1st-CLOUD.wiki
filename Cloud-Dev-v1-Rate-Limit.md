# v1 Nginx 사용자별 요청 제한

한 계정으로 그룹 생성 API를 반복 호출했을 때 약 97초 만에 Nginx worker가 메모리 부족으로 종료됐다. Nginx에 사용자별 초당 3요청, burst 10 제한을 적용한 뒤 같은 병렬 호출 설정으로 다시 측정하자, 5분 동안 OOM이 발생하지 않았다. 서버 사양과 Nginx의 64MiB 메모리 한도는 그대로 유지했다.

| 비교 항목 | 제한 전의 OOM 재현 | 사용자별 3요청/초, burst 10 적용 후 |
| --- | --- | --- |
| Nginx worker OOM | 1회 | 0회 |
| 테스트 종료 | 약 97초에 OOM 발생 후 중단 | 5분 정상 종료 |
| 최초 90초의 백엔드 전달 요청 | 9,914건 | 275건 |
| 전체 실행 중 Nginx 차단 응답 | 0건 | 1,175,941건 |
| 전체 실행 중 연결 실패 / 5xx | 983건 / 1건 | 0건 / 0건 |

동일한 최초 90초를 비교하면 백엔드로 전달한 요청이 97.23% 감소했다. 초과 요청은 백엔드에 전달하지 않고 Nginx가 429로 응답했다. 측정 대상은 운영 사양과 같은 테스트용 복제 환경이다.

## 문제와 원인

이전 장애에서는 로그인한 사용자 한 명이 `POST /api/groups`를 반복 호출했고 Nginx worker OOM이 발생했다. 같은 유형의 장애를 운영 사양의 복제 환경에서 재현한 뒤 요청 제한 전후를 비교했다.

제한 전에는 OOM 직전까지 완료된 10,640건 모두 백엔드의 409 응답을 받았다. 이미 존재하는 그룹명이므로 생성은 거절됐지만, 요청은 계속 Nginx와 백엔드에서 처리됐다. 업무 오류를 반환하는 것만으로 과도한 호출이 제한되지는 않았다.

커널 로그에서 Nginx 컨테이너의 메모리 한도에 따른 worker 종료를 확인했다. worker는 실제 요청을 처리하는 프로세스다.

```text
memory: usage 65540kB, limit 65536kB, failcnt 2441
oom-kill:constraint=CONSTRAINT_MEMCG,...task=nginx,pid=4991
Memory cgroup out of memory: Killed process 4991 (nginx)
```

긴 cgroup 경로와 부가 필드는 생략했다. 원본 경로는 Nginx 컨테이너와 일치했고 `oom_kill=1`과 worker의 signal 9 종료 기록도 확인했다. master는 계속 실행됐으며 컨테이너 재시작은 없었다. 따라서 재시작 횟수만으로 OOM 여부를 판단하지 않았다.

## Nginx에서 전체 API를 제한

Nginx는 로그인한 사용자의 전체 `/api/` 요청을 검증된 JWT 사용자 ID별로 합산한다. 조회, 생성, 수정, 삭제와 그룹 생성에 모두 초당 3요청, burst 10을 적용하며 다른 API로 바꿔 호출해도 같은 한도를 사용한다.

| 설정 | 적용 내용 |
| --- | --- |
| 전체 API | 사용자별 초당 3요청, burst 10, nodelay |
| 로그인한 사용자 | 서명과 시간 조건을 검증한 JWT의 사용자 ID(`sub`) 기준 |
| 로그인 전 요청 | 검증된 사용자 ID가 없으므로 사용자별 제한 미적용. IP별 제한은 사용하지 않음 |
| 초과 응답 | 429, 백엔드 미전달 |
| 인증 실패 | 제한 판정 후 보호 API에 401. 로그인 전 API의 인증 처리는 백엔드에서 수행 |

Nginx njs가 JWT의 HS256 서명, 발급과 만료 시각, 사용자 ID와 역할을 검증한다. 같은 사용자의 토큰 교체나 `X-User-ID` 위조로 한도를 바꿀 수 없다. 로그인한 사용자는 같은 IP를 사용해도 각자의 한도를 적용받는다.

요청 제한을 먼저 판정한 뒤 보호 API의 인증을 검사한다. 초과 요청과 인증 실패는 요청 본문을 읽거나 백엔드로 전달하기 전에 거절한다. 로그인, 토큰 재발급과 CORS preflight는 인증 없이도 동작한다. 이 요청에도 검증된 JWT가 있으면 같은 사용자 한도를 적용한다. 최초 순간에는 기본 요청 1건과 burst 10건을 합쳐 최대 11건을 즉시 처리할 수 있다.

```nginx
limit_req_zone $rate_limit_user zone=api_user:1m rate=3r/s;

# /api/ location
limit_req zone=api_user burst=10 nodelay;
limit_req_status 429;
```

로컬 Docker에서 여러 API가 같은 3요청/초, burst 10 한도를 사용하는지 확인했다. 처음 11건 통과 후 429, 같은 IP의 사용자별 한도 구분, 토큰과 경로 변경에 의한 우회 거절, 요청 본문 수신 전 차단과 백엔드 미전달을 확인했다.

JWT 검증에 필요한 메인 설정은 `nginx/main/nginx.conf`에서 관리하고, 사용자별 제한 파일은 `nginx/rate-limit/`에 둔다. 기본 `docker-compose.yml`에 적용하며 로컬도 같은 설정을 사용한다. `docker-compose.awslogs.yml`은 로그 전송만 담당한다.

이 측정은 한 계정의 그룹 생성 반복에서 OOM 방지를 확인한 결과다. 정상 사용자 흐름의 429 여부와 정상 혼합 트래픽 성능은 별도 검증 대상이다. 사용자 ID가 없는 DoS 공격은 Nginx 앞단에서 차단하는 범위다.

## 비교 조건

제한 전 열은 기존 OOM 재현 원본이고, 제한 후 열은 전체 API에 3요청/초, burst 10을 적용한 실측이다.

| 항목 | 두 실행의 공통 조건 |
| --- | --- |
| 테스트 대상 | 기존 t4g.small, 2GiB RAM |
| 요청 생성 서버 | 기존 t4g.large, k6 |
| Nginx | 같은 이미지, 메모리 한도 64MiB |
| 요청 | 사용자 한 명, 같은 JWT 사용자 ID, 같은 `POST /api/groups` 본문 |
| 호출 방식 | 30초 동안 병렬 반복 수를 1개에서 800개로 증가, 이후 4분 30초 유지 |
| 반복 간격 | 각 반복이 응답을 받은 뒤 대기 없이 다음 요청 전송 |
| 시작 상태 | 복제 서버 재부팅 후 서비스 정상 상태 확인. DB 초기화 없음 |
| 변경 사항 | Nginx의 JWT 검증과 사용자별 요청 제한만 추가 |

병렬 반복 800개는 사용자 800명이 아니라 한 계정이 동시에 반복하는 요청 수다. 제한 전후에 서버 사양, 서비스 이미지, 데이터와 백엔드 코드는 바꾸지 않았다.

rate limit 적용 전은 최초 OOM에서 중단했고 제한 후는 5분을 완료했다. 제한 후에는 빠른 429 응답으로 반복 횟수도 늘어나므로 동일한 초당 요청 수를 고정한 비교는 아니다. 전달량 감소율은 두 실행의 최초 90초로 계산했다. 제한 후 전체 5분에는 911건이 백엔드로 전달되고 1,175,941건이 차단됐다. 409는 중복 그룹명 응답이며 그룹 생성 성공을 뜻하지 않는다.

메모리 사용량은 제한 후에도 64MiB 부근까지 올라갔지만 커널과 cgroup의 OOM 기록은 0이었다. cAdvisor working set 관측 최대는 47.66MiB였다. 호스트 CPU 평균은 약 92.94%로 여전히 높았다. 이번 결과는 단일 계정 반복 호출에서 5분 동안 OOM을 방지한 검증이며, 장시간 안정성이나 정상 혼합 트래픽의 성능까지 확인한 것은 아니다. 과거 공격의 원본 스크립트와 동시성은 없어 당시 입력 전체를 동일하게 복원했다고 주장하지 않는다.

## 재현 방법

기본 `docker-compose.yml`에서 제한을 활성화하고 부하테스트 override에서 제한 전 상태로 복구한다.

공통 환경은 [loadtest/v1/README.md](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/main/loadtest/v1/README.md)를 따른다. `loadtest/v1/attack/README.md`의 파일 복사 절차로 공통 Nginx 설정도 테스트 대상 서버에 전달한다. 요청 생성 서버의 JWT 키를 백엔드와 맞추고, 테스트 대상 서버의 `~/attack/nginx/JWT_SECRET`에도 같은 키를 준비한다. 키는 Nginx worker만 읽을 수 있게 설정하고 소스에 포함하지 않는다. 테스트에 사용한 Nginx 이미지에는 njs 모듈이 포함돼 있었다.

제한 없는 구성은 테스트 대상 서버의 `~/target`에서 기본 두 Compose 파일로 Nginx를 재생성한다.

```bash
cd ~/target
docker compose -f docker-compose.yml -f docker-compose.loadtest.yml \
  up -d --no-deps --force-recreate nginx
docker exec nginx nginx -t
```

요청 생성 서버에서 다음 명령으로 실행한다. 최초 OOM을 확인하면 다른 터미널에서 `docker kill --signal=SIGINT <TESTID>`로 중단한다. 관측할 때는 Nginx cgroup의 `memory.events`와 커널 OOM 로그를 확인한다.

```bash
cd ~/runner
TESTID="unlimited-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p results
set -o pipefail
K6_SCRIPTS_DIR=../attack/k6 docker compose run --rm --no-deps --interactive=false --name "$TESTID" k6 run \
  --vus 1 --stage 30s:800 --stage 4m30s:800 \
  -e TESTID="$TESTID" \
  --out experimental-prometheus-rw \
  --out "json=/results/$TESTID.metrics.json.gz" \
  group-repeat.js 2>&1 | tee "results/$TESTID.log"
```

로그와 커널 기록을 보관한 뒤 테스트 대상 서버를 재부팅해 시작 상태를 맞춘다. 제한 적용은 Compose 파일 하나를 추가해 Nginx를 재생성한다.

```bash
cd ~/target
docker compose -f docker-compose.yml -f docker-compose.loadtest.yml \
  -f ../attack/docker-compose.rate-limit.yml up -d --no-deps --force-recreate nginx
docker exec nginx nginx -t
```

서비스 정상 상태, 64MiB 한도와 OOM 카운터 0을 확인한다. 위 명령의 TESTID 접두어를 `limited`로 바꿔 같은 k6 입력으로 실행한다. 5분 종료 후 OOM 0, 초과 요청의 429와 백엔드 미전달을 확인한다. 제한을 제거하려면 위의 기본 두 Compose 파일로 Nginx를 다시 생성한다.
