---
name: reference-office-doc-text-extraction
description: hwpx·xlsx·pptx 설계서를 텍스트로 뽑는 방법 — hwpx는 섹션이 여러 개라 section0만 뽑으면 안 된다
metadata: 
  node_type: memory
  type: reference
  originSessionId: a3108ae8-9caf-4ca5-b2a0-56247a7b5a75
  modified: 2026-08-05T05:50:25.720Z
---

# 설계서(hwpx·xlsx·pptx) 텍스트 추출

2026-08-05 감리 산출물 5종 대조 때 만든 방법. 스크립트는 세션 scratchpad에 있었으므로 필요하면 재작성한다.

## hwpx

zip이다. 풀면 `Contents/section0.xml`, `section1.xml` … 으로 **본문이 여러 파일에 쪼개져 있다.**

⚠️ **함정: `section0.xml`만 뽑으면 안 된다.** 데이터베이스 설계서는 section0가 163줄인데 전체는 1543줄이었다 — **10분의 1만 나온다.** 반드시 `section*.xml`을 번호순으로 전부 처리해 이어붙일 것.

- 텍스트는 `hp:t` 요소, 표는 `hp:tbl` → `hp:tr` → `hp:tc`
- 네임스페이스 `http://www.hancom.co.kr/hwpml/2011/paragraph`
- 표를 `| a | b |` 형태로 뽑아야 컬럼 정의·인터페이스 명세가 읽힌다
- 44MB hwpx(이미지 포함)가 텍스트로는 97KB였다

## xlsx

`openpyxl` (설치돼 있음, 3.1.5). `load_workbook(data_only=True)`로 수식이 아닌 계산값을 읽는다.
시트마다 `# SHEET: 이름` 헤더를 넣고 행을 `| a | b |`로 뽑으면 grep으로 시트 위치를 찾을 수 있다.
인터페이스 설계서는 시트 65개 = 210KB 텍스트였다.

## pptx

`python-pptx` (설치돼 있음). 도형 순회 시 **그룹 도형은 재귀**로 들어가야 하고, `has_table`인 도형은 표로 따로 뽑는다.
슬라이드마다 `# SLIDE n` 헤더. 화면정의서 75슬라이드 = 93KB.

## 공통

추출본을 `audit/` 같은 곳에 남겨두면 서브에이전트에게 **"몇 줄~몇 줄을 읽어라"** 로 분할 지시할 수 있다. 이게 병렬 대조의 전제다.

## PPT 렌더 검수용 폰트 (2026-09-17)
- 사내 PPT 양식 본문은 `페이퍼로지 5 Medium`, 띠 제목 `페이퍼로지 8 ExtraBold`. WSL 에 없으면 LibreOffice 가 좁은 폰트로 대체해 **넘침을 못 잡고 띠 제목이 비어 보인다.**
- 파일 위치: `/mnt/c/Users/user/AppData/Local/Microsoft/Windows/Fonts/Paperlogy-*.ttf`(9종) + `NanumSquare*.ttf`. `~/.local/share/fonts/` 에 복사 후 `fc-cache -f`. 09-17 설치 완료.
- 🔴 **사내 PPT 양식(`PPT 양식.pptx`)은 폰트를 「사용된 글자만」 부분 내장한다(`saveSubsetFonts="1"`, `ppt/fonts/*.fntdata`).** 그 폰트가 없는 PC(맥 등)에서는 내장 조각을 쓰기 때문에 **새로 써 넣은 글자가 통째로 비어 보인다**(09-17 실측: 들·바·런·데·됩·몇 누락). 조립 후 반드시 `scratchpad ppt/strip_fonts.py in out` 으로 내장 폰트·참조를 걷어낸다. 사용자가 "글자가 안 들어갔다/빠졌다"고 하면 넘침보다 이것부터 의심.

## 인덱스에서 옮긴 요지 (2026-09-29)

- [설계서 텍스트 추출(hwpx·xlsx·pptx)](reference-office-doc-text-extraction.md) — **hwpx는 section*.xml 전부 합쳐야 함**(section0만 뽑으면 1/10만 나옴)
