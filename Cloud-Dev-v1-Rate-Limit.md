# v1 Nginx 사용자별 요청 제한

한 계정으로 그룹 생성 API를 반복 호출했을 때 약 97초 만에 Nginx worker가 메모리 부족으로 종료됐다. Nginx에 사용자별 요청 제한을 적용한 뒤 같은 병렬 호출 설정으로 다시 측정하자, 5분 동안 OOM이 발생하지 않았다. 서버 사양과 Nginx의 64MiB 메모리 한도는 그대로 유지했다.

| 비교 항목 | 제한 전 | 사용자별 제한 적용 후 |
| --- | --- | --- |
| Nginx worker OOM | 1회 | 0회 |
| 테스트 종료 | 약 97초에 OOM 발생 후 중단 | 5분 정상 종료 |
| 최초 90초의 백엔드 전달 요청 | 9,914건 | 94건 |
| 전체 실행 중 Nginx 차단 응답 | 0건 | 1,158,253건 |
| 전체 실행 중 연결 실패 / 5xx | 983건 / 1건 | 0건 / 0건 |

동일한 최초 90초를 비교하면 백엔드로 전달한 요청이 99.05% 감소했다. 초과 요청은 백엔드에 전달하지 않고 Nginx가 429로 응답했다. 제한은 테스트용 복제 환경에 적용했으며 운영에는 아직 적용하지 않았다.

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

## Nginx에서 사용자별로 차단

그룹 생성 API에 사용자별 지속 1요청/초 제한을 적용했다. 순간적인 요청은 `burst=5`로 허용하고, 초과분은 지연시키지 않고 429로 거절했다.

| 설정 | 적용 내용 |
| --- | --- |
| 대상 | `POST /api/groups` |
| 사용자 식별 | 서명과 시간 조건을 검증한 JWT의 사용자 ID(`sub`) |
| 요청 제한 | `rate=1r/s`, `burst=5`, `nodelay` |
| 초과 응답 | 429, 백엔드 미전달 |
| 인증 실패 | 401 |
| 사용자별 카운터 | Nginx shared memory zone 1MiB |

IP를 공유하는 다른 사용자가 함께 제한되지 않도록 사용자 ID를 기준으로 삼았다. Nginx의 njs 모듈로 JWT의 HS256 서명, 만료와 발급 시각, 사용자 ID와 역할 형식을 검증한다. 클라이언트가 임의로 보낸 사용자 헤더나 검증하지 않은 토큰 값은 제한 기준으로 사용하지 않는다.

검증한 사용자 ID를 `limit_req`에 전달해 요청 본문을 읽거나 백엔드로 전달하기 전에 초과 요청을 거절한다. JWT 검증 키는 백엔드와 같은 값을 비공개 파일로 마운트한다. 백엔드 코드와 업무 권한 검사는 변경하지 않았다.

설정의 핵심은 다음과 같다. JWT 검증과 요청 경로별 키 설정을 포함한 전체 구성은 `loadtest/v1/attack/nginx/`에 있다.

```nginx
# http 블록
limit_req_zone $rate_limit_user zone=group_user:1m rate=1r/s;

# /api/groups location 블록
limit_req zone=group_user burst=5 nodelay;
limit_req_status 429;
```

기능 확인에서도 사용자 구분과 차단 동작을 검증했다.

| 확인한 요청 | 결과 |
| --- | --- |
| 같은 사용자로 연속 호출 | 처음 6건은 백엔드 응답, 이후 429 |
| 같은 사용자의 토큰 교체 또는 `X-User-ID` 위조 | 같은 제한을 적용해 429 |
| 같은 IP의 다른 사용자 | 별도 한도로 백엔드 응답 |
| 누락, 변조, 만료 또는 형식이 잘못된 JWT | 401 |
| 그룹 조회와 health 요청 | 200 |
| 한도를 소진한 뒤 본문을 보내지 않은 요청 | 본문 수신 전 429 |

1요청/초와 burst 5는 이번 검증에 사용한 값이다. 운영 적용 값은 정상 사용자의 실제 요청 빈도를 확인해 정해야 한다.

## 비교 조건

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

병렬 반복 800개는 사용자 800명을 뜻하지 않는다. 한 계정이 동시에 반복하는 요청 수다. 제한 전후에 서버 사양, 서비스 이미지, 데이터와 백엔드 코드는 바꾸지 않았다.

제한 전은 최초 OOM에서 중단했고 제한 후는 5분을 완료했다. 제한 후에는 빠른 429 응답으로 반복 횟수도 늘어나므로 동일한 초당 요청 수를 고정한 비교는 아니다. 전달량 감소율은 두 실행의 최초 90초로 계산했다. 제한 후 전체 5분에는 306건이 백엔드로 전달되고 1,158,253건이 차단됐다. 409는 중복 그룹명 응답이며 그룹 생성 성공을 뜻하지 않는다.

메모리 사용량은 제한 후에도 64MiB 부근까지 올라갔지만 커널과 cgroup의 OOM 기록은 0이었다. 호스트 CPU 평균은 약 92.68%로 여전히 높았다. 이번 결과는 단일 계정 반복 호출에서 5분 동안 OOM을 방지한 검증이며, 장시간 안정성이나 정상 혼합 트래픽의 성능까지 확인한 것은 아니다. 과거 공격의 원본 스크립트와 동시성은 없어 당시 입력 전체를 동일하게 복원했다고 주장하지 않는다.

## 재현 방법

공통 환경은 [loadtest/v1/README.md](https://github.com/100-hours-a-week/KTB4-1st-CLOUD/blob/ba68dfa78d07a239addb5da1f369603459d11faf/loadtest/v1/README.md)를 따른다. `loadtest/v1/attack/`을 두 서버의 `~/attack`으로 복사한다. 요청 생성 서버의 JWT 키를 백엔드와 맞추고, 테스트 대상 서버의 `~/attack/nginx/jwt.secret`에도 같은 키를 준비한다. 키는 Nginx worker만 읽을 수 있게 설정하고 소스에 포함하지 않는다. 테스트에 사용한 Nginx 이미지에는 njs 모듈이 포함돼 있었다.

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

### 분석 원본

최종 비교의 원본은 final project의 `v1-rate-limit/`에 보존했다. `p0/round-3`은 제한 전, `p1/round-3`은 제한 후 실행이다. 대용량 원본과 별도로 이 문서에 결과 집계와 커널 근거를 남겼다.

| 원본 | 내용 |
| --- | --- |
| `p0/round-3/summary.json`, `p1/round-3/summary.json` | 요청 수와 상태별 응답, 자원 지표, OOM 여부 |
| `comparison.json` | 최초 90초의 백엔드 전달량 비교 |
| `p0/round-3/p0-20261012-r3-800vu.kernel.log` | Nginx worker OOM |
| `p1/round-3/after.txt`, `functional.json` | OOM 0과 사용자별 차단 기능 확인 |
| `p1/round-3/applied-nginx.conf`, `applied-group-rate-limit.js` | 실제 적용한 설정과 JWT 검증 코드 |

관련 문서: [[v1 정상 트래픽 부하테스트|Cloud-Dev-v1-Load-Test]]
