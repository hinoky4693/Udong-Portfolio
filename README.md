<h1 align="center">UDONG | 우리들의 동아리</h1>
<p align="center">동아리 활동부터 일정, 채팅, 투표, 회비 및 정산까지 한곳에서 관리하는 웹 서비스</p>
<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-334155?style=flat-square"/>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-334155?style=flat-square"/>
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
  <img alt="React" src="https://img.shields.io/badge/React-334155?style=flat-square&logo=react"/>
</p>

## Project Overview

2025년 8~9월 | SSAFY 6인 팀 프로젝트 | 백엔드 개발

동아리 운영에 필요한 여러 기능을 하나의 서비스로 제공하는 프로젝트입니다. 저는 채팅방과 실시간 메시지 처리, 행사 참여 정보 연동을 중심으로 개발했습니다.

| 영역 | 기술 |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA, JWT, WebSocket |
| Database | MySQL |
| Frontend | React, TypeScript |
| Infrastructure | Docker, Nginx, Jenkins, AWS S3 |

## My Contributions

- 동아리 전체 채팅방(GLOBAL)과 행사별 채팅방(EVENT) 개발
- 채팅방 유형에 따라 동아리 가입 및 행사 참여 여부 확인
- 동일 대상의 채팅방 중복 생성 및 멤버 중복 등록 방지
- WebSocket 메시지 처리, DB 저장 및 방 단위 전송
- 행사 채팅방 퇴장과 행사 참여 정보 연동

## 01. 채팅방 설계

| 유형 | 연결 대상 | 참여 조건 |
| --- | --- | --- |
| GLOBAL | 동아리 | 동아리 가입 사용자 |
| EVENT | 행사 | 행사 참여 사용자 |

채팅방 유형과 대상 ID를 기준으로 방을 조회합니다. 유형별 참여 조건을 확인한 후 멤버를 등록하고, 동일한 대상에 중복된 방이 생성되지 않도록 서비스의 존재 여부 확인과 DB 유니크 제약조건을 함께 사용했습니다.

[ChatRoomService](code-examples/backend/backend/business/src/main/java/com/udong/backend/chat/service/ChatRoomService.java) / [ChatRoom](code-examples/backend/backend/business/src/main/java/com/udong/backend/chat/entity/ChatRoom.java) / [ChatRoomRepository](code-examples/backend/backend/business/src/main/java/com/udong/backend/chat/repository/ChatRoomRepository.java)

## 02. 실시간 메시지 처리

```mermaid
flowchart LR
    C[React Client] -->|REST| R[ChatRoomController]
    R --> S[ChatRoomService]
    S --> DB[(MySQL)]
    C -->|WebSocket| W[ChatWebSocketHandler]
    W --> M[ChatMessageService]
    M --> DB
    W -->|Room broadcast| C
```

WebSocket으로 받은 메시지를 DB에 저장한 후 같은 방에 연결된 세션으로 전달합니다. 연결이 종료되면 세션 목록에서 해당 연결을 정리합니다.

[ChatWebSocketHandler](code-examples/backend/backend/business/src/main/java/com/udong/backend/chat/websocket/ChatWebSocketHandler.java) / [ChatMessageService](code-examples/backend/backend/business/src/main/java/com/udong/backend/chat/service/ChatMessageService.java)

## 03. 행사와 채팅방 연동

행사 채팅방을 나갈 때 채팅방 멤버 정보뿐 아니라 연결된 행사 참여 정보도 함께 삭제합니다. 두 작업을 하나의 트랜잭션에서 처리하여 참여 상태가 어긋나는 상황을 줄이고자 했습니다.

## Repository Guide

| 경로 | 내용 |
| --- | --- |
| [code-examples/backend](code-examples/backend) | 팀 프로젝트에서 선별한 채팅 관련 Java 코드 |
| [docs/chat-api.md](docs/chat-api.md) | 채팅 REST API 및 데이터 흐름 |
| [docs/scope.md](docs/scope.md) | 저장소 공개 범위 및 코드 사용 안내 |

이 저장소는 기존 팀 프로젝트의 일부를 소개하는 포트폴리오입니다. 원본 프로젝트와 분리되어 있으며 전체 애플리케이션을 실행하기 위한 저장소는 아닙니다. 공동 작업물의 공개 범위는 팀원과 협의하여 결정합니다.
