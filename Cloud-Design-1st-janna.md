# 목표
- 작은 비용과 운영 복잡도로 서비스를 빠르게 출시할 수 있는 환경 구축
- EC2를 몇 대 사용할 거야?
- 어떤 애플리케이션을 컨테이너화할 거야?
- 단순 구성을 선택함으로써 어떤 기술 부채를 감수했어?
- 과연 서비스 규모에 맞는 적절한 아키텍처일까?

---

# 서비스 규모

| 항목                  | v1                                                                   | v2                                     | v3                         |
| :------------------ | :------------------------------------------------------------------- | :------------------------------------- | :------------------------- |
| **타겟 유저**           | KTB 교육생 (20대 중반-30대 초반)                                              | 대학교 기숙사생, 1인 가구                        | 상태가 좋지만 불필요한 물품이 있는 한국 거주자 |
| **SOM(목표 시장)**      | 30명                                                                  | 100만 명                                 | 500만 명                     |
| **MAU**             | 30명                                                                  | 100만 명                                 | 500만 명                     |
| **DAU**             | 30명                                                                  | 25만 명                                  | 125만 명                     |
| **Peak 동시 사용자**     | 20명                                                                  | 12,500                                 | 62,500                     |
| **체류 시간**           | 180초                                                                 | 300초                                   | 600초                       |
| **세션 평균 요청수**       | 27                                                                   | 11                                     | 14.23                      |
| **세션 초당 요청수**       | 0.15                                                                 | 0.04                                   | 0.02                       |
| **Peak RPS**        | 3                                                                    | 500                                    | 1,250                      |
| **트래픽 집중 시간**       | 평일 쉬는 시간(9:00-18:00 중 매시 50분부터 정각 사이)<br>19-21시<br>점심시간(11:50-13:00) | 19-21시                                 | -                          |
| **트래픽/자원 사용량 큰 기능** | 이미지 업로드                                                              | v1 동일 + 스마트 검색<br>물품 등록 검증 시 AI API 호출 | v2 동일 + 채팅 시뮬레이션           |

### Peak RPS 계산법
1. user flow의 요청 수 계산
2. 세션 별 user flow 확률을 설정해 세션별 요청 수 계산
3. 세션 RPS를 Peak 동시 사용자와 곱해 Peak 시간의 RPS 산정

### 핵심 User Flow
> 요청 횟수는 조회할 물품 개수, 채팅 횟수 등에 따라 다르기에 흐름을 직접 작성해보며 산정했다.

1. 디스코드 링크 진입 및 회원, 그룹 가입 => 요청 5
2. [애자1] 팀원들이 등록한 간식 확인 => 요청 6
3. 본인 물품 1개 등록 교환 요청 => 요청 2
4. 채팅으로 교환 시간 및 위치 조율 => 요청 11
5. 교육장 내부에서 직거래 => 요청 2(완료 처리)

---

# 서버 구성요소_현시점 AI/풀스택 팀원분들이 필요로 하는 요소
- SpringBoot(Backend) 1
- React(Frontend_CSR) 1
- MySQL(RDBMS) 1
- MongoDB(NoSQL) 1
- FastAPI(AI server) 1
- Redis(Cache) 1

### 배포 빈도
- 매주 월요일 오전 10시

---

## 배포 방식

우리는 자체적인 서버를 구축할 인력도, 비용도 없으니까 클라우드 서비스(IaaS)를 사용한다.

### 클라우드 서비스
<details>
<summary>서비스 종류</summary>
<div markdown="1">

- AWS
  - 시장의 선두주자로, 점유율(약 40%)도 가장 높아 레퍼런스가 많다.
  - IAM 권한 등 세밀한 설정 커스텀이 가능하지만, 이로 인해 진입 장벽이 높고 비용 예측이 복잡하다.
  - 수백 개에 달하는 다양한 서비스를 제공하지만, 비용 대비 꼭 필요한 서비스인지 면밀히 검토해야 한다.
  - 1개월쯤 전에 클라우드 현직자 특강에서 "3사 모두 99.9% 이상의 가용성을 보장한다지만, 실제 사용을 하다보면 AWS가 훨씬 가용성이 높다"는 이야기를 들었는데 관련 자료를 찾지는 못해서 AWS를 사용하는 이유로 꼽기는 부족하다.
- Azure
  - 시장 점유율(약 20%) 2위로, Microsoft의 서비스들과 호환성이 훌륭하다.
  - 플랫폼이나 문서가 복잡해서 진입장벽이 있다.
- GCP
  - 시장 점유율(약 10%) 3위로, 구글의 기술(K8s, Google API 등)들과 호환성이 훌륭하다.
  - 다른 서비스에 비해 약간 저렴한 편이지만, 서비스 선택폭이 좁다.
  - 데이터 분석이나 AI 분야(TensorFlow, Vertex AI)를 주력으로 삼고 있다.
  - v2부터는 우리 서비스의 AI를 API 호출에서 모델 서빙 방식으로 전환하는 방식을 고려하고 있어서 가성비 측면에서 GCP도 고려해볼 만하다.

</div>
</details>

1. 지금 우리는 작은 비용과 운영 복잡도로 빨리 구축하는 게 목표다.
2. 뭘 선택하든 DAU가 30명이고 최대 100명의 유저가 있다고 해도 인스턴스 1~2대면 충분하다.
3. 우리팀 클라우드 인원이 두 명인데, 두 명 다 AWS만 사용 경험이 있다.
4. 현재로서 체감할 수 있는 AWS와 Azure, GCP에서 사용하게 될 서비스의 차이가 크지 않고, 비용도 현재 필요한 구성이면 거의 차이가 없다.
5. 빠르게 구축하기 위해 익숙하고 레퍼런스가 많은 AWS를 사용한다.

### FE 배포도 AWS에서 해야 할까?

<details>
<summary>FE 배포 방식</summary>
<div markdown="1">

- EC2 Nginx
  - 특징
    - EC2 디스크에 저장된 빌드 파일을 Nginx 프로세스가 읽어서 HTTP 응답
    - 비용: EC2 인스턴스 비용(유료 자원 소모)
    - 캐싱 및 속도: EC2 리전에 의존
    - SSL/TLS 인증서: 인증서를 Nginx에 직접 세팅하고 주기적 갱신 필요
    - CI/CD: EC2로 빌드 파일 전송
    - SSR: Node.js 컨테이너 추가
  - 단점
    - 배포 시 EC2에 파일을 전송하는 작업 필요
    - 사용자가 늘어나면 FE 정적 파일 전송이 EC2 인스턴스의 네트워크 대역폭을 사용해서 BE API 응답 속도에 악영향
    - 인스턴스에 문제가 생기면 FE 화면도 노출되지 않아 점검 중 안내 등 불가
- AWS S3 + CloudFront
  - 특징
    - S3 버킷에 빌드 파일 업로드 후 CloudFront 엣지 캐싱
    - 비용: 거의 무료(프리티어 1TB/월)
    - 캐싱 및 속도: 글로벌 로케이션 캐싱, 빠름
    - SSL/TLS 인증서: AWS ACM으로 관리(자동 갱신)
    - CI/CD: S3로 sync 후 캐시 무효화
    - SSR: Lambda 추가
  - 단점
    - 배포 시 S3에 파일을 전송하는 작업 필요
    - S3 버킷 정책 관리
- Vercel
  - 특징
    - Git Push 시 자동 빌드 및 글로벌 Edge Network 배포
    - 비용: Hobby(개인/학습용) 티어 100GB/월 무료, 상업적 이용 시 유료
    - 캐싱 및 속도: 글로벌 엣지 네트워크 기본 탑재, 빠름
    - SSL/TLS 인증서: 도메인 연결 시 자동 발급 및 갱신
    - CI/CD: GitHub 레포 연동하면 끝
    - SSR: 지원
  - 단점
    - 상업적 프로젝트나 팀 프로젝트(GitHub Organization)는 비용 발생
    - 월간 대역폭 100GB 초과 시 서비스 일시 정지
- Github Pages
  - 특징
    - GitHub 레포의 특정 브랜치/정적 파일 호스팅
    - 비용: 100GB/월 무료
    - 캐싱 및 속도: 글로벌 CDN이 탑재되어 있으나 설정 제약이 있어 보통 수준
    - SSL/TLS 인증서: 자동 발급 및 갱신
    - CI/CD: GitHub Actions 템플릿 제공
    - SSR: 미지원
  - 단점
    - SPA 라우팅 주소로 직접 접근하거나 새로고침 시 404 에러 발생 위험으로 우회 설정 필요
    - 월간 대역폭 100GB 초과 시 서비스 일시 정지
    - 저장소가 public이어야 하며 private 저장소 배포는 유료 플랜 필요

</div>
</details>

1. 지금 1차 배포에서는 유저가 30~100명이라 월간 대역폭 100GB에 미치지 않을 것이기에 토큰 한도는 고려하지 않아도 된다.
2. 저장소는 public이지만, 팀 프로젝트(organization)이기 때문에 vercel은 추가 비용이 발생하기에 탈락이다.
3. GitHub Pages는 404 우회 설정이 필요한 점에서 복잡도가 증가하는데, 편의성도 있지만 복잡도가 더 클 것으로 판단해서 탈락이다.
4. CloudFront는 최대 장점이 글로벌 캐싱인데, [바꾸까]는 국내 거주자만 사용할 서비스이기 때문에 필요 없다.
5. 따라서 CloudFront와 Nginx는 현재 규모에서 크게 차이가 없다고 판단했다.
6. 다만, S3 버킷 정책을 FE 배포만을 위해 따로 관리하는 것보다는 Docker Compose로 다른 구성 요소들과 묶어서 한 번에 관리하는 게 더 편리하고 구조를 이해하기 쉬울 것이다.
7. 결론적으로 Nginx 당첨

---

## EC2 인스턴스 구성

1차 배포에서는 FastAPI가 AI 모델을 직접 다루지 않고 외부 API 중계 역할만 수행한다.

사용자도 교육장 내부 인원으로 한정되기 때문에 트래픽 급증 등 돌발 상황이 발생할 확률이 0에 수렴한다.

따라서 최소한의 비용과 빠른 배포를 위해 1대의 인스턴스에 모든 요소를 구성한다.

### 이때 어떤 문제가 발생할 수 있을까?

* **리눅스 커널의 OOM Killer가 FastAPI 또는 SpringBoot에서 메모리 누수가 발생했는데, 메모리를 많이 쓰고 있던 MySQL을 종료**
  * 모든 요소를 컨테이너화하여 독립적으로 메모리를 사용하도록 제한하고 최대 사용 한도 지정
* **CPU 경합이 발생하여 컨테이너 간 Context Switching 오버헤드로 인해 전체 서비스 지연**
  * 1차 배포 타겟은 한정적이라 발생 확률이 낮고, 기획 특성 상 수초 이내의 일시적 지연은 허용 가능
* **모든 구성 요소의 로그가 쌓여 디스크 용량이 고갈되고, DB 쓰기 작업 중단으로 전체 시스템 중단**
  * S3, CloudWatch 등 외부 로그 저장소 활용



---

## 각 컨테이너에 요구되는 최소 메모리

DAU가 30이기에 일반적인 운영 환경 기준이 아닌, 기본 구동이 가능한 수준으로 비용 최적화<br>
=> 메모리 관련 설정값(JVM 힙, 최대 Connection 등) 튜닝 필요<br>
=> FE, BE, AI 개발 결과물에 따라 조정이 필요할 수 있다.
* **Nginx: 50MB**
  * 워커 프로세스 1개 메모리 10MB 내외 예상


* **Redis: 128MB**
  * 캐시 메모리 크기 10MB 내외 예상
  * BE의 Redis 활용 범위가 미정인 관계로 여유 있게 산정


* **MySQL: 256MB**
  * BufferPool 축소, 최대 Connection 제한 등 설정으로 220MB 선에서 부팅 예상


* **MongoDB: 512MB**
  * WiredTiger 엔진의 내부 캐시 하한선이 216MB
  * 캐시 외에 엔진 바이너리와 스택, 연결 메모리가 추가되어 실제 약 500MB까지 점유
  * 강제로 축소할 수도 있지만, 리눅스 Swap 메모리 설정을 고려하는 등 OOM Kill을 방지하는 복잡도가 증가하기에 안정적으로 최소 512MB 확보


* **FastAPI: 512MB**
  * 외부 API 호출 전용 서버이기 때문에 충분할 것으로 예상


* **SpringBoot: 1GB**
  * JVM 힙, metaspace, TreadPool 등 축소 시 충분할 것으로 예상

* Certbot: 128MB
  * 상시 구동되지 않고, SSL 인증서 갱신을 위해 60일 주기로 실행될 임시 컨테이너

---

## 인스턴스 비용 산정

* [AWS Pricing Calculator: calculator.aws](https://calculator.aws/#/addService)

각 컨테이너의 최소 메모리의 합은 약 2.5GB이고, OS 커널과 Docker 데몬 오버헤드를 고려하면 3GB가 조금 안 될 거 같다.

SpringBoot, FastAPI 컨테이너의 사용량을 넉넉하게 산정했기 때문에 Swap 메모리를 활용하면 2GiB RAM으로도 구동이 가능할 거 같다.

* `t4g.small`, `t3a.small`, `t3.small`

Swap 설정 없이 넉넉히 운영하려면 4GiB RAM을 사용한다.

* `t4g.medium`, `t3a.medium`, `t3.medium`

가장 대표적인 차이는 제조사(AWS, AMD, Intel)이고, 굳이 x86 프로세서를 고수하며 비용을 더 지불할 이유가 없다.<br>
=> t4g.small 또는 t4g.medium 선택

| 유형 | small 가격(서울 리전)/월 | medium 가격(서울 리전)/월 | 특징 |
| :--- | :--- | :--- | :--- |
| t4g | 15.18$ | 30.37$ | ARM 프로세서로, x86 전용 C-extension 모듈 사용 불가 |
| t3a | 17.08$ | 34.16$ | x86 전용 라이브러리 등이 필요한 경우, t3보다 10% 저렴 |
| t3 | 18.98$ | 37.96$ | Intel CPU에 최적화된 연산 모듈이 필요한 게 아니면 가성비가 안 좋아서 굳이 선택할 이유 없음 |

small과 medium을 현재 상황에서 명확히 결정하기에는 개발 팀원들의 산출물에 따라 달라질 거 같아 무리가 있다.
또한 빠른 배포가 목표이며, 비용 차이가 두 배라고 해도 월 2만원 정도의 금액이라 치명적이지 않다.
설계 단계에 산출물이 없는 상태에서 각 컨테이너를 임시로 가정하고 직접 튜닝을 해서 테스트하기에는 시간적, 비용적으로 효율적이지 않다.

1. t4g.medium이 swap 메모리 설정이나 컨테이너 튜닝이 크게 필요하지 않아서 우선적으로 선택한다.
2. 팀원들이 medium에서 동작을 테스트하고 개발하는 동안, 메모리 절약을 위해 튜닝한 모든 컨테이너가 small에서 무리 없이 동작하는지 확인한다.
3. CI/CD 시 무중단 배포를 할 경우 일시적으로 메모리가 2배로 필요할 수 있기 때문에 필요시 이 부분도 확인한다.
4. 검증을 성공적으로 마친 경우 t4g.medium에서 t4g.small로 전환한다.

---

# 전체 아키텍처
추가로 필요한 구성
- CI/CD 도구
  - 애플리케이션 코드 저장소를 GitHub으로 사용 중이다.<br>
=> 별도 서버 구축이 불필요하며 추가 비용이 없는 GitHub Actions를 사용한다.
- 외부 스토리지
  - 유저가 물품 등록 시 사진을 첨부하기 위해 이미지 파일을 저장할 저장소가 필요하다.<br>
=> 데이터 증가 시 유연한 확장이 가능하며, 사용한 만큼만 비용을 청구하여 경제적인 Amazon S3를 사용한다.

---

# Docker Compose 기반 배포 구조
1대의 EC2 인스턴스에 여러 컨테이너를 다룰 때는 Docker Compose를 활용하면 선언적으로 배포/운영할 수 있다.<br>
=> 구성 요소들의 전반적인 배포 환경을 한 개의 파일에서 확인할 수 있고, 일관적으로 배포할 수 있다.
<details>
<summary> EBS 마운트 </summary>
<div markdown="1">

EBS 마운트 경로 `/var/lib/docker/volumes/`로 지정<br>
=> Docker 엔진이 하위 스토리지 자동 생성<br>
=> 컨테이너 실행 시 내부 UID에 맞춰 디렉터리 권한 자동 설정

</div>
</details>

<details>
<summary> docker-compose.yml </summary>
<div markdown="2">

```
services:
  # 메인 DB
  mysql:
    image: mysql:8.4
    container_name: mysql
    restart: unless-stopped
    # dirty page 디스크 플러시를 위한 대기 시간 확보
    stop_grace_period: 1m
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      TZ: Asia/Seoul
    # 256MB 환경 구동을 위한 메모리 다이어트 옵션 전달
    command:
      - --innodb-buffer-pool-size=128M
      - --performance-schema=OFF
      - --max-connections=30
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    volumes:
      - mysql-data:/var/lib/mysql
    deploy:
      resources:
        limits:
          memory: 384M # 256MB 목표이나 구동 시 버퍼 고려해 384MB 하드 리밋
    healthcheck:
      # 포트 오픈 여부가 아닌 실제 쿼리 응답 여부 검증
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    logging: &default-logging
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - backend-net

  # 채팅 DB
  mongodb:
    image: mongo:7.0
    container_name: mongodb
    restart: unless-stopped
    stop_grace_period: 30s
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      TZ: Asia/Seoul
    # WiredTiger 캐시를 256MB로 명시적 제한하여 OOM Crash 방지
    command: ["mongod", "--wiredTigerCacheSizeGB", "0.25"]
    volumes:
      - mongo-data:/data/db
    deploy:
      resources:
        limits:
          memory: 512M
    healthcheck:
      test: ["CMD-SHELL", "mongosh --eval 'db.adminCommand(\"ping\")' --quiet"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
    logging: *default-logging
    networks:
      - backend-net

  # 세션 관리 및 응답 캐싱
  redis:
    image: redis:7.2-alpine
    container_name: redis
    restart: unless-stopped
    command: >
      redis-server
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 96mb
      --maxmemory-policy allkeys-lru
    deploy:
      resources:
        limits:
          memory: 128M
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 5s
      timeout: 3s
      retries: 3
      start_period: 5s
    logging: *default-logging
    networks:
      - backend-net

  # AI 중계 서버
  fastapi:
    image: ${FASTAPI_IMAGE} # GitHub Actions에서 빌드/푸시한 이미지 태그
    container_name: fastapi
    restart: unless-stopped
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
      - TZ=Asia/Seoul
    deploy:
      resources:
        limits:
          memory: 512M
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging: *default-logging
    networks:
      - backend-net

  # 핵심 비즈니스 로직 API 서버
  springboot:
    image: ${SPRINGBOOT_IMAGE}
    container_name: springboot
    restart: unless-stopped
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/${MYSQL_DATABASE}?useSSL=false&allowPublicKeyRetrieval=true
      - SPRING_DATASOURCE_USERNAME=${MYSQL_USER}
      - SPRING_DATASOURCE_PASSWORD=${MYSQL_PASSWORD}
      - SPRING_DATA_MONGODB_URI=mongodb://${MONGO_INITDB_ROOT_USERNAME}:${MONGO_INITDB_ROOT_PASSWORD}@mongodb:27017/${MONGO_DATABASE}?authSource=admin
      - SPRING_DATA_REDIS_HOST=redis
      - SPRING_DATA_REDIS_PORT=6379
      - SPRING_DATA_REDIS_PASSWORD=${REDIS_PASSWORD}
      - FASTAPI_BASE_URL=http://fastapi:8000
      - TZ=Asia/Seoul
      # JVM 힙 메모리를 512MB로 제한하고 GC 오버헤드를 줄이기 위한 옵션
      - JAVA_OPTS=-Xms256m -Xmx512m -XX:MaxMetaspaceSize=192m
    depends_on:
      mysql:
        condition: service_healthy # MySQL 핑 응답 확인 후 구동 시작
      mongodb:
        condition: service_healthy
      redis:
        condition: service_healthy
      fastapi:
        condition: service_healthy
    deploy:
      resources:
        limits:
          memory: 1024M
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8080/actuator/health || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 40s # Spring Boot JVM 부팅 시간을 감안한 유예시간
    logging: *default-logging
    networks:
      - backend-net
      - frontend-net

  # Reverse Proxy & Static Web Server
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - certbot-certs:/etc/letsencrypt:ro # 발급된 인증서
      - certbot-challenge:/var/www/certbot:ro # Let's Encrypt 검증 파일
    depends_on:
      springboot:
        condition: service_healthy # 백엔드 기동 완료 후 라우팅 오픈
    deploy:
      resources:
        limits:
          memory: 64M
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost/ || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 3
    logging: *default-logging
    networks:
      - frontend-net

  certbot:
    image: certbot/certbot:latest
    container_name: certbot
    profiles: ["tools"] # 상시 구동할 필요가 없기 때문에 명시적으로 호출할 때만 동작
    volumes:
      - certbot-certs:/etc/letsencrypt:rw
      - certbot-challenge:/var/www/certbot:rw

# 네트워크 분리: DB/캐시는 외부에 노출되지 않도록 완전 격리
networks:
  backend-net:
    driver: bridge
  frontend-net:
    driver: bridge

volumes:
  mysql-data:
  mongo-data:
  certbot-certs:
  certbot-challenge:
```
</div>
</details>