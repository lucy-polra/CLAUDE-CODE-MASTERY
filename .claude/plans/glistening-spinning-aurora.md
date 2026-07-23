# statusline 이모지 스타일 적용

## Context
사용자는 `/statusline` 명령으로 상태 표시줄에 표시되는 각 값(모델명, 디렉토리, 비용, 컨텍스트 사용량, git 브랜치) 앞에 이모지를 붙여 더 보기 좋게 꾸미고 싶어합니다. 현재 플랜 모드가 활성화되어 있어 실제 파일 수정은 이 플랜이 승인된 이후 별도 턴에서 진행합니다.

## 현재 상태
- 전역 설정 `~/.claude/settings.json`의 `statusLine.command`가 `bash ~/.claude/statusline-command.sh`를 실행하도록 지정되어 있음.
- `~/.claude/statusline-command.sh`는 다음 값을 순서대로 dim 색상 ANSI 코드와 함께 출력함:
  1. 모델명 (`model.display_name`) — dim cyan
  2. 현재 디렉토리명 (`workspace.current_dir` 마지막 폴더) — dim yellow
  3. 누적 비용 (`cost.total_cost_usd`, 있을 때만) — dim green
  4. 컨텍스트 사용률 (`context_window.used_percentage`, 있을 때만) — dim magenta
  5. git 브랜치명 (있을 때만) — dim blue

## 변경 계획
`~/.claude/statusline-command.sh`의 출력 조합 부분(`output=...` 라인들)만 수정하여 각 값 앞에 이모지를 추가합니다. 스크립트의 파싱 로직(jq/node 대체 파싱, git 브랜치 조회 등)은 그대로 유지합니다.

이모지 매핑:
- 모델명 → 🤖
- 디렉토리 → 📁
- 비용 → 💰
- 컨텍스트 사용량 → 📊
- git 브랜치 → 🌿

예시 출력: `🤖 Sonnet 5 📁 CLAUDE-CODE-MASTERY 💰$0.1234 📊[Ctx 42%] 🌿(main)`

### 수정 대상 라인 (현재 스크립트 하단부)
```bash
output="${COLOR_MODEL}${model}${RESET}"
output="${output} ${COLOR_DIR}${dir_name}${RESET}"

if [ -n "$cost" ] && [ "$cost" != "null" ]; then
  ...
  output="${output} ${COLOR_COST}\$${cost_str}${RESET}"
fi

if [ -n "$used_pct" ] && [ "$used_pct" != "null" ]; then
  ...
  output="${output} ${COLOR_CTX}[Ctx ${ctx_str}%]${RESET}"
fi

if [ -n "$branch" ]; then
  output="${output} ${COLOR_BRANCH}(${branch})${RESET}"
fi
```

위 4개 라인의 `${COLOR_X}` 바로 뒤에 각각 `🤖 `, `📁 `, `💰 `, `📊 `, `🌿 ` 이모지 + 공백을 삽입하는 방식으로 `Edit` 툴을 사용해 수정합니다.

## 실행 방법
플랜 승인 후, statusline-setup 서브에이전트가 아닌 직접 `Edit` 툴로 `~/.claude/statusline-command.sh`를 수정합니다 (statusline-setup 에이전트는 설정 파일의 `statusLine` 필드 자체를 구성하는 용도이며, 이번 작업은 이미 연결된 스크립트의 출력 포맷만 바꾸는 것이므로 직접 편집이 더 적합함).

## 검증
1. 수정 후 `bash ~/.claude/statusline-command.sh` 를 샘플 JSON(stdin)으로 직접 실행해 이모지가 포함된 출력이 올바르게 나오는지 확인.
   - 예: `echo '{"model":{"display_name":"Sonnet 5"},"workspace":{"current_dir":"/c/test"},"cost":{"total_cost_usd":0.1234},"context_window":{"used_percentage":42}}' | bash ~/.claude/statusline-command.sh`
2. 터미널이 이모지 및 ANSI dim 색상을 정상적으로 렌더링하는지 육안 확인.
