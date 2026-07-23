# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 언어 및 커뮤니케이션 규칙

### 기본 원칙
- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성 (명확성과 일관성을 위해)
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 준수 (코드 표준 유지)

### 커뮤니케이션 스타일
- 간결하고 명확한 한국어 사용
- 불필요한 설명 최소화
- 코드 변경사항은 간단하게 요약

---

## 프로젝트 구조 및 아키텍처

### 프로젝트 개요
**개발자 웹 이력서 (Developer Portfolio Website)**

개발자의 경력, 기술 스택, 프로젝트 포트폴리오를 한눈에 볼 수 있는 반응형 웹 이력서 사이트입니다.
취업 활동, 프리랜서 활동, 프로젝트 공유 등 다양한 목적으로 활용됩니다.

**주요 기술 스택**
- HTML5
- CSS3 / Tailwind CSS
- JavaScript (Vanilla - 프레임워크 미사용)

**주요 의존성**
- Tailwind CSS (스타일링)
- 추가 라이브러리는 필요에 따라 선택적으로 사용

### 디렉토리 구조

```
resume-website/
├── index.html              # 메인 HTML 파일
├── css/
│   ├── tailwind.css        # Tailwind CSS 설정 및 커스텀 스타일
│   └── custom.css          # 프로젝트 고유 스타일
├── js/
│   └── main.js             # 메인 JavaScript 파일 (인터랙션)
├── assets/
│   ├── images/             # 이미지 폴더 (프로필, 프로젝트 등)
│   ├── icons/              # SVG 아이콘
│   └── fonts/              # 웹 폰트 (선택사항)
├── data/
│   └── resume-data.json    # 이력서 데이터 (선택사항)
├── README.md               # 프로젝트 설명
├── ROADMAP.md              # 개발 로드맵
├── CLAUDE.md               # 이 파일
└── package.json            # 의존성 관리 (Tailwind CSS 설정)
```

---

## 개발 환경 및 명령어

### 설치 및 초기 설정

```bash
# Node.js 및 npm 설치 (Tailwind CSS 사용 시)
node -v   # Node.js 버전 확인
npm -v    # npm 버전 확인

# 프로젝트 의존성 설치
npm install

# 로컬 개발 서버 실행 (Live Server 또는 Python http.server 사용)
# 옵션 1: Python (기본 내장)
python -m http.server 8000

# 옵션 2: Node.js Live Server
npm install -g live-server
live-server
```

### 일반적인 개발 명령어

| 명령어 | 설명 |
|--------|------|
| `npm run build:css` | Tailwind CSS 빌드 (프로덕션) |
| `npm run watch:css` | Tailwind CSS 감시 모드 (개발) |
| `python -m http.server 8000` | 로컬 개발 서버 실행 (포트 8000) |
| `npm run format` | 코드 포맷팅 (선택사항) |
| `npm run lint` | 코드 스타일 검사 (선택사항) |

### Tailwind CSS 설정

```bash
# Tailwind CSS 설정 파일 생성 및 초기화 (필요 시)
npx tailwindcss init

# Watch mode (CSS 파일 자동 생성)
npm run watch:css

# Build for production (최소화)
npm run build:css
```

---

## 주요 파일 및 모듈

### index.html
- 메인 페이지 구조
- 모든 섹션 (헤더, 히어로, 자기소개, 기술 스택, 경력, 프로젝트, 푸터 등) 포함
- 접근성을 위한 시맨틱 HTML 사용

### css/tailwind.css
- Tailwind CSS 기본 설정
- 프로젝트 고유 커스텀 클래스 및 컴포넌트
- 반응형 디자인 (모바일 우선)

### js/main.js
- 스무스 스크롤 기능
- 네비게이션 활성 상태 관리
- 프로젝트 필터링 로직
- 모달 / 팝업 제어
- 다크 모드 토글 (선택사항)
- 언어 전환 기능 (선택사항)

### 모듈 간 의존성
```
index.html
├── css/tailwind.css (스타일링)
└── js/main.js (인터랙션)
```

모든 스타일은 Tailwind CSS 유틸리티 클래스로 관리되며, JavaScript는 DOM 조작 및 이벤트 핸들링만 담당합니다.

---

## 주의사항 및 제약사항

### 코딩 스타일

#### HTML
- 시맨틱 태그 사용 (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` 등)
- 일관된 들여쓰기 (2칸 또는 탭)
- 접근성을 위한 ARIA 속성 사용

#### CSS / Tailwind
- Tailwind 유틸리티 클래스 우선 사용
- 필요한 경우만 커스텀 CSS 작성
- 반응형 디자인: `sm:`, `md:`, `lg:` 프리픽스 사용

#### JavaScript
- Vanilla JavaScript 사용 (프레임워크 미사용)
- 명확한 함수명 (영어)
- 주석은 한국어로 작성
- ES6 문법 사용 (화살표 함수, const/let 등)

### 보안
- API 키, 토큰, 민감한 정보는 절대 코드에 포함하지 않기
- 환경 변수 사용 권장 (`.env` 파일)
- 외부 링크는 `rel="noopener noreferrer"` 추가

### 성능
- 이미지 최적화 (WebP, 압축)
- CSS/JavaScript 미니피케이션 (프로덕션)
- 폰트 최적화 (Google Fonts 서빙 최소화)
- 번들 크기 최소화 (외부 라이브러리 최소 사용)
- Core Web Vitals 준수 (LCP, FID, CLS)

### 접근성 (WCAG 2.1 AA)
- 키보드 네비게이션 지원
- 충분한 색상 대비 (WCAG AA 기준)
- 대체 텍스트 (`alt` 속성) 필수
- 폼 요소에 라벨 연결

### 브라우저 호환성
- 주요 브라우저 지원: Chrome, Firefox, Safari, Edge (최신 2개 버전)
- 반응형 테스트: 모바일(320px), 태블릿(768px), 데스크톱(1024px+)

---

## 개발 워크플로우

### 기본 개발 프로세스
1. ROADMAP.md의 Phase별 체크리스트 확인
2. 로컬 개발 서버 실행 (`python -m http.server 8000`)
3. 브라우저에서 `http://localhost:8000` 접속
4. HTML, CSS, JavaScript 수정
5. 브라우저 새로고침으로 변경 확인
6. 커밋 메시지는 한국어로 작성

### Git 커밋 메시지 예시
```
기능 추가: 네비게이션 바 구현
버그 수정: 모바일 메뉴 스크롤 이슈
스타일 개선: 타이포그래피 조정
문서화: README.md 작성
```

---

## 참고 자료 및 외부 링크

- [Tailwind CSS 공식 문서](https://tailwindcss.com)
- [MDN Web Docs](https://developer.mozilla.org)
- [Can I Use](https://caniuse.com) - 브라우저 호환성 확인
- [Google Fonts](https://fonts.google.com)
- [WCAG 2.1 가이드](https://www.w3.org/WAI/WCAG21/quickref/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse) - 성능 분석

### 배포 플랫폼
- GitHub Pages (무료, GitHub 저장소 필요)
- Netlify (무료, CI/CD 지원)
- Vercel (무료, 최적화된 정적 호스팅)

---

**마지막 업데이트**: 2026-07-16  
**프로젝트 상태**: 초기화 완료 (Phase 1 준비)
