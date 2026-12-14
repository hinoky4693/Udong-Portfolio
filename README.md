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

동아리마다 흩어져 있던 일정과 회비, 행사 참여 정보 등을 한곳에서 관리할 수 있도록 개발한 서비스입니다. 저는 채팅방의 초기 백엔드 설계와 공유 캘린더 구현, 행사 참여 후 채팅방으로 이동하는 화면 연동을 담당했습니다.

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

- GLOBAL / EVENT 채팅방의 초기 엔티티, Repository, Service 및 Controller 설계
- 채팅방 유형과 대상 ID의 복합 유니크 제약조건 및 생성 시 중복 확인
- 채팅방 생성자의 자동 멤버 등록
- 공유 캘린더 화면 개발 및 API 연동
- 행사 참여 응답에 roomId를 추가해 일정 화면에서 해당 채팅방으로 이동

### 01. 채팅방 설계

| 유형 | 연결 대상 |
| --- | --- |
| GLOBAL | 동아리 (club_id) |
| EVENT | 행사 (event_id) |

동아리와 행사에 대응하는 채팅방을 같은 모델로 관리하기 위해 type과 targetId를 구분했습니다. 초기 채팅방 생성 로직에서 동일한 대상의 방이 존재하는지 확인하고, DB에도 두 컬럼의 복합 유니크 제약조건을 적용했습니다. 방을 생성할 때 생성자를 멤버로 등록하는 처리도 함께 구현했습니다.

[ChatRoomService](backend/business/src/main/java/com/udong/backend/chat/service/ChatRoomService.java) / [ChatRoom](backend/business/src/main/java/com/udong/backend/chat/entity/ChatRoom.java)

### 02. 행사 참여와 화면 연동

공유 캘린더를 구현하고 API와 연동했습니다. 행사 참여 처리에서 ChatRoomService가 반환한 roomId를 EventJoinRes에 포함해, 사용자가 일정 화면에서 해당 채팅방으로 바로 이동할 수 있도록 연결했습니다.

[EventJoinService](backend/business/src/main/java/com/udong/backend/calendar/service/EventJoinService.java) / [Calendar](frontend/src/pages/Calendar.tsx)

### 03. 실시간 메시지 처리 (팀 구현)

```mermaid
flowchart LR
    C[React Client] -->|WebSocket| W[ChatWebSocketHandler]
    W --> M[ChatMessageService]
    M --> DB[(MySQL)]
    W -->|Room broadcast| C
```

팀에서는 유형별 참여 조건 검증, 채팅방 퇴장, WebSocket 메시지 저장 및 방 단위 브로드캐스트를 구현했습니다. 개인 기여인 채팅방 초기 설계 및 일정 연동과 구분합니다.

[ChatWebSocketHandler](backend/business/src/main/java/com/udong/backend/chat/websocket/ChatWebSocketHandler.java) / [ChatMessageService](backend/business/src/main/java/com/udong/backend/chat/service/ChatMessageService.java)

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
