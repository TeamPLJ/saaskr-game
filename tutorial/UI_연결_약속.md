# ROOT DEFENSE — 튜토리얼 ↔ UI 연결 약속

> Team PLJ · 작성 2026-12-17 · 튜토리얼 담당: 정승희
> UI 팀·게임 로직 담당에게 전달하는 문서입니다. 튜토리얼은 UI 코드를 고치지 않고, **아래 약속(요소 ID·`data-*` 속성·함수)으로만** 연결됩니다.
> 동작 확인용 샘플: `tutorial.html` (임시 UI가 들어 있어서 브라우저로 바로 열어 볼 수 있음)

---

## 0. 한눈에 보기

```
 UI (화면)                         Tutorial (진행·강조)              Game (게임 로직)
 ───────────                       ────────────────────              ─────────────────
 Enter로 명령 실행  ── onCommand ──▶  단계 판정                ──▶  startAlert, setMission ...
 파일 열림          ── onFileOpen ─▶  명령어 해금                ──▶  setCommands(목록)
 터미널 입력창      ◀── Autocomplete(자동완성)이 스스로 붙음 ──▶  getCompletions(종류)
```

- 명령어는 처음부터 보이지 않습니다. **메모를 열어야 그 메모가 가르치는 명령어가 열리고**, 플레이어가 터미널에 **직접 입력**합니다.
- 입력할 때는 Claude Code CLI처럼 **회색 미리보기 글자 + 후보 목록 + Tab 완성**이 뜹니다.

---

## 1. 붙여 넣을 코드

`tutorial.html`의 **[A] TUTORIAL MODULE** 블록 3개를 본 게임 HTML에 그대로 넣습니다. **[B] TEST HARNESS**는 임시 UI라서 버립니다.

| 블록 | 위치 | 내용 |
|---|---|---|
| `<style id="tut-style">` | `<head>` | 강조·말풍선·오프닝·자동완성 CSS (전부 `tut-` 접두사) |
| `<script id="tut-module">` | `<body>` 끝 | `Tutorial` 객체 |
| `<script id="tut-complete">` | `tut-module` 바로 뒤 | `Autocomplete` 객체 (터미널 자동완성) |

- `Game` 객체는 이 스크립트들보다 **앞이든 뒤든 상관없습니다** (호출할 때 찾음).
- 외부 파일·라이브러리 없음.

---

## 2. UI가 붙여 줄 요소 (ID · `data-*`)

| 용도 | 선택자 | 필수 | 비고 |
|---|---|---|---|
| 탐색기 패널 | `#panel-explorer` | ✅ | |
| DISPLAY 패널 | `#panel-display` | ✅ | |
| 터미널 패널 | `#panel-terminal` | ✅ | |
| 터미널 입력창 | `#panel-terminal input` (또는 `textarea`) | ✅ | 자동완성이 여기에 붙음 |
| 명령어 목록 패널 | `#panel-commands` | ✅ | 내용은 `Game.setCommands`로 그림 (§4) |
| 목표 패널 | `#panel-mission` | ✅ | |
| 탐색기 파일 항목 | `[data-path="srv-web01/guide/00_시작하기.txt"]` | ✅ | **모든 파일**에 전체 경로 |
| 로그 속 IP | `[data-ip="203.0.113.47"]` | ✅ | solo 단계 테두리 대상 |
| 로그 속 계정 | `[data-user="backup"]` | 권장 | |

- 이름을 바꾸고 싶으면 알려 주세요. `tut-module` 맨 위 `SEL` 객체 한 곳만 고치면 됩니다.
- 튜토리얼은 강조할 때 `outline`만 씁니다 (크기·레이아웃 변화 없음). `position`이 `static`인 요소에만 `position: relative`를 잠깐 붙입니다.
- DISPLAY에서 가이드 파일의 `[ ... ]` 부분은 **명령어 표시(코드 스타일)** 로 그려 주세요. 클릭 입력은 없습니다 — 직접 입력하는 게 학습 포인트입니다.
- **명령어 버튼 줄은 없어졌습니다.** `#panel-commands`는 "지금 쓸 수 있는 명령어 + 한 줄 설명"을 보여 주는 안내판입니다 (클릭 기능 없음).

---

## 3. UI → 튜토리얼 (UI 쪽에서 호출)

```js
Tutorial.start();                       // STAGE 1 화면이 준비되면 1번 호출 → 오프닝([시작] / [튜토리얼 건너뛰기])

Tutorial.onCommand(cmdString, { ok, cwd });
// 터미널에서 Enter로 명령을 실행한 "뒤에" 호출
//   cmdString : 입력 원문 그대로 (공백 정리는 튜토리얼이 함)
//   ok        : 실행 성공 여부 (실패면 false → 단계 완료로 안 침)
//   cwd       : 실행 후 현재 폴더 (예: 'srv-web01/logs'). Game.getCwd()가 있으면 생략 가능

Tutorial.onFileOpen(path);              // 파일이 열릴 때마다 (탐색기 클릭이든 cat이든). path = data-path와 같은 전체 경로
```

`Tutorial.onIdle()`은 선택입니다. 튜토리얼이 자체 타이머로 처리합니다.

---

## 4. 튜토리얼 → 게임 (게임 쪽에 만들어 줄 함수)

없는 함수는 콘솔에 로그만 남기고 넘어갑니다 (에러 안 남). **★ = 이번에 새로 생긴 것.**

| 함수 | 언제 호출되나 | 해 줄 일 |
|---|---|---|
| `Game.unlockFile(path)` | 02·03 메모 해금 | 탐색기에 파일 표시 (NEW 표시 권장) |
| `Game.startAlert({ speed })` | 3단계 | 빨간 ALERT + 공격 진행도 게이지 시작 (`speed: 'slow'`) |
| `Game.setGaugeCap(n)` | 3단계 `70`, 끝날 때 `null` | 게이지 상한. `null`이면 상한 해제 |
| `Game.spawnAttack(ip)` | 첫 차단 30초 뒤 | 두 번째 공격 IP 로그 추가 (마지막에 `Accepted password for backup from 203.0.113.88`) |
| `Game.showMessage(text)` | 오탐 안내 | 안내 메시지 표시 (토스트 등) |
| `Game.setMission(index, state, opt?)` | 단계마다 | 목표 체크리스트 갱신. `state`: `'todo'｜'current'｜'done'`. `opt.label`이 있으면 문구 교체 (예: `공격 IP 차단하기 (1/2)`) |
| ★ `Game.setCommands(list)` | 메모를 열어 명령어가 열릴 때 | `#panel-commands`를 다시 그림. `list = [{ name, desc, isNew }]`. 빈 배열이면 "메모를 읽으면 명령어가 나타나요" 같은 문구 |
| ★ `Game.getCompletions(kind, arg)` | 자동완성이 후보를 찾을 때 | 아래 §6 표 참고. `[{ value, desc }]` 배열 반환 |
| ★ `Game.getCwd()` | grep 단계 | 현재 폴더 문자열. 없으면 `onCommand`의 `cwd`를 씀 |
| `Game.threatBlocked(ip)` | 공격 IP 차단 시 | (선택) 있으면 게임이 THREAT BLOCKED 연출, **없으면 튜토리얼이 기본 연출**을 띄움 |

---

## 5. 게임이 튜토리얼에 물어볼 것

```js
Tutorial.isCommandAvailable('ufw')  // false면 실행하지 말고 "아직 모르는 명령어예요. 메모를 먼저 읽어 보세요." 출력
Tutorial.isForgiving()              // true인 동안(STAGE 1 튜토리얼 진행 중) 오탐 감점 금지
Tutorial.getCommands()              // [{ name, desc, isNew }] 지금 쓸 수 있는 명령어
```

### 명령어 해금 표

| 이 메모를 열면 | 열리는 명령어 |
|---|---|
| `guide/00_시작하기.txt` | `cat`, `help`, `clear` |
| `guide/01_로그보기.txt` | `ls`, `cd`, `grep` |
| `guide/02_차단하기.txt` | `ufw` |
| `guide/03_계정잠그기.txt` | `passwd` |
| (마지막 report 단계 진입) | `report` |

- [튜토리얼 건너뛰기]를 누르거나 튜토리얼이 끝나면 **전부 열립니다**.
- 새로 열린 명령어는 한 번 쓸 때까지 `isNew: true` → NEW 표시에 쓰면 됩니다.

---

## 6. 터미널 자동완성 (CLI 스타일)

`Autocomplete`가 `#panel-terminal input`을 **스스로 찾아서 붙습니다** (입력창이 나중에 그려져도 기다렸다가 붙음). 입력창을 직접 지정하려면 `Autocomplete.attach(inputEl)`.

### 키 동작

| 키 | 동작 |
|---|---|
| 글자 입력 | 후보 목록 + 회색 미리보기 표시 |
| `Tab` | 선택된 후보로 지금 단어 완성 (+ 띄어쓰기). 목록이 없으면 회색 미리보기의 다음 단어를 받음 |
| `↑` `↓` | 목록이 열려 있을 때 후보 고르기 |
| `Enter` | 평소엔 그대로 실행. **↑↓로 후보를 고른 직후에만** 그 후보로 완성 (실행 안 함) |
| `→` | 커서가 끝에 있을 때 회색 미리보기 전체 받기 |
| `Esc` | 목록·미리보기 닫기 |
| 마우스 클릭 | 목록의 후보 클릭 = 완성 |

- 키는 **문서 캡처 단계**에서 먼저 받습니다. 목록이 열려 있을 때의 `↑↓`, 후보 선택 직후의 `Enter`는 UI 쪽까지 전달되지 않습니다 → UI의 명령 기록(↑↓ 히스토리)과 겹치지 않습니다. 목록이 닫혀 있으면 모든 키가 UI로 그대로 갑니다.
- 한글 입력 조합 중(`isComposing`)에는 아무것도 하지 않습니다.
- 튜토리얼 안내 단계에서는 **회색 미리보기가 그 단계의 정답 명령**을 보여 줍니다 (예: `cat 01_로그보기.txt`). IP·계정을 고르는 단계는 명령 앞부분까지만 보여 주고, IP·계정은 목록의 설명을 보고 **플레이어가 고릅니다**. solo 단계와 건너뛰기 모드에서는 안내 미리보기가 없습니다.

### `Game.getCompletions(kind, arg)` — 게임이 돌려줄 후보

| kind | arg | 돌려줄 것 | 예 |
|---|---|---|---|
| `'path'` | 입력 중인 폴더 부분 (`''`, `'../'`, `'logs/'` …). **현재 폴더 기준** | 그 폴더 안 항목. 폴더는 끝에 `/` | `[{ value: 'logs/', desc: '폴더' }, { value: 'auth.log', desc: '파일' }]` |
| `'ip'` | — | 로그에 나온 IP. **판단 재료를 desc에** | `[{ value: '203.0.113.47', desc: '실패 7회' }, { value: '198.51.100.23', desc: '실패 3회 · 로그인 성공' }]` |
| `'user'` | — | 로그인에 성공한 계정 | `[{ value: 'backup', desc: '203.0.113.88에서 로그인 성공' }]` |

- 잠긴(해금 전) 파일은 `'path'`에 넣지 마세요.
- 정렬은 게임 마음입니다. 샘플은 "차단 안 된 IP 먼저 → 실패 많은 순"입니다.
- 명령어 문법(`ufw deny from <ip>` 등)과 `grep`의 단어 후보(`FAIL`, `Accepted`)는 `Autocomplete.GRAMMAR`에 들어 있습니다. 새 명령어가 생기면 여기에 한 줄 추가하면 됩니다.

---

## 7. 이벤트 (선택: 필요하면 구독)

```js
document.addEventListener('tutorial:step',     e => e.detail);  // { id, index, quiet }  단계가 바뀔 때
document.addEventListener('tutorial:commands', e => e.detail);  // [{ name, desc, isNew }] 명령어 목록이 바뀔 때
document.addEventListener('tutorial:finish',   e => e.detail);  // { quiet }  튜토리얼 끝 (report 실행 후)
```

---

## 8. 화면 겹침 (z-index · 클래스)

튜토리얼이 쓰는 이름은 전부 `tut-` 접두사입니다. UI 쪽에서 같은 이름만 피해 주세요.

| 요소 | z-index | 비고 |
|---|---|---|
| `.tut-hl` (강조 테두리) | 10 | 대상 요소에 클래스만 붙임 |
| `.tut-ac-ghost` (회색 미리보기) | 15 | 입력창 위에 겹쳐 그림. 입력창 글꼴을 그대로 복사 |
| `#tut-tip` (노란 말풍선) | 20 | 자동완성 목록이 열리면 목록 바깥으로 비켜남 |
| `.tut-ac-list` (후보 목록) | 25 | 입력창 아래, 공간 없으면 위 |
| `#tut-blocked` (THREAT BLOCKED) | 35 | `Game.threatBlocked`가 없을 때만 |
| `#tut-intro` (오프닝) | 40 | |
| `.tut-dim` | — | 스포트라이트. 패널을 `opacity .3` + 클릭 막기 |

색 약속: 강조 초록 `#3ddc97`, 말풍선 노랑 `#f5c451`. **빨강은 경보 전용**이라 튜토리얼은 안 씁니다.

---

## 9. 최소 연결 예시

```js
// 터미널 Enter 처리 (UI 쪽)
input.addEventListener('keydown', e => {
  if (e.key !== 'Enter' || e.isComposing) return;
  const raw = input.value;
  input.value = '';
  const name = raw.trim().split(/\s+/)[0];
  let ok;
  if (!Tutorial.isCommandAvailable(name)) { print('아직 모르는 명령어예요. 메모를 먼저 읽어 보세요.'); ok = false; }
  else ok = runCommand(raw);                       // 게임 로직의 명령 실행 (cat이면 내부에서 openFile → onFileOpen)
  Tutorial.onCommand(raw, { ok, cwd: currentDir }); // 실행 "뒤에"
});

// 파일 열기 (탐색기 클릭·cat 공통)
function openFile(path) {
  renderDisplay(path);
  Tutorial.onFileOpen(path);
}

// 명령어 안내판
Game.setCommands = list => {
  document.querySelector('#panel-commands').innerHTML =
    list.map(c => `<span>${c.name} — ${c.desc}${c.isNew ? ' NEW' : ''}</span>`).join('');
};

// STAGE 1 시작
Tutorial.start();
```

---

## 10. TUTORIAL_SPEC.md에서 바뀐 점

| 명세 | 바뀐 것 | 이유 |
|---|---|---|
| 명령어 버튼 줄 + `data-cmd` 버튼 | **없앰.** `#panel-commands`는 안내판, 명령은 직접 입력 + 자동완성 | 메모 → 명령어 해금 → 직접 입력 흐름 |
| 로그 IP 클릭 → 차단 명령 완성 | **없앰.** `ufw deny from ` 뒤 자동완성 목록에서 IP 선택 (실패 횟수 표시) | 직접 입력 + 판단은 목록 설명으로 |
| 2단계 `[cat 01_로그보기.txt]` 버튼 스포트라이트 | 터미널 입력창 강조 + 회색 미리보기 | 버튼이 없어짐 |
| 5·7단계 바로 터미널 강조 | 새 메모(02·03)를 먼저 강조 → 연 뒤 터미널 강조 | 메모를 읽어야 명령어가 열리므로 |
| `onCommand(cmd)` | `onCommand(cmd, { ok, cwd })` | 실패한 명령·폴더 위치 판단 |
| `setMission(i, state)` | `setMission(i, state, { label })` | `공격 IP 차단하기 (1/2)` 진행 표시 |
| — | `setCommands`, `getCompletions`, `getCwd`, `threatBlocked` 추가 | 명령어 해금·자동완성 |

---

## 11. 확인 부탁 (UI 팀 · 게임 로직)

- [ ] §2 요소 ID / `data-*` 이름 이대로 괜찮은지
- [ ] `#panel-commands` 위치 (터미널 위 vs 목표 아래) — 안내판이라 어디든 동작
- [ ] THREAT BLOCKED 연출: 게임이 `Game.threatBlocked`로 직접 띄울지, 튜토리얼 기본 연출을 쓸지
- [ ] 터미널 ↑↓ 명령 기록을 만들 경우, 자동완성 목록이 열려 있을 땐 자동완성이 ↑↓를 먼저 씀 (§6)
- [ ] `Game.getCompletions('ip')`의 desc 문구 (실패 횟수를 보여 줘도 난이도상 괜찮은지)
