# 백한천 · Java / Spring 백엔드 개발자

메시지를 저장한 뒤 상대방의 화면에 도착하기까지, 각 단계에서 실패하거나 중복될 수 있는 상황을 살펴봅니다.  
최근에는 여러 서버에 접속한 사용자 사이에서 **DM과 알림을 실시간으로 전달하는 기능**을 구현했습니다.

## [옷장을 부탁해](https://github.com/sb13-team2-advanced/sb13-otboo-team2) · 패션 SNS

팔로우, 1:1 메시지, 실시간 알림을 담당했습니다.

| 해결할 문제 | 구현과 관련 PR |
| --- | --- |
| 저장에 실패한 DM이 상대방에게 먼저 보일 수 있습니다. | [트랜잭션 커밋 후 WebSocket으로 DM을 전송했습니다.](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/88) |
| 같은 이벤트를 다시 처리하면 알림이 중복될 수 있습니다. | [Outbox에 이벤트를 기록하고 Kafka 소비 시 처리 이력을 확인했습니다.](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/120) |
| 수신자가 다른 서버에 연결돼 있으면 해당 서버까지 메시지를 보내야 합니다. | [Redis Pub/Sub으로 서버 간 메시지를 전달하고 각 서버가 WebSocket과 SSE로 전송하도록 했습니다.](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/124) |

<details>
<summary>같은 서버에 연결된 사용자에게 DM이 두 번 가지 않도록 한 방법</summary>

발행 서버가 직접 DM을 보내고 Redis에서 같은 메시지를 받아 다시 보내면 수신자는 DM을 두 번 받습니다. Redis를 사용할 때는 발행 서버도 구독을 통해서만 메시지를 전달하도록 경로를 통일했습니다.

Redis Pub/Sub은 메시지를 보관하지 않습니다. 실시간 전송을 놓친 사용자는 [대화 내역 조회 API](https://github.com/sb13-team2-advanced/sb13-otboo-team2/pull/92)로 저장된 DM을 확인할 수 있습니다.

</details>

## [모뉴](https://github.com/sb13-part3-team03/sb13-monew-team03) · 뉴스 서비스

사용자 활동 내역과 알림 API를 담당했습니다. **최근 활동 10개 중 하나를 삭제하면 이전 기록이 빈자리를 채우도록** MongoDB에 활동 이력을 보관하고 조회할 때만 10개로 제한했습니다. 원본 데이터의 변경이 커밋된 뒤에 활동 내역을 갱신했습니다.

[활동 내역 갱신과 조회](https://github.com/sb13-part3-team03/sb13-monew-team03/pull/47) · [알림과 활동 내역 테스트](https://github.com/sb13-part3-team03/sb13-monew-team03/pull/72)

## [HR Bank](https://github.com/Sprint-4team/sb13-HRBank-team04) · 인사 관리 서비스

직원 데이터의 CSV 백업과 백업 상태 관리를 담당했습니다. 마지막 백업과 전체 이력을 조회하는 API를 구현하고, 근태 관리 기능은 API부터 React 화면까지 연결했습니다.

[백업 이력 조회](https://github.com/Sprint-4team/sb13-HRBank-team04/pull/10) · [근태 관리 API와 화면](https://github.com/Sprint-4team/sb13-HRBank-team04/pull/18)
