# 한/영 블로그 글 점검 리포트 (2026-12-14)

자동 점검(6개 에이전트 병렬 리뷰 + 핵심 사실 claim 직접 재검증)으로 `src/content/` 아래의 모든 `ko.md`/`en.md` 짝을 대상으로 ① 번역 drift, ② 표현(어색한 번역·비문·오탈자), ③ Claude Code 관련 서술의 사실 확인을 진행했습니다. `src/content/pages/cv/`는 지침에 따라 제외했습니다(맨 아래 참고).

## 요약

- **점검한 글**: 34개
  - 세부: `posts/ai` 14개(통계 시리즈 제외) · `posts/ai/practical-statistics-for-data-scientists/*` 8개 · `posts/claude` 5개 · `posts/git` 1개 · `posts/python` 3개 · `projects/relu-soft/west-side-barbell-club/*` 2개 · `pages/home` 1개
- **번역 drift**: 0건 — 34개 글 모두 ko/en 섹션·표·코드블록·이미지 참조가 1:1로 대응했고, en.md에 번역되지 않은 한국어도 발견되지 않았습니다.
- **표현(비문·오탈자·직역투)**: 0건 — 이번 점검에서는 보고할 만한 수준의 문제를 찾지 못했습니다.
- **Claude Code 사실 점검 불일치**: 확인된 오류 **10건**, 전부 `posts/claude` 아래 4개 글(`hook` 2건, `loop` 2건, `routine` 4건, `worktree` 2건)에 집중되어 있습니다.
  - 이 10건은 서브에이전트가 공식 문서(`https://code.claude.com/docs/en/`)를 조회해 찾은 뒤, 제가 직접 해당 문서 페이지를 다시 `WebFetch`로 재확인해 교차검증한 것만 남긴 결과입니다. (서브에이전트가 "3개 체크 vs 4개 체크"처럼 보고했지만 제가 직접 원문을 다시 읽어 **반증한 항목 1건은 리포트에서 제외**했습니다 — 아래 "검증 메모" 참고.)
  - "확인 불가"로 분류된 항목은 오류 근거가 아니므로 발견 건수에 넣지 않았습니다.

---

## posts/ai (AI/ML 포스트)

### posts/ai/accuracy-precision-recall-f1-auroc
이상 없음

### posts/ai/experiment-X-Ray-transfer-learning
이상 없음

### posts/ai/experiment-data-normalization-and-augmentation
이상 없음

### posts/ai/experiment-x-ray-transfer-learning-result
이상 없음

### posts/ai/introduction-to-unet
이상 없음

### posts/ai/limitation-of-linear-decision-boundary-and-MLP
이상 없음

### posts/ai/logistic-regression
이상 없음

### posts/ai/lora-peft
이상 없음

### posts/ai/object-detection-metrics-iou-ap-map
이상 없음

### posts/ai/optimizer-scheduler-amp
이상 없음

### posts/ai/r-cnn
이상 없음

### posts/ai/seq2seq-attention-self-attention
이상 없음

### posts/ai/ssd-classification-head-replacement
이상 없음

### posts/ai/tokenization-and-word-embedding
이상 없음

### posts/ai/practical-statistics-for-data-scientists/chi-square-distribution-and-test
이상 없음

### posts/ai/practical-statistics-for-data-scientists/comparing-multiple-groups-anova
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-distribution-and-correlation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-types-location-and-variability-estimation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/normal-and-t-distribution
이상 없음

### posts/ai/practical-statistics-for-data-scientists/sampling-distribution-and-bootstrap
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-significance-and-p-value
이상 없음

---

## posts/claude (Claude Code 관련 포스트)

### posts/claude/hook
번역 drift·표현: 이상 없음 (문단·표·코드블록·이미지 참조까지 1:1 대응).

**[사실 점검] 불일치 2건** — 둘 다 제가 직접 `https://code.claude.com/docs/en/hooks`를 `WebFetch`로 재조회해 확인됨.

1. 인용(요지): "훅 이벤트는 33종입니다" (6개 그룹으로 나눠 이름까지 나열).
   - 문제: 현재 공식 문서의 "Hook lifecycle" 요약표를 직접 끝까지 나열해 센 결과 **총 35개**입니다. 글의 33종 목록에는 없는 2개가 빠져 있습니다: `PreSkillShellCommand`("Before a skill's injected shell command runs. Can block the command." — Tool calls 그룹), `Interrupt`("When an interrupt ends the main conversation's turn." — Per turn 그룹).
   - 전체 35개(제가 직접 나열): `SessionStart, Setup, SessionEnd` / `UserPromptSubmit, UserPromptExpansion, Stop, StopFailure, Interrupt` / `PreToolUse, PermissionRequest, PermissionDenied, PostToolUse, PostToolUseFailure, PostToolBatch, PreSkillShellCommand` / `SubagentStart, SubagentStop, TaskCreated, TaskCompleted, TeammateIdle` / `PreCompact, PostCompact` / `PreModelSwitch, PostModelSwitch` / `Elicitation, ElicitationResult` / `WorktreeCreate, WorktreeRemove, DirectoryAdded` / `InstructionsLoaded, ConfigChange, CwdChanged, FileChanged, Notification, MessageDisplay`.
   - 제안: "33종"을 "35종"으로 갱신하고 두 이벤트를 목록에 추가(단, `PreSkillShellCommand`는 문서상 최근 버전 요구 사항이라 글 작성 시점엔 없었을 수 있음 — 날짜 경과에 따른 자연스러운 drift로 보임).
2. 인용(요지): "stdout이 Claude에게 보이는 이벤트는 셋뿐입니다 — `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`."
   - 문제: 공식 문서 "Exit code 0" 섹션 원문: *"On these events, your plain-text stdout reaches Claude... **`UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, and `PostModelSwitch`**"*. 정확히는 4개이고, `PostModelSwitch`가 빠졌습니다.
   - 제안: "셋뿐"을 "네 개(`PostModelSwitch` 포함)"로 수정.
- 그 외 확인된 항목(공식 문서와 일치): settings.json 3단계 경로, matcher 규칙, hook type 5종과 기본 timeout, 훅 전용 환경변수 목록, 종료코드 0/2 의미, `stop_hook_active`, `disableAllHooks`/`async`/`asyncRewake`, `$CLAUDE_FILE_PATHS`가 존재하지 않는다는 주장.
- 확인 불가(오류 근거 아님, 참고만): `/hooks`·`claude --debug` 커맨드 존재 여부를 이번에 조회한 페이지 범위에서 직접 확인하지 못함.

### posts/claude/intro-automation-hook-loop-routine
번역 drift·표현: 이상 없음. 담긴 facts(대표 이벤트 4종을 "대표적인 것"으로만 소개, `/loop` 3모드, routine 3트리거)는 "전부"라고 주장하지 않아 뒤 세 편의 세부 오류와 직접 충돌하지 않습니다.

### posts/claude/loop
번역 drift·표현: 이상 없음.

**[사실 점검] 불일치 2건** — 둘 다 제가 직접 `https://code.claude.com/docs/en/scheduled-tasks`를 재조회해 확인됨.

1. 인용(요지): "걸어둔 루프는 생성 후 **7일** 뒤 자동으로 만료됩니다."
   - 문제: 공식 문서 "Recurring task expiry" 원문: *"Recurring tasks automatically expire **30 days** after creation... **Before v2.1.330, the limit was 7 days**, and recurring tasks created with `CronCreate` on those versions keep it."* 즉 현재 기준 정답은 **30일**이고, 7일은 v2.1.330 이전에 만들어진 구형 태스크에만 남아있는 레거시 값입니다. `--resume`으로 복원되는 것도 "7일 이내" 기준이 아니라 "만료되지 않은" 기준입니다.
   - 제안: "7일"을 "30일"로 갱신(또는 "v2.1.330 이전엔 7일, 이후엔 30일"로 각주).
2. 인용(요지): "동적(self-paced) 모드에는 지터가 없습니다."
   - 문제: 공식 문서는 동적 루프의 대기도 "one-shot task"로 취급되어 *"a wakeup scheduled for `:00` or `:30` can run a little early"*(최대 90초 조기 발화)라고 명시합니다. 고정 간격처럼 "지연형 지터"는 없는 게 맞지만, "지터가 전혀 없다"는 과장이며 정확히는 "지연은 없지만 `:00`/`:30`에 걸리면 최대 90초 일찍 발화할 수 있다"입니다.
   - 제안: "동적 모드엔 지연형 지터가 없습니다. 다만 `:00`/`:30`에 걸리면 최대 90초 일찍 발화할 수 있습니다"로 수정.
- 그 외 확인된 항목(공식 문서와 일치): `/loop [간격] [프롬프트]` 문법과 3모드, 최소 간격 1분·초의 분 올림, 간격→cron 변환, 고정간격 지터(최대 30분 또는 간격의 절반, 5분 간격은 예외적으로 15초 당겨짐), 멈추는 법(`Esc`=동적만, `stop:true`, `CronDelete`), `loop.md` 경로 우선순위·25,000바이트 절단, `CronList`/`CronDelete`와 세션당 최대 50개, `CLAUDE_CODE_DISABLE_CRON=1`, `Monitor` 도구로 폴링 대체.

### posts/claude/routine
번역 drift·표현: 이상 없음(프롬프트 예시·설정 JSON·터미널 출력까지 내용상 완전히 대응).

**[사실 점검] 불일치 4건** — 전부 제가 직접 `https://code.claude.com/docs/en/routines`를 재조회해 확인됨.

1. 인용(요지): "CLI `/schedule`로는 예약(cron) 트리거만 만들 수 있습니다. GitHub 트리거는 웹 UI에서 붙여야 합니다."
   - 문제: 공식 문서: *"**GitHub trigger**: edit the task on the web, **or ask Claude in the CLI**. Adding one from the CLI requires Claude Code v2.1.225 or later."* GitHub 트리거도 CLI에서 (v2.1.225 이상이면) 자연어로 추가할 수 있습니다. (API 트리거가 CLI 불가라는 서술은 맞습니다: *"You can't add an API trigger or manage its token from the CLI."*)
   - 제안: "GitHub 트리거는 Claude Code v2.1.225 이상 CLI에서도 자연어로 붙일 수 있습니다"로 수정.
2. 인용(요지): "routine 실행도 계정당 **일일** 실행 횟수 상한이 있고, **1회성 실행(one-off)은 상한에서 제외**됩니다."
   - 문제: 공식 문서 "Usage and limits" 표 원문: *"**Scheduled runs, including one-off runs** — 100 per hour — Your account — The run waits until the limit resets."* 단위는 일(day)이 아니라 **시간(hour)**이고, one-off 실행은 제외가 아니라 **명시적으로 포함**됩니다.
   - 제안: "계정당 시간당 100회 상한이 있고, 1회성 실행도 이 상한에 포함됩니다"로 수정.
3. 인용(요지): 네트워크 접근 레벨을 "None / Trusted(기본) / Custom / Full" 4단계로 설명.
   - 문제: 현재 공식 문서(cloud-environments·routines)는 *"The **Default** environment uses **Limited** access with **Allow package managers** checked"*, *"select **Limited** under **Network access**... Select **Full** instead for unrestricted access"*처럼 **None/Limited/Full 3단계**만 정의합니다. "Trusted"·"Custom"은 예전 명칭이며 지금은 둘 다 체크박스·허용 도메인 목록이 딸린 "Limited"로 통합되었습니다.
   - 제안: 레벨 이름·개수를 "None/Limited/Full" 기준으로 갱신(또는 "글 작성 시점의 구 명칭"이라는 각주 추가).
4. 인용(요지): "`claude/` 접두 브랜치는 무조건 통과시키고, 그 외 브랜치는 보호 여부·타인 PR 존재·타인 커밋 존재 3가지를 Claude Code가 직접 검사해 거부합니다."
   - 문제: 공식 문서 원문(정반대 방향): *"Claude pushes its work to a branch prefixed with `claude/` unless your prompt directs it to push to another branch. **To control which branches a run can push to, use branch protection rules or rulesets on GitHub.**"* 즉 Claude Code 자신이 "보호 여부/타인 PR/타인 커밋"을 검사해 거부하는 것이 아니라, 그 통제를 GitHub 쪽 branch protection/rulesets에 맡기도록 안내합니다.
   - 제안: "Claude Code가 3가지 조건을 자체 검사한다"는 서술을 "브랜치별 접근 통제는 GitHub의 branch protection rules/rulesets으로 해야 하며, Claude Code 자체는 분기를 제한하지 않습니다"로 정정.
- 참고(용어 변경, 오류로 단정하지 않음): 현재 공식 문서는 이 기능을 **"cloud scheduled tasks" (구 routine)**로 개명했습니다. 글이 "routine"이라는 이름을 쓰는 것 자체는 작성 시점 기준으로 맞았을 가능성이 높고, CLI 별칭(`/routines`)·URL(`claude.ai/code/routines`)·API 필드명에는 지금도 레거시로 남아 있어 틀렸다고 보긴 어렵습니다.
- 확인 불가(오류 근거 아님, 참고만): `clear_mcp_connections` API 필드명, GitHub App의 "Contents: Read and write" 권한명, 기본 네트워크 allowlist에 `code.claude.com` 등이 포함되는지의 전체 목록, `/schedule`이 "Unknown command"로 뜨는 원인 중 "텔레메트리 비활성화" 항목.
- 그 외 확인된 항목(공식 문서와 일치): "routine"=research preview 고지 인용, 최소 cron 간격 1시간, cron 기본 UTC, 모든 커넥터가 기본 포함되고 쓰기까지 승인 없이 호출 가능, `claude mcp add`로 추가한 로컬 MCP 서버는 커넥터 목록에 안 뜸, `/web-setup`은 클론 권한만 부여, CLI `/schedule list`·`update`·`run`과 별칭 `/routines`, 삭제는 웹 UI에서만 가능.

### posts/claude/worktree
번역 drift·표현: 이상 없음(한국어 커밋 메시지 등 터미널 출력도 ko/en 동일 유지).

**[사실 점검] 불일치 2건** — 둘 다 제가 직접 `https://code.claude.com/docs/en/worktrees`를 재조회해 확인됨.

1. 인용(요지): "워크트리 안에서 `claude --resume` 하지 마세요. 재개는 메인 체크아웃에서 실행해야 합니다."
   - 문제: 공식 문서 "Resume a worktree session" 원문: *"**Claude Code re-enters a worktree it created with git under `.claude/worktrees/` even when you launch from inside it.**"* 즉 `-w`로 만든(이 글 전체가 다루는) 표준 워크트리는 **그 안에서 `--resume`해도 정상적으로 재진입됩니다**. 문서가 실제로 "메인 체크아웃에서 실행하라"고 요구하는 경우는 `git worktree add`로 직접 만든(기본 위치 밖의) 워크트리뿐입니다(*"a launch from a subdirectory of a worktree you created with `git worktree add` declines, so launch those from the main checkout"*).
   - 제안: "-w로 만든 워크트리 안에서는 재개가 정상 동작합니다. git worktree add로 직접 만든 워크트리에서만 메인 체크아웃으로 가서 재개하세요"로 구분해서 정정.
2. 인용(요지): "같은 이름으로 재호출 시 클린하면 리셋됩니다(조건: 변경·미추적 없음, Claude가 만든 브랜치 유지, 자기 커밋 없거나 병합완료, baseRef=fresh이고 PR번호 아님)."
   - 문제: 공식 문서 "Reuse a worktree name" 원문은 같은 조건들에 더해 **"The sandbox isn't restricting file writes in your session, and neither the worktree's nor the main checkout's `.claude` settings files enable the sandbox"** 조건을 추가로 요구합니다. 글에는 이 조건이 빠져 있습니다(ko/en 둘 다 똑같이 빠져 있어 번역 drift는 아니고, 문서 갱신분 미반영).
   - 제안: 리셋 조건 목록에 "샌드박스가 파일쓰기를 제한하고 있지 않을 것"을 추가.
- 그 외 확인된 항목(공식 문서와 일치): `claude -w <name>` → `.claude/worktrees/<name>/`과 브랜치명 `worktree-<name>`, 워크스페이스 트러스트 요구(`-p`는 생략), `baseRef`(fresh/head) 기본값과 fresh의 24시간 주기 fetch·원격 없을 때 폴백, `.worktreeinclude` 규칙, `EnterWorktree` 승인(bypassPermissions만 예외), 세션 종료 시 정리 규칙 3단계, `-p` 워크트리의 lock 처리, 서브에이전트 워크트리 `agent-` 접두·`isolation: worktree`·`cleanupPeriodDays`, PR 체크아웃(`claude -w "#1234"` → `pull/1234/head` → `.claude/worktrees/pr-1234`), `.claude` 심볼릭 링크 시 생성 거부.
- **검증 메모(이번에 반증해 제외한 항목)**: 이전 점검(2026-11-23)에서 "워크트리 격리 가드레일이 3가지가 아니라 4가지(파일 편집/작업 디렉터리/git 우회/명령 형태)"라고 지적된 적이 있어 이번에도 재확인했으나, 공식 문서("How Claude Code enforces isolation")는 **정확히 3가지만 "Claude Code applies these checks"로 명시적으로 나열**합니다(File edits / Command working directory / Git redirects). "명령 형태(command shape)"에 대한 서술은 4번째 체크가 아니라, 오히려 "이런 경우엔 git 우회 검사를 **피해갈 수 있다**"는 한계 설명("A command can still reach the main checkout in ways such as these... when Claude Code can't tell from the text where git runs")입니다. 따라서 글의 "세 가지"는 현재 문서와 일치하며, 이 항목은 오류 목록에서 뺐습니다. (File edits 체크가 `Edit`/`Write`뿐 아니라 `NotebookEdit`도 막는다는 점은 글에 빠져 있지만, 사소한 누락이라 별도 항목으로 세지 않았습니다.)

---

## posts/git

### posts/git/worktree
이상 없음. 이 글은 Claude Code 고유 기능이 아니라 git 자체의 worktree 메커니즘을 다루므로 Claude Code 공식 문서 대조 대상에서 제외했습니다(글에 등장하는 Claude Code 관련 요소는 브랜치명·경로 예시뿐이며 사실 주장은 없음).

---

## posts/python

### posts/python/01-everything-is-an-object
이상 없음

### posts/python/02-variables-are-name-tags
이상 없음

### posts/python/03-the-inside-story-of-if
이상 없음

---

## projects/relu-soft/west-side-barbell-club

### projects/relu-soft/west-side-barbell-club/01-about-conjugate
이상 없음

### projects/relu-soft/west-side-barbell-club/02-raise-a-prob-and-sol
이상 없음

---

## pages/home

### pages/home
이상 없음

---

## 제외 사항

`src/content/pages/cv/`는 작업 지시에 따라 점검에서 제외했습니다.

---

Discord 전송: `DISCORD_WEBHOOK_URL`이 설정되어 있어 위 요약을 Discord로 전송했습니다(HTTP 204).
