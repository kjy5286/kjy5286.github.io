# 김현수 포트폴리오

**불편함을 이해하고, 더 쉬운 경험을 만드는 프론트엔드 개발자** 김현수의 포트폴리오 사이트입니다.

- 사이트: https://kjy5286.github.io
- React 19 · TypeScript · Vite · React Router
- 폰트: Pretendard (npm 패키지로 자체 호스팅, 필요한 글자만 내려받는 dynamic subset)

## 실행

```bash
npm install
npm run dev       # 개발 서버 (http://localhost:5173) — 자리표시자·미연결 링크 안내가 보입니다
npm run build     # 타입 검사 + 배포용 빌드(dist/) + 프로젝트별 공유 메타데이터 HTML 생성
npm run preview   # 빌드 결과 확인 (http://localhost:4173) — 실제 배포 화면과 같습니다
```

Node.js 22.18 이상이 필요합니다. (빌드 후 스크립트가 `src/content/site.ts`를 직접 읽습니다.)

## 페이지 구성

### 홈 `/`

| 순서 | 섹션 | 내용 |
| --- | --- | --- |
| 소개 | 첫 화면 | 핵심 문구(‘불편함’ 흔들림·‘더 쉬운 경험’ 강조 애니메이션), 이름, 소개, 포트폴리오 PDF |
| 01 | 가치관 | 개발자로서 지키는 세 가지와 관련 경험, 상세 과정 링크 |
| 02 | 기술 스택 | 분야별 기술 상자와 AI 활용 방식 |
| 03 | 대표 프로젝트 | DRAW&YOU·띠링 카드 (누르면 상세 페이지) |
| 04 | 연락 | 이메일, GitHub, 포트폴리오 PDF |

- 넓은 화면(가로 1024px·세로 680px 이상)에서는 휠·키보드 한 번에 한 섹션씩 이동합니다. (`src/lib/usePanelScroll.ts`)
- 가로 1280px 이상에서는 오른쪽에 섹션 내비게이션이 보입니다. (`src/components/SideNav.tsx`)
- 모션 감소 설정을 켜면 애니메이션 없이 바로 보입니다.

### 프로젝트 상세

| 경로 | 내용 |
| --- | --- |
| `/projects/drawandyou` | DRAW&YOU — 캔버스 성능 문제 분석과 개선 |
| `/projects/ddiring` | 띠링 — 음성 안내 기능 설계와 판단 |

상세 URL은 각각 공유할 수 있습니다. 빌드 시 `dist/projects/<slug>.html`·`dist/projects/<slug>/index.html`에 프로젝트별 제목·설명·미리보기 이미지가 들어갑니다.

## 내용 수정

모든 문구·프로젝트·기술 스택·가치관·링크는 **`src/content/site.ts` 한 파일**에서 수정합니다. (타입은 `src/content/types.ts`)

- 링크 `href`가 `''`이면 버튼이 화면에 나타나지 않습니다. (개발 모드에서만 "미연결" 안내 표시)
- 이미지 `src`가 없으면 개발 모드에서만 "자리표시자 · 실제 자료 아님" 상자가 보이고, 배포 빌드에서는 숨겨집니다.
- 프로젝트 카드 이미지는 `thumbnail`(16:10, 1600×1000 권장), 상세 페이지 대표 이미지는 `hero`입니다.
- 공유 미리보기 이미지(1200×630)는 홈이 `siteMeta.ogImage`, 프로젝트는 각 `meta.ogImage`입니다. 바꾼 뒤 카카오톡에서 예전 이미지가 보이면 [카카오 공유 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 캐시를 초기화하세요.

## 사용한 실제 자료

- DRAW&YOU 화면: [DRAW-AND-YOU/WEB-Frontend](https://github.com/DRAW-AND-YOU/WEB-Frontend) `docs/images/`의 서비스 캡처를 WebP로 변환
- 띠링 앱 시작 화면: 본인 제공 캡처 (`public/images/ddiring/start-*.webp`)
- 프로젝트 카드 이미지: 본인이 Figma로 만든 로고 이미지 (`public/images/*/card-*.webp`)
- 홈 공유 이미지: 사이트 첫 화면 캡처 (`public/og/home.jpg`)
- 포트폴리오 PDF: `public/files/kim-hyunsoo-portfolio.pdf` — 이메일·전화번호 일부를 가린 공개용 버전
- 시연 영상·Figma·사용자 매뉴얼 링크: 포트폴리오 PDF에 연결된 주소와 동일

## 교체·추가할 자료

| 자료 | 넣을 위치 | 현재 상태 |
| --- | --- | --- |
| DRAW&YOU 성능 측정 캡처 (Performance 탭·DevTools) | `public/images/drawandyou/performance.webp` 후 `detail.result.evidence.src` | 없음 → 숨김 |
| DRAW&YOU 시연 영상 URL (선택) | `projects[0].links`의 `demo` | 없음 → 버튼 숨김 |
| 띠링 테스트용 APK 공개 링크 (선택) | `projects[1].links`의 `apk` | 없음 → 버튼 숨김 |
| 띠링 앱 내부 화면 추가 캡처 (선택) | `public/images/ddiring/` 후 `projects[1].detail.gallery` | 시작 화면 1장 |

## 배포 (GitHub Pages)

`main` 브랜치에 반영되면 `.github/workflows/deploy-pages.yml`이 빌드해 https://kjy5286.github.io 에 자동 배포합니다. (Actions 탭에서 수동 실행도 가능)

- 저장소 Settings → Pages → Source가 **GitHub Actions**여야 합니다.
- 빌드 때 `SITE_URL=https://kjy5286.github.io`를 넣어 공유 이미지·canonical·`sitemap.xml`·`robots.txt`의 주소를 만듭니다. 개인 도메인으로 옮기면 이 값과 Pages의 Custom domain을 함께 바꾸세요.
- 페이지 이동은 프로젝트별 정적 HTML과 `404.html`로 처리합니다. `public/.nojekyll`은 Jekyll 처리를 끄기 위한 파일입니다.

Vercel에서도 그대로 배포할 수 있습니다(`vercel.json` 포함). 이때 `SITE_URL`을 비워 두면 Vercel의 프로덕션 도메인을 자동으로 씁니다.
