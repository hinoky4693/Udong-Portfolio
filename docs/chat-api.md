# 채팅 API 및 데이터 흐름

## REST API

| Method | Path | 기능 |
| --- | --- | --- |
| POST | /v1/chat/rooms | 채팅방 생성 |
| POST | /v1/chat/rooms/{typeCode}/{targetId}/members | 채팅방 멤버 추가 |
| GET | /v1/chat/rooms?clubId=... | 동아리 내 내 채팅방 조회 |
| GET | /v1/chat/rooms/{chatId}/participants | 참여자 조회 |
| DELETE | /v1/chat/rooms/{chatId}/leave | 채팅방 퇴장 |
| DELETE | /v1/chat/rooms/{chatId} | 생성자의 채팅방 삭제 |
| GET | /v1/chats/{roomId}/messages | 최근 메시지 조회 |

## 처리 구조

- ChatRoomService: 방 생성, 참여 조건 확인, 멤버 등록 및 퇴장 처리.
- ChatRoom: 방의 유형 및 연결 대상을 관리하고, 두 값의 조합에 유니크 제약조건을 적용.
- ChatMessageService: 메시지 저장 및 최근 메시지 조회.
- ChatWebSocketHandler: 연결 세션 관리, 메시지 저장 요청 및 방 단위 브로드캐스트.

현재 구현은 단일 서버의 메모리에서 연결 세션을 관리하는 방식입니다. 여러 서버에 걸친 메시지 전달이나 운영 환경 보안 강화를 위한 기능은 별도로 검토해야 합니다.
