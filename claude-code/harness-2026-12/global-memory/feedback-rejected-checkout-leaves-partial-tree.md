---
name: feedback-rejected-checkout-leaves-partial-tree
description: Bash 로 띄운 git checkout 이 사용자 거부로 중간에 죽으면 HEAD 는 안 움직이고 워킹트리만 반쯤 덮인다 — 거부 직후 git status 부터 확인
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9b7dc3e2-7281-4a11-8b47-adebe5c21acb
  modified: 2026-09-07T08:29:25.219Z
---

2026-09-07 `git checkout develop && ...` 을 Bash 로 띄웠다가 사용자가 중간에 거부(interrupt)했다. HEAD 는 그대로인데 **추적 파일 128개가 대상 브랜치 내용으로 덮이고 새 파일 16개가 생긴 채** 남았다(mtime 전부 같은 초). 한 파일은 지워지고 새 내용은 안 써진 상태였다.

**Why:** 거부 시 프로세스가 쓰기 도중 죽는다. 그 다음 `git checkout` 은 "local changes would be overwritten" 로 막혀 원인을 모르면 사용자 작업분으로 오판한다.

**How to apply:**
- 브랜치 전환 Bash 가 거부됐으면 **바로 `git status --short | grep -v '^??' | wc -l`** 을 본다. 0 이 아니면 이 사고다
- 판정: 직전에 트리가 깨끗했고, `git diff <대상브랜치> --name-only` 와 대조해 변경분이 전부 대상 브랜치 내용이며 mtime 이 한 초에 몰려 있으면 사용자 작업이 아니다
- 복구: `git checkout -- .` + 그 초에 생긴 untracked 경로만 `rm -rf`(루트의 문서·SQL 은 건드리지 않는다). 다른 git 프로세스가 `index.lock` 을 잡고 있으면 먼저 죽인다
- 관련:
