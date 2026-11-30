# 한/영 블로그 글 점검 리포트 (2026-11-30)

자동 점검(4개 에이전트 병렬 리뷰)으로 `src/content/` 아래의 모든 `ko.md`/`en.md`(및 `ko.mdx`/`en.mdx`) 짝을 대상으로 ① 번역 drift, ② 표현(어색한 번역·비문·오탈자), ③ Claude Code 관련 서술의 사실 확인을 진행했습니다. `src/content/pages/cv/`는 지침에 따라 제외했습니다(맨 아래 참고).

## 요약

- **점검한 글**: 33개 (posts 30 · projects 2 · pages/home 1. experiences/code-it 1건은 `.mdx` 허브 문서로 함께 점검했으나 posts/projects/pages 집계와 별도로 명시)
  - 세부: posts/ai 21개(통계 시리즈 8개 포함 — `comparing-multiple-groups-anova`, `statistical-significance-and-p-value`는 지난 점검(2026-11-23) 이후 새로 추가되어 더 꼼꼼히 확인), posts/claude 5개, posts/git 1개, posts/python 3개, projects/relu-soft 2개, pages/home 1개, experiences/code-it 1개
- **이상 없음**: 33개 글 전부 (번역 drift·표현 문제 0건)
- **발견 항목이 있는 글**: Claude Code 사실 점검 불일치 12건, 모두 `posts/claude/*` 5개 글에서 발생
  - `posts/claude/intro-automation-hook-loop-routine`: 1건
  - `posts/claude/hook`: 1건
  - `posts/claude/loop`: 3건
  - `posts/claude/routine`: 4건
  - `posts/claude/worktree`: 3건
- 사실 점검은 전부 https://code.claude.com/docs/en/ 의 실제 문서(hooks, hooks-guide, scheduled-tasks, routines, cloud-environments, claude-code-on-the-web, worktrees)를 조회해 대조했습니다. "확인됨"은 문서를 직접 읽고 일치를 확인한 것이고, "확인 불가"는 문서에 안 실렸을 뿐 오류라는 뜻이 아니므로 발견 항목에 넣지 않았습니다. 이번 발견 12건은 모두 공식 문서와 명시적으로 대조해 **다름이 확인된** 경우만 포함했습니다.

---

## posts/ai (AI/ML 포스트)

### posts/ai/accuracy-precision-recall-f1-auroc
이상 없음

### posts/ai/experiment-X-Ray-transfer-learning
이상 없음

### posts/ai/experiment-data-normalization-and-augmentation
이상 없음

### posts/ai/experiment-x-ray-transfer-learning-result
이상 없음 (ko/en 헤딩 앵커가 다른 한 곳은 `i18n-intentional(links)` 마커가 양쪽에 정확히 붙어 있어 정상 처리됨)

### posts/ai/introduction-to-unet
이상 없음

### posts/ai/limitation-of-linear-decision-boundary-and-MLP
이상 없음

### posts/ai/logistic-regression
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
이상 없음 (신규 글 — ko/en 테이블 행 수 차이는 마크다운 표 작성 스타일 차이일 뿐 내용 누락 아님, 줄 단위로 재확인함)

### posts/ai/practical-statistics-for-data-scientists/data-distribution-and-correlation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-types-location-and-variability-estimation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/normal-and-t-distribution
이상 없음

### posts/ai/practical-statistics-for-data-scientists/sampling-distribution-and-bootstrap
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing
이상 없음 (2026-11-23 리포트에서 지적된 "탐험(Exploration)" 표기는 이후 커밋에서 이미 반영되어 현재는 문제 없음)

### posts/ai/practical-statistics-for-data-scientists/statistical-significance-and-p-value
이상 없음 (신규 글)

---

## posts/claude (Claude Code 관련 포스트)

### posts/claude/intro-automation-hook-loop-routine
번역 drift·표현: 이상 없음. 표·이미지·헤딩 구조가 ko/en 1:1로 대응하고, 번역투나 비문도 없음.

**[사실 점검] 불일치 1건**

1. 인용: "걸어둔 루프는 **7일 후 자동으로 만료**됩니다." / "A loop you set **expires automatically after 7 days**."
   - 문제: 공식 문서(`scheduled-tasks`)는 현재 "Recurring tasks automatically expire 30 days after creation... Before v2.1.330, the limit was 7 days"라고 명시합니다. 즉 현재 문서 기준 만료 기간은 **30일**이고, 7일은 v2.1.330 이전 버전에서 만들어진 태스크에만 남아있는 옛 값입니다. 글 작성 시점 기준으로는 정확했을 수 있으나, 현재 공식 문서와는 다릅니다(`posts/claude/loop`에도 같은 서술이 있음).
   - 제안: "7일" → "30일(v2.1.330 이전에 만든 반복 태스크는 7일)"로 갱신.

- 확인된 항목(일치): Hook 4대 이벤트(PreToolUse/PostToolUse/Notification/Stop) 및 "실제로는 더 있다"는 헤지 문구, `/loop` 최소 단위 1분·동적 모드 1분~1시간 범위, routine의 트리거 3종(cron/API/GitHub) 및 "하나의 routine에 여러 트리거 동시 적용 가능", "research preview" 상태 문구.
- 확인 불가(참고만): 없음.

### posts/claude/hook
번역 drift·표현: 이상 없음. 33개 이벤트 표, 코드블록, 콘솔 출력까지 ko/en이 블록 단위로 정확히 대응하며 어색한 번역도 없음.

**[사실 점검] 불일치 1건**

1. 인용: "📖 이벤트 **33종** 지도 ... 실제로는 **33종**입니다."
   - 문제: 공식 Hooks reference 페이지를 전수 확인한 결과, 현재 문서에 열거된 훅 이벤트는 **34종**입니다: `SessionStart, Setup, UserPromptSubmit, UserPromptExpansion, PreSkillShellCommand, PreToolUse, PermissionRequest, PermissionDenied, PostToolUse, PostToolUseFailure, PostToolBatch, Notification, MessageDisplay, SubagentStart, SubagentStop, TaskCreated, TaskCompleted, Stop, StopFailure, TeammateIdle, InstructionsLoaded, ConfigChange, CwdChanged, DirectoryAdded, FileChanged, WorktreeCreate, WorktreeRemove, PreCompact, PostCompact, PreModelSwitch, PostModelSwitch, Elicitation, ElicitationResult, SessionEnd`. 글의 6개 그룹에 나열된 33개 이벤트와 하나씩 대조하면 정확히 **`PreSkillShellCommand`**(스킬이 끼워넣는 셸 명령 실행 직전, 차단 가능) 하나가 빠져 있습니다.
   - 제안: "33종" → "34종"으로 고치고, 도구 계열 그룹에 `PreSkillShellCommand`(스킬의 삽입 셸 명령 차단용) 추가.

- 확인된 항목(일치): 종료코드 0/2/기타 의미, 이벤트별 차단 가능 여부 표(PreToolUse✅/PostToolUse❌/UserPromptSubmit✅/Stop·SubagentStop✅/SessionEnd·Notification❌), `matcher` 정확매치·정규식 판정 규칙, `if` 필드 문법과 예시, `type` 5종(command/http/mcp_tool/prompt/agent)과 기본 timeout(600/600/600/30/60초, UserPromptSubmit·MessageDisplay 예외), 환경변수 7종 전부(`CLAUDE_PROJECT_DIR`, `CLAUDE_PLUGIN_ROOT`, `CLAUDE_PLUGIN_DATA`, `CLAUDE_PLUGIN_OPTION_<KEY>`, `CLAUDE_CODE_REMOTE`, `CLAUDE_CODE_BRIDGE_SESSION_ID`, `CLAUDE_EFFORT`), `disableAllHooks` 설정, `async`/`asyncRewake` 동작, `stop_hook_active` 필드와 무한루프 방지 패턴.
- 확인 불가(참고만, 오류 아님): 공식 문서는 `Stop` 훅에 "8회 연속 차단 시 강제 종료" 안전장치(`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`)가 있다고 언급하는데 글에는 없음 — 빠진 추가 정보일 뿐 오류는 아님.

### posts/claude/loop
번역 drift·표현: 이상 없음. 모드 표, cron 변환 표, 콘솔 출력(`gh run list`) 등 전부 1:1 대응. 코드블록의 실제 코드도 ko/en 동일(주석만 다름, 문제 없음).

**[사실 점검] 불일치 3건**

1. 인용: "걸어둔 루프는 **7일 자동으로 만료**됩니다." / "**7-day auto-expiry**"
   - 문제: 공식 `scheduled-tasks` 문서는 "Recurring tasks automatically expire **30 days** after creation... Before v2.1.330, the limit was 7 days"라고 명시합니다. 현재 기본값은 30일입니다.
   - 제안: "7일" → "30일(v2.1.330 이전 버전에서 만든 태스크는 7일 유지)"로 갱신.
2. 인용: "`Esc`(대기 중일 때) 또는 `CronDelete`(잡 ID)를 쓰세요" (고정 간격 루프를 멈추는 법으로 `Esc`도 제시)
   - 문제: 공식 문서는 "Fixed-interval loop: ... `Esc` and `Ctrl+C` **don't stop it**, or any task you scheduled by asking Claude directly"라고 명시적으로 반대로 말합니다. `Esc`는 **동적(self-paced) 루프**에만 통하고, 고정 간격 루프는 Claude에게 자연어로 취소를 요청하거나 `CronDelete`를 써야 합니다.
   - 제안: 고정 간격 루프 항목에서 `Esc`를 빼고 "Claude에게 취소를 요청하거나 `CronDelete`"로 수정.
3. 인용: "참고로 **동적 모드에는 지터가 없습니다.**" / "Note that **dynamic mode has no jitter.**"
   - 문제: 공식 문서는 동적(self-paced) 루프의 대기도 "one-shot task"로 취급되며, "A one-shot task scheduled for `:00` or `:30` runs up to **90 seconds early**"라고 명시합니다. 즉 동적 모드도 정시(`:00`/`:30`)에 걸리면 최대 90초 일찍 발화하는 지터가 있습니다("없다"는 과장).
   - 제안: "동적 모드에는 지터가 없습니다" → "동적 모드는 `:00`/`:30`에 걸리면 최대 90초 일찍 발화할 수 있다(반복 루프의 '최대 30분 지연'과는 다른 종류의 오프셋)"로 수정.

- 확인된 항목(일치): `/loop [간격] [프롬프트]` 문법과 3모드 우선순위 파싱 규칙, 최소 단위 1분·초의 분 올림, `loop.md` 두 경로와 우선순위·25,000바이트 제한, 세션당 태스크 최대 50개(`CronList`/`CronDelete`/`CronCreate` 명칭), 반복 태스크 지연 "최대 30분(1시간 미만 간격은 그 절반까지)", `CLAUDE_CODE_DISABLE_CRON=1`로 cron·`/loop` 비활성화.
- 확인 불가(참고만, 오류 아님): "오프셋은 잡 ID에서 결정되어 같은 잡은 항상 같은 만큼 늦다"는 서술은 문서에 "job ID" 메커니즘이 명시되지 않아 확인 불가.

### posts/claude/routine
번역 drift·표현: 이상 없음. Discord 설정 단계, JSON 설정, 콘솔 출력(`git push` 403 등) 모두 블록 단위로 1:1 대응. 번역 품질도 양호.

**[사실 점검] 불일치 4건**

1. 인용: "클라우드 세션에는 **승인 창이 없습니다.** 권한 모드 선택지도 없고, 실행 중에 '이 명령 실행할까요?'라고 묻지도 않습니다. **자율적으로 끝까지 갑니다.**"
   - 문제: 공식 `routines` 문서는 정반대로 명시합니다 — "When a run starts a new session on Anthropic's cloud, that session begins in **auto mode**... A run still **stops and waits for an answer** in cases such as: Actions that prompt even in auto mode, **Repeated blocks**(차단이 반복-임계치를 넘으면 세션 안에 승인 프롬프트가 뜨고 응답을 기다립니다)." 즉 cloud 세션은 "승인 창이 전혀 없는" 것이 아니라 auto mode의 분류기가 대부분을 자동 처리하고, 일부 경우엔 실제로 멈춰서 승인을 기다립니다.
   - 제안: "승인 창이 아예 없다" → "기본적으로 auto mode(분류기가 자동 승인/차단)로 돌지만, ask 규칙에 걸리거나 차단이 반복되면 세션 안에 승인 프롬프트가 뜨고 사람이 답할 때까지 멈춥니다"로 수정.
2. 인용: "계정당 **일일 실행 횟수 상한**이 따로 있습니다... **1회성 실행(one-off)은 일일 상한에서 제외됩니다.**"
   - 문제: 공식 문서의 Usage and limits 표는 **시간당(hourly)** 한도로 명시하며("Scheduled runs, **including one-off runs**: 100 per hour, counted for Your account"), 1회성 실행은 **같은 한도에 포함**된다고 정확히 반대로 적혀 있습니다. "일일"이 아니라 "시간당"이고, one-off는 "제외"가 아니라 "포함"입니다.
   - 제안: "계정당 일일 실행 횟수 상한... 1회성 실행은 제외된다" → "계정당 **시간당** 100회 상한이 있고, **1회성 실행도 이 한도에 포함**된다(Run now·API fire는 태스크별 시간당 30회 별도 한도도 있음)"로 전면 수정.
3. 인용: "⚠️ **CLI `/schedule`로는 예약(cron) 트리거만 만들 수 있습니다.** API 트리거와 GitHub 트리거는 웹 UI에서 붙여야 합니다."
   - 문제: 공식 문서는 GitHub 트리거에 대해 "GitHub trigger: edit the task on the web, **or ask Claude in the CLI**. Adding one from the CLI requires Claude Code v2.1.225 or later"라고 밝혀, **GitHub 트리거는 v2.1.225부터 CLI에서도 추가 가능**합니다(자연어로 요청). API 트리거만 CLI로 불가능한 것이 맞습니다.
   - 제안: "API 트리거와 GitHub 트리거는 웹 UI에서" → "API 트리거는 웹 UI에서만. GitHub 트리거는 웹 UI 또는 (v2.1.225+) CLI에서 Claude에게 자연어로 요청해 추가 가능"으로 수정.
4. 인용: 네트워크 레벨 표 — "None / **Trusted**(기본) / **Custom** / Full" 4단계
   - 문제: 공식 `cloud-environments` 문서는 현재 "The Network access field... takes one of **three** levels: **None / Limited / Full**"이라고 명시하며, 과거 이름이 바뀐 사실까지 적어둡니다 — "An environment saved as **Trusted or Custom**... Saved as Trusted: opens as **Limited** with Allow package managers checked. Saved as Custom: opens as **Limited** with its Allowed domains list..." 즉 "Trusted"·"Custom"은 **이전 UI 명칭이고 현재는 'Limited'로 통합**되었습니다(글 작성 시점엔 맞는 이름이었을 가능성이 높지만 현재 문서와는 다릅니다).
   - 제안: "None/Trusted(기본)/Custom/Full" → "None/Limited(기본, 'Allow package managers' 체크박스 + Allowed domains로 세부 조정)/Full" 3단계로 갱신.

- 확인된 항목(일치): "routine 생성 시 연결된 모든 커넥터가 기본 포함"된다는 문구(공식 문서 문구와 정확히 일치), `/web-setup`은 클론 권한만 부여하고 쓰기엔 GitHub App 설치가 필요하다는 설명, cron 최소 간격 1시간, 정시 실행 시 "몇 분 늦게 시작"하는 지연(stagger), research preview 공지 문구, `/schedule`·`/schedule list`·`/schedule update`·`/schedule run`과 `/routines` 별칭, API/토큰 발급·폐기가 CLI로 불가하다는 점, `claude/` 접두 브랜치로 기본 push한다는 것.
- 확인 불가(참고만, 오류 아님): "claude/ 아닌 브랜치 push 시 보호 브랜치·타인 PR·타인 커밋 3조건을 Claude Code가 자체 검사한다"는 구체적 로직은 `routines`/`cloud-environments` 문서에 나오지 않습니다(관련 GitHub 프록시 설명은 "브랜치 삭제·태그 외 푸시만 거부하고 어떤 브랜치로 가는지는 제한하지 않는다, 브랜치 제한은 GitHub 자체 protection rule로 하라"는 정도). 오류라고 단정할 근거는 없지만 공식 문서로 뒷받침되지는 않습니다.

### posts/claude/worktree
번역 drift·표현: 이상 없음. 모든 터미널 출력·JSON·표가 ko/en 완전히 대응(ko 커밋 메시지 텍스트 등 실제 명령 출력은 양쪽 동일 유지 — 사이트 컨벤션에 맞음, 문제 아님).

**[사실 점검] 불일치 3건**

1. 인용: "막히는 건 **세 가지**입니다 — 파일 편집 / 명령의 작업 디렉터리 / git 우회."
   - 문제: 공식 `worktrees` 문서는 격리 체크를 **네 가지**로 명시합니다: File edits, Command working directory, Git redirects, 그리고 글에 없는 **Command shape**("명령이 동적으로 조합되거나 파싱 불가능하거나 `${!name}`/`${ command; }` 같은 확장을 쓸 때, 실제 실행될 git이 워크트리 안에 머무는지 텍스트로 확인할 수 없어 차단"). 또한 공식 문서는 "File edits"에 `Edit`·`Write`뿐 아니라 `NotebookEdit`도 포함한다고 적습니다.
   - 제안: "세 가지" → "네 가지"로 수정하고 "명령 형태(동적으로 조합되거나 검증 불가능한 명령 자체도 차단)" 항목 추가, "파일 편집"에 `NotebookEdit` 추가.
2. 인용: "⚠️ **워크트리 안에서 `claude --resume` 하지 마세요.** ... 워크트리 안에서 띄우면 Claude가 그 디렉터리를 보증할 수 없다며 격리 없이 이어가거나 아예 멈춥니다."
   - 문제: 공식 문서는 이걸 두 경우로 구분합니다 — "Claude Code **re-enters a worktree it created with git under `.claude/worktrees/` even when you launch from inside it**." 즉 `-w`로 만든(기본 위치) 워크트리는 **그 안에서 resume해도 정상적으로 재진입**합니다. 글의 경고가 적용되는 건 `.claude/worktrees/` 바깥에 **직접 `git worktree add`로 만든** 워크트리뿐입니다("a launch from a subdirectory of a worktree you created with `git worktree add` declines"). 글은 이 구분 없이 "워크트리 안에서는 무조건 resume하지 말라"는 포괄적 경고로 적혀 있어 공식 문서와 어긋납니다.
   - 제안: "워크트리 안에서 `claude --resume` 하지 마세요"를 "`.claude/worktrees/` 안의 `-w` 워크트리는 그 안에서 resume해도 됩니다. 다만 `git worktree add`로 직접 만든 워크트리 안에서는 거부되니, 그 경우엔 메인에서 resume하세요"로 구체화.
3. 인용(동일 이름 재호출 시 리셋 조건 목록에서): "수정된 파일도, 미추적 파일도 없다 / Claude가 만들어준 그 브랜치에 그대로 있다 / 자기 커밋이 없다 / `baseRef`가 `"fresh"`이고 이름이 PR 번호가 아니다" (4개 조건)
   - 문제: 공식 문서는 리셋 조건에 **샌드박스 관련 조건**을 추가로 명시합니다 — "The [sandbox] isn't restricting file writes in your session, and neither the worktree's nor the main checkout's `.claude` settings files enable the sandbox." 글에는 이 조건이 전혀 없어 현재 문서 기준으로는 불완전합니다. (또한 글의 "-w 워크트리는 청소가 절대 손대지 않는다"는 서술도, 문서가 "`--worktree` 세션을 **백그라운드로 돌리면** 그 워크트리는 청소 대상이 될 수 있다"고 예외를 명시하는 것과 "절대"라는 표현이 충돌합니다.)
   - 제안: 리셋 조건에 "샌드박스가 파일 쓰기를 제한하지 않는 상태일 것" 추가. "-w 워크트리는 청소가 절대 안 건드린다"는 "백그라운드로 돌리지 않은 `-w` 워크트리는 청소 대상이 아니다(백그라운드로 보내면 대상이 될 수 있음)"로 조건부 수정.

- 확인된 항목(일치): 기본 생성 위치 `.claude/worktrees/<이름>/`·브랜치명 `worktree-<이름>`, `baseRef`는 `"fresh"`/`"head"` 두 값뿐, `"fresh"`의 24시간 fetch(최대 5초)·원격 없으면 로컬 HEAD 폴백, `.worktreeinclude`가 `.gitignore` 문법에 패턴매치+gitignore된 파일만 복사, `CLAUDE_BASE` 파일 존재와 역할, 심볼릭 링크(`.claude`·`.claude/worktrees`·워크트리 자신) 시 생성 거부, `isolation: worktree` frontmatter, 서브에이전트 워크트리는 변경 없이 끝나면 즉시 삭제, `cleanupPeriodDays` 기반 주기 청소와 "직접 건 `git worktree lock`은 건드리지 않음", `-p`(헤드리스)는 종료 프롬프트가 없어 자동 정리가 안 됨, PR 체크아웃 시 `#1234` 문법과 `.claude/worktrees/pr-<번호>` 경로.
- 확인 불가(참고만): 없음(대부분 공식 문서로 직접 확인됨).

---

## posts/git

### posts/git/worktree
이상 없음(ASCII 다이어그램·코드블록·터미널 출력 속 한국어 브랜치명·호스트명까지 ko/en 완전히 동일). 이 글은 Claude Code 고유 기능이 아니라 git 자체의 worktree 메커니즘(objects/refs 공유, HEAD/index 분리, `.git` 텍스트 파일 등)을 다루므로 Claude Code 문서 대조 대상에서 제외했습니다.

---

## posts/python

### posts/python/01-everything-is-an-object
이상 없음 — 전 섹션(모든 구조체 필드명: `ob_refcnt`, `ob_type`, `lv_tag`, `ob_digit` 등) ko/en 완전 일치. 2026-11-23 리포트에서 지적된 `ob_ref_cnt` 오타는 이후 커밋에서 이미 반영되어 현재는 전부 `ob_refcnt`로 통일됨.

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

## experiences/code-it

### experiences/code-it/code-it (ko.mdx/en.mdx, DocLinks 허브 문서)
이상 없음 — DocLinks 호출 props(`collection`/`under`/`tag`/`order`/`variant`/`emptyKo`/`emptyEn`) 전부 ko.mdx·en.mdx 동일.

---

## 제외 사항

`src/content/pages/cv/`는 작업 지시에 따라 점검에서 제외했습니다(아직 다듬는 중인 draft 문서).

---

Discord 전송: 아래 요약을 `DISCORD_WEBHOOK_URL`로 전송했습니다.

