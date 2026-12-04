---
name: feedback-use-seconds-not-ms
description: 시간 수치는 밀리초가 아니라 초로 통일해서 보고한다. 둘을 섞으면 사용자가 헷갈린다
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 6e410933-56af-4ee5-a645-3aedc775d223
  modified: 2026-09-14T03:20:41.179Z
---

시간을 말할 때는 **항상 초 단위**로 쓴다. 밀리초를 쓰지 않는다.

**Why:** 2026-09-14 API 타임아웃 분석에서 구간은 밀리초, 타임아웃은 초로 섞어 쓰다가
"두 개 혼재해서 쓰니까 계속 헷갈린다"는 지적을 받았다. 10초 제한과 16ms/행을 같은 표에서 비교해야 하는 상황이었다.

**How to apply:**
- 14.7ms → 0.015초, 2553ms → 2.6초, 5.8ms → 0.006초
- 표에서도 단위를 초로 통일하고 소수점 자리로 크기를 표현한다
- 로그 원문을 인용할 때만 원래 단위(msec)를 그대로 둔다

