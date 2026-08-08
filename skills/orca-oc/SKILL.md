---
name: orca-oc
description: Use when the user wants two or more independent jobs run at the same time by Orca-managed worker agents in isolated git worktrees, with this session supervising them. Triggers include /orca-oc, "워커 띄워", "워크트리 워커", "병렬로 동시에 돌려", "오케스트레이션", "동시에 여러 작업".
---

# orca-oc (Orca 워크트리 워커 오케스트레이션)

이 세션이 **지휘자**가 되어, 작업 하나당 워크트리 하나 + 워커 에이전트 하나를 띄우고 감독한다.
워크트리 격리는 선택이 아니라 **필수 조건**이다 — 워커 여럿이 한 체크아웃을 공유하면 브랜치와
미커밋 변경이 서로를 덮어쓴다.

## 인자

`/orca-oc <작업 설명 또는 작업 목록>`

작업이 2개 이상으로 갈라지지 않으면 워커를 띄우지 말고 그냥 직접 한다. 목록이 모호하면
착수 전에 사용자에게 묻는다. 각 작업에 kebab-case slug 하나씩 붙인다(워크트리 이름이 된다).

## 전제 — 하나라도 아니면 멈추고 보고한다

```bash
orca status                 # runtimeState: ready 여야 한다
echo "$ORCA_TERMINAL_HANDLE" # 비어 있으면 이 세션은 Orca 터미널 밖 → 지휘자가 될 수 없다
git rev-parse --show-toplevel
```

## 1. 지휘자 세션에 이름 붙이기

```bash
orca terminal send --terminal "$ORCA_TERMINAL_HANDLE" --text "/rename oc-<주제-slug>" --enter
orca terminal rename --terminal "$ORCA_TERMINAL_HANDLE" --title "OC: <주제>"
```

`/rename`은 자기 터미널로 되쏘는 것이라 입력 큐에 들어가고 **턴이 끝날 때** 적용된다. 같은 턴에서
결과를 확인하려 들지 않는다. 질문·권한 승인 같은 **대화형 다이얼로그가 떠 있는 동안에는 보내지
않는다** — 입력이 그 다이얼로그로 들어간다.

## 2. main 현행화 — primary 워크트리는 건드리지 않는다

```bash
git fetch origin
git fetch origin main:main   # 로컬 main이 어디에도 체크아웃돼 있지 않을 때만 성공. 거부되면 그대로 넘어간다.
```

모든 워커의 기점은 `origin/main`이다. **primary 워크트리에서 `git pull`·`git commit`을 돌리지
않는다** — 여러 세션이 저장소를 공유하므로 primary의 체크아웃 브랜치는 언제든 남의 것일 수 있고,
증상이 조용하다(커밋은 성공하고 push는 "Everything up-to-date"라고 답한다).

## 3. Run 생성

```bash
orca orchestration run-create --objective "<이번 라운드가 끝내려는 것 한 문장>" --json
```

## 4. 워커 1개당 워크트리 1개

기본(Orca 관리 에이전트 — 권한 프롬프트를 orca가 알아서 처리):

```bash
orca worktree create --name <slug> --no-parent --base-branch origin/main --agent claude --json
```

핸들은 `result.agentTerminalHandle`, 구 런타임은 `result.startupTerminal.handle`.

커스텀 모델(fable 등)은 `--agent`로 지정할 수 없다:

```bash
orca worktree create --name <slug> --no-parent --base-branch origin/main --json
orca terminal create --worktree name:<slug> \
  --command 'claude --model fable --dangerously-skip-permissions' --json
```

`--dangerously-skip-permissions`가 빠지면 워커가 첫 `orca orchestration send`부터 권한 프롬프트에
막혀 아무것도 못 한다.

## 5. 지시 주입 — `terminal send`가 기본이다

```bash
orca orchestration task-create --spec "<지시 전문>" --task-title "<slug>" --json   # 기록·task-id 확보용
orca terminal send --terminal <워커핸들> --text "<지시 전문>" --enter
```

`dispatch --inject`의 주입은 믿지 않는다(실측 6회 시도 6회 실패 — 워커는 안내 화면에 앉아 있는데
task는 `dispatched`로 보인다). 기록은 task-create/dispatch로 남기되 **실제 지시 전달은 terminal
send**로 한다. 이 경로는 coordinator preamble이 안 붙으므로 지시 끝에 보고 의무를 문장으로 덧붙인다:

> 끝나면 `orca orchestration send --type worker_done --task-id <id> --outcome succeeded|failed
> --subject "<slug> 완료" --body "<요약>" --from "$ORCA_TERMINAL_HANDLE"` 로 보고할 것.

`task-create` 응답 JSON에는 spec 개행이 raw로 섞여 python `json.loads` 기본 파서가 깨진다 →
`strict=False`로 파싱하거나 `orca orchestration task-list --json`에서 방금 만든 id를 찾는다.

## 6. 기동 확인 — 건너뛰지 않는다

`orca terminal list --json`에서 각 워커의 **탭 제목**을 본다. 탭 제목은 앞에 상태 글리프가 붙은
워커의 Claude Code 세션 이름이고, 세션 이름이 없으면 저장소 기본값으로 떨어진다.

| 제목 | 판정 |
|---|---|
| `⠐ TASK-006 push-receive-routing 구현` (작업 내용) | 지시를 받았다 |
| `✳ myrepo(main)` 꼴 (`<repo>(<branch>)`), `✳ Claude Code`, `null`/빈 값 | **못 받았다** → 5번의 `terminal send`를 재전송 |

앞 글리프는 점자 스피너(`⠐`·`⠂`)면 지금 돌고 있는 것, `✳`면 입력 대기다.
`terminal read`의 tail은 정상 동작 중인 워커에서도 비어 있을 수 있어 생존 판정 근거가 아니다.

**워커 탭 제목을 지휘자가 `terminal rename`하지 않는다** — 제목이 곧 워커의 세션 이름이라 덮어쓰면
이 판정 신호가 죽는다. 워커 구분은 워크트리 이름(`--name <slug>`)으로 한다.

## 7. 감독

```bash
orca orchestration check --wait --types worker_done,escalation,decision_gate \
  --timeout-ms 3600000 --json > <scratchpad>/oc-check-<n>.json
```

백그라운드로 돌리고 **파서를 붙이지 않는다**(출력이 keepalive 여러 줄 + 최종 JSON). 완료 후 파일을
직접 읽어 파싱한다. `{count:0}`이나 timeout은 실패가 아니라 정상 체크포인트다 → 다시 건다.
기다리는 동안 지휘자는 자기 작업을 계속한다. 워커가 의심스러우면
`orca terminal read --terminal <h> --limit 60 --json`으로 걸린 지점을 본다.

## 8. 통합 — 지휘자 몫

**커밋·push 직전마다** `git branch --show-current`를 확인한다. 세션 초반에 main이었다는 사실이
지금도 main이라는 근거가 되지 않는다. main 반영은 로컬 브랜치와 무관한 형태로:

```bash
git push origin <sha>:main
```

지휘자가 main에 직접 문서를 커밋해야 하면 primary 대신 임시 워크트리를 쓴다:

```bash
git worktree add --detach <scratchpad>/oc-tmp origin/main
# 편집 → 커밋
git push origin <sha>:main
git worktree remove <scratchpad>/oc-tmp
```

## 9. 정리

산출물이 main에 들어간 것을 **확인한 뒤에만** 워크트리를 지운다.

```bash
orca worktree rm --worktree name:<slug> --json
```

## 절대 금지

| 금지 | 이유 |
|---|---|
| `git reset --hard`, `git stash -u` | 남의 미커밋 변경·untracked 파일이 함께 날아간다 (실사고 있음) |
| primary 워크트리에서 pull/commit | 체크아웃 브랜치가 남의 것일 수 있고 실패가 조용하다 |
| force push, 공유 브랜치 히스토리 재작성 | — |
| `/tmp` 고정 이름 임시 파일 | 동시 워커가 서로 덮어쓴다 → 세션 scratchpad 경로를 쓴다 |
| 워커 탭 제목 rename | 6번의 기동 판정 신호를 죽인다 |

## 함정 요약

| 증상 | 실제 원인 |
|---|---|
| task는 `dispatched`인데 워커가 안 움직인다 | `--inject` 주입 실패 → `terminal send --enter`로 재전송 |
| 워커가 첫 명령에서 멈춰 있다 | 커스텀 모델인데 `--dangerously-skip-permissions`가 빠졌다 |
| `terminal read` tail이 비어 있다 | 판정 근거가 아니다. 탭 제목을 본다 |
| `task-create --json` 파싱 실패 | spec 개행이 raw로 섞임 → `strict=False` 또는 `task-list --json` |
| `git push origin main`이 "Everything up-to-date" | 로컬 main은 최신인데 **체크아웃 브랜치가 main이 아니다** |
| 재dispatch가 안 먹는다 | task가 `dispatched` 상태 → `task-update --id <id> --status ready` 후 재시도 |
