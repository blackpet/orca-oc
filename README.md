# orca-oc

**여러 작업을 동시에 돌리기 위한 Claude Code 스킬.** `/orca-oc`를 실행한 세션이 **지휘자**가 되어,
작업 하나당 격리된 git 워크트리 하나와 [Orca](https://orca.computer) 워커 에이전트 하나를
`origin/main` 기점으로 띄우고 감독한다.

워크트리 격리는 선택이 아니라 필수 조건이다. 워커 여럿이 한 체크아웃을 공유하면 브랜치와 미커밋
변경이 서로를 덮어쓴다.

---

## 무엇을 해결하는가

Orca로 병렬 워커를 띄우는 절차 자체는 어렵지 않지만, 매번 같은 함정을 다시 밟게 된다.
지시가 워커에 실제로 도달했는지 확인하지 않아서 빈 세션이 몇 시간 놀고 있거나, 지휘자가 primary
워크트리에서 커밋했다가 다른 세션 브랜치에 얹거나, 커스텀 모델 워커가 권한 프롬프트에 막혀 멈춘다.

이 스킬은 그 절차와 함정 회피를 한 덩어리로 굳혀 둔 것이다. 본문에 들어간 규칙은 대부분 실제 사고의
결과이며, 각 항목에 왜 그렇게 하는지가 함께 적혀 있다.

## 요구사항

- **Orca** — `orca` CLI가 PATH에 있고 `orca status`의 `runtimeState`가 `ready`
- **Claude Code** — 스킬을 실행하는 세션이 **Orca 터미널 안**에서 돌고 있어야 한다
  (환경변수 `ORCA_TERMINAL_HANDLE`이 있어야 지휘자가 될 수 있다)
- **git 저장소** — 워커의 기점이 되는 `origin/main`이 있는 저장소

## 설치

### 권장: 마켓플레이스로 설치 (user scope)

```bash
claude plugin marketplace add blackpet/orca-oc
claude plugin install orca-oc@orca-oc --scope user
```

> **user scope를 권장합니다.** 이 스킬은 특정 프로젝트에 종속된 것이 아니라 "이 머신에서 작업을
> 병렬로 굴리는 방식"에 관한 것입니다. 어느 저장소에서 일하든 똑같이 쓰게 되므로,
> 프로젝트마다 따로 설치하는 대신 사용자 전역에 한 번 설치해 두는 편이 맞습니다.
> `--scope user`가 `claude plugin install`의 기본값이라 생략해도 되지만, 의도를 남기려면 명시하세요.

Claude Code 안에서는 `/plugin` 메뉴로도 같은 일을 할 수 있습니다.

설치 후 새 세션에서 `/orca-oc`가 잡히는지 확인:

```bash
claude plugin list
```

### 대안: 스킬 디렉터리에 직접 두기

플러그인 관리 없이 파일만 두고 싶다면:

```bash
git clone https://github.com/blackpet/orca-oc.git /tmp/orca-oc
mkdir -p ~/.claude/skills/orca-oc
cp /tmp/orca-oc/skills/orca-oc/SKILL.md ~/.claude/skills/orca-oc/
```

`~/.claude/skills/`가 user scope, `<프로젝트>/.claude/skills/`가 project scope입니다.
여기서도 위와 같은 이유로 `~/.claude/skills/`를 권장합니다.

> ⚠️ 두 방법을 **동시에** 쓰지 마세요. 마켓플레이스로 설치한 뒤에도
> `~/.claude/skills/orca-oc/`가 남아 있으면 같은 이름의 스킬이 두 벌 등록됩니다.
> 한쪽으로 옮겼다면 다른 쪽은 지우세요.

### 업데이트 / 제거

```bash
claude plugin update orca-oc      # 최신으로 (적용은 재시작 후)
claude plugin uninstall orca-oc
claude plugin marketplace remove orca-oc
```

## 사용법

```
/orca-oc <작업 설명 또는 작업 목록>
```

예시:

```
/orca-oc 인증 리팩터링, 결제 웹훅 재시도, 검색 인덱스 마이그레이션 세 개 동시에
```

작업이 2개 이상으로 갈라지지 않으면 스킬은 워커를 띄우지 않고 그냥 직접 하라고 판단합니다.
목록이 모호하면 착수 전에 되묻습니다.

## 실행 흐름

| 단계 | 하는 일 |
|---|---|
| 1 | 지휘자 세션에 이름을 붙인다 (`/rename` 자기주입 + 탭 제목) |
| 2 | `git fetch origin`으로 main을 현행화한다. **primary 워크트리는 건드리지 않는다** |
| 3 | orchestration Run을 만든다 |
| 4 | 작업 하나당 워크트리 하나 + 워커 하나를 `origin/main` 기점으로 띄운다 |
| 5 | 지시를 `orca terminal send --enter`로 직접 주입한다 |
| 6 | 각 워커가 지시를 **실제로 받았는지** 탭 제목으로 확인하고, 못 받았으면 재전송한다 |
| 7 | `orchestration check --wait`를 백그라운드로 걸고 지휘자는 자기 작업을 계속한다 |
| 8 | 통합은 `git push origin <sha>:main` 형태로만 한다 |
| 9 | 산출물이 main에 들어간 것을 확인한 뒤에만 워크트리를 지운다 |

각 단계의 정확한 명령과 근거는 [`skills/orca-oc/SKILL.md`](skills/orca-oc/SKILL.md)에 있습니다.

## 스킬이 피하도록 만들어진 함정

| 증상 | 실제 원인 |
|---|---|
| task는 `dispatched`인데 워커가 안 움직인다 | `dispatch --inject`의 주입 실패. `terminal send --enter`로 재전송해야 한다 |
| 워커가 첫 명령에서 멈춰 있다 | 커스텀 모델인데 `--dangerously-skip-permissions`가 빠졌다 |
| `terminal read`의 tail이 비어 있다 | 생존 판정 근거가 아니다. 탭 제목을 봐야 한다 |
| `task-create --json` 파싱 실패 | spec 개행이 raw로 섞인다. `strict=False`로 파싱하거나 `task-list --json`으로 조회 |
| `git push origin main`이 "Everything up-to-date" | 로컬 main은 최신인데 **체크아웃 브랜치가 main이 아니다** |

## 부수적으로 쓸 만한 것: 세션 이름 자동 지정

스킬은 Claude Code 빌트인 슬래시 명령을 직접 호출할 수 없지만, Orca 터미널 안에서는
자기 자신에게 입력을 되쏘는 경로가 있습니다.

```bash
orca terminal send --terminal "$ORCA_TERMINAL_HANDLE" --text "/rename <이름>" --enter
```

입력 큐에 들어가 **턴이 끝날 때** 실행되므로 같은 턴에서 결과를 확인하려 들면 안 되고,
질문이나 권한 승인 다이얼로그가 떠 있는 동안에는 보내면 안 됩니다(입력이 그 창으로 들어갑니다).
워커를 여러 개 띄워 두면 어느 탭이 무슨 작업인지 제목만 보고 구분할 수 있게 됩니다.

## 라이선스

MIT
