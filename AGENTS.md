# AGENTS.md — kangp.xyz 사역 포털

OpenCode가 이 프로젝트를 이어서 수정·배포·관리할 때 읽는 프로젝트 안내서입니다.

## 1. 프로젝트 개요

- **사이트**: `kangp.xyz` 개인 사역 포털 — 제목 `사역 포털`, 부제 `말씀·예배·공동체 허브`
- **형태**: 정적 사이트, **파일 하나(`index.html`)** 에 HTML·CSS·JS·라인 아이콘 SVG를 모두 내장.
- **빌드 단계 없음**: npm install / build 불필요. `index.html`을 그대로 열거나 정적 호스팅에 올리면 끝.
- **외부 의존**: Pretendard 웹폰트 CDN(jsDelivr) 하나뿐. 실패해도 시스템 한글 폰트로 폴백됨.
- **저장 데이터**: 방문자 브라우저의 `localStorage`에만 저장(서버 없음).
  - `kangp-portal:favorites` — 즐겨찾기한 메뉴 id 배열
  - `kangp-portal:view` — `"grid"` 또는 `"list"`

### 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 포털 본체 (수정 대상은 사실상 이 파일 하나) |
| `AGENTS.md` | 이 문서 — OpenCode용 프로젝트 컨텍스트·배포 매뉴얼 |
| `README.md` | 사람이 빠르게 보는 요약 안내 |
| `wrangler.toml` | Cloudflare Pages 정적 배포 설정 (`name = "kangp-portal"`) |
| `.gitignore` | `.DS_Store`, `node_modules/`, `.wrangler/`, `.env*` 제외 |

## 2. 디자인 제약 (반드시 유지)

사용자가 직접 정한 스타일 원칙입니다. 기능을 추가하거나 다듬을 때도 지켜 주세요.

1. **심플한 스타일** — 여백 넉넉하게, 장식 최소화. 타이포그래피 중심.
2. **교회 이미지·풍경·삽화 금지** — 교회 그림, 언덕/하늘/나무 같은 일러스트, 장식용 SVG 클립아트를 넣지 않습니다. 히어로는 흰 카드 위 제목·부제·검색창만 있는 타이포그래픽 블록입니다.
3. **전체 페이지 2–3색만 사용** — 아래 3색 계열 밖의 색(노랑·초록·보라·주황·분홍 등)을 추가하지 않습니다. 아이콘 배경도 파스텔 그라데이션 금지.
4. **아이콘** — 1.75px 스트로크 모노크롬 라인 아이콘(`currentColor`, 24px 그리드)을 `#F4F4F5` 둥근 사각형 + `#E4E4E7` 헤어라인 테두리 안에 배치. 색은 잉크(`#111827`)만 사용.
5. **액센트는 절제해서** — `.xyz` 표기, 즐겨찾기 활성 별, 포커스 링, `운영 중` 배지, 링크/호버 화살표 정도에만 사용.
6. **상태 배지는 모노크롬** — `준비 중`은 회색 계열 pill + 얇은 테두리. (`운영 중`만 액센트 테두리·글자)

### 색상 팔레트 (CSS 변수는 `index.html`의 `<style>` 맨 위 `:root`)

| 역할 | 변수 | HEX |
| --- | --- | --- |
| 잉크 (본문·제목·활성 필터·라인 아이콘) | `--ink` | `#111827` |
| 잉크 보조 텍스트 | `--ink-muted` | `#52525B` |
| 캔버스(페이지 배경) | `--bg` | `#F4F4F5` |
| 표면(카드·히어로·모달) | `--surface` | `#FFFFFF` |
| 헤어라인 테두리 | `--line` | `#E4E4E7` |
| 포인트 (`.xyz`, 활성 별, 포커스 링, `운영 중`) | `--accent` | `#2563EB` |

- 보더·그림자·비활성 별 등은 위 잉크/액센트의 반투명(`rgba(17,24,39,…)`, `rgba(37,99,235,…)`)만 사용합니다.
- 폰트: `Pretendard Variable` → Pretendard → Apple SD Gothic Neo → Noto Sans KR → Malgun Gothic 순 폴백.

## 3. 메뉴 구성 (7개)

`index.html` 하단 `<script>` 첫 부분의 `PORTAL_CONFIG.sites`에 그대로 정의되어 있습니다.

| 메뉴 | 주소 | 카테고리 | 설명 | 상태 |
| --- | --- | --- | --- | --- |
| 설교 | `sermon.kangp.xyz` | 말씀·예배 | 주일·수요 설교 말씀 아카이브 | `preparing` (준비 중) |
| QT | `my-qt.rkdtjr369-conference.workers.dev` | 말씀·예배 | 매일의 묵상과 기도 나눔 | **`live` (운영 중)** |
| 콘티 | `conti.kangp.xyz` | 말씀·예배 | 예배 찬양 콘티와 악보 | `preparing` |
| 셀관리 | `cell.kangp.xyz` | 공동체 | 셀 모임 일정과 나눔 기록 | `preparing` |
| 고등부 학생관리 | `youth.kangp.xyz` | 공동체 | 고등부 학생 명단·출석 관리 | `preparing` |
| 2026 졸업장 | `kangp-graduation.rkdtjr369-conference.workers.dev` | 공동체 | 나에게 쓰는 졸업장 — 수고한 나의 2026년에게 | **`live` (운영 중)** |
| 통성경 | `bible.kangp.xyz` | 말씀·예배 | 365일 통성경 읽기 도우미 | `preparing` |

### 구현된 기능 (전부 유지)

- 오늘 날짜 표시(매 분 갱신), `© 연도` 자동 반영
- 검색: 이름·주소·카테고리·설명 다중 토큰 검색, `/` 단축키로 포커스, `Esc`로 지우기, 결과 수 안내, 결과 없음 화면 + `전체 보기`
- 카테고리 필터 pill: `전체 7`, `즐겨찾기`(개수 표시), `말씀·예배`, `공동체`
- 그리드/목록 보기 전환(선택 `localStorage` 유지)
- 즐겨찾기 별 토글(`localStorage` 유지, `aria-pressed`·개수 반영)
- `preparing` 카드 클릭(또는 Enter/Space) → **준비 중 안내 모달**: 카테고리·상태 배지·설명·`https://<서브도메인>` 주소·`주소 복사` 버튼(성공 시 `복사됨 ✓`)·`확인`, `Esc`/배경 클릭 닫기, 포커스 복귀, Tab 순환
- `status: "live"` 카드 클릭 → 새 탭으로 바로 이동, `운영 중` 배지 표시
- 반응형: 데스크톱 3열, ≤920px 2열·히어로 세로 배치, ≤640px 모바일(2열 카드, 필터 가로 스크롤), ≤359px 1열. 가로 넘침 없음.

## 4. 도메인 현황

- **`kangp.xyz` 등록 완료** — 호스팅케이알(Hosting.kr)에서 **`정상`** 상태.
  - 만료일: `2027-10-22 07:55`
  - 자동연장: **ON**
- **웹 호스팅은 아직 구매하지 않음** → 유료 웹호스팅 없이 **Cloudflare Pages 무료**로 배포하는 것을 전제로 합니다.
- 네임서버는 아직 호스팅케이알 기본값이며, Cloudflare로 이전해야 합니다(아래 6장).
- **2026 졸업장 페이지**는 별도 Cloudflare Worker(`kangp-graduation`)로 배포되어 이 포털의 "2026 졸업장" 카드(`status: "live"`)에서 연결됩니다.
  - 라이브 주소: <https://kangp-graduation.rkdtjr369-conference.workers.dev> (소스: `../졸업장/`, 재배포는 그 폴더에서 `npx wrangler deploy`)
  - `kangp.xyz`가 Cloudflare로 넘어간 뒤에는 이 Worker에 커스텀 도메인(예: `graduation.kangp.xyz`)을 붙이고 카드의 `host`/`url`을 교체하면 됩니다.
- **My QT(나의 묵상 달력) 페이지**는 별도 Cloudflare Worker(`my-qt`)로 배포되어 이 포털의 "QT" 카드(`status: "live"`)에서 연결됩니다.
  - 라이브 주소: <https://my-qt.rkdtjr369-conference.workers.dev> (소스: `../my-qt/`, D1 데이터베이스 + Durable Object 사용 — 재배포는 그 폴더에서 `npm run build` 후 `npx wrangler deploy --config wrangler.production.jsonc`)
  - `kangp.xyz`가 Cloudflare로 넘어간 뒤에는 이 Worker에 커스텀 도메인(예: `qt.kangp.xyz`)을 붙이고 카드의 `host`/`url`을 교체하면 됩니다.
- 저장소·도메인 관련 계정 인증은 OpenCode 실행 환경의 `gh`(GitHub CLI) / `npx wrangler` 로그인 상태를 따릅니다.

## 5. 수정 방법

### 5-1. 문구·메뉴 설정 — `PORTAL_CONFIG`

`index.html` 맨 아래 `<script>` 첫 부분:

```js
const PORTAL_CONFIG = {
  brand: "kangp.xyz",
  title: "사역 포털",                 // 히어로 제목
  subtitle: "말씀·예배·공동체 허브",   // 히어로 부제
  sites: [
    {
      id: "sermon",                 // 고유 id (URL·localStorage 키로 사용)
      name: "설교",                  // 카드 제목
      host: "sermon.kangp.xyz",     // 표시 주소 + https://<host> 링크
      category: "말씀·예배",          // "말씀·예배" 또는 "공동체"
      description: "주일·수요 설교 말씀 아카이브",
      icon: "sermon",               // ICONS 객체의 키
      status: "preparing"           // "preparing" | "live"
    }
    // ...
  ]
};
```

- **새 카드 추가**: `sites` 배열에 항목 1개 추가 → 카드·검색·필터 개수(`전체 N`)가 자동 반영됩니다.
  - 새 아이콘이 필요하면 같은 `<script>`의 `ICONS` 객체에 `이름: \`<svg …>\`` 형태로 추가하세요. (24px 그리드, `fill="none"`, `stroke="currentColor"`, `stroke-width="1.75"` 유지)
  - 카테고리를 새로 만들면 `#filters`의 pill 버튼도 하나 추가해야 합니다.
- **서브도메인 페이지가 열리면**: 해당 항목의 `status`를 `"preparing"` → `"live"`로 바꿉니다. 카드에 `운영 중` 배지가 붙고 클릭 시 새 탭으로 이동합니다.
- **색상 변경**: `<style>` 맨 위 `:root`의 변수만 수정합니다. (2–3색 원칙 유지)
- 변경 후 `README.md`·이 문서의 메뉴 표·팔레트 설명도 함께 맞춰 주세요.

### 5-2. 로컬 미리보기

```bash
cd kangp-portal
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

- `file://`로 `index.html`을 직접 열어도 동작하지만, 클립보드 복사 등 일부 브라우저 기능은 `http://localhost`에서 가장 안정적입니다.
- 확인할 것: 카드 6개, 검색(`/`, `Esc`), 필터 4종, 별 토글 후 새로고침 유지, 그리드/목록 전환 후 새로고침 유지, 카드 클릭 → 모달 → `주소 복사` → `Esc` 닫기, 390px 폭 가로 스크롤 없음, 콘솔 에러 0.

### 5-3. 커밋 규칙(제안)

- 작은 변경도 의미 단위로 커밋: 예) `feat: 설교 카드 운영 중 전환`, `style: 카드 간격 조정`, `docs: README 갱신`
- `main`에 푸시하면 Cloudflare Pages(Git 연결 시)가 자동 배포합니다.

## 6. OpenCode에서 배포·관리하기 (단계별)

> 순서: **GitHub 저장소 만들기 → Cloudflare Pages 배포 → (선택) Hosting.kr 네임서버를 Cloudflare로 변경 → 사용자 지정 도메인 연결 → 확인**
> 아래 명령은 `kangp-portal/` 폴더에서 실행합니다.

### 6-1. Git 초기화 & GitHub 푸시

```bash
cd kangp-portal
git init
git add .
git commit -m "kangp.xyz 사역 포털 — 심플 3색 미니멀"
git branch -M main

# 방법 A: GitHub CLI (gh 로그인 필요: gh auth login)
gh repo create kangp-portal --public --source=. --remote=origin --push

# 방법 B: 수동
# git remote add origin https://github.com/<GitHub-아이디>/kangp-portal.git
# git push -u origin main
```

- 저장소는 `private`로 해도 Cloudflare Pages(Git 연결)는 사용 가능합니다. 공개 여부는 사용자에게 확인하세요.
- 이후 모든 변경: `git add -A && git commit -m "…" && git push`

### 6-2. Cloudflare Pages 배포

**방법 A — Wrangler CLI (가장 빠름, Git 없이도 가능)**

```bash
npx wrangler login                                   # 브라우저 승인 1회
npx wrangler pages project create kangp-portal --production-branch=main
npx wrangler pages deploy . --project-name=kangp-portal
```

- `wrangler.toml`에 `name = "kangp-portal"`, `pages_build_output_dir = "."`, `compatibility_date = "2026-12-20"` 설정되어 있어 project name·출력 폴더를 자동으로 읽습니다. (`--project-name`, `--branch` 생략 가능)
- 배포 결과 주소는 터미널에 출력되는 `https://<해시>.kangp-portal.pages.dev` (프로덕션은 `https://kangp-portal.pages.dev`).
- 첫 배포 시 프로젝트가 없으면 먼저 `pages project create`를 실행하세요. 빌드 명령은 필요 없습니다.

**방법 B — GitHub 저장소와 연결한 자동 배포 (권장, 푸시할 때마다 자동 반영)**

1. Cloudflare 대시보드 → **Workers 및 Pages** → **만들기(Create)** → **Pages** → **Git에 연결(Connect to Git)**
2. GitHub 계정 연결 후 `kangp-portal` 저장소 선택
3. 빌드 설정: 프레임워크 사전 설정 **없음(None)**, 빌드 명령 **비워 둠**, 빌드 출력 디렉터리 **`/`** (또는 비워 둠)
4. **저장 및 배포(Save and Deploy)**
5. 이후 `main`에 푸시하면 자동 재배포. PR을 열면 미리보기 배포도 생성됩니다.

**방법 C — 대시보드 자산 직접 업로드(보조)**: Pages → 자산 직접 업로드 → `index.html`이 루트에 있는 zip 업로드.

### 6-3. Hosting.kr 네임서버 → Cloudflare

1. Cloudflare 대시보드 → **사이트 추가(Add a domain)** → `kangp.xyz` 입력 → 플랜 **Free** 선택
2. Cloudflare가 기존 DNS 레코드를 스캔합니다. **기존에 쓰던 레코드(MX, TXT, CNAME 등)가 있으면 삭제하지 말고 Cloudflare DNS에 먼저 그대로 복사/이전**하세요. (특히 이 도메인으로 메일을 받고 있다면 MX·SPF/DKIM TXT 필수)
3. Cloudflare가 보여 주는 **네임서버 2개**를 메모합니다. (예: `aria.ns.cloudflare.com`, `dave.ns.cloudflare.com` — 계정마다 다름)
4. [Hosting.kr](https://www.hosting.kr) 로그인 → **도메인 관리** → `kangp.xyz` → **네임서버 변경** → 1·2차 네임서버를 Cloudflare 주소로 입력하고 저장
5. 전파 확인:

```bash
nslookup -type=ns kangp.xyz
# 또는: dig NS kangp.xyz +short
```

Cloudflare 네임서버가 보이거나 대시보드에 **Active**가 뜨면 완료(보통 수십 분, 최대 48시간).

> ⚠️ **주의**: 네임서버를 바꾸면 기존 호스팅의 웹·메일 연결이 모두 Cloudflare DNS를 따르게 됩니다.
> - 현재 유료 웹호스팅은 없으므로 잃을 웹 사이트는 없지만, 도메인을 메일 등에 쓰고 있다면 **MX/TXT 레코드를 먼저 Cloudflare에 옮겨 둔 뒤** 변경하세요.
> - 호스팅케이알의 "네임서버 변경" 메뉴에서 도메인 잠금/만료(2027-10-22 07:55, 자동연장 ON)는 건드리지 않습니다.

### 6-4. 사용자 지정 도메인 연결

Cloudflare 대시보드 → **Workers 및 Pages** → `kangp-portal` 프로젝트 → **사용자 지정 도메인(Custom domains)** → **사용자 지정 도메인 설정**

| 호스트 | 연결 대상 | 비고 |
| --- | --- | --- |
| `kangp.xyz` | `kangp-portal` Pages 프로젝트 | 루트 도메인. 등록 후 DNS 레코드 자동 생성 |
| `www.kangp.xyz` | `kangp-portal` (선택) | 함께 추가하거나, Redirect Rules로 루트로 301 리다이렉트 |
| `sermon.kangp.xyz` | 서브도메인 페이지가 준비되면 해당 프로젝트 | 포털과 같은 페이지를 보여 줄 거면 `kangp-portal` 프로젝트에 그대로 추가 |
| `qt.kangp.xyz` | 〃 | 〃 |
| `conti.kangp.xyz` | 〃 | 〃 |
| `cell.kangp.xyz` | 〃 | 〃 |
| `youth.kangp.xyz` | 〃 | 〃 |
| `bible.kangp.xyz` | 〃 | 〃 |

- 각 서브도메인에 **별도 사이트(별도 Pages 프로젝트)** 를 붙일 경우: 그 프로젝트의 사용자 지정 도메인에 해당 주소를 추가하면 Cloudflare DNS 레코드가 자동 생성됩니다.
- 서브도메인 페이지를 실제로 열어 준 뒤 `PORTAL_CONFIG.sites`의 해당 `status`를 `"live"`로 바꾸고 다시 배포하세요.

### 6-5. 배포 후 확인 체크리스트

- [ ] `https://kangp-portal.pages.dev` 에서 포털이 열린다
- [ ] Cloudflare 대시보드에서 `kangp.xyz`가 **Active**이고, Pages **사용자 지정 도메인**에 `kangp.xyz`가 연결되어 있다
- [ ] `https://kangp.xyz` 에서 카드 7개, 검색(`/`·`Esc`), 필터, 즐겨찾기, 그리드/목록 전환이 동작한다
- [ ] `준비 중` 카드를 누르면 주소 안내 모달이 뜨고 `주소 복사` → `복사됨 ✓` 가 된다
- [ ] 모바일 390px 폭에서 가로 스크롤·넘침이 없다
- [ ] 새로고침 후에도 즐겨찾기·보기 방식이 유지된다
- [ ] 터미널 확인: `curl -I https://kangp.xyz` → `HTTP/2 200` (전파 직후면 몇 분 걸릴 수 있음)
- [ ] 서브도메인 페이지를 만든 뒤 `status: "live"`로 바꾸고 새 탭 이동을 확인한다

## 7. 다음 단계 체크리스트 (OpenCode에서 이어서)

1. `AGENTS.md`(이 문서)와 `index.html`의 `PORTAL_CONFIG`·`:root` 변수를 먼저 확인
2. 6장 순서대로 GitHub 푸시 → Cloudflare Pages 배포 → Hosting.kr 네임서버 변경 → 사용자 지정 도메인 연결 (사용자 확인이 필요한 단계 — 계정 로그인·네임서버 변경·결제 없음 — 는 진행 전에 사용자에게 알리기)
3. 각 서브도메인 페이지(`sermon.`, `qt.`, `conti.`, `cell.`, `youth.`, `bible.`)가 준비되면 해당 사이트 배포 + 사용자 지정 도메인 추가 + `status: "live"` 전환
4. 카드 추가·문구 수정 시 2장의 디자인 제약 유지, 5-2 로컬 미리보기로 확인 후 커밋·푸시
5. 도메인 만료(2027-10-22 07:55) 전 자동연장 상태를 주기적으로 확인

### 추천 OpenCode 시작 프롬프트 (그대로 복사)

```text
kangp.xyz 사역 포털 프로젝트야. 먼저 AGENTS.md를 읽고 이어서 진행해줘.
디자인 제약(심플, 교회 이미지/풍경 없음, 3색 팔레트 #111827 · #FFFFFF/#F4F4F5/#E4E4E7 · #2563EB)은 꼭 지켜줘.

이번에 할 일:
1) kangp-portal 폴더를 git init 하고 GitHub에 kangp-portal 저장소를 만들어 푸시
2) Cloudflare Pages에 wrangler로 배포 (npx wrangler pages deploy . --project-name=kangp-portal)
3) Hosting.kr 네임서버를 Cloudflare로 옮기는 데 필요한 값과 단계 정리 (기존 DNS 레코드 보존 포함)
4) kangp.xyz, www.kangp.xyz 사용자 지정 도메인 연결
5) 배포 후 체크리스트대로 https://kangp.xyz 동작 확인
계정 로그인이 필요하거나 되돌리기 어려운 단계는 진행 전에 알려줘.
```

### OpenCode에 맡길 때 참고

- `kangp-portal/` 폴더를 OpenCode 작업 폴더로 열면 `AGENTS.md`를 자동으로 읽습니다.
- 비밀번호·API 토큰·개인 정보를 `index.html`, `README.md`, 이 문서에 적지 마세요. 인증은 `gh auth login`, `npx wrangler login` 등 CLI 로그인으로 처리합니다.
- 배포는 유료 결제가 필요 없는 Cloudflare Pages **Free** 플랜만 사용합니다.
