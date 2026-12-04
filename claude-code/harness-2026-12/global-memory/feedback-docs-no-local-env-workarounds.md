---
name: feedback-docs-no-local-env-workarounds
description: 동료에게 넘기는 README·가이드에 내 검증 환경(WSL 네이티브 도커 등)에서만 필요했던 우회법을 쓰지 않는다
metadata:
  type: feedback
---

동료용 문서에는 상대 환경에서 필요한 것만 쓴다. 내가 검증하다 겪은 이 PC 전용 문제(예: WSL 네이티브 도커라 `host.docker.internal` 이 안 닿아 `docker network connect` 로 우회)는 문서에 옮기지 않는다.

**Why:** 2026-10-13 포트링크 infra README 에 관제 연결 우회법을 넣었다가 사용자 지적("도커환경 우회법같은건 왜....쓴거야"). 구현 담당은 원래 그 주소로 잘 쓰고 있어 혼란만 준다.

**How to apply:** 문서 쓰기 전 "이 내용이 받는 사람 환경에서도 필요한가"를 확인. 내 환경 문제는 메모리(작업 기록)에만 남긴다. 관련: [[feedback-docs-for-peers-no-code-reading-trace]]
