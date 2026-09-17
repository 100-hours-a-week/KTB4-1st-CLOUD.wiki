# v1 CI 워크플로우 구현 - FE

[2단계. CI(지속적 통합) 파이프라인 설계](Cloud-Design-2nd)에서 정한 CI Trigger를 [KTB4-1st-FE](https://github.com/100-hours-a-week/KTB4-1st-FE) 레포에 실제로 구현한 내용이다.

- 대상 레포: `KTB4-1st-FE`
- 워크플로우 파일: `fe-pr-check.yml`, `fe-docker-publish.yml`

## 워크플로우 구성

| 파일 | 트리거 | 실행 항목 |
| --- | --- | --- |
| `fe-pr-check.yml` | `feat → dev`, `hotfix → main` PR | ESLint 정적 분석, 빌드(`npm run build`), Docker Image 빌드(push 없음) |
| `fe-docker-publish.yml` | `dev` push(merge) | Docker Image 빌드 + GHCR push (`latest`, `dev-<short SHA>`) |
| `fe-docker-publish.yml` | release 태그(`v*.*.*`) push | Docker Image 빌드 + GHCR push (Semantic Version) |

---

## 1) fe-pr-check.yml - PR 검증

```yaml
name: FE CI - PR Check

# feat -> dev PR, hotfix -> main PR: 정적 분석, (단위 테스트 - 테스트 코드 없어 현재 제외), 빌드, Docker Image 빌드(push 없음)
on:
  pull_request:
    branches:
      - dev
      - main
    paths:
      - "ktb_agile_frontend/**"
      - ".github/workflows/fe-pr-check.yml"

# 동일 PR에 연속 Push 발생 시 진행 중이던 이전 실행 자동 취소
concurrency:
  group: fe-pr-check-${{ github.event.pull_request.number }}
  cancel-in-progress: true

defaults:
  run:
    working-directory: ktb_agile_frontend

jobs:
  verify:
    name: 정적 분석 및 빌드
    runs-on: ubuntu-latest
    steps:
      - name: Checkout # 소스 코드 다운로드
        uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24.21.0"
          cache: npm
          cache-dependency-path: ktb_agile_frontend/package-lock.json

      - name: 의존성 설치
        run: npm ci

      - name: 정적 분석 (ESLint)
        run: npm run lint

      # 단위 테스트 - 현재 테스트 코드가 없어 생략

      - name: 빌드
        run: npm run build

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
          context: ktb_agile_frontend # 빌드 컨텍스트 경로
          push: false
          tags: ktb4-1st-fe:pr-${{ github.event.pull_request.number }}

```

**세부 결정 사항**

- **정적 분석: ESLint** — [협업-가이드-v1](https://github.com/100-hours-a-week/KTB4-1st-wiki/wiki/협업-가이드-v1)에서 Next.js 파트의 CI 품질 게이트 도구로 지정됨
- **빌드**: `npm run build`
- **단위 테스트 제외** - 현재 테스트 코드가 없어 생략
- **PR 단계 Docker 빌드는 push 안 함** - PR은 merge가 거절되어 코드가 바뀔 수 있으므로, 빌드 성공 여부만 확인하고 레지스트리에는 올리지 않음

---

## 2) fe-docker-publish.yml - 이미지 빌드/푸시

```yaml
name: FE Docker Image Publish

# dev push(merge): Docker Image 빌드 및 GHCR(100-hours-a-week 조직 소속 패키지) Push
#   - latest(로컬 테스트용 포인터), dev-<short SHA>(불변 추적용) 태그
# release tag(v*.*.*) push: 배포용 Docker Image 빌드 및 GHCR Push
#   - main으로 dev/hotfix가 merge된 뒤, 릴리즈 담당자가 해당 커밋에 Semantic Version 태그(예: v1.0.1)를 push하면 트리거됨
#   - Semantic Version 태그(v 접두어 제외)만 이미지 태그로 사용
on:
  push:
    branches:
      - dev
    tags:
      - "v*.*.*"
    paths:
      - "ktb_agile_frontend/**"
      - ".github/workflows/fe-docker-publish.yml"

# 동일 브랜치/태그에 연속 Push 발생 시 진행 중이던 이전 실행 자동 취소
concurrency:
  group: fe-docker-publish-${{ github.ref }} # dev에 push하면 refs/heads/dev, 태그 push하면 refs/tags/v1.0.1
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  # github.repository는 "100-hours-a-week/KTB4-1st-FE" 형태(docker/metadata-action이 images 값을 자동으로 소문자 변환)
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
          password: ${{ secrets.GHCR_TOKEN }}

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
          docker buildx build \
            --push \
            "${TAG_ARGS[@]}" \
            "${LABEL_ARGS[@]}" \
            ./ktb_agile_frontend

```

**세부 결정 사항**

- **dev 태그**: `latest`(로컬 테스트용 포인터), `dev-<short SHA>`(불변 추적용)
- **main 배포 버전 = Git tag 기반 Semantic Version**
	- 처음에는 `package.json`의 `version` 값을 읽어 태그로 쓰는 방식으로 구현했었으나, AI 레포와 버전 관리 방식을 통일하기 위해 Git tag(`v*.*.*`) push 기준으로 변경했다. (아래 "설계 문서와 달라진 점" 참고)
	- `docker/metadata-action`의 `type=semver,pattern={{version}}`이 push된 태그(예: `v1.0.1`)에서 `v` 접두어를 뗀 `1.0.1`을 자동으로 이미지 태그로 추출
	- **main으로 병합만 해서는 이미지가 만들어지지 않는다.** 반드시 태그를 push해야 트리거된다.
- **릴리즈 절차** (dev/hotfix → main PR merge 이후)
	1. GitHub 저장소 → Releases → **Create a new release**
	2. Target: `main`, 새 태그를 `v1.0.1` 형식으로 입력 후 생성
	3. **Publish release** 클릭 → 태그가 push되어 워크플로우가 자동 실행됨
	- CLI로 `git tag`/`git push` 해도 동일하게 동작하지만, GitHub Release 쪽이 CLI 없이 브라우저에서 끝나고 릴리즈 노트도 함께 남아 이 방법을 사용하기로 결정함
- **라벨 작성자 정보** - `github.event.head_commit.author.name` 대신 `github.actor`를 사용
	- Annotated tag를 push하는 이벤트에서는 `head_commit`이 비어 있을 수 있어(GitHub 웹훅 특성), 항상 값이 채워지는 `github.actor`(태그를 push한 사람)로 대체

---

## 설계 문서(2단계 CI 파이프라인 설계)와 달라진 점

| 항목                           | 설계 문서(2단계)                         | 실제 구현                                         | 사유                                                                                                                                                                     |
| ---------------------------- | ---------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 단위 테스트 (PR 단계)               | 포함                                 | 제외                                            | 현재 테스트 코드 없음                                                                                                                                                           |
| `dev → main` PR 전체 테스트 워크플로우 | 포함                                 | 미구현                                           | 현재 테스트 코드 없음                                                                                                                                                           |
| main 배포 버전 관리                | 명시 안 됨(Semantic Version 태그 사용만 기술) | Git tag(`v*.*.*`) push 기반, GitHub Release로 생성 | 최초 구현은 `package.json` 버전 방식이었으나, 버전을 코드 파일로 관리하면 매 배포마다 그 파일을 고치는 PR이 별도로 필요함. Git tag를 단일 진실 공급원으로 삼으면 그 절차가 없어지고, "태그 push = 배포 트리거"로 자연스럽게 분리된다. AI 레포와 동일한 방식으로 통일 |
| main push(merge) 트리거         | `main` push(merge) 시 이미지 빌드        | release 태그(`v*.*.*`) push 시 이미지 빌드            | 위 버전 관리 방식 변경에 따른 트리거 변경                                                                                                                                               |

## 참고

- [Cloud-Design-2nd](Cloud-Design-2nd) — 2단계 CI 파이프라인 설계 (Trigger, CI Stages, 실패 처리 정책 등 근거)
- [Cloud-Dev-v1-Dockerfile](Cloud-Dev-v1-Dockerfile) — Frontend Dockerfile 구성
