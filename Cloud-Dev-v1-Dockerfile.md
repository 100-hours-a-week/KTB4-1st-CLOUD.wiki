# 애플리케이션 Docker Image 구성

## 서비스별 Dockerfile 구조

| 서비스 | 런타임 | 빌드 전략 | 헬스체크 | 포트 |
| :-- | :-- | :-- | :-- | :-- |
| Backend | Spring Boot (Gradle, Java 21) | 멀티스테이지 (gradle 빌드 → JRE 런타임) | `/actuator/health` | 8080 |
| Frontend | Next.js (App Router) | 멀티스테이지 (node 빌드 → node 런타임, `next start`) | `/api/health` | 3000 |
| AI | FastAPI (Python 3.12-slim) | 단일 스테이지 | `/health` | 8000 |

- 더미 앱은 헬스체크 엔드포인트만 제공하고 비즈니스 로직은 없음
	- 추후 코드가 완성되면 코드만 넣어 Docker Image로 빌드할 수 있어야 함

## Dockerfile 공통 요구사항

- linux/arm64 (AWS EC2 t4g.medium)
	- 팀원 모두 Mac(arm64)를 사용하므로 로컬, 운영 환경 모두 arm64만 필요함
	- Github Actions 러너
		- Github Actions Runner는 기본적으로 x86(amd64)
		- ARM용 이미지를 빌드하기 위해서는 ARM 러너를 따로 사용하거나 QEMU buildx로 크로스 빌드 필요(네이티브 빌드에 비해 느림)
		- 따라서 Github Actions에서 runs on으로 네이티브 arm64 러너를 사용해 빌드한다
- 실제 코드가 나중에 들어와도 변경 없이 빌드할 수 있어야 함
- ~~레이어 캐싱~~
- 환경 변수는 런타임에 주입
	- NEXT.js의 NEXT_PUBLIC_ 제외
- ~~보안 설정~~
	- non root 유저 실행
- ~~종료 처리~~
	- 새 버전 배포시 진행 중인 요청을 마무리하고 종료(graceful shutdown)
- HEALTHCHECK은 docker compose에서 관리해, 어느 쪽이 롤백의 트리거가 되었는지 추적하기 쉽도록 한다.

## 프론트엔드 Dockerfile

```Dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY . .

RUN npm install
RUN npm run build

FROM node:22-alpine AS runner

WORKDIR /app

ENV HOSTNAME=0.0.0.0

COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

- 이미지 크기를 줄이기 위해, NextJS의 standalone 모드와 멀티 스테이지 빌드를 사용한다.

## AI Dockerfile

```Dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- pip 캐시를 이미지에 저장하지 않기 위해 `--no-cache-dir`로 install한다.

