# v1 정상 트래픽 부하테스트

운영 환경과 같은 t4g.small(메모리 2GiB)에 v1을 복제해 측정했다. 예상 API 초당 40건과 채팅 목표 300연결을 3분간 유지한 구간에서 API 실패율 0%, 응답 시간 p95 약 34ms를 기록했다. 예상 API 초당 80건과 채팅 목표 600연결로 높이자 Nginx 요청 처리 프로세스가 64MiB 메모리 한도에 도달해 OOM으로 종료됐다.

| 예상 API 요청/초 | 목표 동시 채팅 연결 | API 요청 수 | 실패율    | 응답 시간 p95 | 결과               |
| ----------- | ----------- | -------- | ------ | --------- | ---------------- |
| 약 20건       | 150개        | 3,579건   | 0%     | 40.3ms    | API 기준 충족        |
| 약 40건       | 300개        | 7,217건   | 0%     | 33.5ms    | API 기준 충족        |
| 약 80건       | 600개        | 8,628건   | 52.43% | 67.7초     | Nginx worker OOM |

요청량과 채팅 연결을 함께 늘렸으며 각 단계는 30초 증가 후 3분 유지하도록 설정했다. API 기준은 p95 2초 미만과 실패율 1% 미만이다. 초당 요청 수는 시나리오에서 계산한 예상값이며 채팅 연결 수는 목표값이다.

## 원인 분석

커널 로그에서 Nginx 컨테이너의 사용량과 한도가 모두 64MiB인 상태로 worker가 종료된 것을 확인했다.

```text
memory: usage 65536kB, limit 65536kB, failcnt 508
oom-kill:constraint=CONSTRAINT_MEMCG,...task=nginx,pid=18507
Memory cgroup out of memory: Killed process 18507 (nginx)
```

원본의 cgroup 경로는 Nginx 컨테이너와 일치했다. 따라서 컨테이너 한도에 따른 OOM으로 판단했다.

| 장애 전 관측                                       | 분석                |
| --------------------------------------------- | ----------------- |
| Nginx 메모리 약 61.9MiB / 한도 64MiB, 활성 연결 최대 801개 | 메모리 한도에 근접        |
| 호스트 가용 메모리 최소 약 86.5MiB, 마지막 수집 CPU 약 85%     | 호스트 자원 여유도 적음     |
| Hikari 사용 중 연결 10개, 대기 최대 70개                 | 백엔드 DB 연결 대기 발생   |
| MySQL 연결 12개 / 한도 30개                         | DB 최대 연결 수 소진은 아님 |
| 요청 생성 서버 CPU 최대 약 10.4%, 가용 메모리 5GiB 이상       | 부하 생성기 문제 없음      |

Nginx 로그에서도 일부 요청이 백엔드 응답을 2~3초 기다렸다. 다만 연결 수 증가와 백엔드 대기 중 무엇이 Nginx 메모리를 얼마나 늘렸는지는 확인하지 못했다. Nginx 한도를 조정할 때도 호스트 전체 메모리 사용량을 함께 검증해야 한다.

## 테스트 조건

물건 목록 2회와 상세 3회 조회를 기본 흐름으로 반복하고, 다음 작업을 추가했다. 비율은 이용 흐름 중 해당 작업을 시도하는 비율이다. 

| 작업 | 실행 비율 |
| --- | --- |
| OAuth state 생성 | 10% |
| 신규 사용자 취향 등록 | 1% |
| 교환 요청 후 완료 또는 거절 | 15% |
| 물건 수정 / 삭제 | 5% / 2% |
| 그룹 가입 / 탈퇴 / 생성 | 5% / 1% / 0.5% |

API 요청 사이에는 평균 1초를 기다렸다. 채팅은 별도로 WebSocket 연결을 유지하고 STOMP 메시지를 기본 40초 간격으로 전송했다. 물건 등록, S3 업로드와 이미지 다운로드, AI 요청, 카카오 로그인 전체 과정, 프론트 페이지 로드는 제외했다.

| 환경          | 구성                                                            |
| ----------- | ------------------------------------------------------------- |
| 테스트 대상      | t4g.small, 2 vCPU, 2GiB RAM                                   |
| 요청 생성 서버    | t4g.large, 2 vCPU, 8GiB RAM, k6 2.3.0                         |
| 서비스         | v1.4.0: FE 1.3.0 / BE v1.1.0 / AI 1.0.0                       |
| 컨테이너 메모리 한도 | Nginx 64MiB, BE 1,024MiB, MySQL 384MiB, FE 256MiB, AI 256MiB  |
| 초기 데이터      | 기본 사용자 2,000명, 신규 사용자 1,000명, 그룹 120개, 물건 24,000개, 채팅방 1,000개 |

운영과 분리한 EC2에서 사설 IP로 통신했다. 관측용 Alloy와 exporter를 추가했으므로 실제 자원 사용량까지 운영과 동일한 것은 아니다.

### 결과 해석 참고 사항

- 정상 종료 요약이 없어 Prometheus의 요청 횟수와 응답 시간 분포에서 결과를 복원했다. p95는 분포 기반 추정값이다. 응답 시간의 95%가 해당 값 이내라는 의미다.
- 요청은 이용 흐름 시작 단계로 분류돼 단계 경계를 넘긴 후속 요청도 포함한다. 요청 수를 3분으로 나눠 정확한 시간별 요청률로 사용하지 않는다.
- 일부 중복 생성 409와 이미 삭제한 항목의 404는 예상 응답으로 허용했다.
- 지표 수집이 OOM보다 먼저 중단돼 장애 순간의 모든 자원 상태를 확보하지 못했다. OOM은 EC2 커널 로그로 확인했다.

## 재현 방법

환경 준비와 데이터 초기화는 loadtest/v1/README.md를 따른다. 정상 트래픽 코드는 `normal/k6/`에 있다.

| 실행 옵션 | 동작 |
| --- | --- |
| `PROFILE=smoke` | 이용 흐름 3회와 채팅 목표 10연결로 기본 동작 확인 |
| `PROFILE=step` | 맨 위 표의 요청량과 연결 수를 순서대로 증가. 각 단계 30초 증가 후 3분 유지 |
| `PROFILE=breakpoint` | 20분 동안 예상 API 초당 약 320건과 채팅 목표 2,400연결까지 연속 증가. 이번에는 미실행 |

기본 동작 확인에서는 API 66건의 실패율 0%, p95 316ms, 채팅 왕복 p95 29ms를 기록했다. 아래 명령으로 먼저 기본 동작을 확인하고, 첫 줄을 `PROFILE=step`으로 바꾸면 요청량 증가 테스트를 실행한다. 요청 생성 서버의 Bash 터미널에서 실행한다.

```bash
PROFILE=smoke
cd ~/runner
TESTID="${PROFILE}-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p results
date -u +%FT%TZ > "results/$TESTID.start"
set -o pipefail
K6_SCRIPTS_DIR=../normal/k6 docker compose run --rm --no-deps --interactive=false --name "$TESTID" k6 run \
  -e PROFILE="$PROFILE" -e TESTID="$TESTID" \
  -e MULTIPLIERS="0.5 1 2 3 4" -e STEP_SECONDS=180 \
  --out experimental-prometheus-rw \
  --out "json=/results/$TESTID.metrics.json.gz" \
  main.js 2>&1 | tee "results/$TESTID.log"
K6_EXIT=${PIPESTATUS[0]}
date -u +%FT%TZ > "results/$TESTID.end"
printf '%s\n' "$K6_EXIT" > "results/$TESTID.exitcode"
```

결과 파일은 요청 생성 서버의 `~/runner/results/`에 저장한다. 정상 종료 요약은 `<testid>.txt`와 `<testid>.json`, 콘솔은 `.log`, 지표 포인트는 `.metrics.json.gz`다. Grafana는 README의 SSH 터널로 접속해 실행 ID와 시간 범위를 선택한다.