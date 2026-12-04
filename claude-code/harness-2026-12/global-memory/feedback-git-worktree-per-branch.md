---
name: feedback-git-worktree-per-branch
description: 브랜치 작업은 worktree 폴더에서, 세션은 주 리포에서만(A안). 끝나면 worktree·로컬 브랜치 삭제
metadata:
  type: feedback
---

모든 프로젝트에서 새 브랜치 작업은 `git worktree` 폴더에서 한다. 주 리포는 기준 브랜치에 그대로 두고 checkout으로 옮기지 않는다. 규칙 본문은 전역 CLAUDE.md 「브랜치 작업 방식」.

- 생성: `git worktree add <주 리포 부모>/<리포명>-wt/<티켓키> -b <브랜치명> <기준 브랜치>`, 경로를 사용자에게 알려 IDE로 열게 함
- 세션은 주 리포 폴더에서만 연다(A안). 파일은 worktree 절대경로, git은 `git -C`
- 끝나면(push·머지 완료): status 확인 → `git worktree remove` → `git branch -d` → `git worktree list`

**Why:** 2026-12-01 사용자 "브랜치가 계속 꼬여… 깃 워크트리에 하자. 앞으로 모든 세션은 작업을 이렇게". 한 폴더에서 checkout을 반복하다 stash·target/·미커밋이 섞였다. 세션을 worktree에서 열면 메모리가 경로 기반이라 MEMORY.md·SoT를 못 읽어 A안(세션은 주 리포)을 골랐다.

**How to apply:** 티켓 착수 시 바로 worktree를 판다. 병렬 세션은 띄우지 않고 순차 처리.
