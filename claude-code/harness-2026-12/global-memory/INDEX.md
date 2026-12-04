# 전역 메모리 색인

모든 프로젝트에 공통으로 적용되는 작업 규칙·참조. 관련 작업 직전에 해당 파일 본문을 Read 한다. 경로는 `~/.claude/global-memory/`.

## Jira
- 🎫 **[Jira 티켓 글은 아주 간결하게](feedback-jira-comment-brevity.md)** 🔴`createJiraIssue`·`addCommentToJiraIssue` 직전에 이 파일을 읽는다
- 🎯 **[남은 일은 무조건 Jira 기준](feedback-jira-is-the-baseline.md)** ⭐"뭐 남았냐"에 문서부터 뒤지지 말 것
- [Jira MCP 대용량 응답 처리](reference-jira-mcp-large-response-handling.md) 파일로 떨어지면 Read 말고 jq로 자를 것

## 질문·보고 방식
- 🙋 **[막혔다고 말한 것만 질문한다](feedback-ask-only-what-blocks.md)** 판단 N건이면 질문도 N건, 조사로 답 나오는 건 조사
- 🔎 **[로그 쿼리는 말만 하고 바로 돌린다](feedback-show-log-query-before-running.md)** 🔴3회 지적. 허락 아님, 턴 안 끊고 최종 답변에 쿼리 모음
- ⏱️ **[시간은 초로 통일](feedback-use-seconds-not-ms.md)** ⭐밀리초 쓰지 않는다

## 문서 작성
- 🗒️ **[외부용 자료는 개조식 건조체](feedback-external-material-dry-tone.md)** 외부용 문서·시각화에 "입니다/했습니다"·홍보 문구 금지
- 📝 **[보고서 초안은 원문 해석을 사실처럼 옮기지 않는다](feedback-report-draft-source-fidelity.md)** ⭐보고서·설계서 초안 쓸 때 먼저
- 🤫 **[동료용 문서는 상대 코드를 안 본 전제로](feedback-docs-for-peers-no-code-reading-trace.md)** ⭐앱 개발자 가이드에 상대 함수명·구조 쓰지 않는다
- 🧹 **[동료용 문서에 내 환경 우회법 쓰지 않기](feedback-docs-no-local-env-workarounds.md)** README·가이드 쓰기 전. 내 검증 환경 문제는 메모리에만

## 설계·구현 태도
- 🛑 **[우회책(@Lazy 등)은 커밋 전에 고리·선택지 먼저](feedback-confirm-before-design-workaround.md)** ⭐기동 실패를 어노테이션으로 조용히 막지 않는다
- 🖼️ **[스키마는 ERD 페이지로 먼저 확인](feedback-confirm-schema-with-diagram.md)** ⭐DDL 쓰기 전 필수
- 🧱 **[DB 설계는 테이블 설계자 관점만](feedback-table-designer-scope.md)** ⭐언제·어떻게 쓰는지는 묻지도 설계하지도 않는다
- 📨 **[넘긴 DDL·명세는 이름을 바꾸지 않는다](feedback-dont-touch-delivered-contracts.md)** ⭐전달본은 추가만, 바꿀 땐 재전달 필요부터 말한다

## 브랜치
- 🌳 **[브랜치 작업은 git worktree 폴더에서, 세션은 주 리포에서](feedback-git-worktree-per-branch.md)** ⭐브랜치 따기 전. 끝나면 worktree·로컬 브랜치 삭제(12-01)

## 도구 함정
- 🛰️ **[외부 원격 작업 중 Orca CLI로 세션 열기·먹통 세션 살리기](reference-orca-remote-session.md)** `orca terminal create --command "claude --remote-control <이름>"`, `terminal read/send`
- ⚠️ **[거부된 git checkout 은 워킹트리를 반쯤 덮는다](feedback-rejected-checkout-leaves-partial-tree.md)** 브랜치 전환 거부되면 먼저 `git status`
- [설계서 텍스트 추출(hwpx·xlsx·pptx)](reference-office-doc-text-extraction.md) hwpx는 section*.xml 전부 합쳐야 함
- 🏛️ **[eGov 5.0 Maven 좌표·로깅 충돌](reference-egovframe-5-maven.md)** artifactId가 `egovframe-rte-*`로 바뀜, 저장소는 curl UA 차단. log4j2로 맞춘다
