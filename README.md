# PlantLog

식물별 물주기 일정과 사진, 관리 기록을 모아 보는 모바일 중심 웹앱입니다. Next.js App Router, TypeScript, Tailwind CSS와 Supabase를 사용합니다.

[작업 인수인계](PROJECT_NOTES.md) · [다음 작업과 점검표](TODO.md) · [Codex 작업 안내](AGENTS.md) · [배포 사이트](https://plantlog-sigma.vercel.app)

## 새 Windows PC에서 처음 열기

1. Git, Node.js와 Codex를 설치합니다. 기존 개발 PC의 Node.js 버전은 24.16.0입니다. GitHub 저장소에 접근할 수 있는 계정으로 인증합니다.
2. PowerShell에서 프로젝트를 보관할 상위 폴더를 열고 아래 명령을 실행합니다. GitHub Desktop으로 이미 복제했다면 해당 폴더에서 마지막 두 줄만 실행합니다.

```powershell
git clone https://github.com/thisntht/plantlog.git
Set-Location plantlog
npm.cmd install
npm.cmd run dev
```

3. 터미널을 켜 둔 채 [로컬 앱](http://localhost:3000)을 엽니다. 포트가 다르면 터미널에 표시된 주소를 사용합니다. 로그인 전에는 샘플 식물이 보입니다.
4. Codex에서 package.json이 있는 **plantlog 폴더**를 열고 아래 문장으로 시작합니다.

> AGENTS.md, PROJECT_NOTES.md, TODO.md와 최근 Git 변경을 읽고 현재 상태와 이어서 할 일을 알려줘.

서버를 중지하려면 Ctrl+C를 누릅니다. node_modules와 .next는 새 PC에서 생성됩니다. 현재 저장소에 package-lock.json이 없어 설치 시점에 따라 의존성 버전이 달라질 수 있습니다.

## 내 식물과 기록 연결하기

화면만 볼 때는 설정이 필요 없습니다. 실제 데이터를 보려면 프로젝트 루트에서 아래 명령으로 로컬 설정 파일을 만듭니다.

```powershell
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
```

기존 Supabase 프로젝트 또는 권한이 있는 Vercel 프로젝트 설정을 참고해 .env.local에 필요한 값만 입력하고 개발 서버를 재시작합니다. [환경변수 예시](.env.example)에는 실제 키가 없습니다.

| 용도 | 변수 |
| --- | --- |
| 로그인과 데이터 조회·저장 | NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY |
| 푸시 구독 | 위 두 값과 NEXT_PUBLIC_VAPID_PUBLIC_KEY, SUPABASE_SERVICE_ROLE_KEY |
| 서버에서 알림 발송 | 구독 설정과 VAPID_PRIVATE_KEY, VAPID_SUBJECT, CRON_SECRET |
| 발송 대상 시간 범위 | NOTIFICATION_WINDOW_MINUTES 선택 설정. 코드에서 30~60분으로 제한 |
| 로그인 후 복귀 경로 | NEXT_PUBLIC_BASE_PATH 선택 설정. 루트 배포에서는 생략 |

- 같은 프로젝트에 기존과 같은 계정으로 로그인하면 원격 기록과 사진을 이용할 수 있습니다. PC를 옮길 때 SQL을 다시 실행하거나 데이터를 복사할 필요가 없습니다.
- 로컬에서도 연결한 DB에 변경이 반영됩니다. 쓰기 테스트는 테스트 계정에서 진행하세요.
- .env.local은 Git에서 제외됩니다. 서버 키와 비밀값은 문서, 채팅, 커밋에 넣지 마세요. NEXT_PUBLIC_ 변수는 브라우저에 공개됩니다.

## 이미 복제한 PC에서 이어가기

작업 전 프로젝트 폴더에서 아래 순서로 확인합니다. 변경 파일이 있다면 먼저 내용을 확인하고 보존합니다.

```powershell
git status --short --branch
git pull --ff-only origin main
```

main 브랜치 기준입니다. 브랜치가 다르거나 이력이 갈라졌다면 강제 동기화하지 말고 차이를 확인합니다. package.json이 바뀌면 설치를 다시 실행합니다.

작업을 마칠 때는 [인수인계](PROJECT_NOTES.md)와 [남은 일](TODO.md)을 갱신하고 GitHub Desktop에서 관련 파일만 선택해 **Commit to main → Push origin** 순서로 올립니다. 다른 PC에서 **Fetch origin → Pull origin**으로 받습니다. 로컬 커밋만으로는 다른 PC에 전달되지 않습니다.

## 확인 명령

```powershell
npm.cmd run typecheck
npm.cmd run build
```

빌드 전 개발 서버를 종료하세요. 현재 별도 test 스크립트가 없어 화면 동작은 [점검표](TODO.md)로 확인합니다.
