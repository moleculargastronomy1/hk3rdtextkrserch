# 붕괴 3rd 메인스토리 텍스트 검색기 (`hk3rdtextkrserch`) 구조 분석 및 개선 제안

> 분석 기준: `main` 브랜치 커밋 `fc780d4` (`https://github.com/moleculargastronomy1/hk3rdtextkrserch.git`)
> 참고 비교 대상: `E:\hsrArchive` (열차 아카이브 검색 구조)

---

## 1. 프로젝트 개요 및 저장소 현황

별도의 빌드 도구나 프레임워크 없이 정적 파일로 구성되어 있으며, GitHub Pages 등 정적 호스팅 환경을 전제로 동작하는 클라이언트 사이드 대사 검색기다.

- **원격 저장소**: `https://github.com/moleculargastronomy1/hk3rdtextkrserch.git`
- **브랜치 / 기준 커밋**: `main` / `fc780d4` (총 17개 커밋)
- **배포/실행 방식**: 정적 HTTP 서버(GitHub Pages 또는 로컬 웹 서버)에서 `index.html`이 동일 경로의 `./dialogue.json`을 `fetch`하여 브라우저 메모리 내에서 검색

### 트래킹 파일 현황

| 파일 | 크기 | 줄/구성 | 역할 및 비고 |
| --- | ---: | --- | --- |
| [index.html](file:///E:/hk3rdtextkrserch/index.html) | 29,540 bytes | 510줄 | HTML + CSS + Vanilla JS 올인원 단일 파일 |
| [dialogue.json](file:///E:/hk3rdtextkrserch/dialogue.json) | 17,693,243 bytes (약 17.7 MB) | JSON 배열 (122,517건) | 런타임에서 전체 다운로드·파싱하는 대사 데이터 |
| [main_all.xlsx](file:///E:/hk3rdtextkrserch/main_all.xlsx) | 5,720,686 bytes (약 5.7 MB) | `대사` 시트 (`$A$1:$C$122518`) | 원본 엑셀 파일(헤더 1행 + 122,517행). 런타임 미사용이나 저장소 루트에 포함됨 |

---

## 2. 데이터 구조 및 실측 분석 (`dialogue.json`)

### 레코드 스키마

```json
{
  "chapter": "1부 1장",
  "speaker": "무라타 히메코",
  "text": "키아나, 상황을 보고해."
}
```

### 실측 통계

- **총 레코드 수**: `122,517`건 (`chapter`, `speaker`, `text` 3개 키가 모든 레코드에 존재)
- **빈 값 현황**:
  - `chapter`: `0`건 (모든 레코드 채워짐)
  - `speaker`: `5,746`건 (빈 문자열 `""`, 내레이션/설명류)
  - `text`: `0`건 (모든 레코드 채워짐)
- **대사 길이**: 평균 `34.3`자, 최대 `176`자, 개행(`\n`) `0`건
- **고유 장(`chapter`)**: `62`개
  - **1부**: `1부 1장` ~ `1부 42장` (`6장`·`7장` 누락, `1부 9-EX1장`, `1부 9-EX2장`, `1부 11-EX1장` 포함)
  - **2부**: `2부 1장` ~ `2부 14장` (`2부 3장 EX`, `2부 7장 EX`, `2부 9장 EX`, `2부 10장 EX`, `2부 11장 EX` 포함, `2부 10장` 본편 없음)
  - **기타**: `미분류` (`13,008`건)
- **장 연속성(매우 유리한 특성)**: `62`개 장 전환 횟수가 정확히 `62`회, 비연속 전환 `0`건으로 **장별로 완전히 연속된 블록**으로 정렬되어 있다. 향후 장 단위 샤딩 및 경계 처리에 추가 정렬 비용 없이 바로 활용할 수 있다.
- **고유 화자(`speaker`)**: `1,049`개
  - 상위 화자: `{PJMS_NICKNAME}` (`5,748`건), `""` (`5,746`건), `제레` (`5,096`건), `메이` (`4,410`건), `송작` (`4,220`건), `후카` (`3,846`건), `내레이션` (`3,815`건), `코랄리` (`3,302`건), `키아나` (`3,249`건), `세나디아` (`3,248`건) 등
  - `speaker` 필드에 `{PJMS_NICKNAME}`이 포함된 총 건수는 `5,789`건(단독 일치 `5,748`건 + 복합 표기 `41`건)

### 원문 내 미처리 마크업·치환 토큰 현황

현재 UI는 원문 문자열을 그대로 이스케이프 출력하므로 아래 게임 내부 토큰·리치 텍스트 태그가 사용자에게 그대로 노출되고 검색 일치에도 영향을 준다.

| 유형 | 대표 토큰 / 태그 | 검출 건수 | 비고 |
| --- | --- | ---: | --- |
| 화자/닉네임 치환 | `{PJMS_NICKNAME}` | 화자 `5,789` / 본문 `893` | 드림시커/플레이어 닉네임 플레이스홀더 |
| 화자/닉네임 치환 | `{DLC_NICKNAME}` | 본문 `35` | DLC 주인공 닉네임 플레이스홀더 |
| 성별 분기 토큰 | `{F:언니}` / `{M:누나}` | `83` / `81` | 외에 `{F:그녀}`(`7`)/`{M:그}`(`7`), `{F:그녀들}`(`3`)/`{M:그들}`(`2`), `{F:에}`(`2`)/`{M:어}`(`2`) 등 |
| 루비(주석) 태그 | `{RUBY_B#...}...{RUBY_E#}` | `124` (`{RUBY_E#}` 기준) | 예: `{RUBY_B#영원한 밤의 도시}...{RUBY_E#}` |
| 색상 태그 | `<color=#...>` / `</color>` | `602` (`</color>` 기준) | `<color=#e13838>`(`132`), `<color=#FF5E41FF>`(`125`) 등 |
| 기울임 태그 | `<i>` / `</i>` | `256` | HTML 미해석으로 리터럴 노출 |
| 크기 태그 | `<size=...>` / `</size>` | `40` | `<size=17>`(`38`) 등 |

*(참고: `<과부하 ON. HP 잔량에 주의하세요>` 같은 서술형 꺾쇠 문구는 태그가 아니므로 파싱 시 속성/태그명 패턴으로 구분 필요.)*

---

## 3. 애플리케이션 아키텍처 (`index.html` 상세 분석)

### 전체 데이터 흐름

```mermaid
flowchart TD
  A["페이지 진입 (index.html)"] --> B["테마 초기화 (FOUC 방지 + localStorage)"]
  B --> C["loadData(): file:// 프로토콜 검사"]
  C --> D["fetch('./dialogue.json') 17.7 MB 일괄 다운로드"]
  D --> E["2,000건 청크 단위 순회 (setTimeout(0) 양보)"]
  E --> F["records[] 원본 + searchIndex[] 소문자 사본 이중 적재"]
  F --> G["검색어 입력 및 submit -> search()"]
  G --> H["2,000건 청크 선형 스캔 (단일 includes)"]
  H --> I["matches[] 인덱스 배열 갱신 (searchVersion 경쟁 방지)"]
  I --> J["renderPage(): 50건 슬라이스 + highlight() + innerHTML"]
  J --> K["대사 버튼 클릭 -> openContext(recordIndex)"]
  K --> L["renderContext(): 전체 배열 기준 index-20..index+20 모달 표시"]
```

### 주요 모듈별 구현 분석

1. **테마 관리 (`<head>` L8–15, IIFE L247–273)**
   - `<head>` 인라인 스크립트에서 `localStorage.getItem('dialogue-theme')` 또는 `prefers-color-scheme`을 읽어 `document.documentElement.dataset.theme`을 즉시 설정해 초기 깜박임(FOUC)을 방지한다.
   - CSS 변수(`--bg`, `--card`, `--text`, `--accent`, `--mark` 등)로 라이트/다크 팔레트를 깔끔하게 분리했다.
   - OS 테마 변경 이벤트(`systemTheme.addEventListener('change', ...)`)에도 반응한다.

2. **데이터 로딩 및 인덱싱 (`loadData()` L383–432)**
   - `file://` 직접 열기를 감지해 안내 에러를 표시한다.
   - `fetch('./dialogue.json')` → `response.json()`으로 17.7 MB 전체를 일괄 파싱한 뒤 `CHUNK_SIZE = 2000` 단위로 `pause()`(`setTimeout(resolve, 0)`)를 끼워 UI 스레드 블로킹을 완화한다.
   - 각 항목을 `{ chapter, speaker, text }` 객체로 `records[]`에 저장하고, `[chapter.toLowerCase(), speaker.toLowerCase(), text.toLowerCase()]` 튜플을 `searchIndex[]`에 중복 저장한다.
   - 실패 시 `#errorBox`와 `다시 시도` 버튼(`#retryButton`)으로 재시도를 지원한다.

3. **검색 엔진 및 하이라이트 (`search()` L352–382, `highlight()` L298–310)**
   - `searchVersion` 카운터를 이용해 이전 비동기 검색 루프를 안전하게 중단(경쟁 상태 방지)한다.
   - `fields[0].includes(loweredQuery) || fields[1].includes(loweredQuery) || fields[2].includes(loweredQuery)` 방식으로 단일 부분 문자열 일치만 검사한다.
   - `highlight()`는 `escapeRegExp()`로 정규식 특수문자를 이스케이프하고, 일치 구간과 비일치 구간에 각각 `escapeHTML()`을 적용하여 XSS를 안전하게 방어한다.

4. **페이지네이션 및 렌더링 (`renderPage()` L319–351, `updatePagination()` L312–318)**
   - `PAGE_SIZE = 50` 고정.
   - 검색어가 비어 있으면 결과 테이블을 숨기고 안내 문구만 표시한다.
   - `prevButton`/`nextButton`으로 1페이지씩 이동하며, 결과 상단으로 `scrollIntoView({ block: 'start' })`한다.

5. **주변 대사 모달 (`openContext()` / `renderContext()` L433–494)**
   - 네이티브 `<dialog id="contextDialog">`를 사용하며, 선택 행 기준 `CONTEXT_SIZE = 41`(앞 20줄 + 선택 1줄 + 뒤 20줄)을 표시한다.
   - `centerSelected`가 `true`일 때 선택된 행을 스크롤 영역 중앙에 맞춘다.
   - 모바일(`<=680px`)에서는 대사 밀도를 높이기 위해 장명 열을 기본적으로 숨기고, `#toggleContextChapter` 버튼으로 `장명 표시 ON/OFF`를 전환할 수 있다.

6. **반응형 CSS 레이아웃 (L17–169)**
   - 데스크톱: `max-width: 1200px` 카드 컨테이너, 3열 고정 레이아웃 테이블(`장명 18% / 화자 17% / 대사 65%`).
   - 모바일(`<=680px`): 테이블을 `display: block` 카드 리스트로 변환하고 `td::before` 라벨을 붙이며, `<dialog>`를 전체 화면(`100dvh`) 모달로 전환한다. `safe-area-inset-*` 대응도 반영되어 있다.

---

## 4. 현재 구조에서 확인된 버그 및 한계

### 성능·구조적 병목
1. **초기 로딩 비용 과다**: 첫 방문(또는 캐시 만료)마다 `17.7 MB` 단일 JSON을 전부 받아야 첫 검색이 가능하며, 모바일 환경에서 체감 대기 시간이 길다.
2. **메인 스레드 메모리 이중 점유**: `records`(원본 객체 122,517개) + `searchIndex`(소문자 문자열 367,551개)를 동시에 메인 스레드 메모리에 유지한다.
3. **데이터 갱신 파이프라인 부재**: 저장소에 `main_all.xlsx`(5.7 MB)가 함께 올라가 있지만 `dialogue.json` 변환 스크립트·검증 규칙이 없어 수동 재생성과 실수 위험이 있다.

### 검색 기능 한계
4. **다중 키워드 AND 검색 불가**: `"키아나 메이"`처럼 공백으로 구분해 검색하면 연속된 문자열 `"키아나 메이"`만 찾아준다.
5. **범위·필드 필터 부재**: 부(`1부`/`2부`/`미분류`), 특정 장(`chapter`), 화자(`speaker`), 검색 대상 필드(`장명`/`화자`/`대사`)를 좁혀 볼 수 없다.
6. **URL 상태 동기화 없음**: 검색어·페이지·선택 대사가 주소에 반영되지 않아 새로고침 시 초기화되고 검색 결과를 링크로 공유할 수 없다.
7. **게임 태그·토큰에 의한 검색 누락/노출**: `<color=#...>` 등이 텍스트 중간에 섞여 있어 태그를 걸친 구절 검색이 실패하고, 원문에도 `{PJMS_NICKNAME}`, `{F:언니}{M:누나}`, `{RUBY_B#...}`, `<i>` 등이 그대로 보인다.

### UI·코드 결함
8. **주변 대사 모달의 장 경계 침범**: `Math.max(0, index - 20)` ~ `contextStart + 41`로 전체 배열을 무조건 슬라이스하므로, 한 장의 시작/끝 부근에서 인접한 다른 장(특히 마지막 `2부 14장`과 `미분류` 사이)의 대사가 섞여 표시된다.
9. **다크 모드 토글 버튼 라벨 불일치 (`index.html` L178, L257–263)**: 테마를 전환해도 아이콘(`☀`/`☾`)과 `title` 속성만 바뀌고 버튼 내부 텍스트 `"다크 모드"`가 고정되어, 다크 상태에서도 `"☀ 다크 모드"`로 표시된다.
10. **모달 백드롭 클릭 닫기 미지원 (`index.html` L480–481)**: `<dialog>` 바깥 어두운 영역을 클릭해도 모달이 닫히지 않아 버튼이나 `Esc`로만 닫아야 한다.
11. **미디어 쿼리 누적·충돌 (`index.html` L75–87, L108–169)**: `@media(max-width:600px)`와 `@media(max-width:680px)` 블록 3개가 차례로 덧붙여져 `body` 패딩, `.theme-toggle`, `.search-form`, 테이블 스타일 등이 중복 정의·덮어쓰기되고 있다.
12. **직접 페이지 이동(점프) 부재**: 수천 건의 검색 결과가 나올 때 `이전`/`다음` 버튼만으로 이동해야 한다.

---

## 5. `E:\hsrArchive` 검색 구조 비교 및 차용 포인트

| 항목 | 현재 `hk3rdtextkrserch` | 참고 `E:\hsrArchive` | 차용 포인트 |
| --- | --- | --- | --- |
| 데이터 적재 | `dialogue.json` 17.7 MB 단일 일괄 다운로드 | `manifest.json` + 32개 샤드(`part-00`~`31`, 각 ~1.5 MB), SHA-256 검증, 동시성 2개 제한 | 장 연속성을 활용한 샤딩 및 무결성 해시 검사 |
| 스레드 모델 | 메인 스레드에서 `setTimeout(0)` 청크 루프 | 전용 Web Worker(`search-text.worker.ts`)에서 로딩·파싱·검색 수행 | 검색·인덱싱을 Worker로 분리하고 UI에는 현재 페이지 50건만 전달 |
| 검색 매칭 | 단일 연속 문자열 `includes` | 공백 분리 다중 키워드 AND (`terms.every`) | 다중 키워드 AND 검색 + 모든 토큰 동시 하이라이트 |
| 범위 / 필터 | 없음 | `전체` / 카테고리 / `기타` 소분류 탭 (`?scope=&kind=`) | `전체` / `1부` / `2부` / `미분류` 탭 + 장/화자/필드 필터 |
| 태그 처리 | 미처리 (리터럴 노출) | `parseGameText()`로 `{RUBY_B#...}` → `<ruby>`, `searchableGameText()`로 검색 분리 | `<color>`, `<i>`, `<size>`, `{RUBY_B#...}`, `{F:\|M:}`, 닉네임 토큰 통합 파싱 |
| 문맥 경계 | 배열 ±20줄 단순 슬라이스 (타 장 침범) | `nearbyDialogue()`에서 동일 `entryId`/`chapterId`/장면 경계로 제한 | 같은 `chapter` 내부로 문맥 슬라이스 경계 제한 |
| URL / 상태 | 없음 (메모리 상태만 유지) | `?q=&scope=&kind=` 및 `#/...&dialogue=...` 딥링크 | 쿼리/해시 동기화로 새로고침 복원 및 결과 링크 공유 |
| 페이지 이동 | `이전` / `다음`만 지원 | `이전` + 숫자 입력 `page-jump` + `다음` | 직접 페이지 입력 이동 추가 |
| 레이아웃 / UX | 3열 고정 테이블 (모바일 카드) | 좌측 메타(화자·임무·링크) / 우측 본문 2열 리스트, `Ctrl+K` 포커스, 검색 지우기, 백드롭 클릭 닫기 | 가독성 중심 2열 대화 레이아웃 + 키보드 단축키 + 백드롭 닫기 |
| 파이프라인 | 원본 엑셀만 루트에 방치 | 스크립트(`scripts/*.mjs`, `*.py`)로 변환·검증·매니페스트 생성 자동화 | `main_all.xlsx` → 정규화/샤딩 JSON 자동 빌드 스크립트 |

### `E:\hsrArchive` 주요 참조 파일
- `src/lib/search-text.worker.ts` & `src/hooks/useSearchText.ts`: Worker 내 캐싱(`cachedQuery`), `AbortController` 취소, 토큰 기반 경쟁 상태 방지, 현재 페이지 윈도우만 반환하는 구조.
- `src/lib/search-text.ts`: `terms.every` 기반 다중 키워드 매칭, `searchScopePath()` URL 파라미터 직렬화, `parseSearchManifest()`/`parseSearchPart()` 스키마 검증.
- `src/lib/game-text.ts` & `src/components/GameText.tsx`: `{RUBY_B#...}{RUBY_E#}` 안전 파싱, React `<ruby>`/`<rp>`/`<rt>` 렌더링, 태그 제거 후 검색용 텍스트 생성(`searchableGameText`), 다중 키워드 `<mark>` 하이라이트.
- `src/lib/dialogue.ts`: `nearbyDialogue()`의 동일 장/장면 경계 판정 로직.
- `src/components/DialogueBrowser.tsx` & `src/App.tsx`: 범위 필터 탭, `page-jump` 입력, `Ctrl+K` 단축키, 검색어 지우기 버튼, `<dialog>` 백드롭 클릭 닫기(`if (event.target === event.currentTarget) closeDialog()`).

---

## 6. 구조 및 UI 개선 제안 (단계별 로드맵)

### 1단계: 단일 파일 유지 · 즉시 개선 (낮은 비용, 높은 체감 효과)

빌드 파이프라인 없이 현재 `index.html` 구조 안에서 바로 반영할 수 있는 개선 항목이다.

1. **다중 키워드 AND 검색 및 다중 토큰 하이라이트**
   - `query.trim().toLowerCase().split(/\s+/).filter(Boolean)`으로 분리 후, 모든 검색어가 레코드(장명+화자+정제된 대사)에 포함되는지 검사한다.
   - `highlight()` 정규식을 `new RegExp(terms.map(escapeRegExp).join('|'), 'gi')`로 확장해 모든 키워드를 강조한다.
2. **게임 마크업 및 치환 토큰 정제 유틸 추가**
   - `searchableGameText(text)`: `<color=...>`, `</color>`, `<i>`, `</i>`, `<size=...>`, `</size>`, `{RUBY_B#...}`/`{RUBY_E#}` 태그를 제거한 순수 본문(+루비 주석)으로 검색 인덱스를 생성한다.
   - `renderGameText(text)`:
     - `{RUBY_B#주석}본문{RUBY_E#}` → `<ruby>본문<rp>(</rp><rt>주석</rt><rp>)</rp></ruby>`
     - `<i>...</i>` → `<em>...</em>`
     - `<color=#...>` / `<size=...>` → 안전한 허용 패턴만 제한적으로 스타일 span으로 변환(또는 깔끔한 기본 텍스트 표시 토글 제공)
     - `{PJMS_NICKNAME}` / `{DLC_NICKNAME}` / `{F:...|M:...}` → 기본 표기 치환 옵션(예: 드림시커 / 성별 F·M 토글 또는 원문 보기 토글)
3. **범위·필드 필터 UI 추가**
   - 검색창 아래에 부 필터 탭(`전체` / `1부` / `2부` / `미분류`) + 장(`chapter`) 드롭다운 + 검색 대상(`전체` / `장명` / `화자` / `대사`) 선택을 추가한다.
   - `speaker`와 `chapter`가 정확히 일치하는 화자 필터(또는 결과 내 클릭으로 해당 화자 필터링)를 지원하면 활용도가 크게 높아진다.
4. **URL 동기화 및 편의 기능**
   - `?q=...&part=...&chapter=...&field=...&page=...` 형태로 URL 쿼리(또는 해시)를 동기화해 새로고침 복원과 링크 공유를 지원한다.
   - `Ctrl+K` / `/` 검색창 포커스, 검색어 지우기(`×`) 버튼, 페이지네이션 직접 이동(`page-jump`) 입력을 추가한다.
5. **주변 대사 모달 개선 및 기존 버그 수정**
   - **장 경계 제한**: `openContext()` 및 `contextPrevious`/`contextNext` 이동 시 선택한 레코드와 동일한 `chapter` 범위 안에서만 표시하고, 경계에 도달하면 이전/다음 버튼을 비활성화(또는 `"이 장의 첫/마지막 대사입니다"` 표시)한다.
   - `<dialog>` 백드롭 클릭 시 닫기 추가 및 대사/장면 복사 버튼 제공.
   - `#themeToggle` 버튼 텍스트를 상태에 맞게 `"라이트 모드"` / `"다크 모드"`로 동적 갱신.
   - 중복된 `@media(max-width:600px)`와 3개의 `@media(max-width:680px)` 블록을 단일 반응형 섹션으로 통합 정리.

### 2단계: 성능·데이터 구조 고도화 (`hsrArchive` Worker/샤딩 패턴 적용)

1. **사전(Dictionary) 압축 + 장/부 단위 샤딩**
   - 현재 JSON은 `"chapter":"1부 31장","speaker":"키아나","text":...` 키·값이 `122,517`번 반복된다.
   - `chapters[]`(62개)와 `speakers[]`(1,049개) 사전 테이블을 분리하고 레코드를 `[chapterIdx, speakerIdx, text]` 튜플로 변환하는 것만으로 파일 크기와 파싱 비용을 크게 줄일 수 있다.
   - `62`개 장이 이미 완전히 연속 정렬되어 있으므로, 부별/장 구간별 샤드(예: `data/manifest.json` + `data/part1-*.json`, `data/part2-*.json`, `data/misc.json`, 각 SHA-256 포함)로 분할하면 사용자가 원하는 부(예: `2부`만)를 선택했을 때 해당 데이터만 지연 로딩할 수 있다.
2. **Web Worker 검색 분리**
   - `search.worker.js`로 데이터 다운로드·파싱·소문자 인덱스 생성·검색 루프를 이관한다.
   - Worker가 `matches[]`를 캐시하고 UI 스레드에는 `{ total, rows: slice(offset, offset + 50), chapterCounts }`만 전송해 메인 스레드 GC·렌더 부담을 최소화한다.
3. **자동 데이터 변환 파이프라인 구축**
   - `scripts/build-data.mjs`(또는 Python 스크립트)를 추가해 `main_all.xlsx` → 스키마 검증 → 태그/토큰 분석 리포트 → 사전 압축/샤딩 JSON + `manifest.json` 생성을 재현 가능하게 만든다.
   - 런타임에 쓰이지 않는 `main_all.xlsx`(5.7 MB)는 배포 브랜치/정적 루트에서 분리(`data-src/` 또는 GitHub Releases/별도 관리)하는 것을 검토한다.

### 3단계: UI/UX 확장 (아카이브 경험 강화)

1. **2열 대화형 리스트 레이아웃 및 가독성 제어**
   - `hsrArchive`와 유사하게 데스크톱에서도 `좌측 메타(화자 · 장명)` / `우측 본문(대사)` 2열 구조로 개편해 시선 이동과 긴 대사 가독성을 개선한다.
   - 글자 크기 조절(`작게` / `기본` / `크게`, `localStorage` 저장)을 추가한다.
2. **검색 결과 내 장별 분포 요약**
   - 검색 결과 상단에 매칭된 장과 건수(예: `1부 31장 (42)`, `2부 1장 (19)`)를 칩으로 요약 표시하고, 클릭 시 해당 장으로 즉시 필터링한다.
3. **장별 원문 리더 모드**
   - 검색어 없이도 특정 장을 선택해 처음부터 연속으로 읽을 수 있는 모드와, 검색 결과에서 `"이 위치부터 읽기"`로 연결되는 흐름을 제공한다.

---

## 7. 권장 적용 순서 요약

| 우선순위 | 작업 | 기대 효과 |
| :---: | --- | --- |
| P0 | 테마 토글 라벨 수정, 모달 백드롭 닫기, CSS 미디어 쿼리 정리, 장 경계 제한 | 즉시 체감되는 결함 제거 |
| P0 | 다중 키워드 AND 검색, 다중 하이라이트, 태그 정제(`searchableGameText`) | 검색 정확도 및 가독성 대폭 향상 |
| P1 | 부/장/화자/필드 필터, URL 쿼리 동기화, `page-jump`, `Ctrl+K`/지우기 버튼 | 결과 공유·대량 탐색 편의성 확보 |
| P1 | 사전 압축 + 샤딩 JSON + `build-data` 스크립트 | 초기 로딩 전송량·메모리 절감 및 갱신 자동화 |
| P2 | Web Worker 검색 분리, 장별 분포 칩, 2열 대화 레이아웃, 장별 리더 모드 | 대규모 데이터에서도 매끄러운 아카이브 UX 완성 |
