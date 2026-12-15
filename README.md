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
├── Claude/                    활성 프로필 (앱이 읽는 곳)
├── Claude.work/               쉬는 프로필
├── Claude.account-state/      사이드바 계정 폴더 목록 (synced-orgs)
└── Claude.backup-<시각>/      init 때 뜬 백업
```

| 프로필마다 따로 | 전환할 때 복사 | 새 프로필을 만들 때 복제 |
|---|---|---|
| 앱 로그인 정보, claude.ai 커넥터, 계정 플러그인 목록, 데스크탑 MCP 서버 설정, Cowork 세션 | 사이드바 세션 목록(`claude-code-sessions`), 하위 세션 알림(`side-session-notes`), 워크트리 목록, 세션 프리셋, 앱 안 브라우저 창의 로그인(쿠키와 저장소), Code 탭 화면 설정, 테마 | 내려받은 VM 이미지와 Claude Code 바이너리(합쳐 13GB 정도) |

Code 탭 화면 설정은 `claude_desktop_config.json`의 `preferences.epitaxyPrefs`에 있다.
추론 수준, 기본 편집기, 세션 필터, 섹션 접힘, 창 배치, diff 배치, 폴더별 권한 모드 같은 것들이다.
이 파일에는 계정별 값과 MCP 서버 설정도 섞여 있어서 파일째 복사하지 않고 키만 옮긴다.
- 계정 ID가 붙지 않은 화면 설정은 그대로 덮어쓴다. 마지막으로 쓴 프로필의 설정이 이긴다.
- 폴더별 권한 모드는 키에 계정 ID가 붙어 있다. 나가는 계정 ID를 들어오는 계정 ID로 바꿔서 옮기고, 들어오는 계정에만 있던 폴더 설정은 남긴다.
- 계정 ID가 붙은 나머지 키(안내를 봤는지 여부 등)는 옮기지 않는다.
- 계정 ID는 `mcp-user-tool-toggles.json`의 `owners` 키에서 읽는다. 들어오는 계정이 아직 로그인한 적 없으면 권한 모드만 건너뛴다.

테마와 창 확대 비율은 `config.json`의 `userThemeMode`, `windowControlsZoomFactor`만 옮긴다.

앱 안 브라우저 창은 `Partitions/launch-preview-cowork-shared`에 쿠키와 저장소를 둔다.
앱 자체의 claude.ai 로그인(데이터 폴더 바로 아래 `Cookies`)과는 따로라서, 브라우저 창 로그인만 계정과 상관없이 같게 둘 수 있다.
그래서 개발 서버, 사내 사이트, 회사 계정의 claude.ai 로그인이 어느 계정으로 바꿔도 그대로 남는다.
쿠키는 키체인의 같은 앱 키로 암호화돼서 프로필끼리 복사해도 읽힌다.
1.6GB 중 대부분인 캐시는 빼고 4MB 정도만 넘긴다.

프로필 폴더 안에는 심링크를 두지 않는다.
앱이 데이터 폴더 아래 심링크를 거부하기 때문이다.
처음에는 공용 폴더를 심링크로 같이 썼는데, 세션 저장이 `ENOTDIR`로 실패했고 로그에 "Refusing to follow symlink under root"가 남았다.
앱을 하나만 띄우니 전환할 때 복사해도 같이 쓰는 것과 결과가 같다.

큰 폴더는 APFS 복제(`cp -c`)로 넘긴다.
복제는 디스크를 더 쓰지 않고, 그 뒤로는 프로필마다 앱이 따로 관리한다.

### 사이드바 계정 폴더 맞추기

사이드바 목록은 `claude-code-sessions/<계정 ID>/<조직 ID>/`에 계정마다 따로 쌓인다.
전환할 때마다 나가는 프로필 안의 계정·조직 폴더를 모두 같은 내용으로 맞춘 뒤, 들어오는 프로필로 복사한다.

1. 이미 맞춰 둔 폴더 중 가장 최근에 바뀐 폴더를 원본으로 삼는다. 앱은 지금 계정의 폴더에만 쓰므로 그 폴더가 가장 최근이다.
2. 처음 보는 폴더(새 계정이 처음 로그인하며 만든 폴더)의 세션 파일은 원본에 합친다.
3. 원본을 나머지 폴더로 그대로 복사한다. 원본에 없는 파일은 지워서, 지운 세션이 되살아나지 않게 한다.

맞춰 둔 폴더 목록은 `Claude.account-state/synced-orgs`에 적는다.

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
2. 지금 로그인된 계정에 이름을 붙인다. 사이드바 관련 파일을 `Claude.backup-<시각>`에 백업한다.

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

5. 사이드바에 원래 세션들이 보이는지 확인한다. 새 계정은 처음 로그인할 때 빈 계정 폴더를 만들어서 목록이 비어 보일 수 있다. 그러면 `use work`로 한 번 바꿨다가 `use personal`로 돌아온다.

## 매일 쓰기

```bash
claude-account use work
claude-account use personal
claude-account status          # 지금 켜진 프로필과 쉬는 프로필
```

`use`는 앱에 종료를 요청하고 60초까지 기다린다. 안 꺼지면 아무것도 옮기지 않고 멈춘다.

## 심링크 방식에서 옮겨 오기

2026-12-14 첫 버전은 공용 폴더를 `Claude.shared`에 두고 심링크로 같이 썼다.
그 상태가 남아 있으면 `use`가 멈추고 `migrate`를 먼저 하라고 알려 준다.
앱을 끄고 Terminal에서 실행한다.

```bash
claude-account migrate
```

모든 심링크를 실제 폴더로 바꾸고, 쉬는 프로필을 활성 프로필의 내용으로 맞춘다.
이전 공용 폴더는 `Claude.shared.migrated-<시각>`으로 이름을 바꿔 남긴다. 문제없으면 지워도 된다.

## 알아 둘 것

- 전환하면 앱이 꺼진다. 돌던 세션은 끊기고, 앱이 다시 뜬 뒤 이어서 한다.
- claude.ai 커넥터(Drive, Figma, Notion 등)는 계정을 따라간다. 회사 커넥터를 쓰던 세션을 개인 계정에서 열면 그 커넥터가 없다.
- claude.ai에서 받는 플러그인도 계정을 따라간다. 회사 카탈로그 플러그인(`pm-toolkit`, `code-map`, `domain-glossary`)은 개인 계정에서 안 보인다. `~/.claude`에 직접 설치한 플러그인은 두 계정이 같이 쓴다.
- 아티팩트는 발행한 계정 소유라 다른 계정에서 안 열린다. 앱 안 브라우저 창에 회사 계정으로 claude.ai 로그인을 해 두면, 개인 계정일 때도 그 창에서 회사 아티팩트를 열 수 있다.
- 앱 두 개를 동시에 띄우지 않는다는 전제로 만들었다.
- 비공식 방법이다. 앱 업데이트로 데이터 폴더 구조가 바뀌면 깨질 수 있다.
- 계정 정지 위험은 낮게 본다. 바뀌는 건 내 맥의 폴더 이름과 복사본뿐이고, 로그인은 공식 앱이 직접 한다. 토큰을 꺼내 쓰거나 프록시로 계정을 돌려 쓰지 않는다.

## 되돌리기

시험해 보지는 않았다. 앱을 끄고 Terminal에서 한다.

1. 회사 계정 프로필이 켜져 있게 한다. `claude-account use work`를 실행하고, 앱이 다시 뜨면 끈다.
2. 표시 파일과 상태 폴더를 지운다. 활성 프로필 폴더는 원래 앱 폴더 그대로라 손댈 게 없다.

   ```bash
   cd ~/Library/Application\ Support
   rm Claude/.claude-account
   rm -r Claude.account-state
   ```

3. 필요 없으면 다른 프로필 폴더(`Claude.personal`)를 지운다.

계정·조직 폴더들은 같은 내용으로 맞춰진 채 남는다. 회사 계정 동작에는 영향이 없다.

## 확인한 것

- 가짜 앱 데이터 폴더로 `init`, `new`, `use`를 왕복했다. 새 계정 폴더 합치기, 지운 세션이 되살아나지 않는지, 하위 세션 알림과 워크트리 목록 복사, 앱 로그인 분리, 브라우저 창 로그인 복사(캐시 제외)를 확인했다.
- 실제 설정 파일 사본으로 Code 탭 설정 옮기기를 돌렸다. 회사 계정 ID가 붙은 키가 개인 쪽으로 새지 않고, MCP 서버 설정과 다른 키는 그대로인 것을 확인했다.
- 가짜 폴더에 첫 버전(심링크 방식)을 깐 뒤 `migrate`로 옮겨서 심링크가 0개가 되고 세션이 그대로인 것을 확인했다.
- 2026-12-14 실제 앱에서 회사 계정에서 개인 계정으로 바꿨다. 첫 버전에서는 계정 폴더 심링크 때문에 세션 저장이 실패했다("Couldn't save this session" 알림). 그 폴더를 실제 폴더로 바꾸자 앱이 밀린 저장을 다시 해서 복구됐다.
