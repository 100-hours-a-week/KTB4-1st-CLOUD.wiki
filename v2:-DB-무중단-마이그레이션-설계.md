# 개요
목표: v2로 DB 아키텍처를 전환하며 현재 운영 중인 서비스에 영향을 최소화하고, 사용자 경험을 해치지 않도록 **무중단 마이그레이션**을 진행한다.

## v1(기존)
> 단일 EC2 인스턴스(모든 운영 컨테이너 공존) 내부 컨테이너(MySQL) + EBS 볼륨<br>

### 기존 구조의 문제점
- 단일 장애점(SPOF) 및 무중단 운영 불가
  - WAS, MySQL, MongoDB, Redis가 단일 OS 커널과 호스트 자원을 공유한다.
  - OOM Killer, 커널 패닉, 인스턴스 장애 발생 시 서비스 전체가 중단될 수 있다.
  - 정기 배포 및 DB 유지보수 시 다운타임이 불가피하다.
- 단일 EBS 디스크 I/O 경합 및 처리량 병목
  - MySQL, MongoDB, Redis, 애플리케이션 로그가 단일 EBS(gp2/gp3) 볼륨의 IOPS와 대역폭을 공유한다.
  - 특정 데이터베이스의 쓰기 트래픽이 증가하면 디스크 I/O 경합으로 인해 핵심 거래/인증 관련 MySQL 트랜잭션까지 Commit 지연 및 Lock Timeout 에러를 유발한다.
- 비현실적인 메모리 설정에 따른 Buffer Pool 잠식
  - 기존 buffer-pool-size=128M는 활성 데이터셋(Working Set)을 유지하기에 부족하다.
  - 대량의 채팅 텍스트가 MySQL에 저장될 경우 인덱스 B-Tree 분할과 함께 유저/물품 엔티티 캐시를 지속적으로 밀어내는 버퍼 풀 오염(Buffer Pool Churn)이 발생한다.
- 커넥션 고갈 위험
  - max-connections=30 설정은 향후 WAS 다중화 환경을 감당하지 못해, 피크 트래픽 발생 시 커넥션 획득 실패 및 요청 지연을 야기한다.
- 재해 복구 및 백업의 신뢰성 부재
  - 스케줄러 기반의 수동 덤프 방식은 백업 실행 시 순간적인 락 경합을 유발한다.
  - 장애 발생 시 특정 시점 복구(PITR)가 불가능하여 직전 트랜잭션 유실 위험이 크다.

<br>

## v2(목표)
> RDS Multi-AZ MySQL + MongoDB Atlas

### 개선 사항
- 스토리지 및 I/O 물리 격리
  - RDBMS(거래/유저)와 NoSQL(채팅), 캐시(세션/웹소켓)를 물리적으로 분리된 인프라로 격리하여 디스크 I/O 경합을 차단한다.
  - MySQL 전용 gp3 볼륨(기본 3,000 IOPS, 125 MB/s)을 통해 트랜잭션 지연을 1~2ms 수준으로 안정화한다.
- RDS Multi-AZ 동기식 복제를 통한 고가용성(HA) 확보
  - 주 인스턴스(Primary) 장애 발생 시 관리자의 수동 개입 없이 60초 이내에 예비 인스턴스(Standby)로 DNS 기반 자동 장애 조치(Auto-Failover)가 완료되어 단일 장애점을 제거한다.
- 버퍼 풀 Hit Ratio 극대화 및 도메인 집중
  - 가변 길이 텍스트 기반의 고빈도 쓰기(Append-only) 작업인 채팅 데이터를 MongoDB로 이전함으로써, MySQL Buffer Pool(2.8GB)을 핵심 도메인(trade, item, user)의 인덱스 및 데이터 페이지 캐싱에 온전히 집중시켜 99% 이상의 메모리 적중률을 유지한다.
- HikariCP와 연계된 안전 커넥션 풀 확보
  - max_connections를 100으로 증설한다.
  - 무중단 롤링 배포 시 구/신버전 WAS 컨테이너가 공존하는 오버랩 구간(최대 40개 커넥션)과 AWS RDS 백그라운드 헬스체크 데몬 슬롯을 안전하게 수용한다.
- 관리형 백업 체계(PITR) 도입
  - AWS RDS의 지속적 트랜잭션 로그 백업을 통해 원하는 특정 시점(초 단위)으로 즉시 인스턴스를 복원할 수 있는 복구 체계를 구축한다.
- DB 시스템 운영 공수 최소화
  - 복잡한 Replica Set 구성, 엔진 버전 마이너 패치, 스토리지 자동 확장을 클라우드 관리형 서비스에 위임하여 핵심 비즈니스 개발에 집중한다.
  - 인프라 운영 부담을 줄이되, 모니터링/복구/보안 설정은 별도로 검증한다.

<details>
<summary> MongoDB Replica Set 도입 이유  </summary>

### 동작 원리
1. 데이터 복제
   - 클라이언트의 모든 쓰기 요청은 Primary 노드에서만 처리된다.
   - Primary는 데이터 변경 내역을 Operations Log(oplog)에 기록한다.
   - Secondary 노드들은 oplog를 실시간으로 로컬에 비동기 replay하여 데이터 정합성을 유지한다.
2. Heartbeat
   - 클러스터의 모든 노드는 2초마다 서로에게 하트비트 패킷을 전송하여 생존 여부를 모니터링한다.
3. Primary 노드 자동 선출 및 장애 복구
   - 10초 이내에 Primary의 하트비트 응답이 없으면, Secondary 노드들이 선출 알고리즘을 가동한다.
   - 과반수(노드가 3개면 2개 이상)의 투표를 얻은 가장 최신 oplog를 가진 Secondary가 새로운 Primary로 자동 승격된다.

### 사용 이유
- 단일 인스턴스 장애 시 관리자 개입이나 수동 복구 스크립트 없이 5초 이내에 애플리케이션 드라이버가 새 Primary를 감지하여 연결하므로 채팅 서비스 다운타임을 최소화한다.
- 중요 데이터 저장 시 `w: "majority` 옵션을 적용하면 과반수의 Secondary 노드에 oplog 기록 완료 후 커밋 응답을 반환하므로, Primary 노드 크래시 발생 시 데이터 롤백을 방지한다.
- Rolling Update 방식으로 Secondary 노드를 하나씩 패치/업그레이드 후 마지막에 Primary를 안전하게 전환할 수 있어 점검 중에도 서비스를 무중단으로 운영할 수 있다.

</details>

<details>

<summary> MongoDB Atlas vs 직접 EC2 인스턴스에 replica set 구축 </summary>

> 현재 팀 내에 전담할 DBA가 없고, 현재 급하게 성장 중인 서비스라 고가용성이 매우 중요하다.<br>
  따라서 약 20$/월 비용 지출을 감수하고 관리형 서비스를 이용한다.

비교 항목 | MongoDB Atlas (완전 관리형) | 직접 EC2에 Replica Set 구축 (Self-Hosted)
-- | -- | --
설치 및 초기 구성 | 클릭 몇 번으로 클러스터 생성 | OS 설치, MongoDB 패키지 설치, 키파일/인증 설정, rs.initiate() 수동 구성
백업 및 복구 | 자동 백업 및 시점 복구(PITR) 기본 제공 | 스크립트 작성, S3 연동 및 복구 절차 직접 구현 필요
패치 및 업그레이드 | 벤더가 무중단/정기 패치 및 버전 업그레이드 관리 | OS 보안 패치, MongoDB 버전 업그레이드를 직접 테스트하고 수행
고가용성(HA) 및 장애 극복 | Primary 장애 시 자동 페일오버 및 노드 교체 | 하트비트 감시, 장애 감지 및 수동/스크립트 기반 조치 구성 필요
비용 (인프라 대비) | 약 57.6$ | 약 35$~40$ (t4g.small 2대 + t4g.nano 1대)
운영 리소스 (인건비) | 최소한의 관리만 필요 | DB 유지보수, 장애 대응, 모니터링을 위한 전담 엔지니어 시간 소모
보안 및 규정 준수 | 암호화(AES-256), PrivateLink, SOC 2/HIPAA 등 기본 인증 확보 | 보안 그룹, VPC, 디스크 암호화 등을 직접 설정 및 감사(Audit) 대응

</details>

<br>

## 마이그레이션 핵심 원칙
- Zero-Downtime
  - 마이그레이션 실행 중에도 사용자의 읽기/쓰기 요청을 100% 정상 수용하며 전환한다.
- Failure Isolation
  - 신규 인프라 검증과 데이터 복제 중 문제가 발생해도 기존 MySQL을 운영 원본으로 유지한다.
  - 전환 승인 전까지 애플리케이션의 쓰기 대상은 기존 MySQL로 유지한다.
- Instant Rollback
  - 전환 직후 예기치 못한 병목이나 데이터 불일치가 발생할 경우, 1분 이내에 이전 인프라 상태로 복귀할 수 있는 롤백 경로를 유지한다.
  - RDS에 쓰기가 발생한 이후에는 DB URL만 원복하면 신규 데이터가 유실될 수 있으므로, 롤백 가능 조건을 명확히 정의한다.

<br>

---
<br>

# 무중단 마이그레이션 아키텍처 및 실행 계획
- RDS MySQL 이관을 먼저 성공적으로 완료한 뒤, 채팅 데이터 MongoDB 분리를 별도로 진행한다.
  - 인프라 물리 이관(동종 DB)과 이종 DB 및 비즈니스 로직 수정을 동시 진행하면 실패 원인 격리가 불가하다.

## DB 전환을 위한 설정
<details>
<summary> ProxySQL은 사용하지 않는다. </summary>

ProxySQL: 애플리케이션과 DB 서버 사이에서 요청을 중계하고 관리한다.
- 애플리케이션이 보내는 SQL 쿼리를 분석하여 쓰기 작업은 Primary DB로, 읽기 작업은 Secondary DB로 자동 분류하여 전달한다.
- 읽기 전용 쿼리를 여러 Secondary DB에 분산 처리하여 DB 전체 부하를 줄인다.
- 애플리케이션과 DB 간의 커넥션을 효율적으로 관리하여 네트워크 리소스를 최적화하고 DB 서버의 연결 과부하를 방지한다.
- Primary 또는 Secondary 서버에 장애가 발생하면, 이를 감지하여 비정상 노드를 트래픽 대상에서 자동 제외한다.
- 자주 조회되는 쿼리 결과를 메모리에 캐시하거나, 성능 향상을 위해 특정 쿼리를 동적으로 수정할 수 있다.

현재 v2 설계에서는 읽기 분산을 하지 않는다.<br>
일회성 DB 마이그레이션을 위해 새로운 미들웨어 컨테이너를 띄우고, 포트 바인딩 및 라우팅 룰을 학습/관리해야 하는 운영 복잡도가 크다.<br>
결론적으로 ProxySQL의 기능을 대부분 사용하지 않고, DB 연결 경로를 바꾸는 용도로만 활용하는 것은 리소스 비용에 비하면 적절치 못하다.
</details>

<details>
<summary> `AbstractRoutingDataSource`를 활용한다. </summary>

- Spring Boot 내부 메모리에서 커넥션 타깃을 동적으로 스위칭하므로 WAS 재시작이 필요 없다.
- 자원을 추가로 소모하지 않는다.
- 관리자 API 호출 1회로 2초 이내 롤백이 가능하다.
</details>

### Transaction Drain & Write Barrier
<details>
<summary> 정합성 문제가 발생하는 예시 </summary>

1. Transaction A가 EC2 MySQL에서 결제/게시글 작성 시작.
2. 그 순간 라우팅 스위치가 켜져 타깃이 RDS로 전환
3. 2ms 뒤 들어온 Transaction B가 RDS 조회.
4. Transaction A의 데이터가 아직 RDS로 Binlog 복제(수십 ms 소요)되지 않아 Transaction B는 데이터가 없다고 판단(정합성 파괴).

</details>

**`ReentrantReadWriteLock`**
1. WriteLock 요청
2. 신규 요청들은 ThreadPool에서 대기(Hold)
3. 실행 중이던 트랜잭션들이 완전히 커밋될 때까지 대기(Drain: 약 20~50ms)
4. EC2 트랜잭션 0개, RDS 복제 지연 0 확인 (약 50ms)
5. DataSource 타깃을 RDS로 교체
6. WriteLock 해제

**`LazyConnectionDataSourceProxy`**
- `JpaTransactionManager`는 `@Transactional`에 진입하는 즉시 커넥션을 획득하려는 특성이 있다.
- `LazyConnectionDataSourceProxy`를 결합하여 라우팅 데이터소스를 감싸야 실제 SQL 쿼리가 실행되는 시점에 커넥션을 가져오도록 보장한다.

**Flyway 스키마 정합성 보장**
- 덤프 및 복원 시 `flyway_schema_history` 테이블이 RDS로 그대로 복제된다.
- 다중 DataSource 환경에서는 Spring Boot 기본 자동 구성이 비활성화되므로, ec2DataSource와 rdsDataSource 중 현재 활성 DataSource를 바라보는 별도의 Flyway 빈 구성을 유지하여 부팅 시 버전 충돌 없이 기동되도록 한다.

## EC2 MySQL -> AWS RDS 무중단 이관
> 애플리케이션 가동 상태를 유지한 채, MySQL의 Binary Log 기반 Replication을 활용하여 RDS로 데이터를 동기화한다.

### 인프라 사전 준비
1. EC2 VPC ID 확인
2. DB 서브넷 그룹 생성(EC2와 동일한 VPC)
3. 보안 그룹 상호 참조 인바운드 설정
   - EC2 보안 그룹
     - 프로토콜: TCP
     - 포트 범위: 3306
     - 소스: RDS 보안 그룹
   - RDS 보안 그룹
     - 프로토콜: TCP
     - 포트 범위: 3306
     - 소스: EC2 보안 그룹
   - 네트워크 ACL 및 라우팅 테이블이 연결을 차단하지 않는지 확인한다.
4. RDS는 Multi-AZ 배포와 자동 백업을 활성화한다.

### 호스트 레벨 실시간 포트 포워딩
> RDS가 EC2 내부의 MySQL로부터 Binlog를 읽어오려면 EC2 호스트의 사설 IP의 포트로 접근할 수 있어야 한다.<br>
하지만 현재 구축된 환경은 내부 `backend-net` bridge로만 통신이 가능하다.<br>
docker-compose.yml에 호스트 포트 바인딩을 추가하여 재실행하면, 컨테이너가 재생성되며 DB 접속이 끊어지며 서비스가 중단된다.

MySQL 컨테이너를 재시작하지 않고 EC2 호스트 OS에서 즉시 트래픽을 컨테이너 내부 IP로 토스하도록 설정한다.
1. 컨테이너 내부 IP 확인(EC2 호스트에서 실행)
   ```
   CONTAINER_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql)
   echo $CONTAINER_IP  # 예: 172.18.0.2
   ```
2. 호스트 3306 요청을 컨테이너로 중계
   ```
   sudo yum install -y socat

   # EC2의 사설 IP를 확인하여 변수 생성
   EC2_PRIVATE_IP="<EC2_PRIVATE_IP>"
   
   # 백그라운드로 3306 프록시 실행
   sudo nohup socat TCP-LISTEN:3306,bind="${EC2_PRIVATE_IP}",fork,reuseaddr \
   TCP:"${CONTAINER_IP}":3306 \
   > /var/log/socat-mysql-proxy.log 2>&1 &
   ```
3. 적용된 설정 확인
   - ```
     sudo ss -tlpn | grep 3306
     # 출력: LISTEN ... <EC2_PRIVATE_IP>:3306 ...
     ```
   - `docker exec mysql mysqladmin ping -u root -p`
   - `sudo tail -n 100 /var/log/socat-mysql-proxy.log`

### 원본 MySQL Binlog 설정 확인
```
SELECT VERSION();

SHOW VARIABLES WHERE Variable_name IN (
  'server_id',
  'log_bin',
  'binlog_format',
  'binlog_row_image',
  'binlog_expire_logs_seconds',
  'gtid_mode'
);

SHOW BINARY LOG STATUS;
```
- log_bin이 ON이어야 한다.
- server_id가 0이 아닌 고유값인가?
- binlog_format은 ROW를 권장한다.
- Binlog 보존 기간이 덤프, 복원, 복제 지연을 감당할 만큼 충분한가?
- 원본과 RDS의 버전 및 설정 호환성을 확인한다.

### 무중단 이관
1. 상호 접속할 복제 계정 생성
   - ```
     # mysql root 비밀번호 확인 필요(환경변수 공유 페이지 확인)
     docker exec -it mysql mysql -u root -p
     ```
   - ```SQL
     # EC2 mysql 컨테이너 내부
     CREATE USER 'repl_user'@'172.31.%.%' IDENTIFIED BY '<패스워드>';

     GRANT REPLICATION REPLICA, REPLICATION CLIENT ON *.* TO 'repl_user'@'172.31.%.%';

     SHOW GRANTS FOR 'repl_user'@'172.31.%.%';
     ```
   - RDS 인스턴스에 접속
     ```
     mysql -h <RDS_ENDPOINT> -P 3306 -u <RDS_MASTER_USER> -p
     ```
   - ```SQL
     # RDS 내부
     # RDS Binlog 보존 기간 설정
     CALL mysql.rds_set_configuration('binlog retention hours', 24);
     CALL mysql.rds_show_configuration;
     
     # 역방향 복제(롤백 대비)용 계정 생성
     CREATE USER 'reverse_repl'@'172.31.%.%' IDENTIFIED BY '<패스워드>';

     GRANT REPLICATION REPLICA, REPLICATION CLIENT ON *.* TO 'reverse_repl'@'172.31.%.%';

     SHOW GRANTS FOR 'reverse_repl'@'172.31.%.%';
     ```
2. 데이터 덤프
   - 스크립트 활용
     ```
     set -euo pipefail

     DUMP_FILE="$HOME/mysql-migration-dump.sql"

     # 입력 프롬프트에 MySQL root 비밀번호 입력
     docker exec mysql mysqldump -u root -p \
     --databases ${MYSQL_DATABASE} \
     --single-transaction \  # 일관된 스냅샷 생성(덤프 도중 DDL 변경을 수행하지 않는다.)
     --source-data=2 \  # 덤프 시점의 Binlog 파일명과 위치를 주석 형태로 기록
     --quick \
     --routines \
     --triggers \
     --events \
     --set-gtid-purged=OFF > "$DUMP_FILE"

     test -s "$DUMP_FILE"
     echo "Dump created: $DUMP_FILE"
     ls -lh "$DUMP_FILE"
     ```
   - 덤프 파일 상단에서 동기화 시작 지점 확인(파일명, 포지션 숫자 기록해두기)
     ```
     grep -m 1 -E 'CHANGE REPLICATION SOURCE TO' \
     "$HOME/mysql-migration-dump.sql"
     # 출력 예시: CHANGE REPLICATION SOURCE TO SOURCE_LOG_FILE='binlog.000005', SOURCE_LOG_POS=154;
     ```
3. RDS MySQL에 덤프 데이터 밀어넣기
   ```
   mysql -h <RDS_ENDPOINT> -P 3306 -u <RSD_MASTER_USER> -p < "$HOME/mysql-migration-dump.sql"
   ```
   ```SQL
   # 초기 데이터(덤프) 복원 후 RDS에 접속해서 핵심 테이블 데이터 건수와 주요 데이터, 인덱스, 제약 조건 등이 원본과 일치하는지 확인
   SHOW DATABASES;
   USE <MYSQL_DATABASE>;
   SHOW TABLES;
   ```
4. RDS를 Replica로 연결 및 복제 시작
   - RDS 인스턴스에 접속
     ```
     mysql -h <RDS_ENDPOINT> -P 3306 -u <RDS_MASTER_USER> -p
     ```
     ```SQL
     # autocommit 활성화 확인
     SELECT @@autocommit;
     ```
   - AWS 제공 저장 프로시저 호출
     ```SQL
     CALL mysql.rds_set_external_source (
       '<EC2_PRIVATE_IP>'
       3306,
       'repl_user',
       '<패스워드>',
       '<binlog.xxxx>',  -- 기록해둔 파일명
       <197>,            -- 기록해둔 포지션
       1               -- SSL 암호화 플래그(0: 평문, 1: TLS)
     );
   - 복제 시작
     ```SQL
     CALL mysql.rds_start_replication;
     ```
   - 복제 상태 모니터링
     ```SQL
     SHOW REPLICA STATUS;
     # Replica_IO_Running: Yes
     # Replica_SQL_Running: Yes
     # Last_IO_Error: 비어있음
     # Last_SQL_Error: 비어있음
     # Seconds_Behind_Source: 0 (지연 상태)
     ```
5. 트래픽 전환
   > RDS와 MySQL 데이터가 실시간으로 일치하는 것을 확인 후 수행한다.

   전환 전 체크리스트
   - WAS(Spring Boot)에 `AbstractRoutingDataSource` 및 `MigrationBarrierManager`가 배포되어 정상 작동 중이다.
   - RDS의 복제 I/O 및 SQL 스레드가 정상 동작한다.
   - 복제 오류가 없다.
   - 핵심 테이블 데이터 및 작업 결과가 검증 기준을 만족한다.
   - RDS 커넥션, CPU, 메모리 및 스토리지 지표가 정상이다.
   - RDS에 연결하는 WAS의 환경변수와 보안 그룹이 준비되어 있다.
   - 전환 실패 시 대응 담당자와 중단 기준이 정해져 있다.
   - 전환 중 새 쓰기를 대기시키는 동안 읽기 요청은 가능한 한 계속 제공할 수 있다.
   - 쓰기 게이트의 제한 시간과 실패 시 처리 정책이 정해져 있다.

   <br>

   <details>
   <summary> Cutover 자동화 스크립트 </summary>

   ```
   #!/usr/bin/env bash
   set -euo pipefail
   
   # ==========================================
   # 환경 변수 정의
   # ==========================================
   RDS_HOST="<RDS_ENDPOINT>"
   RDS_USER="<RDS_ADMIN_USER>"
   RDS_PASS="<RDS_ADMIN_PASSWORD>"
   
   EC2_CONTAINER="mysql"
   EC2_PASS="${MYSQL_ROOT_PASSWORD}"
   REVERSE_USER="reverse_repl"
   REVERSE_PASS="ReverseSecurePass123!"
   
   WAS_ADMIN_URL="http://localhost:8080/internal/admin/migration"
   
   echo "=========================================="
   echo " [Step 1] 사전 복제 지연(Replication Lag) 검증"
   echo "=========================================="
   LAG=$(mysql -h "$RDS_HOST" -u "$RDS_USER" -p"$RDS_PASS" -Nse \
     "SELECT COALESCE(Seconds_Behind_Master, 999) FROM performance_schema.replication_connection_status rcs JOIN performance_schema.replication_applier_status_by_worker ras ON 1=1 LIMIT 1;" 2>/dev/null || \
     mysql -h "$RDS_HOST" -u "$RDS_USER" -p"$RDS_PASS" -e "SHOW REPLICA STATUS\G" | grep "Seconds_Behind_Source" | awk '{print $2}')
   
   if [ "$LAG" != "0" ]; then
     echo "❌ [ERROR] RDS 복제 지연이 0이 아닙니다! (현재 지연: ${LAG}초)"
     echo "동기화가 완료될 때까지 전환을 중단합니다."
     exit 1
   fi
   echo "✅ 복제 지연 0초 확인 완료."
   
   # 인간 검증 게이트: 최종 확인 프롬프트
   read -p "정말 RDS로 트래픽을 전환하시겠습니까? (yes 입력): " CONFIRM
   if [ "$CONFIRM" != "yes" ]; then
     echo "전환이 취소되었습니다."
     exit 0
   fi
   
   echo "=========================================="
   echo " [Step 2] WAS 쓰기 배리어 발동 및 RDS 타깃 스위치"
   echo "=========================================="
   HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" -X POST "${WAS_ADMIN_URL}/switch?target=RDS")
   if [ "$HTTP_STATUS" != "200" ]; then
     echo "❌ [ERROR] WAS 라우팅 타깃 교체 실패 (HTTP $HTTP_STATUS)"
     exit 1
   fi
   echo "✅ WAS DB 타깃 교체 완료 (RDS 전환)"
   
   echo "=========================================="
   echo " [Step 3] EC2 MySQL 쓰기 차단 (Double-Safety)"
   echo "=========================================="
   docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "SET GLOBAL read_only = ON;"
   echo "✅ EC2 MySQL read_only 활성화 완료"
   
   echo "=========================================="
   echo " [Step 4] RDS 정방향 복제 해제 및 Binlog 좌표 추출"
   echo "=========================================="
   mysql -h "$RDS_HOST" -u "$RDS_USER" -p"$RDS_PASS" -e "CALL mysql.rds_stop_replication; CALL mysql.rds_reset_external_source;"
   
   # RDS의 최신 Binlog 파일명과 Position을 공백 없이 추출
   BINLOG_STATUS=$(mysql -h "$RDS_HOST" -u "$RDS_USER" -p"$RDS_PASS" -Nse "SHOW BINARY LOG STATUS;")
   LOG_FILE=$(echo "$BINLOG_STATUS" | awk '{print $1}')
   LOG_POS=$(echo "$BINLOG_STATUS" | awk '{print $2}')
   
   echo "✅ RDS 최신 Binlog 좌표 추출 성공: File=${LOG_FILE}, Pos=${LOG_POS}"
   
   echo "=========================================="
   echo " [Step 5] EC2 MySQL 역방향 복제 시작 (1분 롤백 파이프라인)"
   echo "=========================================="
   docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "
   CHANGE REPLICATION SOURCE TO
     SOURCE_HOST='${RDS_HOST}',
     SOURCE_PORT=3306,
     SOURCE_USER='${REVERSE_USER}',
     SOURCE_PASSWORD='${REVERSE_PASS}',
     SOURCE_LOG_FILE='${LOG_FILE}',
     SOURCE_LOG_POS=${LOG_POS},
     SOURCE_SSL=1;
   START REPLICA;
   "
   
   # 역방향 복제 상태 즉시 검증
   REPL_IO=$(docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "SHOW REPLICA STATUS\G" | grep "Replica_IO_Running:" | awk '{print $2}')
   REPL_SQL=$(docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "SHOW REPLICA STATUS\G" | grep "Replica_SQL_Running:" | awk '{print $2}')
   
   if [ "$REPL_IO" = "Yes" ] && [ "$REPL_SQL" = "Yes" ]; then
     echo "🎉 [성공] 무중단 트래픽 전환 및 역방향 복제 가동 완료!"
   else
     echo "⚠️ [주의] 역방향 복제 스레드 확인 필요 (IO: $REPL_IO, SQL: $REPL_SQL)"
   fi
   ```
   </details>

6. 복제 분리 및 단독 인스턴스 승격
   > 모든 WAS 트래픽이 RDS로 전환되고 EC2 MySQL의 활성 커넥션이 0개가 된 것을 확인한 후 복제 종료
   ```SQL
   # RDS에서 실행
   CALL mysql.rds_stop_replication;
   CALL mysql.rds_reset_external_source;
   ```

### 장애 발생 시 롤백
<details>
<summary> 긴급 롤백 자동화 스크립트 </summary>

```
#!/usr/bin/env bash
set -euo pipefail

EC2_CONTAINER="mysql"
EC2_PASS="${MYSQL_ROOT_PASSWORD}"
WAS_ADMIN_URL="http://localhost:8080/internal/admin/migration"

echo "🚨 [긴급] EC2 MySQL로 롤백을 시작합니다..."

# 1. WAS 라우팅 타깃을 즉시 EC2로 원복
echo "1. WAS DB 라우팅 타깃 복구 중..."
curl -s -X POST "${WAS_ADMIN_URL}/switch?target=EC2" > /dev/null
echo "✅ WAS 타깃 EC2 복구 완료"

# 2. EC2 MySQL 쓰기 락 해제
echo "2. EC2 MySQL 쓰기 잠금 해제 중..."
docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "SET GLOBAL read_only = OFF;"
echo "✅ EC2 MySQL read_only 해제 완료"

# 3. 역방향 복제 중단
echo "3. 역방향 복제 중단 중..."
docker exec "$EC2_CONTAINER" mysql -u root -p"$EC2_PASS" -e "STOP REPLICA; RESET REPLICA ALL;"
echo "✅ 역방향 복제 정리 완료"

echo "🎉 [완료] 시스템이 이전 EC2 환경으로 정상 롤백되었습니다."
```
</details>

<br>

---
<br>

## MySQL 채팅 데이터 -> MongoDB Atlas 무중단 분리
쓰기 | 읽기 
-- | --
MySQL만 | 읽기: MySQL
MySQL + MongoDB (이중 쓰기) | 읽기: MySQL (과거 데이터 백필 병행)
MySQL + MongoDB (이중 쓰기) | 읽기: MongoDB (검증 및 롤백 경로 확보)
MongoDB만                  | 읽기: MongoDB (MySQL 채팅 테이블 폐기)