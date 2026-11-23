# 한/영 블로그 글 점검 리포트 (2026-11-23)

자동 점검(5개 에이전트 병렬 리뷰)으로 `src/content/` 아래의 모든 `ko.md`/`en.md`(및 `ko.mdx`/`en.mdx`) 짝을 대상으로 ① 번역 drift, ② 표현(어색한 번역·비문·오탈자), ③ Claude Code 관련 서술의 사실 확인을 진행했습니다. `src/content/pages/cv/`는 지침에 따라 제외했습니다(맨 아래 참고).

## 요약

- **점검한 글**: 32개 (posts 29 · projects 2 · pages/home 1. experiences/code-it 1건은 `.mdx` 허브 문서로 함께 점검했으나 posts/projects/pages 집계와 별도로 명시)
  - 세부: posts/ai 20개(통계 시리즈 6개 포함), posts/claude 5개, posts/git 1개, posts/python 3개, projects/relu-soft 2개, pages/home 1개, experiences/code-it 1개
- **이상 없음**: 25개 글
- **발견 항목이 있는 글**: 7개 글, 총 14건
  - 번역 drift: 1건 (`posts/claude/loop`)
  - 표현(비문·오탈자): 3건 (`posts/ai/introduction-to-unet`, `posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing`, `posts/python/01-everything-is-an-object`)
  - Claude Code 사실 점검 불일치: 10건 (`posts/claude/hook` 1건, `posts/claude/loop` 2건, `posts/claude/routine` 4건, `posts/claude/worktree` 3건)
- 사실 점검은 전부 https://code.claude.com/docs/en/ 의 실제 문서를 조회해 대조했습니다. "확인됨"은 문서를 직접 읽고 일치를 확인한 것이고, "확인 불가"는 문서에 안 실렸을 뿐 오류라는 뜻이 아니므로 발견 항목에 넣지 않았습니다.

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
**[표현] en.md 문법 오류**

- 파일: `src/content/posts/ai/introduction-to-unet/en.md` (356행 근처)
- 인용: `"So UNet arrived introduced as "a network and training strategy that makes strong use of data augmentation"."`
- 문제: "arrived introduced as"는 이중 동사가 겹친 비문. ko.md의 "그래서 UNet은 '...'라는 소개와 함께 등장합니다"에 해당하는 자리.
- 제안: `"So UNet arrived, introduced as "a network and training strategy that makes strong use of data augmentation"."` 또는 더 자연스럽게 `"So UNet was introduced as "a network and training strategy that makes strong use of data augmentation"."`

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

### posts/ai/practical-statistics-for-data-scientists/data-distribution-and-correlation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/data-types-location-and-variability-estimation
이상 없음

### posts/ai/practical-statistics-for-data-scientists/normal-and-t-distribution
이상 없음

### posts/ai/practical-statistics-for-data-scientists/sampling-distribution-and-bootstrap
이상 없음

### posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing
**[표현] ko.md 비문 (탐험/활용 콜아웃)**

- 파일: `src/content/posts/ai/practical-statistics-for-data-scientists/statistical-experiments-and-significance-testing/ko.md`
- 인용: `- **탐험 (Exploitation의 반대 / Exploration):** 아직 안 해봤거나 데이터가 부족한 다른 선택지를 시도해보는 것입니다.`
- 문제: "탐험" 항목 괄호 안에 "Exploitation의 반대"와 "Exploration"이 슬래시로 나열되어 두 개의 서로 다른 설명처럼 보임. 바로 위 "활용(Exploitation)" 항목의 표기 패턴과도 어긋남. (en.md는 `**Exploration (the opposite of exploitation):**`로 이미 자연스러워 번역 쪽은 문제 없음 — ko 원문만 다듬으면 됨.)
- 제안: `- **탐험(Exploration, Exploitation의 반대):**` 또는 단순히 `- **탐험(Exploration):**`

---

## posts/claude (Claude Code 관련 포스트)

### posts/claude/hook
번역 drift·표현: 이상 없음 (문단·표·코드블록·이미지 참조까지 1:1 대응).

**[사실 점검] 불일치 1건**

- 파일: `src/content/posts/claude/hook/ko.md` / `en.md`
- 인용(요지): "stdout이 Claude에게 보이는 이벤트는 셋뿐입니다 — `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`."
- 문제: 공식 문서(hooks reference, "Events where stdout reaches Claude")는 이보다 범위가 넓음.
  - 일반 stdout이 그대로 context로 추가되는 이벤트 4개: `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, **`PostModelSwitch`**
  - `hookSpecificOutput.additionalContext`로 전달되는 이벤트 11개: `SessionStart`, `SubagentStart`, `UserPromptSubmit`, `UserPromptExpansion`, `PreToolUse`, **`PostToolUse`**, `PostToolUseFailure`, `PostToolBatch`, `Stop`, `SubagentStop`, `PostModelSwitch`
  - 특히 `PostToolUse`도 `additionalContext`로 Claude에게 말을 걸 수 있는데, 이는 같은 글의 "실전 1"에서 소개하는 `PostToolUse` 훅의 `additionalContext` 예시와 글 스스로 모순됩니다.
- 제안: "셋뿐입니다" 문장을 "단순 stdout-as-context는 4개 이벤트(`UserPromptSubmit`/`UserPromptExpansion`/`SessionStart`/`PostModelSwitch`)뿐이고, `additionalContext`는 더 많은 이벤트에서 쓸 수 있습니다"로 수정.
- (참고) 훅 이벤트 "33종" 서술은 **확인됨** — 공식 문서에서 직접 열거해 센 결과 정확히 33개이며 글의 6개 그룹·33개 이름과 1:1 일치: `SessionStart, Setup, UserPromptSubmit, UserPromptExpansion, PreToolUse, PermissionRequest, PermissionDenied, PostToolUse, PostToolUseFailure, PostToolBatch, Notification, MessageDisplay, SubagentStart, SubagentStop, TaskCreated, TaskCompleted, Stop, StopFailure, TeammateIdle, InstructionsLoaded, ConfigChange, CwdChanged, DirectoryAdded, FileChanged, WorktreeCreate, WorktreeRemove, PreCompact, PostCompact, PreModelSwitch, PostModelSwitch, Elicitation, ElicitationResult, SessionEnd`.
- 그 외 확인된 항목(모두 공식 문서와 일치): 종료코드 0/2 의미, settings.json 3단계 경로, matcher 규칙, hook type 5종과 기본 timeout, 환경변수 7종, `stop_hook_active`, `disableAllHooks`/`async`/`asyncRewake`.

### posts/claude/intro-automation-hook-loop-routine
번역 drift·표현: 이상 없음. 대표 이벤트 4종(PreToolUse/PostToolUse/Notification/Stop)을 "대표적인 것"으로만 소개하여 33종 전체와 충돌 없음 — 확인됨.

### posts/claude/loop
**[번역 drift] 1건**

- 파일: `src/content/posts/claude/loop/ko.md` / `en.md`
- 인용: "실전 1"의 `gh run list` 터미널 출력 코드블록. ko.md는 실제 커밋명을 한국어 그대로(`feat(toc): 목차 추가` 등) 두었는데, en.md는 이를 영어로 번역(`feat(toc): add table of contents` 등)했습니다.
- 문제: 이 블로그의 다른 글(`posts/claude/worktree`, `posts/git/worktree`)은 동일한 성격의 "실제 터미널 출력" 속 한국어(커밋 메시지 등)를 ko/en 양쪽에 그대로 동일하게 유지하는 것이 일관된 컨벤션인데, `loop` 글만 en.md가 이를 깨고 번역해 코드블록 내용이 달라졌습니다.
- 제안: en.md의 해당 터미널 출력 블록을 ko.md와 동일한 한국어 커밋명으로 되돌리기.

**[사실 점검] 불일치 2건**

1. 인용: "`:00`이나 `:30`을 피하면 지터를 피할 수 있습니다(`3 9 * * *`처럼)."
   - 문제: 공식 문서의 이 조언·예시(`3 9 * * *`)는 글자 그대로 존재하지만, **반복(recurring) 작업의 지터가 아니라 1회성(one-shot) 작업이 `:00`/`:30`에 최대 90초 "일찍" 발화하는 현상을 피하는 조언**입니다. 반복 작업의 지연(최대 30분 또는 간격의 절반)은 분을 바꿔도 사라지지 않습니다.
   - 제안: 이 조언이 가리키는 대상을 "1회성 작업의 조기 발화 방지"로 바로잡거나, 반복 작업 지터에 대한 서술에서 분리.
2. 인용: "`claude --resume` 또는 `--continue`로 재개하면 만료 전 태스크(반복은 생성 후 7일 이내)가 복원됩니다"를 동적 모드 설명 바로 아래 범용적으로 서술.
   - 문제: 공식 문서(scheduled-tasks, Limitations)는 "A self-paced `/loop` isn't restored either"라고 명시 — **동적(self-paced) 루프는 재개 시 복원되지 않습니다**(복원되는 건 `CronCreate`로 만든 고정 간격 태스크뿐). 이 예외 없이 "복원됩니다"라고만 쓰면 동적 루프도 복원되는 것처럼 오해하게 됩니다.
   - 제안: 동적 모드 섹션에 "단, self-paced 루프는 재개해도 복원되지 않으며 `/loop`를 다시 실행해야 한다"는 단서를 추가.
- 그 외 확인된 항목(모두 공식 문서와 일치): `/loop [간격] [프롬프트]` 문법과 3가지 모드, 간격 단위/최소 1분/초의 분 올림, `Monitor` 도구의 역할, 동적 모드 `stop:true`, `loop.md` 경로 우선순위·25,000바이트 제한, 멈추는 법(Esc/자동종료/CronDelete/7일 만료), `CronList`/`CronDelete`와 세션당 최대 50개, 지터 범위(1시간 이하는 최대 절반, 그 외는 최대 30분).

### posts/claude/routine
번역 drift·표현: 이상 없음(프롬프트 예시·설정 JSON·터미널 출력까지 내용상 완전히 대응).

**[사실 점검] 불일치 4건**

1. 인용: "CLI `/schedule`로는 예약(cron) 트리거만 만들 수 있습니다. API 트리거와 GitHub 트리거는 웹 UI에서 붙여야 합니다."
   - 문제: 공식 문서는 Claude Code v2.1.225 이상에서 **CLI로도 GitHub 트리거를 붙일 수 있다**고 안내합니다("ask Claude to attach a GitHub trigger to an existing scheduled task"). API 트리거를 CLI로 붙일 수 있는지는 확인 불가.
   - 제안: "GitHub 트리거는 v2.1.225 이상 CLI에서도 붙일 수 있습니다"로 수정.
2. 인용: "클라우드 세션에는 승인 창이 없습니다. ... 자율적으로 끝까지 갑니다."
   - 문제: 공식 문서("Permission prompts during a run")는 세션이 기본적으로 auto mode로 시작하지만, "Actions that prompt even in auto mode"에 해당하는 동작이나 반복 차단이 임계값에 닿으면 **승인 창이 뜨고 응답을 기다린다**고 명시합니다. 승인 창이 전혀 없는 게 아닙니다.
   - 제안: "기본은 승인 없이 진행하지만, 특정 동작이나 반복 차단 시에는 승인 창이 뜨고 응답을 기다립니다"로 수정.
3. 인용: 네트워크 접근 레벨을 "None / Trusted(기본) / Custom / Full" 4단계로 설명.
   - 문제: 현재 공식 문서(cloud-environments)는 "**None / Limited / Full**" 3단계만 정의합니다. "Trusted"·"Custom"은 예전 명칭으로, 지금은 둘 다 "Limited"로 통합되었고(하위호환 설명: Trusted로 저장된 환경은 Limited로, Custom으로 저장된 환경도 자체 도메인 목록을 가진 Limited로 열립니다) 체크박스 라벨도 "Also include default list of common package managers"에서 "Allow package managers"로 바뀌었습니다(기능은 동일).
   - 제안: 레벨 이름과 개수를 현재 문서 기준("None/Limited/Full")으로 갱신하거나, 글이 쓰인 시점 기준의 용어임을 각주로 명시.
4. 인용: "routine 실행도 계정당 **일일** 실행 횟수 상한이 있고, **1회성 실행(one-off)은 일일 상한에서 제외**됩니다."
   - 문제: 공식 문서(Usage and limits)는 단위가 **일(day)이 아니라 시간(hour)**이고, one-off 실행을 상한에서 빼는 게 아니라 **포함**시킵니다: "Scheduled runs, including one-off runs: 100/hour(계정 전체)", "Run now·API fires·재실행 설정: 30/hour(태스크별)", "Run now·재실행 설정: 100/hour(계정 전체)". 글의 조언은 현재 문서와 반대입니다.
   - 제안: "시간당 100회(계정 전체) 상한이 있고, 1회성 실행도 이 상한에 포함됩니다"로 수정.
- 확인 불가(오류로 집계하지 않음, 참고만): "claude/ 접두 브랜치는 통과, 다른 브랜치는 보호브랜치/타인 PR/타인 커밋 여부를 검사해 거부"한다는 서술의 구체적 로직(공식 문서는 branch protection rules/rulesets 사용을 안내할 뿐 이 3가지 자체 검사 로직을 문서에서 찾지 못함), GitHub App의 "Contents: Read and write" 권한명과 `/web-setup`의 권한 범위.
- 그 외 확인된 항목: "routine"=research preview(현재는 "scheduled tasks"로 이름 변경, 구 명칭도 계속 쓰임), 최소 cron 간격 1시간, cron 기본 UTC, `mcp_connections` 기본값 "전부", `claude/` 접두 브랜치 push와 사용자 계정 기록, CLI `/schedule list`·`update`·`run`과 별칭 `/routines`, `/schedule` 미표시 원인, 삭제는 웹에서만 가능.

### posts/claude/worktree
번역 drift·표현: 이상 없음(한국어 커밋 메시지 등 터미널 출력도 ko/en 동일 유지).

**[사실 점검] 불일치 3건**

1. 인용: "막히는 건 **세 가지**입니다 — 파일 편집 / 명령의 작업 디렉터리 / git 우회."
   - 문제: 공식 문서("How Claude Code enforces isolation")는 **4가지**를 열거합니다: ① File edits ② Command working directory ③ Git redirects ④ **Command shape**(명령어가 런타임에 계산되거나 파싱 불가하거나 `${!name}`/`${ command; }` 같은 확장이 있어 실제 실행될 git을 텍스트로 확인할 수 없는 경우 차단). 글은 4번째를 빠뜨려 "세 가지"라는 숫자가 현재 문서와 다릅니다.
   - 제안: "네 가지"로 고치고 Command shape 체크를 추가 서술.
2. 인용: "`-w`로 직접 만든 워크트리 — 청소는 여기엔 절대 손대지 않습니다."
   - 문제: 공식 문서는 이를 무조건적 예외로 두지 않습니다. 정확히는 "**백그라운드로 돌리지 않은** `--worktree` 세션의 워크트리"만 청소 대상에서 빠지고, **백그라운드로 돌린 `-w` 세션의 워크트리는 오히려 주기 청소(sweep) 대상**이 됩니다.
   - 제안: "`-w`로 만들었어도 백그라운드로 돌리면 청소 대상이 됩니다"는 단서 추가.
3. 인용: "워크트리 안에서 `claude --resume` 하지 마세요. 재개는 메인 체크아웃에서 실행해야 합니다."
   - 문제: 공식 문서("Resume a worktree session")는 워크트리 종류에 따라 구분합니다 — `.claude/worktrees/` 아래에 git으로 만든(=`-w`로 만든) 워크트리는 **그 안에서 실행해도 정상적으로 재진입**됩니다. 문제가 되는 건 `git worktree add`로 직접 만든(기본 위치 밖의) 워크트리뿐입니다.
   - 제안: "`-w`로 만든 워크트리 안에서는 재개가 정상 동작하고, `git worktree add`로 직접 만든 워크트리에서만 메인 체크아웃으로 가서 재개하세요"로 구분.
- 그 외 확인된 항목: `claude -w <name>` → `.claude/worktrees/<name>/`과 브랜치명 `worktree-<name>`, `baseRef` 기본값(fresh/head), 워크스페이스 트러스트 요구 여부, fresh 24시간 주기 fetch와 원격 없을 때 폴백, `.worktreeinclude` 규칙, 이름 재사용 시 리셋 조건(문서의 "샌드박스가 파일쓰기를 제한하지 않아야 한다" 조건은 글에 누락 — 오류는 아님), `-p` 워크트리의 lock 처리, 서브에이전트 워크트리 `agent-` 접두와 `isolation: worktree`, `cleanupPeriodDays`.

---

## posts/git

### posts/git/worktree
번역 drift·표현: 이상 없음(ASCII 다이어그램·코드블록·터미널 출력 속 한국어 브랜치명·호스트명까지 ko/en 완전히 동일).
사실 점검: 이 글은 Claude Code 고유 기능이 아니라 git 자체의 worktree 메커니즘(objects/refs 공유, HEAD/index 분리, `.git` 텍스트 파일 등)을 다루므로 Claude Code 문서 대조 대상에서 제외. 서술된 git 동작은 일반적인 git 설명과 상충하는 부분 없음.

---

## posts/python

### posts/python/01-everything-is-an-object
**[표현] ko.md 오타 (코드 주석, 사실관계 오류)**

- 파일: `src/content/posts/python/01-everything-is-an-object/ko.md` (177, 180, 190, 191행)
- 문제: 실제 CPython 필드명은 `ob_refcnt`(언더스코어 없음, ko.md 48·104·119·884행에서는 정확히 이렇게 씀)인데, 177·180·190·191행 코드 주석에서만 `ob_ref_cnt`(언더스코어 추가)로 일관되게 오타가 남아 있음.
  - 177행: `# 그 시작 주소(addr)부터 8바이트(ob_ref_cnt)를 부호있는 정수로 읽기`
  - 180행: `# 그 시작 주소(addr)부터 8바이트(ob_ref_cnt)를 부호있는 정수로 읽기 -> 2가 나옴`
  - 190행: `*(Py_ssize_t*)addr = 1          // 그 객체의 시작 주소부터 처음 8byte 값은 1. 즉, ob_ref_cnt == 1`
  - 191행: `y = x 후 다시   = 2               // alias를 하나 추가하니 ob_ref_cnt == 2`
- 참고: en.md는 해당 네 곳 모두 이미 `ob_refcnt`로 정확히 되어 있어 drift는 아니고 ko 쪽 오타만의 문제입니다.
- 제안: 네 곳 모두 `ob_ref_cnt` → `ob_refcnt`로 통일.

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
이상 없음 (DocLinks props — `collection`/`under`/`tag`/`order`/`variant`/`emptyKo`/`emptyEn` — 모두 ko.mdx·en.mdx 동일)

---

## 제외 사항

`src/content/pages/cv/`는 작업 지시에 따라 점검에서 제외했습니다(아직 다듬는 중인 draft 문서).

---

Discord 전송: 아래 요약을 `DISCORD_WEBHOOK_URL`로 전송했습니다.
