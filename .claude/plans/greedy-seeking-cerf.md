# CLAUDE.md 작성 계획

## Context

`/init` 명령으로 저장소 분석 후 CLAUDE.md를 생성/개선하는 작업. 탐색 결과, 이 저장소는 실제로는 **"개발자 웹 이력서" 프로젝트가 아니라 Claude Code 사용법을 연습하기 위한 실습용 샌드박스 저장소**임이 확인됨.

- git HEAD에는 `CLAUDE.md`, `ROADMAP.md`, `tailwind.config.js`가 존재하지만, 현재 작업 트리에서는 세 파일 모두 **삭제된 상태**(unstaged deletion, `git status`에서 ` D` 표시)이며, 애초에 `resume-website/`, `index.html`, `css/`, `js/`, `package.json` 등 실제 웹사이트 구현물은 한 번도 생성된 적이 없음.
- 실제로 존재하는 것은 git/파일 조작 연습 흔적(`bug.md`, `bug1.md`, `dev1.md`, `dev2.md`, `login.md`, `signup.md` — 전부 "OO 기능 구현 완료!" 식의 1~2줄 placeholder), `scratchpad/calculator.html`(바닐라 JS 계산기 실습 예제) 하나, 그리고 `.claude/` 하위의 Claude Code 설정(`settings.json`, `settings.local.json`, `rules/`, `plans/`, `output-styles/`)뿐.
- `.claude/rules/code-style.md`, `.claude/rules/git- rules.md`에 이미 사용자가 정의해 둔 규칙(들여쓰기 2칸, camelCase, 동사형 함수명, 한글 주석, 한글 커밋 메시지, `feature/기능명` 브랜치, 커밋 전 린트)이 있으나 아직 git에 커밋되지 않은 untracked 상태.
- `.claude/settings.json`에 `defaultMode: "plan"`이 설정되어 있어 이 저장소에서는 항상 Plan Mode로 시작함.
- package.json, 테스트/빌드/린트 도구가 전혀 없음 — Node 프로젝트가 아님.

따라서 존재하지 않는 이력서 웹사이트를 기술하던 옛 CLAUDE.md를 폐기하고, **실제 저장소 상태(실습 샌드박스)를 정확히 반영하는 새 CLAUDE.md**를 루트에 작성한다. 없는 빌드/테스트 명령을 지어내지 않고, "명령어가 없다"는 사실 자체를 명시한다.

## 실행 내용

루트에 `CLAUDE.md` 파일을 아래 내용으로 새로 작성(Write 도구 사용):

```markdown
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 저장소 성격

이 저장소는 실제 제품 코드베이스가 아니라 **Claude Code 사용법(파일 조작, git 워크플로우, plan mode 등)을 연습하기 위한 실습용 샌드박스**입니다. 커밋 이력은 "로그인 기능 구현 완료" 같은 텍스트를 md 파일에 채워 넣으며 git 커밋/브랜치/머지 흐름을 연습한 흔적이며, 실제 애플리케이션 코드는 아닙니다.

- `package.json`, 빌드 도구, 테스트 프레임워크, 린터가 존재하지 않습니다. **빌드/테스트/린트 명령어를 지어내지 마세요.**
- 루트의 `bug.md`, `bug1.md`, `dev1.md`, `dev2.md`, `login.md`, `signup.md`는 실제 기능 스펙이나 코드가 아니라, git 실습 중 만들어진 1~2줄짜리 placeholder 텍스트입니다.
- `scratchpad/`는 임시 실습 산출물 디렉토리입니다. 현재 `calculator.html`(외부 의존성 없는 바닐라 JS 계산기 단일 파일) 하나가 있습니다. 이 디렉토리에 새 실습 코드를 자유롭게 추가/수정해도 됩니다.
- `develop`, `hotfix/결제-오류` 브랜치도 실습용으로 존재하며 실제 결제 기능과는 무관합니다.

## Claude Code 설정 (`.claude/`)

- `settings.json`에 `"defaultMode": "plan"`이 설정되어 있어, 이 저장소에서는 기본적으로 Plan Mode로 시작합니다.
- `rules/code-style.md`, `rules/git- rules.md`에 정의된 규칙(아래 "코드/커밋 규칙" 참고)을 준수하세요.
- `plans/`에는 과거 plan mode 세션의 계획 파일들이 보관됩니다.
- `output-styles/beginner.md`는 초보자 친화적 설명 스타일을 정의합니다.

## 코드/커밋 규칙

`.claude/rules/`에 정의된 규칙:

- 들여쓰기: 스페이스 2칸
- 변수명: camelCase
- 함수명: 동사로 시작 (예: `getUserData`, `handleClick`)
- 주석: 한글로 작성
- 커밋 메시지: 한글로 작성
- 브랜치명: `feature/기능명` 형식
- 커밋 전 린트 실행 (※ 현재 저장소에 린트 도구가 설정되어 있지 않으므로, 린트 설정이 추가되기 전까지는 해당 사항 없음)

## 언어 및 커뮤니케이션

- 기본 응답 언어: 한국어
- 코드 주석, 커밋 메시지, 문서화: 한국어
- 변수명/함수명: 영어
- 간결하고 명확하게, 불필요한 설명 최소화
```

## 검증

- 파일 작성 후 `Read` 도구로 내용이 의도대로 저장되었는지 확인.
- 사용자에게 기존(git HEAD) CLAUDE.md·ROADMAP.md·tailwind.config.js 삭제 상태를 그대로 둘지, 커밋할지 여부는 별도로 확인 필요(이번 작업 범위에는 git 커밋 포함하지 않음 — 파일 작성만 수행).
