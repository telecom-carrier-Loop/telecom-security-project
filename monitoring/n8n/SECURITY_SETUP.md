# n8n 비밀값 설정

워크플로 5개에서 Discord Webhook URL과 X-API-Key 고정값을 제거했습니다.
`LOOP_DISCORD_WEBHOOK_URL`, `LOOP_SECURITY_API_KEY`를 n8n 실행 환경에 주입하세요.
예시 파일은 `.env.example`이며 실제 `.env`는 커밋하지 않습니다.
환경변수 접근이 차단된 환경에서는 관리자가 n8n Credentials의 Header Auth 등을 생성해 노드에 연결하세요.
브라우저 코드·워크플로 JSON에 새 비밀값을 입력해 내보내지 마세요.

기존에 노출된 API 키와 Discord Webhook은 폐기·재발급해야 합니다. 파일 삭제만으로 기존 키가 무효화되지 않습니다.
기존 커밋·태그·포크·PR 캐시에는 원본이 남습니다. 팀원과 작업 중단·재클론 일정을 맞춰 이력 정리를 진행하세요.
현재 수정은 정상 커밋으로 적용하며 공유 이력을 강제 변경하지 않습니다.
