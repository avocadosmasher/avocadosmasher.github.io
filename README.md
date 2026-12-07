# devlog — Astro 기술 블로그

<https://avocadosmasher.github.io/> 에서 운영하는 개인 기술 블로그입니다.
Astro 5 정적 사이트이며, 마크다운으로 쓰는 **블로그 글**과 브라우저에서 작성하는 **용어 카드(Fragments)** 두 가지 콘텐츠를 담습니다.
`main`에 반영되면 GitHub Actions가 검사를 통과한 빌드만 GitHub Pages에 배포합니다.

## 페이지 구성

| 경로 | 내용 |
| --- | --- |
| `/` | 홈. 프로필, 요즘 쓰는 기술, 최근 글 |
| `/blog/` | 글 목록. 사이드바 카테고리·태그 필터(글 개수 자동 집계), 목록 안 검색 |
| `/blog/<slug>/` | 글 상세. 우측 floating 목차(현재 섹션 강조, 모바일은 우하단 버튼) |
| `/fragments/` | 용어 카드. 검색·카테고리 필터·카드 팝업·관계 그래프, 작성자는 웹에서 작성·발행 |
| `/tags/` | 글에 쓰인 태그 모음(많이 쓴 순) |
| `/about/` | 소개, 경력, 프로젝트, 기술 스택 |

모든 페이지 공통으로 글 검색 오버레이(⌘K / Ctrl+K, 방향키·Enter), 다크 모드 토글(선택값 기억), 반응형(PC 3단 → 모바일 단일 칼럼 + 드로어)을 지원합니다.

## 빠르게 시작하기

```bash
npm install      # 의존성 설치 (최초 1회)
npm run dev      # 개발 서버 → http://localhost:4321/
npm run build    # 프로덕션 빌드 (dist/ 생성)
npm run preview  # 빌드 결과 미리보기
npm run check    # 타입 검사 (astro check)
```

- Node.js는 `.node-version`의 **24.22.1**을 기준으로 합니다. `package.json`은 `>=24.22.1 <25`만 허용하고, `.npmrc`(`engine-strict`)가 구형 Node로 설치하는 것을 거절합니다.
- PC의 Node.js를 업데이트한 뒤에는 터미널과 개발 서버, Node 기반 도구를 다시 시작합니다. 영향과 복구 기준은 [`docs/plan/Node.js-보안-업데이트-개발계획.md`](docs/plan/Node.js-보안-업데이트-개발계획.md)를 참고합니다.

## 내 정보와 설정 바꾸기

- `src/consts.ts` — 사이트 설정의 단일 진입점입니다.
  - `SITE`(사이트 제목·설명), `PROFILE`(홈 프로필·이메일·소셜)
  - `CATEGORIES`(카테고리와 색상), `SKILLS`(요즘 쓰는 기술)
  - `ABOUT_INTRO`·`CAREER`·`PROJECTS`(About 페이지), `NAV`(상단 메뉴)
- `src/styles/global.css` 맨 위 `:root` — 색상 토큰입니다. `--accent` 한 줄만 바꿔도 전체 포인트 색이 바뀝니다. Fragments 전용 스타일은 `src/styles/fragments.css`에 있습니다.
- `astro.config.mjs` — 지금은 유저 페이지(`<유저명>.github.io/`)로 배포하므로 `site`만 두고 `base`는 쓰지 않습니다.
  프로젝트 페이지(`<유저명>.github.io/<레포명>/`)로 옮기려면 `base: '/<레포명>/'`를 추가합니다. 컴포넌트의 내부 링크는 `src/utils.ts`의 `href()`로 만들어야 base 경로가 자동으로 붙습니다.

## 글 쓰기

글은 **폴더/index.md** 방식으로 씁니다. 폴더 이름이 곧 URL이 되고, 글에 쓰는 이미지는 같은 폴더에 둡니다.

```
src/content/blog/
  my-first-post/          → /blog/my-first-post/
    index.md
    image.png             ← 본문에서 ./image.png 로 참조
```

````markdown
---
title: 글 제목
description: 카드와 검색에 보이는 한 줄 요약
category: AI              # consts.ts 의 CATEGORIES 키와 정확히 일치
tags: [Astro, 회고]
pubDate: 2026-06-21       # YYYY-MM-DD, 정렬 기준 (최신순)
readingTime: 8분          # 선택. 없으면 본문 길이로 자동 계산
draft: false              # true 면 빌드에서 제외
---

본문은 마크다운으로 씁니다.

## 이렇게 쓴 ## (h2) 와 ### (h3) 제목이
우측 목차에 자동으로 들어갑니다.
````

- 필수 프론트매터는 `title`, `description`, `category`, `pubDate`입니다. 스키마는 `src/content.config.ts`에 있습니다.
- 현재 카테고리는 `AI`, `Frontend`, `Backend`, `DevOps`, `Database`, `회고/생각`입니다. 새 카테고리는 `CATEGORIES`에 `이름: '#색상코드'` 한 줄을 추가하면 사이드바·카드·라벨에 반영됩니다.
- 빌드 에러는 대부분 프론트매터 문제(필수 필드 누락, `category` 불일치, `pubDate` 형식 오류)입니다. push 전에 `npm run build`로 확인합니다.

## Fragments (용어 카드)

`/fragments/`에서 GitHub로 로그인한 작성자가 카드를 만들고, 고치고, 지운 뒤 원하는 시점에 한 번에 발행합니다. 별도 서버나 DB 없이 GitHub 저장소와 Actions만 사용합니다.

```
fragments-draft ──(발행: merge)──▶ main ──(Actions)──▶ GitHub Pages
      ▲
      └── 웹에서 저장/수정/삭제
```

- 카드 하나는 `src/content/fragments/<id>.md` 한 파일입니다. 프론트매터 스키마는 `src/lib/fragments.ts`에 있습니다.
- 웹에서 저장한 내용은 `fragments-draft` 브랜치에만 쌓이고, **발행** 버튼이 `main`에 한 번 병합해 배포를 한 번 실행합니다. `fragments-draft` push는 CI를 돌리지 않습니다.
- 로그인은 Cloudflare Worker(`workers/fragment-oauth/`)가 GitHub OAuth를 중계합니다. Worker가 운영 도메인만 허용하므로 로컬에서는 운영 로그인을 할 수 없습니다.
- 저장 기능은 `main` 배포 빌드(`FRAGMENT_WRITER_OAUTH_ORIGIN` 지정)에서만 켜집니다. 로컬 빌드와 PR 검사 빌드에서 작성 창은 미리보기로만 동작합니다.
- 초안 브랜치는 공개 저장소에 있으므로, 발행 전 카드도 저장소를 직접 열면 누구나 볼 수 있습니다.

사용법과 문제 해결, 동작 원리는 [`docs/guide/Fragment-운영가이드.md`](docs/guide/Fragment-운영가이드.md)에 있습니다.

## 검사와 배포

| 이벤트 | 워크플로 | 하는 일 |
| --- | --- | --- |
| PR, `main`·`fragments-draft` 외 브랜치 push | `ci.yml` → `verify.yml` | 타입 검사, 단위·통합 테스트, 빌드, preview·모바일/접근성·성능 E2E |
| `main` push | `deploy.yml` → `verify.yml` | 같은 검사를 통과한 `dist/`만 GitHub Pages에 배포. 실패하면 이전 사이트 유지 |

GitHub 레포 **Settings → Pages → Build and deployment → Source**는 **GitHub Actions**로 설정합니다. 테스트는 로컬에서도 같은 명령으로 실행할 수 있습니다.

| 명령 | 범위 |
| --- | --- |
| `npm test` | 단위·통합 테스트 (`test:unit`, `test:integration`로 나눠 실행 가능) |
| `npm run test:e2e` / `test:e2e:preview` | 개발 서버 / 빌드 산출물에서의 조회·검색·팝업·그래프 |
| `npm run test:h01` | 모바일·테마·접근성 |
| `npm run test:h02` | 대규모 카드·관계 성능 |
| `npm run test:oauth` | 로그인·저장·수정·삭제·관계 (모의 GitHub) |
| `npm run test:draft` | 초안 브랜치·발행·배포 상태 (운영 모드 빌드) |

E2E 테스트를 처음 실행하기 전에는 `npx playwright install chromium`으로 브라우저를 설치합니다.

## 작업 절차

- 작업 완료 절차는 [`AGENTS.md`](AGENTS.md)를 따릅니다. 자동 검사 뒤 수동 확인을 받고, 명시적인 **통과** 판정 후에만 커밋·push합니다.
- 최초 체크아웃에서 `git config core.hooksPath .githooks`로 훅을 켭니다. `pre-commit`·`pre-push` 훅이 `node scripts/manual-review.mjs approve`로 기록한 승인 트리와 실제 변경을 대조합니다.
- 작업 이력은 `npm run log:new -- "<제목>"`으로 `docs/log/`에 항목을 만들고, 현재 상태는 `STATUS.md`에 갱신합니다.

## 폴더 구조

```
.
├─ astro.config.mjs        ← 배포 주소(site)
├─ src/
│  ├─ consts.ts            ← 사이트/프로필/카테고리/About/내비 설정 (여기부터 수정)
│  ├─ content.config.ts    ← 글·카드 프론트매터 스키마
│  ├─ content/
│  │  ├─ blog/<slug>/index.md   ← 블로그 글 (이미지는 같은 폴더)
│  │  └─ fragments/<id>.md      ← 용어 카드
│  ├─ components/          ← Navbar, Sidebar, PostCard, TableOfContents, SearchOverlay, FragmentComposer …
│  ├─ layouts/             ← BaseLayout, PostLayout
│  ├─ lib/                 ← Fragments 조회·저장·발행·배포 상태·로그인 로직
│  ├─ scripts/             ← Fragments 화면·작성 창·관계 그래프 클라이언트 스크립트
│  ├─ styles/              ← global.css(디자인 토큰), fragments.css
│  ├─ utils.ts             ← href(), postHref(), catColor(), fmtDate() 등
│  └─ pages/
│     ├─ index.astro       ← 홈/프로필
│     ├─ blog/             ← 글 목록, 글 상세([slug].astro)
│     ├─ fragments/        ← 용어 카드
│     ├─ tags/             ← 태그 모음
│     ├─ about/            ← 소개
│     └─ search.json.ts    ← 검색 데이터
├─ workers/fragment-oauth/ ← GitHub OAuth 중계 Cloudflare Worker
├─ tests/                  ← unit, integration, e2e, h01, h02, oauth, draft
├─ scripts/                ← 승인 기록(manual-review), 작업 로그 생성(log-new), 테스트 보조
├─ .githooks/              ← 승인 트리 검사 훅
├─ .github/workflows/      ← ci.yml, verify.yml, deploy.yml
└─ docs/                   ← 아래 문서 안내 참고
```

## 문서 안내

| 찾는 것 | 위치 |
| --- | --- |
| 현재 상태와 다음 할 일 | [`STATUS.md`](STATUS.md) |
| 작업 절차·판정 규칙 | [`AGENTS.md`](AGENTS.md) |
| 프로젝트 구조·명령 (에이전트용 요약) | [`CLAUDE.md`](CLAUDE.md) |
| 블로그 글 운영법 | [`docs/guide/운영가이드.md`](docs/guide/운영가이드.md) |
| Fragments 운영법 | [`docs/guide/Fragment-운영가이드.md`](docs/guide/Fragment-운영가이드.md) |
| Fragments 개발 결과 총정리 | [`docs/Fragment-개발-최종보고서.md`](docs/Fragment-개발-최종보고서.md) |
| 앞으로의 개선 계획 | [`docs/plan/개선계획.md`](docs/plan/개선계획.md) 등 `docs/plan/` |
| 왜 그렇게 정했나 | `docs/decision/` |
| 과거 작업 이력 | [`docs/log/INDEX.md`](docs/log/INDEX.md) |
| 끝난 단계의 기록 | `docs/archive/` |
