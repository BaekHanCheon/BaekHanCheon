# 안녕하세요, 백엔드 개발자 백한천입니다 👋

Java와 Spring Boot로 백엔드 서비스를 개발합니다.  
메시지를 저장하고 전달하는 과정에서 실패와 중복을 어떻게 처리할지 고민합니다.

## 🛠️ Tech Stack

**Backend**  
![Java](./java.svg) ![Spring Boot](./springboot.svg)

**Database & Persistence**  
![PostgreSQL](./postgresql.svg) ![MongoDB](./mongodb.svg) ![JPA](./jpa.svg) ![QueryDSL](./querydsl.svg)

**Messaging & Real-Time**  
![Apache Kafka](./apachekafka.svg) ![Redis](./redis.svg) ![WebSocket](./websocket.svg) ![SSE](./sse.svg)

**Tools**  
![Swagger](./swagger.svg) ![Git](./git.svg) ![GitHub](./github.svg)

## 🚀 Selected Projects

### 1. [옷장을 부탁해](https://github.com/sb13-team2-advanced/sb13-otboo-team2) · 패션 SNS

**개발 기간**　2026.10.23 – 2026.11.30　│　**참여 인원**　6명

**담당**　팔로우 · 1:1 메시지 · 실시간 알림  
**기술**　Spring Boot · Kafka · Redis · WebSocket · SSE

- 알림 이벤트를 Outbox에 기록하고 Kafka에서 소비할 때 처리 이력을 확인해 중복 알림을 방지했습니다.
- 여러 서버에 연결된 사용자에게 DM을 전달하기 위해 Redis Pub/Sub을 적용했습니다. 발행 서버도 구독 경로로만 전송해 같은 DM이 두 번 전달되지 않도록 했습니다.

[커밋 후 DM 전송 #88](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/88) · [알림 비동기 처리 #120](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/120) · [서버 간 메시지 전달 #124](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/124)

### 2. [MoNew](https://github.com/sb13-part3-team03/sb13-monew-team03) · 뉴스 통합 서비스

**개발 기간**　2026.08.11 – 2026.09.04　│　**참여 인원**　6명

**담당**　사용자 활동 내역 · 알림 API · 계층별 테스트  
**기술**　Spring Boot · MongoDB

- 최근 활동 10개 중 하나를 삭제해도 이전 기록이 빈자리를 채우도록, 활동 이력은 보관하고 조회할 때만 10개로 제한했습니다.

[활동 내역 갱신과 조회 #47](https://github.com/sb13-part3-team03/sb13-monew-team03/pull/47) · [테스트 보완 #72](https://github.com/sb13-part3-team03/sb13-monew-team03/pull/72)

### 3. [HR Bank](https://github.com/Sprint-4team/sb13-HRBank-team04) · 인사 관리 서비스

**개발 기간**　2026.07.08 – 2026.07.20　│　**참여 인원**　5명

**담당**　직원 데이터 백업 · 백업 이력 조회 · 근태 관리  
**기술**　Spring Boot · React

- CSV 백업 상태와 이력을 조회하는 API를 만들고 근태 관리 API를 React 화면에 연결했습니다.

[백업 이력 조회 #10](https://github.com/Sprint-4team/sb13-HRBank-team04/pull/10) · [근태 관리 구현 #18](https://github.com/Sprint-4team/sb13-HRBank-team04/pull/18)
