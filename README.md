# claude-account

Claude 데스크탑 앱 하나로 회사 계정과 개인 계정을 오가는 쉘 스크립트다.
계정을 바꿔도 사이드바 세션 목록, 하위 세션, 워크트리 목록이 그대로 남는다.

```bash
claude-account use personal   # 앱을 끄고 개인 계정으로 바꾼 뒤 다시 연다
claude-account use work       # 회사 계정으로 돌아간다
```

## 왜 만들었나

회사 Team 계정 사용량만으로는 하루 작업이 모자라다.
회사는 한도를 늘려 주지 않아서 개인 구글 계정의 구독을 같이 쓴다.

작업은 기능마다 세션 하나를 열고, 그 아래 하위 세션에 병렬 작업을 맡긴 뒤 결과를 모으는 식으로 한다.
세션별로 격리해서 하나씩 들여다보는 방식이라 사이드바가 작업의 중심이다.

Claude 데스크탑은 계정을 바꾸려면 로그아웃해야 한다.
사이드바 세션 목록도 계정마다 따로 저장해서, 계정을 바꾸면 하던 세션이 목록에서 사라진다.

검토했다가 버린 대안은 아래와 같다.

| 대안 | 버린 이유 |
|---|---|
| [Orca](https://github.com/stablyai/orca) | 계정 등록, 전환, 돌던 세션 이어가기까지 된다. 그런데 Electron 앱에 에디터, 터미널, 브라우저를 다 싣고 있어서 느리다. 데스크탑 앱의 하위 세션 알림, 작업 목록, 아티팩트도 없다 |
| Paseo, herdr, T3 Code 등 | 다중 계정 기능이 없다 |
| [csw](https://github.com/mtxr/claude-switch) | 데스크탑 계정 전환은 되지만 사이드바도 계정마다 따로 남는다. Claude Code 로그인 토큰까지 다루는 바이너리라 스타 19개짜리에 맡기기 찜찜했다 |
| 앱 두 개 동시 실행 (`--user-data-dir`) | 사이드바가 앱마다 따로다. 같은 폴더를 공유하게 만들면 두 앱이 같은 파일을 동시에 쓴다 |
| 공식 기능 | [anthropics/claude-code#18435](https://github.com/anthropics/claude-code/issues/18435)에 요청만 있고 답이 없다 |

## 동작 방식

Claude 데스크탑은 상태를 전부 `~/Library/Application Support/Claude`에 저장한다.
스크립트는 이 폴더를 프로필마다 하나씩 두고, 이름을 맞바꿔서 계정을 바꾼다.
로그인 정보가 이 폴더 여러 곳(Local Storage, Cookies, IndexedDB 등)에 흩어져 있어서 폴더째 바꾸는 게 가장 확실하다.

```
~/Library/Application Support/
├── Claude/                  활성 프로필 (앱이 읽는 곳)
├── Claude.work/             쉬는 프로필
├── Claude.shared/           모든 프로필이 같이 쓰는 것
│   ├── claude-code-sessions/
│   ├── side-session-notes/
│   ├── vm_bundles/  claude-code/  claude-code-vm/
│   ├── .primary-org         사이드바 기준 폴더
│   └── .backups/            스크립트가 치운 폴더
└── Claude.backup-<시각>/    init 때 뜬 백업
```

| 프로필마다 따로 | 같이 씀 (심링크) | 전환할 때 복사 |
|---|---|---|
| 로그인 정보, claude.ai 커넥터, 플러그인 목록, Cowork 세션 | 사이드바 세션 목록, 하위 세션 알림, 내려받은 VM 이미지와 Claude Code 바이너리(합쳐 13GB 정도) | 워크트리 목록(`git-worktrees.json`), 세션 프리셋(`ccd-session-presets.json`) |

파일 두 개는 심링크로 걸지 않고 복사한다.
앱이 임시 파일을 쓴 뒤 바꿔치기하면 심링크가 일반 파일로 바뀔 수 있어서다.
앱을 하나만 띄우니 전환할 때 복사해도 결과는 같다.

사이드바 목록은 `claude-code-sessions/<계정 ID>/<조직 ID>/`에 계정마다 쌓인다.
스크립트는 세션이 가장 많은 폴더를 기준으로 정해 `.primary-org`에 적고, 나머지 계정·조직 폴더를 그 폴더로 가는 심링크로 바꾼다.
원래 있던 세션 파일(`local_*`)은 기준 폴더로 옮기고, 남은 것은 `.backups`로 치운다.
새 계정이 처음 로그인하면서 폴더를 새로 만들면 다음 전환 때 연결된다.

대화 기록 원본, 설정, 스킬, 훅, 메모리는 원래 `~/.claude`에 있어서 계정과 상관없이 같다.
그래서 개인 계정으로 바꾼 뒤 회사 계정에서 하던 세션을 열어도 대화가 이어진다.

## 설치

```bash
git clone git@github.com-personal:donghyun1998/claude-account.git ~/claude-account
```

```bash
ln -s ~/claude-account/claude-account ~/.local/bin/claude-account
```

## 처음 한 번

Claude 앱 안의 터미널에서는 실행하지 않는다.
앱을 끄는 순간 스크립트도 같이 죽어서 폴더가 반쯤 옮겨진 채로 남기 때문이다.
스크립트가 이 상황을 감지해서 막는다. Terminal이나 iTerm에서 실행한다.

1. Claude 앱을 Cmd+Q로 끈다.
2. 지금 로그인된 계정에 이름을 붙인다. 사이드바 관련 파일을 `Claude.backup-<시각>`에 백업하고 공용 폴더를 만든다.

   ```bash
   claude-account init work
   ```

3. 다른 계정용 빈 프로필을 만든다.

   ```bash
   claude-account new personal
   ```

4. 그 프로필로 바꾼다. 앱이 로그아웃 상태로 열리면 그 계정으로 로그인한다.

   ```bash
   claude-account use personal
   ```

5. 사이드바에 원래 세션들이 보이는지 확인한다. 비어 있으면 `use work`로 한 번 바꿨다가 `use personal`로 돌아온다.

## 매일 쓰기

```bash
claude-account use work
claude-account use personal
claude-account status          # 지금 켜진 프로필과 쉬는 프로필
```

`use`는 앱에 종료를 요청하고 60초까지 기다린다. 안 꺼지면 아무것도 옮기지 않고 멈춘다.

## 알아 둘 것

- 전환하면 앱이 꺼진다. 돌던 세션은 끊기고, 앱이 다시 뜬 뒤 이어서 한다.
- claude.ai 커넥터(Drive, Figma, Notion 등)는 계정을 따라간다. 회사 커넥터를 쓰던 세션을 개인 계정에서 열면 그 커넥터가 없다.
- 앱 두 개를 동시에 띄우지 않는다는 전제로 만들었다.
- 비공식 방법이다. 앱 업데이트로 데이터 폴더 구조가 바뀌면 깨질 수 있다. 그래도 스크립트가 치운 폴더는 `.backups`에 남아서 지워지는 데이터는 없다.
- 계정 정지 위험은 낮게 본다. 바뀌는 건 내 맥의 폴더 이름과 심링크뿐이고, 로그인은 공식 앱이 직접 한다. 토큰을 꺼내 쓰거나 프록시로 계정을 돌려 쓰지 않는다.

## 되돌리기

시험해 보지는 않았다. 앱을 끄고 Terminal에서 한다.

1. 회사 계정 프로필이 켜져 있게 한다. `claude-account use work`를 실행하고, 앱이 다시 뜨면 끈다.
2. 공용 폴더를 원래 자리로 돌린다.

   ```bash
   cd ~/Library/Application\ Support
   for d in claude-code-sessions side-session-notes vm_bundles claude-code claude-code-vm; do
     rm "Claude/$d" && mv "Claude.shared/$d" "Claude/$d"
   done
   ```

3. `Claude/.claude-account` 파일을 지운다. 다른 프로필 폴더(`Claude.personal`)와 `Claude.shared`는 필요 없으면 지운다.

계정·조직 폴더끼리 걸어 둔 심링크는 남아도 회사 계정 동작에는 영향이 없다.
원래대로 따로 쓰고 싶으면 `Claude.shared/.backups/org-*`를 원래 자리로 옮긴다.

## 확인한 것

- 가짜 앱 데이터 폴더와 실제 사이드바 사본으로 `init`, `new`, `use`를 왕복했다.
- 2026-12-14 실제 앱에서 회사 계정에서 개인 계정으로 바꿨다. 사이드바와 하위 세션이 그대로 보였고, 개인 계정은 미리 연결해 둔 폴더를 썼다.
