# ROOT DEFENSE — 튜토리얼 ↔ UI 연결 약속

> Team PLJ · 2026-12-17 (2판: 엔진/시나리오 분리, 기초 튜토리얼) · 튜토리얼 담당: 정승희
> UI 팀·게임 로직 담당에게 전달하는 문서입니다. 튜토리얼은 UI 코드를 고치지 않고, **아래 약속(요소 ID·`data-*` 속성·함수)으로만** 연결됩니다.
> 부품: `tutorial-module.html` (UI 없음 — 혼자 열면 빈 화면이 정상)

---

## 0. 한눈에 보기

```
 UI (화면)                         Tutorial 엔진 + 시나리오               Game (게임 로직)
 ───────────                       ────────────────────────              ─────────────────
 Enter로 명령 실행  ── onCommand ──▶  단계 판정·강조                ──▶  setMissions, setMission
 파일 열림          ── onFileOpen ─▶  명령어 해금                    ──▶  setCommands(목록), addFiles(메모)
 터미널 입력창      ◀── Autocomplete(자동완성)이 스스로 붙음 ──▶  getCompletions(종류), getCwd()
```

- **튜토리얼 = 게임의 기초 조작만** 가르칩니다.
  - 클릭으로 파일 열기
  - 명령어 입력 (Tab 자동완성)
  - 폴더 보기·이동
  - 혼자서 파일 확인하기
  - 공격·경보 같은 게임 이벤트는 없습니다.
- 명령어는 처음부터 보이지 않습니다. **메모를 열어야 그 메모가 가르치는 명령어가 열리고**, 플레이어가 터미널에 **직접 입력**합니다.
- 입력할 때는 Claude Code CLI처럼 **회색 미리보기 글자 + 후보 목록 + Tab 완성**이 뜹니다.
- 코드는 **엔진**(진행·강조·해금·자동완성)과 **시나리오**(단계·메모·목표 = 데이터)로 나뉘어 있습니다. 튜토리얼 내용이 바뀌어도 UI 쪽 연결은 그대로입니다.

---

## 1. 붙여 넣을 코드

`tutorial-module.html` 안의 블록 4개를 본 게임 HTML에 **이 순서대로** 넣습니다.

| 블록 | 위치 | 내용 |
|---|---|---|
| `<style id="tut-style">` | `<head>` | 강조·말풍선·오프닝·자동완성 CSS (전부 `tut-` 접두사) |
| `<script id="tut-module">` | `<body>` 끝 | `Tutorial` 엔진 |
| `<script id="tut-complete">` | 그 뒤 | `Autocomplete` (터미널 자동완성) |
| `<script id="tut-scenario">` | 그 뒤 | `TUTORIAL_SCENARIO` (튜토리얼 내용). 내용이 바뀌면 이 블록만 교체 |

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
| 명령어 안내판 | `#panel-commands` | ✅ | 내용은 `Game.setCommands`로 그림 (§4) |
| 목표 패널 | `#panel-mission` | ✅ | 내용은 `Game.setMissions` / `setMission`으로 그림 |
| 탐색기 파일 항목 | `[data-path="srv-web01/guide/00_시작하기.txt"]` | ✅ | **모든 파일**에 전체 경로 |

- **지금 `index.html`(UI 틀)과 이름이 다릅니다.**
  - UI 틀의 ID: `#tree`, `#cmd`, `#log`, `#doc`, `#goals` …
  - 튜토리얼이 찾는 이름: 위 표
  - 어느 쪽으로 맞출지 정해 주세요. 튜토리얼 쪽을 바꾸려면 `tut-module` 맨 위 `SEL` 객체 한 곳만 고치면 됩니다.
- 튜토리얼은 강조할 때 `outline`만 씁니다 (크기·레이아웃 변화 없음). `position`이 `static`인 요소에만 `position: relative`를 잠깐 붙입니다.
- DISPLAY에서 메모의 `[ ... ]` 부분은 **명령어 표시(코드 스타일)**로 그려 주세요. 클릭 입력은 없습니다 — 직접 입력하는 게 학습 포인트입니다.
- `#panel-commands`는 "지금 쓸 수 있는 명령어 + 한 줄 설명"을 보여 주는 **안내판**입니다 (클릭 기능 없음).

---

## 3. UI → 튜토리얼 (UI 쪽에서 호출)

```js
Tutorial.start(TUTORIAL_SCENARIO);      // 튜토리얼 화면이 준비되면 1번 → 오프닝([시작] / [튜토리얼 건너뛰기])

Tutorial.onCommand(cmdString, { ok, cwd });
// 터미널에서 Enter로 명령을 실행한 "뒤에" 호출
//   cmdString : 입력 원문 그대로 (공백 정리는 튜토리얼이 함)
//   ok        : 실행 성공 여부 (실패면 false → 단계 완료로 안 침)
//   cwd       : 실행 후 현재 폴더 (예: 'srv-web01/notes'). Game.getCwd()가 있으면 생략 가능

Tutorial.onFileOpen(path);              // 파일이 열릴 때마다 (탐색기 클릭이든 cat이든). path = data-path와 같은 전체 경로
```

`Tutorial.onIdle()`은 선택입니다. 튜토리얼이 자체 타이머로 처리합니다.

---

## 4. 튜토리얼 → 게임 (게임 쪽에 만들어 줄 함수)

없는 함수는 콘솔에 로그만 남기고 넘어갑니다 (에러 안 남).

### 4-1. 엔진이 부르는 것 (튜토리얼 내용과 상관없이 항상)

| 함수 | 언제 | 해 줄 일 |
|---|---|---|
| `Game.addFiles(files)` | 시작할 때 | 튜토리얼 메모를 가상 파일 시스템에 추가. `files = { '전체경로': { text, locked } }`. `locked: true`면 탐색기·자동완성에 숨김 |
| `Game.setMissions(list)` | 시작할 때 | 목표 체크리스트를 문구 배열로 새로 그림 |
| `Game.setMission(index, state, opt?)` | 단계마다 | 한 줄 상태 바꾸기. `state`: `'todo'｜'current'｜'done'`. `opt.label`이 있으면 문구 교체 |
| `Game.setCommands(list)` | 메모를 열어 명령어가 열릴 때 | `#panel-commands`를 다시 그림. `list = [{ name, desc, isNew }]`. 빈 배열이면 "메모를 읽으면 명령어가 나타나요" 같은 문구 |
| `Game.getCompletions(kind, arg)` | 자동완성이 후보를 찾을 때 | §6 표 참고 |
| `Game.getCwd()` | 단계 안내 문구를 정할 때 | 현재 폴더 문자열. 없으면 `onCommand`의 `cwd`를 씀 |
| `Game.showMessage(text)` | 시나리오가 안내 메시지를 띄울 때 | 토스트 등으로 표시 (기초 튜토리얼은 안 씀) |

### 4-2. 시나리오가 부를 수 있는 것 (시나리오에 따라 다름)

시나리오는 `t.game('함수이름', ...)`으로 어떤 `Game` 함수든 부를 수 있습니다.
- **기초 튜토리얼(현재)은 4-1 말고 부르는 게 없습니다.**
- 시나리오에 경보·공격 같은 연출을 넣으면 그때 필요한 함수를 이 표에 추가합니다 (예: `startAlert`, `spawnAttack`, `unlockFile`).

---

## 5. 게임이 튜토리얼에 물어볼 것

```js
Tutorial.isCommandAvailable('cd')   // false면 실행하지 말고 "아직 모르는 명령어예요. 메모를 먼저 읽어 보세요." 출력
                                    // 튜토리얼이 다루지 않는 명령어는 항상 true
Tutorial.isActive()                 // 튜토리얼 진행 중인지
Tutorial.isForgiving()              // true인 동안 벌점(오탐 감점 등) 주지 않기
Tutorial.getCommands()              // [{ name, desc, isNew }] 지금 쓸 수 있는 명령어
```

### 기초 튜토리얼(현재 시나리오) 흐름과 명령어 해금

| # | 단계 | 플레이어 행동 | 강조 | 열리는 명령어 |
|---|---|---|---|---|
| 1 | 클릭 | 탐색기에서 `guide/00_시작하기.txt` 클릭 | 파일 + 스포트라이트 | `cat`, `help`, `clear` |
| 2 | 명령어 입력 | `c` → Tab → Tab → Enter (`cat 01_명령어.txt`) | 입력창 + 회색 미리보기 | `ls`, `cd` |
| 3 | 폴더 보기 | `ls` | 입력창 + 회색 미리보기 | |
| 4 | 폴더 이동 | `cd ../notes` | 입력창 + 회색 미리보기 | |
| 5 | 혼자 해 보기 | `notes/02_마지막메모.txt`를 클릭 또는 `cat` | **없음** (15초 무입력 시 테두리만) | |

- 끝나면 "TUTORIAL CLEAR" 배너가 뜨고 **명령어가 전부 열립니다**.
- [튜토리얼 건너뛰기]도 바로 끝 + 전부 열림.
- 메모 문구·경로(`srv-web01/guide`, `srv-web01/notes`)는 초안입니다. 게임의 실제 폴더 구조에 맞춰 바꿀 예정입니다.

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

- 키는 **문서 캡처 단계**에서 먼저 받습니다.
  - 목록이 열려 있을 때의 `↑↓`, 후보를 고른 직후의 `Enter`는 UI 쪽까지 전달되지 않습니다. 그래서 UI의 명령 기록(↑↓ 히스토리)과 겹치지 않습니다.
  - 목록이 닫혀 있으면 모든 키가 UI로 그대로 갑니다.
- 한글 입력 조합 중(`isComposing`)에는 아무것도 하지 않습니다.
- **어떤 명령어가 후보로 나오나**
  - 튜토리얼 진행 중: 해금된 명령어만 나옵니다.
  - 튜토리얼이 끝난 뒤: 자동완성 문법에 있는 모든 명령어가 나옵니다 (`cat ls cd grep ufw passwd report help clear`). 스테이지에서도 그대로 쓰면 됩니다.
- 튜토리얼 안내 단계에서는 **회색 미리보기가 그 단계에서 칠 명령**을 보여 줍니다. 혼자 해 보기 단계와 건너뛰기에서는 안내 미리보기가 없습니다.
- **UI 틀에 `#suggest`가 있습니다.** 자체 명령어 추천이라면 자동완성과 겹치니 둘 중 하나로 정해 주세요.

### `Game.getCompletions(kind, arg)` — 게임이 돌려줄 후보

| kind | arg | 돌려줄 것 | 예 |
|---|---|---|---|
| `'path'` | 입력 중인 폴더 부분 (`''`, `'../'`, `'notes/'` …). **현재 폴더 기준** | 그 폴더 안 항목. 폴더는 끝에 `/` | `[{ value: 'notes/', desc: '폴더' }, { value: '01_명령어.txt', desc: '파일' }]` |
| `'ip'` | — | (스테이지용) 로그에 나온 IP. 판단 재료를 desc에 | `[{ value: '203.0.113.47', desc: '실패 7회' }]` |
| `'user'` | — | (스테이지용) 로그인에 성공한 계정 | `[{ value: 'backup', desc: '203.0.113.88에서 로그인 성공' }]` |
| `'word'` | — | (스테이지용) `grep` 검색어 후보 | `[{ value: 'FAIL', desc: '로그인 실패한 줄' }]` |

- 잠긴 파일은 `'path'`에 넣지 마세요.
- 기초 튜토리얼에 필요한 건 `'path'`뿐입니다.
- 명령어 문법(`ufw deny from <ip>` 등)은 `Autocomplete.GRAMMAR`에 있습니다. 새 명령어가 생기면 여기에 한 줄 추가합니다.

---

## 7. 이벤트 (선택: 필요하면 구독)

```js
document.addEventListener('tutorial:step',     e => e.detail);  // { id, index, quiet }  단계가 바뀔 때 (오프닝은 id 'intro')
document.addEventListener('tutorial:commands', e => e.detail);  // [{ name, desc, isNew }] 명령어 목록이 바뀔 때
document.addEventListener('tutorial:finish',   e => e.detail);  // { id, quiet }  튜토리얼 끝 → 첫 스테이지로 넘어가면 됨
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
| `#tut-banner` (완료 배너) | 35 | 화면 가운데 초록 연출 |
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

// 튜토리얼이 넘겨주는 것 받기
Game.addFiles    = files => { Object.assign(vfs, files); renderTree(); };
Game.setMissions = list  => renderGoals(list);
Game.setCommands = list  => {
  document.querySelector('#panel-commands').innerHTML =
    list.map(c => `<span>${c.name} — ${c.desc}${c.isNew ? ' NEW' : ''}</span>`).join('');
};

// 시작, 끝나면 첫 스테이지로
Tutorial.start(TUTORIAL_SCENARIO);
document.addEventListener('tutorial:finish', () => startStage(1));
```

---

## 10. 확인 부탁 (UI 팀 · 게임 로직)

- [ ] §2 요소 ID / `data-*` 이름을 어느 쪽으로 맞출지 (UI 틀 `#tree #cmd #log #doc #goals` vs 튜토리얼 `#panel-*`)
- [ ] `#panel-commands`(명령어 안내판) 위치 — 안내판이라 어디든 동작
- [ ] UI 틀의 `#suggest`와 튜토리얼 자동완성 중 무엇을 쓸지
- [ ] 터미널 ↑↓ 명령 기록을 만들 경우, 자동완성 목록이 열려 있을 땐 자동완성이 ↑↓를 먼저 씀 (§6)
- [ ] 튜토리얼 메모를 둘 실제 폴더 경로 (지금 초안: `srv-web01/guide`, `srv-web01/notes`)
