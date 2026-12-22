# kangp.xyz 사역 포털

`kangp.xyz` 메인 포털 페이지입니다. **파일 하나(`index.html`)** 로 동작하는 정적 사이트라서 빌드 과정 없이 Cloudflare Pages에 그대로 올릴 수 있습니다.

> 🤖 **OpenCode로 이어서 작업하기** — 프로젝트 컨텍스트, 디자인 제약, 편집 방법, 배포·도메인 연결의 단계별 명령과 시작 프롬프트는 **[`AGENTS.md`](./AGENTS.md)** 에 정리되어 있습니다. OpenCode에서 이 폴더를 열면 `AGENTS.md`를 자동으로 읽습니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 포털 본체 (CSS·자바스크립트·라인 아이콘 SVG 내장, 외부 의존 없음) |
| `AGENTS.md` | OpenCode용 프로젝트 안내서 — 디자인 제약·수정 방법·배포/도메인 절차·시작 프롬프트 |
| `README.md` | 이 요약 문서 |
| `wrangler.toml` | Cloudflare Pages 정적 배포 설정 (`name = "kangp-portal"`, 출력 폴더 `.`) |
| `.gitignore` | `.DS_Store`, `node_modules/`, `.wrangler/`, `.env*` 제외 |

- 미리보기: `python3 -m http.server 8000` 후 `http://localhost:8000`, 또는 `index.html`을 브라우저에서 바로 열기
- 미리보기 이미지: `downloads/kangp-portal-desktop.png` (1280×800), `downloads/kangp-portal-mobile.png` (390×844)
- 업로드용 압축 파일: `downloads/kangp-portal-site.zip`

## 디자인 — 심플 3색 미니멀

삽화·풍경·교회 이미지 없이 타이포그래피와 모노크롬 라인 아이콘만 사용합니다.

| 역할 | 색상 |
| --- | --- |
| 잉크 (글자·활성 필터·라인 아이콘) | `#111827`, 보조 글자 `#52525B` |
| 캔버스·표면·헤어라인 | `#F4F4F5`, `#FFFFFF`, `#E4E4E7` |
| 포인트 (`.xyz`·활성 별·포커스 링·`운영 중`) | `#2563EB` |

색상은 `index.html` `<style>` 맨 위 `:root` 변수(`--ink`, `--ink-muted`, `--bg`, `--surface`, `--line`, `--accent`)로만 바꿉니다.

## 메뉴 (7개)

| 메뉴 | 주소 | 카테고리 | 설명 | 상태 |
| --- | --- | --- | --- | --- |
| 설교 | `sermon.kangp.xyz` | 말씀·예배 | 주일·수요 설교 말씀 아카이브 | 준비 중 |
| QT | `my-qt.rkdtjr369-conference.workers.dev` | 말씀·예배 | 매일의 묵상과 기도 나눔 | **운영 중** |
| 콘티 | `conti.kangp.xyz` | 말씀·예배 | 예배 찬양 콘티와 악보 | 준비 중 |
| 셀관리 | `cell.kangp.xyz` | 공동체 | 셀 모임 일정과 나눔 기록 | 준비 중 |
| 고등부 학생관리 | `youth.kangp.xyz` | 공동체 | 고등부 학생 명단·출석 관리 | 준비 중 |
| 2026 졸업장 | `kangp-graduation.rkdtjr369-conference.workers.dev` | 공동체 | 나에게 쓰는 졸업장 — 수고한 나의 2026년에게 | **운영 중** |
| 통성경 | `bible.kangp.xyz` | 말씀·예배 | 365일 통성경 읽기 도우미 | 준비 중 |

기능: 오늘 날짜 표시, 검색(`/` 단축키, `Esc`로 지우기), 카테고리 필터(`전체 7` · `즐겨찾기` · `말씀·예배` · `공동체`), 그리드/목록 보기 전환, 즐겨찾기 별 토글, 모바일 반응형.
아직 열리지 않은 메뉴를 누르면 깨진 링크 대신 **준비 중 안내 창**이 열리고 주소를 복사할 수 있습니다.
즐겨찾기와 보기 방식은 방문자 브라우저 `localStorage`(`kangp-portal:favorites`, `kangp-portal:view`)에만 저장되며 서버로 전송되지 않습니다.

## 도메인 현황

- `kangp.xyz` — Hosting.kr(**호스팅케이알**)에 등록 완료, 상태 **정상**, 만료 `2027-10-22 07:55`, 자동연장 **ON**
- 웹 호스팅은 미구매 → **Cloudflare Pages 무료**로 배포

## 배포 요약 (자세한 절차는 [`AGENTS.md`](./AGENTS.md) 6장)

1. **GitHub**: `git init` → 커밋 → `gh repo create kangp-portal --public --source=. --remote=origin --push`
2. **Cloudflare Pages** — Wrangler CLI: `npx wrangler login` → `npx wrangler pages project create kangp-portal --production-branch=main` → `npx wrangler pages deploy . --project-name=kangp-portal`
   또는 대시보드에서 GitHub 저장소 연결(프레임워크 없음, 빌드 명령 비움, 출력 디렉터리 `/`)로 자동 배포
3. **Hosting.kr 네임서버 → Cloudflare**: Cloudflare에 `kangp.xyz` 추가 → 안내받은 네임서버 2개를 호스팅케이알 도메인 관리의 네임서버 변경 화면에 입력
   ⚠️ 기존 메일(MX)·TXT 등 DNS 레코드가 있으면 **Cloudflare DNS에 먼저 옮겨 둔 뒤** 네임서버를 바꾸세요.
4. **사용자 지정 도메인**: Pages 프로젝트에 `kangp.xyz`·`www.kangp.xyz` 추가. 서브도메인 페이지가 준비되면 `sermon.` `qt.` `conti.` `cell.` `youth.` `bible.` 을 해당 프로젝트에 추가하고 `index.html`의 `status`를 `"live"`로 변경

## 페이지 수정

1. 문구·메뉴: `index.html` 맨 아래 `<script>` 첫 부분 `PORTAL_CONFIG` (`sites` 배열에 항목을 추가하면 카드·검색·필터 개수가 자동 반영)
2. 색상: `<style>` 맨 위 `:root` CSS 변수
3. 아이콘: 같은 `<script>`의 `ICONS` 객체 (24px 그리드, 1.75px 스트로크 라인 아이콘)
