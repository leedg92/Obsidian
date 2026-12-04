---
name: reference-jira-mcp-large-response-handling
description: Jira MCP의 JQL 조회는 응답이 커서 파일로 떨어진다 — 처음부터 jq로 잘라 읽을 것
metadata: 
  node_type: memory
  type: reference
  originSessionId: da59107a-463a-4a42-85c9-47350128b08e
  modified: 2026-08-10T23:28:23.409Z
---

# Jira MCP JQL 조회는 응답이 크다

`mcp__atlassian__searchJiraIssuesUsingJql`은 **10~30건만 넘어도 토큰 한도를 초과**해 결과가 파일로 저장된다.
`fields`를 좁혀도 소용없다 — 이슈마다 `project`(아바타 URL 4개)·`assignee`(아바타 4개)·`status`·`issuetype` 메타가 통째로 붙는다.
2026-08-11 세션에서 세 번 연속 겪었다 (미완료 티켓 23건 = 95KB, 에픽 60건 = 138KB).

## 대응

파일 경로가 결과에 나오면 **Read 하지 말고 jq로 바로 자른다.**

```bash
jq -r '.issues.nodes[] | [.key, .fields.status.name, (.fields.duedate // "-"), .fields.summary] | @tsv' <저장된경로>
```

정렬이 필요하면 뒤에 `| sort -t$'\t' -k3` 같은 걸 붙인다.

**소량 조회는 그대로 받아도 된다** — 1~2건 특정 키 조회(`key in (A, B)`)는 파일로 안 떨어진다.
필드 구조(에픽=`parent`, 릴리즈=`fixVersions`, 모듈=`labels`)를 확인할 때 이 방식이 편하다.


