# 애디슨 칸반

빌드 과정 없이 `index.html` 하나로 동작하는 칸반 보드입니다. 데이터는 Firebase Realtime Database에 실시간으로 저장되고, Vercel로 배포됩니다.

- 배포 주소: https://challenge-kanban.vercel.app/

## 주요 기능

### 공개 칸반
- 여러 프로젝트를 만들고 왼쪽 사이드바에서 전환합니다.
- 카드를 드래그해서 컬럼 사이로 옮깁니다.
- 카드마다 제목, 우선순위(높음/보통/낮음), 담당자, 시작일·마감일, 참고 링크, 연결된 카드를 넣을 수 있습니다.
- 여러 사람이 같은 보드를 동시에 보며, 변경 내용은 실시간으로 반영됩니다. 화면 위에 연결 상태가 표시됩니다.

### Private 칸반 (본인 전용)
- 주소 끝에 `#private`를 붙여 들어가면(예: `https://challenge-kanban.vercel.app/#private`) 사이드바에 Private 영역이 나타납니다. 한 번 로그인한 뒤에는 `#private` 없이도 보입니다.
- Google 계정으로 로그인하고, 로그인한 본인만 자기 데이터를 읽고 쓸 수 있습니다.
- 접근 제한은 Firebase 보안 규칙에서 처리합니다. 규칙에 적은 이메일 한 개(인증된 이메일)만 허용되므로, 다른 사람이 `#private`로 들어와 로그인해도 데이터에 접근할 수 없습니다.

### 컬럼 편집
- 프로젝트(칸반)마다 컬럼을 따로 설정합니다. 컬럼 추가, 삭제, 이름 변경, 순서 변경, 색 변경, 넓게 표시가 가능합니다.
- 카드가 남아 있는 컬럼을 지우면, 그 카드들을 옮길 컬럼을 먼저 고르게 합니다.
- 저장된 컬럼이 없는 프로젝트는 기본 컬럼을 씁니다: 백로그, 대기중, 진행중, 테스트/PR, 완료, Hold, Drop.

### 아카이브
- 컬럼 편집에서 📦 체크박스를 켠 컬럼의 카드에는 아카이브 버튼이 표시됩니다. 기본값은 "완료" 컬럼입니다.
- 아카이브한 카드는 아카이브 서랍에서 다시 볼 수 있습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML, CSS, JS 인라인). Firebase compat SDK 10.14.1을 CDN으로 불러옵니다. |
| `database.rules.json` | Firebase Realtime Database 보안 규칙 예시 |

### 데이터 구조 (Firebase Realtime Database)

공개 칸반은 `kanban`, Private 칸반은 `private/$uid` 아래에 같은 구조로 저장됩니다.

```
kanban/                         # 공개 칸반 (누구나 읽기/쓰기)
  projects/{projId}             # 프로젝트 목록 { name, ... }
  data/{projId}                 # { tasks, archived, nextId, members }
  columns/{projId}              # [{ id, label, color, wide, archive }]

private/{uid}/                  # Private 칸반 (본인만)
  projects/{projId}
  data/{projId}
  columns/{projId}
```

컬럼 설정은 `data`와 분리된 `columns` 경로에 저장되어, 카드 저장이 컬럼 설정을 덮어쓰지 않습니다.

### 보안 규칙 (`database.rules.json`)

- `kanban`: 누구나 읽기/쓰기 가능
- `private/$uid`: 로그인했고, `auth.uid`가 경로의 `$uid`와 같고, 이메일이 인증됐고, 이메일이 규칙에 적은 주소와 같을 때만 읽기/쓰기 가능

저장소에는 `YOUR_EMAIL@gmail.com` 자리표시자만 들어 있습니다. 실제 이메일은 Firebase 콘솔의 규칙에만 입력하고 저장소에는 커밋하지 마세요.

## Firebase 설정 방법

1. [Firebase 콘솔](https://console.firebase.google.com/)에서 프로젝트를 만들고 **Realtime Database**를 생성합니다.
2. 웹 앱을 등록하고, 발급된 설정값으로 `index.html`의 `firebaseConfig`를 바꿉니다. (`apiKey`, `authDomain`, `databaseURL` 등)
3. **Authentication > Sign-in method**에서 **Google** 로그인을 사용 설정합니다.
4. **Authentication > Settings > 승인된 도메인**에 배포 도메인(예: `challenge-kanban.vercel.app`)을 추가합니다. 로컬에서 테스트하려면 `localhost`도 필요합니다.
5. **Realtime Database > 규칙**에 `database.rules.json` 내용을 붙여 넣고, `YOUR_EMAIL@gmail.com`을 본인 Google 계정 이메일로 바꾼 뒤 게시합니다.

> 참고: Firebase 웹 설정값(`apiKey` 등)은 공개되어도 되는 값입니다. 데이터 보호는 보안 규칙이 담당합니다.

## 로컬 실행

빌드가 없으므로 정적 서버로 열기만 하면 됩니다. Google 로그인은 `file://`에서 동작하지 않으니 서버를 띄워 주세요.

```bash
npx serve .
# 또는
python3 -m http.server 8000
```

## 배포

Vercel에 이 저장소가 연결되어 있어, `main` 브랜치에 머지하면 자동으로 프로덕션에 배포됩니다. 작업은 브랜치에서 PR을 열고, 머지해서 배포하는 흐름으로 진행합니다.
