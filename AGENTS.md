# PlantLog에서 Codex로 작업하기

## 시작할 때

- [README](README.md)에서 실행 방법을, [인수인계](PROJECT_NOTES.md)와 [점검표](TODO.md)에서 진행 상황을 확인한다. 새 대화에서는 이전 PC의 대화 내용을 알고 있다고 가정하지 않는다.
- git status --short --branch와 git log -5 --oneline으로 현재 브랜치와 사용자 변경을 확인한다. 동기화할 때는 로컬 작업을 보존하고 main에서 git pull --ff-only origin main을 사용한다.
- 사용자 요청을 우선한다. 점검표의 제안만 보고 새 기능이나 운영 설정 변경을 시작하지 않는다.

## 수정할 때

- 사용자 안내와 화면 문구는 기존 한국어 표현에 맞춘다. 모바일 화면 폭, 하단 탭 여백, 공통 카드와 대화상자 동작을 유지한다.
- 데이터 흐름은 components/AppProviders.tsx에서 먼저 확인한다. 샘플과 로그인 상태를 구분하고 DB 필드 변경 시 lib/types.ts, lib/supabase/mappers.ts와 supabase 폴더를 함께 검토한다.
- 환경변수는 이름과 용도만 문서화한다. .env.local 및 키 값을 출력하거나 커밋하지 않는다. PC 설치만을 위해 운영 DB에 SQL을 실행하지 않는다.

## 마칠 때

- 코드 변경 시 npm.cmd run typecheck를 실행하고 빌드에 영향을 주면 npm.cmd run build도 확인한다. UI 변경은 관련 화면을 모바일 폭에서 확인한다. 문서만 바뀌면 링크, 명령, git diff --check를 확인한다.
- 인수인계에 필요한 결정과 남은 일이 바뀌면 PROJECT_NOTES.md와 TODO.md에 반영한다. 실제로 확인한 결과와 미확인 항목을 구분한다.
- 커밋 전 git diff --cached로 대상 파일을 검토한다. GitHub 업로드 요청이 있으면 푸시 후 로컬 HEAD와 원격 브랜치의 커밋이 같은지 확인한다.
