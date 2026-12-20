# 신도대장 — 사찰 종무행정 통합장부 (Google Apps Script 단독 웹 앱)

사찰 종무실의 신도 가족대장·가족구성원·영가명단·기도접수를 구글 시트 4개 탭에 두고,
Apps Script 웹 앱 하나로 조회·연말정산 확인서·법당 태블릿 축원카드·신규 등록을 처리하는 도구입니다.

> 예시 데이터(20가족)의 이름·주소·연락처(`010-****-0101` 꼴)는 모두 가상의 자리표시자입니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `gas/Code.gs` | 서버 코드 (시트 연결, 조회·등록 API, `setupAll`, `expandTo200Families`) |
| `gas/index.html` | 웹 앱 화면 (신도관리 · 기도접수 · 기도탭 · 축원카드) |
| `gas/appsscript.json` | Apps Script 매니페스트 (Asia/Seoul, V8, 웹 앱 설정) |
| `배포_안내.md` | 구글 시트 업로드부터 웹 앱 배포까지 차근차근 안내 |

## 동작 요약

- **신도관리**: 이름(대표·구성원·영가), 연락처 뒷자리, 주소, 가족ID로 검색 → 가족카드(구성원 만 나이·영가·기도접수·연도별 합계) · 신규 가족/구성원/영가 등록
- **기도접수**: 기도 접수 등록 · 연도·기도종류별 기도비 합계와 납부내역 확인서 미리보기·인쇄(PDF)·CSV
- **기도탭**: 데이터에 있는 기도종류 × 연도별 목록 카드 → 누르면 해당 축원카드로 이동
- **축원카드**: 법당 태블릿용 생축/영가 축원카드 (큰 글씨, 야간 모드, 전체 화면, 화면 꺼짐 방지, 이전/다음, 축원 완료 체크)
  - 생축: 주소 → 대표자 → 연도·기도종류 → 가족구성원 목록
  - 영가: `망부 김해 후인 김두식 영가` (본관 괄호 없음) + 제사일

## 배포 메모

- `gas/Code.gs`의 `getSS_()`는 이 배포 환경에 맞춰 `SpreadsheetApp.openById('<스프레드시트 ID>')`로 연결합니다.
  (시트에서 `확장 프로그램 → Apps Script`로 연 바운드 프로젝트로 쓸 때는 `SpreadsheetApp.getActiveSpreadsheet()`로 바꾸면 됩니다.)
- 첫 1회 함수 선택 상자에서 `setupAll`을 실행하면 4개 탭과 서식이 준비되고, 빈 시트이면 예시 20가족이 채워집니다.
- 배포 → 새 배포 → 웹 앱 (실행: 나, 액세스 권한: 모든 사용자)로 `/exec` 주소를 받습니다.
  법당 태블릿은 주소 끝에 `?page=tablet`을 붙여 바로가기로 엽니다.
- `expandTo200Families()`는 200가족 확장 시험용 함수입니다. 운영 시트가 아니라 복사본에서만 실행하세요.

## Apps Script 배포본 메모 (2026-12-20)

- 이 프로젝트는 `index.html` 원문(약 161KB)을 Apps Script 편집기에 그대로 넣으면 편집기 저장이 실패하고, HtmlService가 내보내는 HTML도 160KB 부근에서 잘릴 수 있어,
  `gas/index_loader.html`(gzip+base64로 압축한 원문을 브라우저에서 풀어 `document.write`로 실행하는 48KB 짜리 껍데기)을 앱스스크립트의 `index` 파일로 배포했습니다.
- `doGet`의 `?page=tablet` 치환은 껍데기 안의 `__TBL_INITIAL_PAGE__` 자리를 거쳐 원문에 전달됩니다.
- 압축 해제(`DecompressionStream`)를 지원하지 않는 아주 오래된 브라우저에서는 GitHub Raw의 `gas/index.html`을 내려받아 실행합니다.
- 실제 원문을 고치면 `index_loader.html`도 다시 만들어야 합니다(`tmp/gas-verify/index_loader.html` 생성 스크립트 참고).

---

[화엄세계 — 복지계 DX·AX 경험 공유](https://bachteardc-rgb.github.io/hwaeom/)
