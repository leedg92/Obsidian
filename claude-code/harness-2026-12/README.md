# Claude Code 하네스 백업 (2026-12-04)

회사 PC의 `~/.claude` 설정에서 회사 고유 정보를 빼고 일반화한 사본. 폴더 구조는 `~/.claude`와 같다.

## 들어 있는 것

| 경로 | 내용 |
|---|---|
| `CLAUDE.md` | 전역 규칙(존댓말, 코딩 규칙, 주석 규칙, 줄표 금지, 브랜치·worktree, 오케스트레이션, 설계 원칙, 회고 등) |
| `settings.json` | 훅 13종, 권한 허용 목록, 플러그인·마켓플레이스, env |
| `personas/` | 빌더·검토자·테스터·수정자 |
| `skills/` | analyze, ask, onboard(개인 KB용), eli5, humanizer, orchestration(Orca) |
| `global-memory/` | 프로젝트 공통 작업 습관 메모리 19건 + `INDEX.md` |
| `mcp-servers.json` | MCP 서버 목록(`~/.claude.json`의 `mcpServers` 부분만) |

## 뺀 것

- 인증 파일, 세션·히스토리·업로드·캐시
- 프로젝트별 메모리(`projects/`), 사내 KB(`claude-ref/`)
- 사내 전용 스킬(주간보고, 팀 주간보고 취합, 인터페이스 등록, kb-check), 이슈트래커 페르소나
- 사내 GitLab 마켓플레이스 플러그인(gov-pmo-kit, sysdesign-pipeline), 사내 MCP(interface-api)
- 회사 리포 경로가 들어간 권한 허용 항목, 사내 KB 동기화 훅
- 회사 전용 메모리(Jira 사이트 환경, 검토자 지정, 사내 티켓 가이드, 사내 명세 양식 등)

## 새 PC 설치

1. Claude Code 설치 후 한 번 실행해 로그인한다.
2. 파일 복사(WSL·Linux·macOS 기준)
   ```bash
   SRC=<이 폴더 경로>
   cp "$SRC/CLAUDE.md" "$SRC/settings.json" ~/.claude/
   cp -r "$SRC/personas" "$SRC/skills" "$SRC/global-memory" ~/.claude/
   ```
3. MCP 서버 등록: `mcp-servers.json`의 서버를 `claude mcp add`로 하나씩 넣거나, `~/.claude.json`의 `mcpServers`에 붙여 넣는다.
   - `magic`은 21st.dev API 키가 필요하다. `atlassian`은 개인 Atlassian 계정이 있을 때만 쓴다.
4. 플러그인: Claude Code 첫 실행 때 `settings.json`의 마켓플레이스(hwpx, 365-skills, ponytail)를 받는다. 안 받아지면 `/plugin`에서 직접 설치한다.
   - claude-mem은 `/plugin marketplace add thedotmack/claude-mem` 후 설치한다.
5. 자리표시자 채우기
   - `CLAUDE.md`: `<JIRA_SITE>`, `<JIRA_CLOUD_ID>`, `<MY_JIRA_ACCOUNT_ID>` (Jira를 안 쓰면 비워 둔다. 「티켓 기반 작업 원칙」 절은 Atlassian MCP가 연결된 세션에서만 적용된다)
   - `settings.json` env: `HWPX_AUTOMATION_WORKSPACE_ROOTS`
   - `global-memory/reference-orca-remote-session.md`: Orca 설치 경로

## 알아둘 점

- `settings.json`의 훅 대부분(`ORCA_AGENT` 들어간 것)은 Orca 앱이 넣은 것이다. Orca를 안 쓰면 지워도 된다.
- `CLAUDE.md`의 Jira·주간보고·감리·hwpx 규칙은 회사 업무 방식에 맞춘 것이다. 개인 작업에 안 맞으면 절 단위로 지운다.
- `claude-ref`(SoT 문서) 경로는 규칙에 남겨 두었다. 개인 KB를 `~/.claude/claude-ref/`에 만들면 analyze·ask·onboard 스킬이 그대로 동작한다.
- 원본의 compact 훅 문구가 「람다/Stream 금지」로 남아 있어 `CLAUDE.md`(조건부 허용)와 어긋났다. 이 사본에서는 `CLAUDE.md` 기준으로 맞췄다.
