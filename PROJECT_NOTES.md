# PlantLog 작업 인수인계

## 어디까지 진행됐나요?

문서 정리 직전 앱 커밋은 43fd4f2입니다. 이후 변경은 git log -8 --oneline으로 확인합니다.

- 홈에서 물주기 대상과 미루기를 확인하고 월간 캘린더에서 예정일과 실제 기록을 구분합니다.
- 식물 목록과 상세에서 식물 정보, 날짜별 기록, 사진을 확인합니다. 최근에는 목록 필터와 상세 카드 간격을 조정하고 여러 기록을 한 카드에 모았습니다.
- 2c9dfbf에서 캘린더의 여러 기록 처리를 수정했습니다. 1be52ca에서 모달 동작을 통일하고 fde0643에서 로그인 창을 카드 형태로 바꿨습니다. 43fd4f2에서는 로그아웃 확인창과 캘린더를 다듬었습니다.
- Google과 Kakao 로그인, Supabase 저장 코드가 구현되어 있습니다. 설정이 없거나 로그인 전이면 샘플 데이터를 표시합니다. 샘플 화면만으로 저장 성공을 판단하지 않습니다.

## 수정할 곳 찾기

| 영역 | 먼저 볼 파일 |
| --- | --- |
| 하단 탭과 공통 레이아웃 | [BottomTabNav](components/BottomTabNav.tsx), [AppShell](components/AppShell.tsx), [전역 스타일](app/globals.css) |
| 홈과 날짜 계산 | [HomeDashboard](components/HomeDashboard.tsx), [watering](lib/watering.ts), [date](lib/date.ts) |
| 월간 캘린더와 기록 | [MonthlyCalendar](components/MonthlyCalendar.tsx), [기록 입력](components/WateringLogFormSheet.tsx), [기록 상세](components/WateringLogDetailSheet.tsx) |
| 식물 관리 | [목록](components/PlantList.tsx), [등록](components/PlantForm.tsx), [상세](components/PlantDetail.tsx) |
| 인증과 데이터 | [로그인 창](components/LoginDialog.tsx), [공통 상태와 저장](components/AppProviders.tsx), [DB 변환](lib/supabase/mappers.ts) |
| 알림 | [마이](app/mypage/page.tsx), [구독 API](app/api/push/subscribe/route.ts), [발송 API](app/api/notifications/send/route.ts), [서비스 워커](public/sw.js) |

## 외부 서비스 점검 메모

아래는 저장소에 기록된 구성입니다. 실제 운영 설정과 발송 상태는 이번 문서 작업에서 확인하지 않았습니다.

- 로그인 후 현재 사이트 루트로 돌아옵니다. 로컬 로그인 후 배포 사이트로 이동하면 Supabase Auth의 Redirect URLs에 실제 로컬 주소(예: http://localhost:3000/)가 허용되는지 확인합니다. 기존 Site URL은 https://plantlog-sigma.vercel.app 입니다.
- Kakao Developers에 등록하는 Supabase 콜백은 https://iisiwlpzncuzgryvdwcx.supabase.co/auth/v1/callback 입니다. 로컬 앱 주소와 용도가 다릅니다. 기존 설정 메모에서 profile_nickname과 profile_image는 선택 항목이며 앱 코드에서는 별도 scope를 지정하지 않습니다.
- [초기 스키마](supabase/schema.sql)와 [추가 SQL](supabase/)은 DB 변경 이력 확인용입니다. 사진은 plant-photos 버킷에 저장합니다.
- 기존 설계는 외부 스케줄러가 5분마다 GET /api/notifications/send를 Authorization 헤더의 Bearer 토큰(CRON_SECRET)으로 호출합니다. 발송 대상 시간 범위와 호출 주기는 별개입니다. [중복 발송 방지 컬럼](supabase/add-notification-sent-date.sql)도 참고합니다.
- 로그인 세션과 알림 권한은 새 브라우저에서 다시 확인합니다. 운영 발송 API를 단순 연결 테스트로 호출하면 실제 알림이 전송될 수 있습니다.

## 다음 작업자에게

마지막 작업은 PC 전환용 문서 정리입니다. 확정된 다음 기능 요청은 없습니다. [점검표](TODO.md)에서 필요한 항목을 선택하세요. 작업을 넘길 때 변경 이유, 확인 결과, 미확인 사항을 이 단락에 갱신합니다.
