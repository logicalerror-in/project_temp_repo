# Project Memory – blue IaC / Application Architecture

## 1. 프로젝트 개요

이 프로젝트는 Raspberry Pi 5 8GB 단일 노드 기반 온프레미스 환경에서, IaC 기반으로 실무형 인프라·운영·보안·배포 경험을 축적하기 위한 장기 프로젝트이다.

목적은 단순 서비스 호스팅이 아니라, 실제 기업 환경과 유사한 구조적 사고, 보안 정책, 운영 흐름, 배포 기준을 개인 프로젝트 환경에서 최대한 재현하는 것이다.

기본 작업 흐름은 다음을 따른다.

- 로컬에서 설계
- Git 브랜치 생성
- 코드/문서 변경
- PR 생성
- squash merge
- 필요 시 Raspberry Pi에서 pull 및 실행 검증

서버에서의 즉흥적 수작업은 금지하며, 변경 사항은 가능한 한 IaC 또는 명확한 문서 기준으로 환원한다.

---

## 2. 현재 저장소 구조와 책임 경계

현재 프로젝트는 repo 분리 방향으로 진행한다.

### 2.1 Infra 저장소

- `blue.iac_etf`
- private 유지
- application code를 포함하지 않는 infra-only repository
- 기존 `infra/**` 구조는 repository root 기준으로 flatten 완료

현재 구조 기준:

- `compose/`: Docker Compose 파일
- `bootstrap/`: host/bootstrap 스크립트
- `edge/`: Nginx, Traefik, Certbot, DDNS
- `shared/`: PostgreSQL, Kafka, Kafka UI 등 shared runtime
- `vpn/`: WireGuard
- `env/`: 비민감 infra 설정
- `secrets/`: 민감 infra 설정

`blue.iac_etf`에는 admin/user application source code를 두지 않는다.

### 2.2 Application 저장소

application code는 `blue.iac_etf` 밖의 별도 repo에서 관리한다.

현재 생성/진행 기준 repo:

- `blue.admin_front`
- `blue.admin_bff`
- `blue.admin_workspace`
- `blue.admin_gateway`
- `blue.admin_auth`
- `blue.admin_service_template`
- `blue.user_front`
- `blue.user_app`

향후 admin domain service는 필요 시 별도 repo로 생성한다.

예:

- `blue.admin_etf`
- `blue.admin_collector`
- `blue.admin_analysis`

---

## 3. 저장소 공개 정책

### 3.1 Private

- `blue.iac_etf`
- `blue.deploy`

이유:

- 실제 infra topology
- DNS/TLS/VPN/DDNS/Route53/WireGuard 정보
- Raspberry Pi 배포 구조
- compose 조합
- network/domain routing
- secret file path
- 운영 topology가 포함될 수 있음

### 3.2 Public

포트폴리오 목적상 application repo는 public을 기본으로 한다.

- `blue.admin_front`
- `blue.admin_bff`
- `blue.admin_gateway`
- `blue.admin_service_template`
- `blue.user_front`
- `blue.user_app`

단, public repo에는 real secret, 실제 운영 env, Pi IP, 운영 topology, client secret, session secret을 commit하지 않는다. `.env.example`에는 dummy 값만 둔다.

### 3.3 조건부 Public

- `blue.admin_workspace`
  - local development orchestration만 포함하는 동안 public 가능
  - 실제 운영 도메인, Pi IP, secret, production topology가 들어가면 private 전환 검토

- `blue.admin_auth`
  - Spring Authorization Server / OAuth2 / OIDC 포트폴리오 가치 때문에 초기 public 가능
  - 실제 issuer, client, key, token storage, 운영 auth 설정이 들어가면 private 전환 재검토

---

## 4. 전체 아키텍처 원칙

### 4.1 Edge 중심 구조

Infra edge는 2-tier 구조를 유지한다.

- Tier 1: Nginx
  - 외부 진입점
  - HTTP/HTTPS 처리
  - TLS 종료
  - unknown host 차단
  - HSTS 및 보안 헤더 적용

- Tier 2: Traefik
  - 내부 라우팅
  - Docker provider 기반 서비스 디스커버리
  - Admin/User service routing

권장 network 구조:

- `net_edge`: Nginx ↔ Traefik
- `net_admin`: Traefik ↔ Admin services
- `net_user`: Traefik ↔ User services
- `net_shared`: Application services ↔ PostgreSQL/Kafka/Redis 후보

Nginx가 `net_admin` 또는 `net_user`에 직접 붙는 구조는 피한다.

### 4.2 DNS / TLS 정책

DNS A 레코드는 wildcard A 레코드를 사용하지 않는다.

Admin:

- `logicalerror.in`
- `www.logicalerror.in`

User:

- `finitory.com`
- `www.finitory.com`

TLS 인증서는 root + wildcard 인증서를 유지한다.

Admin:

- `logicalerror.in`
- `*.logicalerror.in`

User:

- `finitory.com`
- `*.finitory.com`

TLS는 Let’s Encrypt + Certbot DNS-01 Route53 방식이다.

### 4.3 HTTP/HTTPS 정책

- HTTPS-only 운영 원칙
- HTTP는 HTTPS redirect 또는 drop 용도로만 사용
- TLS 오류 시 HTTP 백도어 제공 금지
- Nginx 인증서 로드 실패 시 fail-close
- Admin 도메인은 HSTS `includeSubDomains` 유지

### 4.4 보안 원칙

- 민감 정보는 env가 아니라 file-based secret 우선
- real secret은 Git에 commit하지 않음
- public repo는 `.env.example`만 commit
- Alpine 이미지는 지양
- 운영 container image tag는 `latest`, `lts`, major-only 등 moving tag를 피하고 specific version tag 또는 digest 사용
- 문제가 생기면 network, DNS, boot timing, Docker network, volume, permission 문제를 먼저 의심

---

## 5. Infra Runtime 상태

### 5.1 Edge

현재 edge stack은 `-p edge`로 분리 실행한다.

구성:

- Nginx
- Traefik
- Certbot
- DDNS
- route-test whoami containers
- nginx reloader

edge와 shared runtime은 같은 compose project로 묶지 않는다.

### 5.2 Shared Runtime

현재 shared stack은 `-p shared`로 분리 실행한다.

구성:

- PostgreSQL
- Kafka single broker
- Kafka UI / Redpanda Console

PostgreSQL:

- container: `shared-postgres`
- image: `postgres:17.6-bookworm`
- VPN-only bind: `10.80.0.1:5432`
- DB/ROLE 자동 provisioning은 아직 하지 않음
- 초기 설계 단계에서는 DB client 기반 수동 DB/ROLE 작업 허용
- schema/table/index/outbox_events는 application migration 책임

Kafka:

- container: `shared-kafka`
- image: `apache/kafka:4.1.2`
- single broker
- KRaft mode
- replication.factor=1
- Docker shared network 내부 접근
- auto topic creation true
- stable topic은 필요 시 IaC script로 승격

Kafka UI:

- Redpanda Console 사용
- image: `docker.redpanda.com/redpandadata/console:v3.7.3`
- VPN-only bind: `10.80.0.1:18080`
- 관찰/검증 도구이며 stable topic 생성 기준은 IaC script

### 5.3 Redis / Jenkins / Outbox Relay

Redis:

- 아직 구현하지 않음
- application 요구가 생긴 뒤 도입 판단
- BFF session, cache, CQRS read model, rate limit 등이 실제 요구가 되면 검토

Jenkins:

- 아직 구현하지 않음
- app build/deploy 대상이 생긴 뒤 판단
- 초기에는 Jenkins보다 수동 build/deploy 또는 MacBook 기반 실행 흐름을 우선 검토

Outbox Relay:

- 아직 구현하지 않음
- polling 기반 Relay PoC 후보
- application migration, outbox_events, event contract, consumer 요구가 생긴 뒤 검토

---

## 6. Application Architecture 결정

### 6.1 Admin Side

Admin은 여러 repo 기반으로 구성한다.

초기 주요 구성 후보:

- `blue.admin_front`
- `blue.admin_bff`
- `blue.admin_auth`
- `blue.admin_gateway`
- `blue.admin_service_template`
- 향후 domain services

Admin Front:

- React + TypeScript + Vite
- Same-Origin REST API 사용
- OAuth2/OIDC token을 직접 저장하지 않음
- production container는 nginx 정적 파일 serve 방식
- API 호출은 `/api/*` 상대 경로 사용

Admin BFF:

- NestJS + TypeScript
- OAuth2/OIDC confidential client 후보
- 향후 HttpOnly Secure session cookie 발급/관리
- Authorization Server가 발급한 token을 서버 세션에 보관
- downstream으로 access token 전달
- frontend-facing REST API 제공
- business authorization 또는 service-specific permission 최종 판단은 하지 않음

Admin Auth:

- Spring Boot + Spring Authorization Server 후보
- OAuth2/OIDC Authorization Server 역할
- 초기에는 빠른 구축을 위해 Spring Authorization Server 사용
- 전체 서비스가 안정된 뒤 직접 구현 여부 재검토

Admin Gateway:

- Application API Gateway 후보
- JWT/OIDC access token validation
- common admin scope/role coarse check
- request id propagation
- authenticated user context header 생성 후보
- token 발급, refresh token 관리, frontend session, OAuth login UI, business authorization은 담당하지 않음

Admin Services:

- Resource Server처럼 동작
- access token 검증 가능해야 함
- fine-grained authorization과 business permission은 각 service가 유지

### 6.2 User Side

User는 초기에는 monolith를 우선 고려한다.

주요 repo:

- `blue.user_front`
- `blue.user_app`

User Front:

- React + TypeScript 후보

User App:

- Java / Spring Boot 기반 user monolith 후보
- `finitory.com` 사용자 서비스를 담당
- 서비스 분리는 실제 복잡도가 생긴 뒤 검토

---

## 7. Auth / Session / API 정책

### 7.1 BFF Confidential Client

Admin BFF는 OAuth2/OIDC confidential client 방식으로 간다.

브라우저에는 OAuth2/OIDC token을 직접 주지 않는다.

권장 흐름:

- Auth Server → BFF:
  - access token
  - refresh token
  - id token

- BFF:
  - token set을 서버 세션에 보관
  - Frontend에는 HttpOnly Secure SameSite session cookie 발급

- Frontend:
  - session cookie만 보유
  - OAuth token을 직접 저장하지 않음

### 7.2 API 경로

Admin 도메인 자체가 admin side를 의미하므로 API prefix는 `/api`를 사용한다.

초기 BFF API:

- `GET /health`
- `GET /api/me`

향후 확장 후보:

- `/api/dashboard`
- `/api/etf`
- `/api/auth`

`/api/bff` 또는 `/api/admin`은 현재 구조에서는 중복되므로 사용하지 않는다.

### 7.3 Same-Origin

CORS는 기본적으로 Same-Origin 구조로 피한다.

로컬 개발:

- Browser → `http://localhost:11000`
- Frontend는 `/api/*` 상대 경로 호출
- Vite proxy가 `admin-bff:12000`으로 전달

Pi/운영 후보:

- `https://www.logicalerror.in/` 또는 admin domain path → Admin Front
- 같은 origin의 `/api/*` → Admin BFF

---

## 8. Port 정책

로컬 개발과 향후 Pi 검증을 위해 port 대역을 일관성 있게 유지한다.

Admin:

- `11000`: admin_front
- `12000`: admin_bff
- `12100`: admin_gateway 후보
- `12200`: admin_auth 후보
- `13010`: admin_etf 후보
- `13020`: admin_collector 후보
- `13030`: admin_analysis 후보

User:

- `14000`: user_front 후보
- `15000`: user_app 후보

Infra:

- `80/443`: public edge
- `5432`: PostgreSQL, VPN-only
- `18080`: Kafka UI, VPN-only

---

## 9. Local Workspace / Deploy 정책

### 9.1 blue.admin_workspace

`blue.admin_workspace`는 local development orchestration 전용 repo이다.

목표:

- local에서 admin_front + admin_bff를 함께 실행
- 향후 auth/gateway/domain service를 추가할 수 있는 구조 유지
- production topology, Pi IP, real secret, real domain을 포함하지 않음

권장 구조:

- `compose.yml`: local admin stack entrypoint
- `compose.front.yml`: admin front local dev
- `compose.bff.yml`: admin bff local dev
- `.env.example`
- `.gitignore`
- `README.md`

Compose는 service별 파일을 분리하고 root `compose.yml`에서 include한다.

Local workspace에서는 app repo의 production Dockerfile image를 사용하지 않는다.

대신:

- Node 개발용 image
- source bind mount
- Vite dev server
- Nest watch mode
- Vite proxy

를 사용한다.

각 app repo의 Dockerfile은 production image contract로 유지한다.

### 9.2 blue.deploy

`blue.deploy`는 향후 Pi/운영 배포용 repo 후보이다.

- private 유지
- image tag
- compose 조합
- domain routing
- network
- secret file path
- Raspberry Pi deployment topology 관리 후보

아직 생성/구현하지 않음.

---

## 10. Migration / DB 정책

DB runtime은 infra 책임이다.

DB 내부 객체는 application 책임이다.

Application 책임:

- schema
- table
- index
- outbox_events
- migration
- business data model

초기 개발에서는 DB client 기반 수동 schema 실험을 허용한다.

단, 안정화된 schema는 나중에 application migration으로 환원해야 한다.

Migration tool은 기술 스택별로 나중에 결정한다.

후보:

- Spring Boot: Flyway 우선 후보
- Python/FastAPI: Alembic 후보
- Node/NestJS: Prisma/TypeORM/Drizzle 또는 SQL migration 후보

H2는 빠른 PoC 또는 unit test 용도로만 허용한다.

실제 schema/migration 검증 기준은 PostgreSQL이다.

현재 admin_front/admin_bff 단계에서는 DB/Redis를 붙이지 않는다.

---

## 11. Step 진행 히스토리

### Step 0 완료

- IaC 채택 결정
- Git → Raspberry Pi pull 실행 모델 합의
- 프로젝트 전반 철학 정립

### Step 1 완료

- 디렉터리 구조 철학 확정
- env/secrets 분리 원칙 확정

### Step 2 완료

- GitHub 저장소 생성
- 브랜치/커밋/PR 규칙 확정

### Step 3 완료

- Edge 기본 구조 설계
- Nginx / Traefik compose 분리

### Step 4 완료

- Traefik Docker API 호환 문제 해결
- Traefik v3.6.1 pin

### Step 5 완료

- Edge 라우팅 검증
- Docker DNS resolver 적용
- Nginx reloader 안정화
- Nginx ↔ Traefik race condition 해결

### Step 6 완료

- Certbot DNS-01 Route53 자동화
- certbot/nginx compose 완전 분리
- letsencrypt state/logs named volume 영속화
- deploy_hook 기반 certificate sync
- 전체 재기동 및 HTTPS 검증 완료

### Step 7 완료

- HTTP → HTTPS 리다이렉트 정책 확정
- unknown host 444/drop 정책 적용
- HTTPS-only 운영 원칙 확정
- HSTS includeSubDomains 유지
- TLS/HSTS 공통 설정 스니펫화

### Step 8 완료

- WireGuard VPN 구성
- SSH 및 내부 관리 서비스 접근을 VPN 중심으로 전환
- PostgreSQL/Kafka UI 등 VPN-only 접근 기준 확립

### Step 9 완료

- Shared Runtime Infra 기준 완료
- PostgreSQL runtime infra 추가
- Kafka single broker runtime infra 추가
- Kafka UI / Redpanda Console 추가
- Redis boundary documentation
- Jenkins boundary documentation
- Outbox Relay design documentation
- Step 9 summary documentation
- Kafka README 복구
- main 브랜치 동기화

### Step 10 진행 중

Step 10은 Application 구조 진입 단계이다.

완료된 작업:

- repo 분리 방향 확정
- `blue.iac_etf` infra-only repo 복원
- `admin/`, `user/`, `docs/` 제거
- `infra/**` → repository root flatten 완료
- Raspberry Pi에서 edge/shared 분리 실행 검증 완료
- edge stack 정상
- shared stack 정상
- Kafka healthcheck healthy
- HTTPS local SNI 테스트 성공
- unknown host 차단 확인
- PostgreSQL/Kafka UI VPN-only bind 확인
- `blue.admin_front` skeleton 완료
- React + TypeScript + Vite
- ESLint / Prettier
- `/api` Same-Origin path 기준
- nginx 정적 serve Dockerfile
- Docker build 검증
- PR/merge 완료
- `blue.admin_bff` skeleton 완료
- NestJS + TypeScript
- `GET /health`
- `GET /api/me`
- 세미콜론 사용 Prettier 설정
- Docker build 검증
- front ↔ bff 연결 검증
- PR/merge 완료

현재 진행/다음 작업:

- `blue.admin_workspace` 구성
- local admin stack compose 구성
- `compose.yml` + service별 compose include 구조 사용
- front/bff local 통합 실행 검증
- public repo로 유지하되 운영 정보/secret/topology는 포함하지 않음

---

## 12. 향후 진행 후보

우선순위 순서:

1. `blue.admin_workspace`
   - local front+bff 통합 개발 환경 완성
   - `compose.yml`
   - `compose.front.yml`
   - `compose.bff.yml`
   - `.env.example`
   - README

2. `blue.admin_auth`
   - Spring Authorization Server skeleton
   - OAuth2/OIDC Authorization Server PoC
   - BFF confidential client 연결 준비
   - 실제 운영 auth 설정이 들어가면 public/private 재검토

3. `blue.admin_gateway`
   - JWT/OIDC access token validation
   - common admin scope/role coarse check
   - request id propagation
   - Resource Server 경계 검증

4. front + bff + auth + gateway local workspace 통합

5. `blue.deploy`
   - Pi/운영 배포 compose 조합
   - private repo
   - image tag 기반 배포 검토
   - Jenkins 또는 MacBook 기반 배포 흐름 검토

6. Admin domain service 도입
   - `blue.admin_etf`
   - `blue.admin_collector`
   - `blue.admin_analysis`
   - `blue.admin_service_template`을 template/starter로 사용

7. User side 진입
   - `blue.user_front`
   - `blue.user_app`

8. Redis 도입 여부 재검토
   - BFF session
   - cache
   - CQRS read model
   - rate limit 요구 발생 시

9. Outbox Relay PoC
   - application migration/event contract/consumer 요구 발생 후

10. Jenkins/CI/CD
   - app build/deploy 흐름이 안정된 뒤 검토

---

## 13. Git / 작업 규칙

브랜치 규칙:

- `feat/`
- `fix/`
- `chore/`
- `test/`
- `refactor/`

커밋 메시지:

- 영어
- Conventional Commits 스타일

PR:

- 제목/본문은 한글
- squash merge
- merge 후 작업 브랜치 삭제

작업 원칙:

- 한 번에 하나의 스텝만 진행
- 설계 → 합의 → 파일 변경 → 검증 순서 유지
- 현재 스텝이 검증되기 전 다음 스텝으로 이동하지 않음
- 코드 수정 시 파일명과 전체 파일 내용을 제공
- 부분 수정 지시보다 전체 파일 교체가 가능한 형태를 선호
- Raspberry Pi 실행이 필요한 변경이면 실행 명령, 로그 확인, 기대 결과, 실패 시 확인 지점을 함께 정리
- 문서/로컬 개발 repo 변경처럼 Pi 실행이 필요 없으면 “Raspberry Pi 실행 검증 불필요”라고 명시

---

## 14. 현재 요약

현재 프로젝트는 infra 기반 구축을 완료하고 application repo 분리 단계에 진입했다.

`blue.iac_etf`는 infra-only private repo로 정리되었고, repository root가 infra root 역할을 한다.

Admin application은 별도 public repo 기반으로 진행 중이다.

현재 `blue.admin_front`와 `blue.admin_bff` skeleton은 완료되었고, 다음 핵심 작업은 `blue.admin_workspace`를 통해 local admin stack 통합 실행 기준을 확정하는 것이다.
