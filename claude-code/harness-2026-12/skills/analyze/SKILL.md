---
description: 특정 모듈·흐름·파일·이벤트를 SoT(claude-ref) 우선 확인 후 코드 구조를 분석. onboard의 분석 단계를 반복 실행 가능하게 분리. /analyze <대상>으로 호출.
---

# /analyze — SoT 우선 코드/흐름 분석 (반복용)

`/onboard`(신규 프로젝트 1회 적응)에서 **분석 부분만 떼어 반복 실행**하는 스킬. 특정 대상을 SoT와 코드로 함께 파악한다.

## 입력
분석 대상: 모듈 / 파일 / 이벤트 흐름 / 기능 (예: "VBS 예약 흐름", "복화 게이트", `InternalGateService`)

## 절차

### 1. SoT 우선 확인 (common 먼저 → projects 상세)
도메인 지식 참조 순서:
1. `~/.claude/claude-ref/common/` — **인프라간 흐름(큰 그림) 먼저** (system-overview, port-domain, glossary)
2. `~/.claude/claude-ref/projects/<project_id>/` — 해당 프로젝트 상세 (system-overview, vbs-flow/tss-flow, api-endpoints, data-dict)
3. 로컬 메모리 → 그래도 없으면 사용자 질문 (추측 금지)
- 실무 은어는 `glossary.yaml`로 정식 용어·`code_ref` 식별자 매핑

### 2. 코드 구조 분석
- 진입점·Controller·Service·DB 매핑
- **망 분기(VBS/TSS)·터미널별 분기**를 명시적으로 확인 (같은 기능도 망에 따라 다름)
- code_ref 식별자로 grep (줄번호 금지 — 드리프트)

### 3. SoT ↔ 코드 대조
- SoT 문서 내용과 실제 코드가 일치하는지 확인
- **불일치 발견 = stale 후보** → 사용자에게 알리고 `/kb-check`로 KB 갱신 제안 가능

## 출력
```
## 분석: <대상> (정식 용어)
- SoT 근거: <문서·식별자>
- 망/터미널 분기: <VBS/TSS, 터미널별>

### 구조
- 진입점 → Controller → Service → DB: <식별자 체인>

### SoT ↔ 코드 대조
- 일치: <항목>
- ⚠️ 불일치(stale 후보): <항목> → /kb-check 제안
```

## 가드
- SoT에 없으면 추측 금지 → 사용자 질문.
- 소스 직접 수정 금지(분석 전용). 수정은 사용자 오더 후 builder/fixer.
- 줄번호 금지 — 식별자(file+method/field+분기조건)로.
