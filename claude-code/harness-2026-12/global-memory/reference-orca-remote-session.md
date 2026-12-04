---
name: reference-orca-remote-session
description: 외부(노트북 원격) 작업 중 Orca CLI로 새 Claude 세션을 원격 제어로 열거나, 먹통 세션 화면을 읽고 답하는 방법
metadata:
  type: reference
---
사용자가 외부에서 노트북으로 Remote Control 세션을 쓰다가 다른 세션이 멈추면(승인 창·질문 대기 등), 원격 화면에서는 그 질문이 안 보인다. 이때 살아 있는 Claude 세션이 Orca CLI로 대신 처리한다.

- Orca CLI(Windows 설치본): `/mnt/c/Users/user/AppData/Local/Programs/orca/resources/bin/orca.exe` (WSL PATH에는 없음. `ORCA_CLI_COMMAND` 환경변수가 있으면 그 값 우선)
- 상태 확인: `orca status --json`
- 새 세션(원격 제어 켜서) 열기:
  `orca terminal create --worktree path:<리포 경로> --title <이름> --command "claude --remote-control <이름>" --focus`
  → Orca에 탭이 생기고 claude.ai·앱 원격 목록에 <이름>으로 뜬다
- 먹통 세션 살리기:
  - `orca terminal list --json` 으로 핸들 찾기
  - `orca terminal read --terminal <핸들>` 로 화면(승인 창·질문) 읽기
  - `orca terminal send --terminal <핸들> --text "<답>" --enter` 로 답 입력, `--interrupt` 로 끊기
- 화면 잠금 상태에서도 동작(키 입력이 아니라 Orca 런타임 경유)

주의:
- 다른 세션에 대신 입력하는 건 그 세션 승인을 대신 누르는 것 → 무엇을 입력할지 사용자에게 먼저 알리고 한다
- 같은 리포에 세션 추가는 「한 리포 = 한 세션」 규칙과 충돌 → 먹통 세션 대체용으로만, 열기 전에 기존 세션 정리 여부 확인
- 2026-10-29 실제 사례: 작업 세션 하나가 컴파일/push 질문으로 멈췄는데 사용자가 원격이라 못 봐서 작업이 밀림
