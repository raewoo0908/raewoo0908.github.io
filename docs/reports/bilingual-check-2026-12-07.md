# 한/영 블로그 글 점검 리포트 (2026-12-07)

자동 점검(5개 에이전트 병렬 리뷰 + 코디네이터의 직접 재검증)으로 `src/content/` 아래의 모든 `ko.md`/`en.md` 짝을 대상으로 ① 번역 drift, ② 표현(직역투·비문·오탈자), ③ Claude Code 관련 서술의 사실 확인을 진행했습니다. `src/content/pages/cv/`는 지침에 따라 제외했습니다(맨 아래 참고).

## 요약

- **점검한 글**: 33개
  - posts/ai: 21개 (통계 시리즈 8개 포함)
  - posts/claude: 5개
  - posts/git: 1개
  - posts/python: 3개
  - projects/relu-soft/west-side-barbell-club: 2개
  - pages/home: 1개
- **이상 없음**: 28개 글
- **발견 항목이 있는 글**: 5개 글 (모두 `posts/claude/*`), 총 10건
  - 번역 drift: 0건
  - 표현(직역투·비문·오탈자): 0건
  - Claude Code 사실 점검 불일치: 10건 (`posts/claude/hook` 2건, `posts/claude/loop` 1건, `posts/claude/routine` 4건, `posts/claude/worktree` 3건)
- 사실 점검은 전부 https://code.claude.com/docs/en/ 의 실제 문서를 WebFetch로 조회해 대조했습니다(hooks·worktrees·scheduled-tasks·routines·cloud-environments 페이지). "확인됨"은 문서를 직접 읽고 대조한 것이고, "확인 불가"는 문서에 안 실렸을 뿐 오류라는 뜻이 아니므로 발견 항목에 넣지 않았습니다. 개수를 세는 지적(훅 이벤트 종류 수, 워크트리 가드레일 수)은 공식 문서를 끝까지 나열해 직접 센 뒤 코디네이터가 다시 한 번 독립적으로 재확인했습니다.

---

## posts/ai (AI/ML 포스트, 통계 시리즈 포함, 21개)

### posts/ai/accuracy-precision-recall-f1-auroc
이상 없음

### posts/ai/experiment-X-Ray-transfer-learning
이상 없음

### posts/ai/experiment-data-normalization-and-augmentation
이상 없음

### posts/ai/experiment-x-ray-transfer-learning-result
이상 없음 (729행 전체 대조 — 표·코드블록·Grad-CAM 섹션까지 일치)

### posts/ai/introduction-to-unet
이상 없음 (971행 전체 대조 — 수식·표·PyTorch 코드블록까지 일치)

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
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-distribution-and-correlation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-types-location-and-variability-estimation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/normal-and-t-distribution
이상 없음 (ko/en 번역은 서로 일치하므로 drift·표현 문제는 없음. 단, 이 점검의 범위는 번역·표현·Claude Code 사실 확인이라 본문의 일반 역사적 사실까지는 검증 대상이 아니라 리포트에 올리지 않음)

### posts/ai/practical-statistics-for-data-scientists/sampling-distribution-and-bootstrap
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-significance-and-p-value
이상 없음

---

## posts/claude (Claude Code 관련 포스트, 5개)

### posts/claude/hook
번역 drift·표현: 이상 없음 (문단·표·코드블록·이미지 참조까지 1:1 대응).

**[사실 점검] 불일치 2건**

1. 파일: `src/content/posts/claude/hook/ko.md` / `en.md` (약 250행)
   - 인용(ko): `"stdout이 Claude에게 보이는 이벤트는 셋뿐입니다 — UserPromptSubmit, UserPromptExpansion, SessionStart."`
   - 인용(en): `"Only three events have their stdout shown to Claude — UserPromptSubmit, UserPromptExpansion and SessionStart."`
   - **확인됨(불일치)**: https://code.claude.com/docs/en/hooks 는 "Claude Code adds plain-text stdout as context that Claude can see and act on"하는 이벤트로 `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, **`PostModelSwitch`** 4개를 명시합니다(`PreCompact`는 stdout이 압축 요약으로 들어가는 별도 경로). "셋"이 아니라 "넷"입니다.
   - 제안: "넷뿐입니다 — `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, `PostModelSwitch`"로 수정.

2. 파일: `src/content/posts/claude/hook/ko.md` / `en.md` (약 187~249행, "이벤트 33종 지도" / "A map of all 33 events")
   - 글의 6개 그룹·33개 이벤트 목록을 공식 문서와 대조하여 끝까지 직접 세어 확인했습니다(코디네이터가 독립적으로 재검증).
   - 공식 문서(hooks 페이지)를 처음부터 끝까지 나열해 센 현재 전체 이벤트 목록(34개): `SessionStart, Setup, UserPromptSubmit, UserPromptExpansion, PreSkillShellCommand, PreToolUse, PermissionRequest, PermissionDenied, PostToolUse, PostToolUseFailure, PostToolBatch, Notification, MessageDisplay, SubagentStart, SubagentStop, TaskCreated, TaskCompleted, Stop, StopFailure, TeammateIdle, InstructionsLoaded, ConfigChange, CwdChanged, DirectoryAdded, FileChanged, WorktreeCreate, WorktreeRemove, PreCompact, PostCompact, PreModelSwitch, PostModelSwitch, Elicitation, ElicitationResult, SessionEnd`.
   - **확인됨(불일치, 다만 오류라기보다 최신화 필요)**: 글의 33개 목록은 이 34개 중 `PreSkillShellCommand` 하나만 빠진 상태로 나머지는 정확히 일치합니다. 글이 쓰인 시점엔 33개가 맞았을 가능성이 높고, 그 뒤 `PreSkillShellCommand`가 새로 추가된 것으로 보입니다.
   - 제안: "33종" → "34종"으로 숫자를 올리고, "도구 계열" 표에 `PreSkillShellCommand`(스킬이 쉘 명령을 실행하기 직전) 행을 추가.

### posts/claude/intro-automation-hook-loop-routine
이상 없음 (대표 이벤트 4종·설정 예시·routine 3트리거 요약 모두 공식 문서와 일치하며, ko/en 간 구조·표·이미지 참조가 1:1로 대응됨.)

### posts/claude/loop
번역 drift·표현: 이상 없음.

**[사실 점검] 불일치 1건 (ko/en 양쪽 2곳)**

- 파일: `src/content/posts/claude/loop/ko.md` / `en.md` (약 169행, "7일 자동 만료" 항목. 본문 중 "걸어둔 루프는 7일 후 자동으로 만료됩니다"에도 동일 수치 재등장)
- 인용(ko): `"7일 자동 만료 — 잊고 방치해도 마지막으로 한 번 더 실행한 뒤 스스로 삭제됩니다."`
- 인용(en): `"7-day auto-expiry — even if you forget it, it fires one last time and then deletes itself."`
- **확인됨(불일치)**: https://code.claude.com/docs/en/scheduled-tasks 는 "Recurring tasks automatically expire 30 days after creation... Before v2.1.330, the limit was 7 days, and recurring tasks created with `CronCreate` on those versions keep it."라고 명시합니다. 현재 기본값은 **30일**이고, 7일은 v2.1.330 이전 버전에서 만들어진 태스크에만 남아있는 옛 값입니다.
- 제안: "30일 자동 만료"로 고치거나, 특정 버전을 기준으로 쓴 글이라면 "v2.1.330 이전 기준(현재는 30일)"이라는 단서를 추가.
- (참고, 확인 불가·오류 아님) 같은 섹션의 간격→cron 변환표에서 `Nm`(N≤59), `Nh`(N≤23) 같은 N 상한값은 공식 문서가 5필드 cron 문법과 예시만 제공할 뿐 이 상한을 직접 명시하지 않아 문서로는 검증되지 않습니다.
- 그 외 확인된 항목(공식 문서와 일치): 최소 간격 1분, 초 단위는 분으로 올림, 동적 모드의 지터(최대 30분 또는 간격의 절반), `CLAUDE_CODE_DISABLE_CRON=1`, 세션당 최대 50개 태스크, `loop.md` 경로 우선순위와 25,000바이트 제한, `Esc`/`CronDelete`/`stop:true`의 구분(고정 간격 루프는 `stop:true`로 안 멈춘다는 서술 포함).

### posts/claude/routine
번역 drift·표현: 이상 없음.

**[사실 점검] 불일치 4건**

1. 파일: `src/content/posts/claude/routine/ko.md` / `en.md` (약 82행)
   - 인용(ko): `"CLI /schedule로는 예약(cron) 트리거만 만들 수 있습니다. API 트리거와 GitHub 트리거는 웹 UI에서 붙여야 합니다."`
   - 인용(en): `"/schedule only creates schedule triggers. API and GitHub triggers have to be attached from the web UI..."`
   - **확인됨(불일치, 일부)**: https://code.claude.com/docs/en/routines 는 "From the CLI, install the app from the GitHub App page first, then ask Claude to attach a GitHub trigger to an existing scheduled task... The CLI path requires Claude Code v2.1.225 or later."라고 되어 있어, **GitHub 트리거는 현재 CLI에서도 (앱 설치 후) 붙일 수 있습니다.** API 트리거만 "You can't add an API trigger or manage its token from the CLI."로 CLI에서 불가능하다고 남아있습니다.
   - 제안: "API 트리거는 웹 UI에서만 붙일 수 있고, GitHub 트리거는 v2.1.225 이상이면 GitHub App 설치 후 CLI에서도 붙일 수 있습니다"로 수정.

2. 파일: `src/content/posts/claude/routine/ko.md` / `en.md` (약 58행)
   - 인용(ko): `"클라우드 세션에는 승인 창이 없습니다. 권한 모드 선택지도 없고, 실행 중에 '이 명령 실행할까요?'라고 묻지도 않습니다. 자율적으로 끝까지 갑니다."`
   - 인용(en): `"Cloud sessions have no approval prompts... It goes end to end autonomously."`
   - **확인됨(불일치)**: 공식 문서("Permission prompts during a run")는 "that session begins in auto mode... A run still stops and waits for an answer in cases such as these: **Actions that prompt even in auto mode**(ask 규칙에 매칭될 때), **Repeated blocks**(차단이 반복 임계값에 닿으면 세션에 승인 창이 뜨고 응답을 기다림)"이라고 명시합니다. "승인 창이 전혀 없다"는 단언은 현재 동작과 다릅니다.
   - 제안: "기본은 승인 없이(auto mode) 진행하지만, ask 규칙에 걸리는 동작이나 반복 차단이 임계값에 닿으면 승인 창이 뜨고 응답을 기다립니다"로 완화.

3. 파일: `src/content/posts/claude/routine/ko.md` / `en.md` (약 302~310행, 네트워크 허용목록 표)
   - 인용(ko): `"클라우드 환경은 기본이 Trusted인데..."` / 표: `None / Trusted(기본) / Custom / Full` 4단계, 체크박스 문구 `"Also include default list of common package managers"`.
   - **확인됨(불일치)**: https://code.claude.com/docs/en/cloud-environments 의 현재 "Access levels"는 **`None` / `Limited` / `Full` 3단계**만 정의합니다. 문서는 하위호환 설명도 함께 적어둡니다: `"An environment saved as Trusted or Custom keeps reaching the same hosts and opens this way: Saved as Trusted: opens as Limited with Allow package managers checked"` — 즉 "Trusted"·"Custom"은 예전 명칭이고 지금은 둘 다 "Limited"로 통합되었습니다. 체크박스 문구도 현재는 `"Allow package managers"`로 바뀌었습니다(동작은 동일).
   - 제안: 표를 `None / Limited(기본, Allow package managers 체크) / Full` 3단계로 갱신하고, 본문의 "Custom으로 바꾸고"도 "Limited로 바꾸고"로, 체크박스 문구도 현재 라벨로 수정. (글이 쓰인 시점 캡처 화면 기준이라면 "현재는 Limited로 명칭이 바뀌었다"는 각주만 추가해도 됨.)

4. 파일: `src/content/posts/claude/routine/ko.md` / `en.md` (약 411행)
   - 인용(ko): `"계정당 일일 실행 횟수 상한이 따로 있습니다... 1회성 실행(one-off)은 일일 상한에서 제외됩니다."`
   - 인용(en): `"a separate daily cap on runs per account... One-off runs are exempt from the daily cap."`
   - **확인됨(불일치)**: 공식 문서(Usage and limits 표)는 `"Scheduled runs, including one-off runs | 100 per hour | Your account | The run waits until the limit resets"`라고 명시합니다. (a) 단위는 **일(day)이 아니라 시간(hour)**이고, (b) one-off 실행은 이 한도에서 **제외가 아니라 포함**됩니다. 글의 서술은 두 지점 모두 현재 문서와 반대입니다.
   - 제안: "계정당 시간당 100회 실행 상한이 있고, 1회성 실행도 이 상한에 포함됩니다"로 수정.
- 그 외 확인된 항목(공식 문서와 일치): 최소 cron 간격 1시간, cron은 기본 UTC(`CRON_TZ=` 접두로 바꿀 수 있음), `/schedule`·`/schedule list`·`update`·`run`과 별칭 `/routines`, 토큰 발급·폐기가 CLI로 불가능하다는 서술, 삭제는 웹 전용.
- (참고, 확인 불가·오류 아님) `clear_mcp_connections` 같은 세부 API 필드명과 "claude/ 외 브랜치 push 시 보호브랜치·타인 PR·타인 커밋 3조건 검사"의 구체 로직은 이번에 조회한 routines·cloud-environments 페이지에는 나오지 않아 검증하지 못했습니다. 문서에 없을 뿐 실제 동작이 아니라는 뜻은 아니므로 오류로 집계하지 않았습니다.

### posts/claude/worktree
번역 drift·표현: 이상 없음.

**[사실 점검] 불일치 3건**

1. 파일: `src/content/posts/claude/worktree/ko.md` / `en.md` (약 330행)
   - 인용(ko): `"막히는 건 세 가지입니다 — 파일 편집, 명령의 작업 디렉터리, git 우회"`
   - 인용(en): `"Three things get blocked — File edits, A command's working directory, git redirects."`
   - **확인됨(불일치, 개수)**: https://code.claude.com/docs/en/worktrees 의 "How Claude Code enforces isolation"는 체크를 **네 가지** 열거합니다: ① File edits ② Command working directory ③ Git redirects ④ **Command shape** — "명령어 이름이 실행 시점에 계산되거나, 문법을 파싱할 수 없거나, `${!name}`·`${ command; }` 같은 확장이 있어 실제로 실행될 git을 텍스트로 확인할 수 없을 때" 차단되며, 이 검사는 끌 수 없다고 명시됩니다.
   - 제안: "세 가지" → "네 가지"로 고치고 "명령어 모양(Command shape)" 항목을 추가.

2. 파일: `src/content/posts/claude/worktree/ko.md` / `en.md` (약 404행)
   - 인용(ko): `"-w 로 직접 만든 워크트리 — 청소는 여기엔 절대 손대지 않습니다"`
   - **확인됨(불일치)**: 공식 문서("Clean up subagent and background-session worktrees")는 이를 무조건적 예외로 두지 않습니다 — "When you background a `--worktree` session, its worktree becomes a background-session worktree that the sweep can remove." 즉 **`-w`로 만든 워크트리라도 세션을 백그라운드로 보내면 주기 청소(sweep) 대상이 됩니다.** "절대 손대지 않는" 것은 백그라운드로 보내지 않은 대화형 `-w` 세션의 워크트리뿐입니다.
   - 제안: "대화형으로 계속 띄워둔 `-w` 워크트리는 청소 대상이 아니지만, 백그라운드로 보내면 청소 대상이 됩니다"는 단서 추가.

3. 파일: `src/content/posts/claude/worktree/ko.md` / `en.md` (약 549행)
   - 인용(ko): `"워크트리 안에서 claude --resume 하지 마세요. 재개는 메인 체크아웃에서 실행해야 합니다."`
   - **확인됨(불일치)**: 공식 문서("Resume a worktree session")는 워크트리 종류에 따라 다릅니다 — `.claude/worktrees/` 아래에 git으로 만든(즉 `-w`로 만든) 워크트리는 **"Claude Code re-enters a worktree it created with git under `.claude/worktrees/` even when you launch from inside it"**, 즉 그 안에서 재개해도 정상적으로 재진입됩니다. 안에서 재개하면 안 되는 건 `git worktree add`로 직접 만든(기본 위치 밖의) 워크트리뿐입니다.
   - 제안: "`-w`로 만든 워크트리 안에서는 재개가 정상 동작하고, `git worktree add`로 직접 만든 워크트리에서만 메인 체크아웃으로 가서 재개하세요"로 구분.
- 그 외 확인된 항목(공식 문서와 일치): 기본 경로 `.claude/worktrees/<name>/`과 브랜치명 `worktree-<name>`, `worktree.baseRef`의 `fresh`/`head` 두 값, `.worktreeinclude` 문법(`.gitignore` 문법·gitignore된 파일만 복사), 종료 시 정리 규칙(깨끗함+무명→자동삭제, 깨끗함+명명→질문, 변경 있음→질문), lock 동작과 `git worktree unlock`, `claude -w "#1234"` PR/MR 워크트리, 서브에이전트 `isolation: worktree` frontmatter, `cleanupPeriodDays`.

---

## posts/git

### posts/git/worktree
이상 없음. 이 글은 Claude Code 고유 기능이 아니라 git 자체의 worktree 메커니즘(objects/refs 공유, HEAD/index 분리 등)을 다루므로 Claude Code 공식 문서 대조 대상이 아닙니다. (`git branch`/`git worktree list` 실제 출력에 담긴 한국어 브랜치명은 ko/en 양쪽에 그대로 두는 게 맞으므로 지적하지 않음.)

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

`src/content/pages/cv/`는 작업 지시에 따라 점검에서 제외했습니다(초안 상태로 계속 다듬는 중인 문서).

---

Discord 전송: 아래 요약을 `DISCORD_WEBHOOK_URL`로 전송했습니다.
