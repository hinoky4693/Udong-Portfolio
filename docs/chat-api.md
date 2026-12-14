# 채팅 API

| Method | Path | 기능 |
| --- | --- | --- |
| POST | /api/v1/chat/rooms | 채팅방 생성 |
| POST | /api/v1/chat/rooms/{typeCode}/{targetId}/members | 멤버 추가 |
| GET | /api/v1/chat/rooms?clubId=... | 동아리 내 내 채팅방 조회 |
| GET | /api/v1/chat/rooms/{chatId}/participants | 참여자 조회 |
| DELETE | /api/v1/chat/rooms/{chatId}/leave | 채팅방 퇴장 |
| DELETE | /api/v1/chat/rooms/{chatId} | 채팅방 삭제 |
| GET | /api/v1/chats/{roomId}/messages | 최근 메시지 조회 |

WebSocket: /api/ws/chat

ChatRoomService에서 채팅방 유형과 참여 조건을 확인합니다. ChatMessageService가 메시지를 저장하고 ChatWebSocketHandler가 같은 방의 연결 세션으로 전달합니다. 현재 구현의 메시지 브로드캐스트는 단일 서버 메모리 기반입니다.
