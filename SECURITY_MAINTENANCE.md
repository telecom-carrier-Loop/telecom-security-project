# Security maintenance

실제 `.env`, API 키, 봇 토큰, Discord Webhook URL, 개인키는 저장소에 넣지 않습니다.
새 값은 서비스의 환경변수·Secret 저장소에 입력하며 예시는 빈 값만 제공합니다.
보안 정리 전 노출된 값은 폐기·재발급해야 합니다. 현재 파일에서 제거해도 Git 이력에는 남습니다.
공유 이력 정리는 팀원과 일정 조율 후 별도로 수행하세요.

검사: Gitleaks v8.30.1 기본 규칙과 Discord/n8n 추가 규칙을 사용합니다.
`gitleaks dir . --redact=100 --config .gitleaks.toml`로 작업 파일을 검사하세요.
전체 이력은 `gitleaks git . --log-opts=--all --redact=100 --config .gitleaks.toml`로 검사합니다.
