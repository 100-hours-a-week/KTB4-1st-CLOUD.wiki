# v1 CI 워크플로우 구현 - AI

[2단계. CI(지속적 통합) 파이프라인 설계](Cloud-Design-2nd)에서 정한 CI Trigger를 [KTB4_1st_AI](https://github.com/100-hours-a-week/KTB4_1st_AI) 레포에 실제로 구현한 내용이다.

- 대상 레포: `KTB4_1st_AI` (FastAPI)
- 워크플로우 파일: `ai-pr-check.yml`, `ai-docker-publish.yml`

## 워크플로우 구성

| 파일 | 트리거 | 실행 항목 |
| --- | --- | --- |
| `ai-pr-check.yml` | `feat → dev`, `hotfix → main` PR | Ruff 정적 분석, 빌드 검증(앱 임포트), Docker Image 빌드(push 없음) |
| `ai-docker-publish.yml` | `dev` push(merge) | Docker Image 빌드 + GHCR push (`latest`, `dev-<short SHA>`), dev 이미지 최신 3개만 유지 |
| `ai-docker-publish.yml` | release 태그(`v*.*.*`) push | Docker Image 빌드 + GHCR push (Semantic Version), 배포 이미지 최신 5개만 유지 |

---

## 1) ai-pr-check.yml - PR 검증

```yaml
name: AI CI - PR Check

# Actions 목록에 커밋 메시지 대신 PR 번호/대상 브랜치가 보이도록 지정
run-name: "PR Check #${{ github.event.pull_request.number }} → ${{ github.event.pull_request.base.ref }}"

# feat -> dev PR, hotfix -> main PR: 정적 분석, (단위 테스트 - 테스트 코드 없어 현재 제외), 빌드 검증, Docker Image 빌드(push 없음)
on:
  pull_request:
    branches:
      - dev
      - main

# 동일 PR에 연속 Push 발생 시 진행 중이던 이전 실행 자동 취소
concurrency:
  group: ai-pr-check-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  verify:
    name: 정적 분석 및 빌드 검증
    runs-on: ubuntu-latest
    steps:
      - name: Checkout # 소스 코드 다운로드
        uses: actions/checkout@v7

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.13.13"
          cache: pip

      - name: 의존성 설치
        run: pip install --no-cache-dir -r requirements.txt ruff

      - name: 정적 분석 (Ruff Lint)
        run: ruff check .

      - name: 정적 분석 (Ruff Format)
        run: ruff format --check .

      # 단위 테스트 - 현재 테스트 코드가 없어 생략

      - name: 빌드 검증 (앱 임포트)
        run: python -c "from main import app"

  docker-build:
    name: Docker Image 빌드 (검증용, push 없음)
    needs: verify
    # ARM64 전용 GitHub Hosted 러너 사용
    runs-on: ubuntu-24.04-arm
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Docker Image 빌드 (push 없음)
        uses: docker/build-push-action@v7
        with:
          context: . # 빌드 컨텍스트 경로
          push: false
          tags: ktb4-1st-ai:pr-${{ github.event.pull_request.number }}

```

**세부 결정 사항**

- **실행명(`run-name`)**
	- Actions 실행 목록에는 기본으로 커밋 메시지가 표시되어 어떤 PR의 실행인지 한눈에 구분하기 어렵다. 그래서 `PR Check #10 → dev`처럼 PR 번호와 대상 브랜치가 보이도록 지정한다.
- **정적 분석: Ruff**
	- [협업-가이드-v1](https://github.com/100-hours-a-week/KTB4-1st-wiki/wiki/협업-가이드-v1)에서 FastAPI 파트의 CI 품질 게이트 도구로 지정됨. 별도 설정 파일(`pyproject.toml` 등)은 추가하지 않고 Ruff 기본 룰셋을 그대로 사용한다.
	- 설계 문서(2단계)에서 언급한 "import 정리"는 기본 룰셋에는 포함되지 않지만, 팀이 정식으로 합의하기 전까지는 임의로 프로젝트 설정 파일을 추가하지 않기로 했다.
- **Python 버전 고정(3.13.13)**
- **빌드 단계를 앱 임포트로 대체**
	- Python은 컴파일 단계가 없기 때문에 `python -c "from main import app"`으로 FastAPI 앱이 문법/임포트 오류 없이 로드되는지 확인해 같은 목적(빌드 실패 조기 발견)을 달성한다.
- **단위 테스트 제외**
	- 현재 테스트 코드가 없어 생략
- **PR 단계 Docker 빌드는 push 안 함**
	- PR은 merge가 거절되어 코드가 바뀔 수 있으므로, 빌드 성공 여부만 확인하고 레지스트리에는 올리지 않는다.

---

## 2) ai-docker-publish.yml - 이미지 빌드/푸시

```yaml
name: AI Docker Image Publish

# Actions 목록에 커밋 메시지 대신 트리거한 브랜치/태그가 보이도록 지정
run-name: "Docker Publish: ${{ github.ref_name }} (${{ github.actor }})"

# dev push(merge): Docker Image 빌드 및 GHCR(100-hours-a-week 조직 소속 패키지) Push
#   - latest(로컬 테스트용 포인터), dev-<short SHA>(불변 추적용) 태그
# release tag(v*.*.*) push: 배포용 Docker Image 빌드 및 GHCR Push
#   - main으로 dev/hotfix가 merge된 뒤, 해당 커밋에 Semantic Version 태그(예: v1.0.1)를 push하면 트리거됨
#   - Semantic Version 태그만 이미지 태그로 사용
on:
  push:
    branches:
      - dev
    tags:
      - "v*.*.*"

# 동일 브랜치/태그에 연속 Push 발생 시 진행 중이던 이전 실행 자동 취소
concurrency:
  group: ai-docker-publish-${{ github.ref }} # dev에 push하면 refs/heads/dev, 태그 push하면 refs/tags/v1.0.1
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  # github.repository는 "100-hours-a-week/KTB4_1st_AI" 형태(docker/metadata-action이 images 값을 자동으로 소문자 변환)
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    name: Docker Image 빌드 및 GHCR Push
    # ARM64 전용 GitHub Hosted 러너 사용
    runs-on: ubuntu-24.04-arm
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Login to GHCR
        uses: docker/login-action@v4
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Docker 메타데이터(태그/라벨) 생성
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          # dev          : latest(로컬 테스트용 포인터), dev-<short SHA>(불변 추적용)
          # release tag  : push된 태그(v1.0.1)에서 v를 뗀 Semantic Version을 그대로 태그로 사용
          tags: |
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/dev' }}
            type=sha,format=short,prefix=dev-,enable=${{ github.ref == 'refs/heads/dev' }}
            type=semver,pattern={{version}}
          labels: |
            org.opencontainers.image.authors=${{ github.actor }}

      - name: Docker Image 빌드 및 Push
        id: build-push
        run: |
          set -e

          # 태그 변환
          TAG_ARGS=()
          while IFS= read -r tag; do
            [ -z "$tag" ] && continue
            TAG_ARGS+=(--tag "$tag")
          done <<< "${{ steps.meta.outputs.tags }}"

          # 라벨 변환
          LABEL_ARGS=()
          while IFS= read -r label; do
            [ -z "$label" ] && continue
            LABEL_ARGS+=(--label "$label")
          done <<< "${{ steps.meta.outputs.labels }}"

          # 이미지 빌드 + GHCR push
          # --provenance=false --sbom=false: 이미지 빌드 시 SBOM 생성 및 Provenance 서명 생성을 건너뜀(불필요한 증명서 생성 방지)
          docker buildx build \
            --push \
            --provenance=false \
            --sbom=false \
            "${TAG_ARGS[@]}" \
            "${LABEL_ARGS[@]}" \
            .

      - name: dev 이미지 정리 (최신 3개만 유지)
        if: github.ref == 'refs/heads/dev'
        uses: dataaxiom/ghcr-cleanup-action@d52806a0dc70b430571a37da1fde39733ffd640f # v1
        with:
          package: ktb4_1st_ai # GHCR 패키지명은 소문자만 허용되어 레포명(KTB4_1st_AI)과 다름
          delete-tags: "dev-*"
          keep-n-tagged: 3
          delete-untagged: true

      - name: main 배포 이미지 정리 (최신 5개만 유지)
        if: startsWith(github.ref, 'refs/tags/v')
        uses: dataaxiom/ghcr-cleanup-action@d52806a0dc70b430571a37da1fde39733ffd640f # v1
        with:
          package: ktb4_1st_ai
          delete-tags: "*.*.*"
          keep-n-tagged: 5
          delete-untagged: true

```

**세부 결정 사항**

- **실행명(`run-name`)**: `Docker Publish: dev (홍길동)`, `Docker Publish: v1.0.1 (홍길동)`처럼 트리거한 브랜치/태그와 실행한 사람이 Actions 실행 목록에 보이도록 지정한다.
- **GHCR 인증: `GITHUB_TOKEN`**
  - 워크플로우가 실행될 때마다 GitHub이 자동으로 발급하는 토큰이라 별도 시크릿 등록이나 만료 관리가 필요 없다.
  - 잡의 `permissions`에 `packages: write`를 선언해 이 토큰에 GHCR push 권한을 준다.
  - 이미지는 조직(100-hours-a-week) 소속 패키지로 올라가므로, GHCR 패키지 설정의 **Manage Actions access**에 이 레포가 등록되어 있어야 `GITHUB_TOKEN`으로 push와 정리가 가능하다.
- **dev 태그**: `latest`(로컬 테스트용 포인터), `dev-<short SHA>`(불변 추적용). 설계 문서(2단계) 그대로 유지.
- **main 배포 버전 = Git tag 기반 Semantic Version** (설계 문서 대비 변경된 부분, 아래 "설계 문서와 달라진 점" 참고)
  - `docker/metadata-action`의 `type=semver,pattern={{version}}`이 push된 태그(예: `v1.0.1`)에서 `v` 접두어를 뗀 `1.0.1`을 자동으로 이미지 태그로 추출한다.
  - `v` 접두어를 떼는 이유: Git/GitHub 쪽은 버전 태그에 `v`를 붙이는 게 관례(`v1.0.1`)인 반면, Docker 이미지 태그는 접두어 없이 숫자만 쓰는 게 관례(예: `python:3.13.13`)라, 두 생태계의 차이를 `metadata-action`이 자동으로 맞춰준다.
  - **main으로 병합만 해서는 이미지가 만들어지지 않는다.** 반드시 태그를 push해야 트리거된다.
- **릴리즈 절차** (dev/hotfix → main PR merge 이후)
  1. GitHub 저장소 → Releases → **Draft a new release**
  2. Target: `main`, 새 태그를 `v1.0.1` 형식으로 입력 후 생성
  3. **Publish release** 클릭 → 태그가 push되어 워크플로우가 자동 실행됨
  - CLI로 `git tag`/`git push` 해도 동일하게 동작하지만, GitHub Release 쪽이 CLI 없이 브라우저에서 끝나고 릴리즈 노트도 함께 남아 이 방법을 권장한다.
  - 어떤 자리(MAJOR/MINOR/PATCH)를 올릴지는 설계 문서의 기존 규칙을 그대로 따른다: hotfix는 항상 PATCH, 정기 배포는 그 주 변경 중 영향도가 가장 큰 등급.
- **라벨 작성자 정보**: `github.event.head_commit.author.name` 대신 `github.actor`를 사용한다. Annotated tag를 push하는 이벤트에서는 `head_commit`이 비어 있을 수 있어(GitHub 웹훅 특성), 항상 값이 채워지는 `github.actor`(태그를 push한 사람)로 대체했다.
- **빌드 증명서 생성 끔(`--provenance=false --sbom=false`)**
  - Buildx는 이미지를 push할 때 빌드 출처 증명서(Provenance)를 이미지와 별도의 manifest로 함께 올린다. GHCR에서는 이 manifest가 태그 없는(untagged) 버전으로 따로 쌓여, 이미지 1개를 push해도 패키지 버전이 여러 개로 보인다.
  - 현재 이 증명서를 검증하는 단계가 없으므로 Provenance와 SBOM 생성을 모두 끄고, push 1회당 이미지 1개만 남도록 한다. 아래 이미지 정리 스텝의 개수 계산도 이 전제에 맞춰져 있다.
- **이미지 정리: `dataaxiom/ghcr-cleanup-action`**
  - [2단계 설계의 image 개수 관리 정책](Cloud-Design-2nd)대로 테스트용 dev 이미지는 최신 3개, 롤백용 배포 이미지는 최신 5개만 GHCR에 남긴다. 스텝별 조건은 아래 표와 같다.
  - 두 스텝은 같은 패키지를 대상으로 하지만 정리 대상 태그 패턴이 겹치지 않아, dev 정리가 배포 이미지를 지우거나 그 반대가 되는 일이 없다. `latest`는 항상 가장 최근 dev 이미지를 가리키므로 함께 유지된다.
  - `delete-untagged: true`로 태그가 하나도 남지 않은 이미지(untagged)도 함께 지운다.
  - `package`에는 GHCR 패키지명 `ktb4_1st_ai`를 쓴다. GHCR 패키지명은 소문자만 허용되어 레포명(`KTB4_1st_AI`)을 소문자로 바꾼 이름이다.
  - 서드파티 Action이므로 태그(`v1`) 대신 커밋 SHA로 고정해, 태그가 다른 코드로 옮겨지더라도 검토하지 않은 코드가 실행되지 않게 한다.

| 스텝 | 실행 조건 | 정리 대상 태그 | 유지 개수 |
| --- | --- | --- | --- |
| dev 이미지 정리 | `dev` push | `dev-*` | 최신 3개 |
| main 배포 이미지 정리 | release 태그(`v*.*.*`) push | `*.*.*` (Semantic Version) | 최신 5개 |

---

## 설계 문서(2단계 CI 파이프라인 설계)와 달라진 점

| 항목                           | 설계 문서(2단계)                         | 실제 구현                                         | 사유                                                                                                                                  |
| ---------------------------- | ---------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 단위 테스트 (PR 단계)               | 포함                                 | 제외                                            | 현재 테스트 코드 없음                                                                                                                        |
| `dev → main` PR 전체 테스트 워크플로우 | 포함                                 | 미구현                                           | 현재 테스트 코드 없음                                                                                                                        |
| main 배포 버전 관리                | 명시 안 됨(Semantic Version 태그 사용만 기술) | Git tag(`v*.*.*`) push 기반, GitHub Release로 생성 | 버전을 코드 파일(`package.json`류)로 관리하면 매 배포마다 그 파일을 고치는 PR이 별도로 필요함. Git tag를 단일 진실 공급원으로 삼으면 그 절차가 없어지고, "태그 push = 배포 트리거"로 자연스럽게 분리된다. |
| main push(merge) 트리거         | `main` push(merge) 시 이미지 빌드        | release 태그(`v*.*.*`) push 시 이미지 빌드            | 위 버전 관리 방식 변경에 따른 트리거 변경. main에 병합하는 시점과, 실제로 배포용 이미지를 만드는 시점(태그를 붙이는 시점)을 의도적으로 분리했다.                                              |

## 참고

- [Cloud-Design-2nd](Cloud-Design-2nd) - 2단계 CI 파이프라인 설계 (Trigger, CI Stages, 실패 처리 정책 등 근거)
- [Cloud-Dev-v1-Dockerfile](Cloud-Dev-v1-Dockerfile) - AI Dockerfile 구성
