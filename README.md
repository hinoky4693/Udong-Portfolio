<h1 align="center">UDONG | 우리들의 동아리</h1>
<p align="center">일정, 채팅, 투표, 회비 및 정산을 한곳에서 관리하는 동아리 운영 서비스</p>
<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java%2021-334155?style=flat-square"/>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
  <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-334155?style=flat-square"/>
  <img alt="React" src="https://img.shields.io/badge/React-334155?style=flat-square&logo=react"/>
</p>

## Project Overview

2025년 8~9월 | SSAFY 6인 팀 프로젝트 | 백엔드 개발

동아리마다 흩어져 있던 일정과 회비, 행사 참여 정보 등을 한곳에서 관리할 수 있도록 개발한 서비스입니다. 저는 채팅방과 실시간 메시지 처리, 행사 참여 정보 연동을 중심으로 개발했습니다.

| 기능 | 설명 |
| --- | --- |
| 동아리 및 회원 | 동아리 생성, 가입, 회원 관리 |
| 일정 및 채팅 | 공유 캘린더, 행사별 채팅방, 실시간 메시지 |
| 회비 및 정산 | 회비 납부, 공동 자금 및 정산 |
| 투표 및 포인트 | 의사결정, 포인트 및 상점 |
| AI 기능 | 동아리 마스코트 생성, MT 일정 추천 |

## Tech Stack

| 영역 | 기술 |
| --- | --- |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Data JPA, JWT, WebSocket |
| Database | MySQL |
| Frontend | React, TypeScript, Vite |
| Infrastructure | Docker, Nginx, Jenkins, AWS S3, Prometheus, Grafana |

## Architecture

```mermaid
flowchart LR
    C[React Client] -->|REST / WebSocket| N[Nginx]
    N --> B[Spring Boot]
    B --> DB[(MySQL)]
    B --> S[AWS S3]
    B --> F[금융 API]
    B --> G[AI API]
```

## My Contributions

- 동아리 전체 채팅방(GLOBAL)과 행사별 채팅방(EVENT) 개발
- 유형에 따른 동아리 가입 및 행사 참여 여부 확인
- 동일 대상의 채팅방 중복 생성 및 멤버 중복 등록 방지
- WebSocket 기반 메시지 처리, DB 저장 및 채팅방별 전송
- 행사 채팅방 퇴장과 행사 참여 정보 연동

### 01. 채팅방 설계

| 유형 | 연결 대상 | 참여 조건 |
| --- | --- | --- |
| GLOBAL | 동아리 | 가입 회원 |
| EVENT | 행사 | 행사 참여자 |

채팅방 유형과 대상 ID를 기준으로 방을 조회하고, 유형에 맞는 참여 조건을 확인한 후 멤버를 등록했습니다. 동일한 대상에 중복된 방이 생기지 않도록 존재 여부 확인과 DB 유니크 제약조건을 사용했습니다.

[ChatRoomService](backend/business/src/main/java/com/udong/backend/chat/service/ChatRoomService.java) / [ChatRoom](backend/business/src/main/java/com/udong/backend/chat/entity/ChatRoom.java)

### 02. 실시간 메시지 처리

```mermaid
flowchart LR
    C[React Client] -->|WebSocket| W[ChatWebSocketHandler]
    W --> M[ChatMessageService]
    M --> DB[(MySQL)]
    W -->|Room broadcast| C
```

WebSocket으로 받은 메시지를 DB에 저장한 뒤 같은 채팅방에 연결된 세션으로 전송합니다. 연결 종료 시 세션 목록을 정리합니다.

[ChatWebSocketHandler](backend/business/src/main/java/com/udong/backend/chat/websocket/ChatWebSocketHandler.java) / [ChatMessageService](backend/business/src/main/java/com/udong/backend/chat/service/ChatMessageService.java)

### 03. 행사와 채팅 연동

행사 채팅방 퇴장 시 채팅방 멤버 정보와 연결된 행사 참여 정보를 하나의 트랜잭션에서 함께 삭제하도록 구현했습니다.

## Repository

| 경로 | 내용 |
| --- | --- |
| [backend/business](backend/business) | Spring Boot 백엔드 |
| [frontend](frontend) | React 프론트엔드 |
| [nginx](nginx) | 리버스 프록시 설정 |
| [prometheus](prometheus) | 모니터링 설정 |
| [docs](docs) | API 및 프로젝트 문서 |

### Local setup

Java 21, Node.js 20 및 MySQL이 필요합니다. 각 폴더의 `.env.example`을 `.env`로 복사하고 본인의 DB 및 외부 서비스 설정을 입력합니다.

```bash
cd backend/business
./gradlew bootRun
```

```bash
cd frontend
npm ci
npm run dev
```

Docker Compose 설정은 로컬 포트 8080을 사용하도록 정리했습니다. 컨테이너에서 접근 가능한 DB 주소 및 별도 외부 서비스 설정이 필요합니다. 기존 운영 서버는 연결하지 않습니다.

이 저장소는 팀 프로젝트의 별도 포트폴리오용 복사본입니다. 원본 Git 이력과 실제 인증정보, 내부 운영 자료는 포함하지 않습니다. 빌드 및 실행은 별도 검증이 필요합니다. 자세한 공개 범위는 [저장소 안내](docs/scope.md)를 참고하세요.
