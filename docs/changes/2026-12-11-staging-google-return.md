# 스테이징 Google 로그인 복귀 확인

W12-C2b4 · REQ-001 · POL-ACCOUNT-001 · POL-AUDIENCE-001. 무료 Supabase 스테이징 프로젝트가 일시 중지되어 로그인 도중 DNS 오류가 발생했다. 프로젝트 재개 후 `ACTIVE_HEALTHY`와 Google 인증 서버로의 302 응답을 확인했다.

첫 브라우저 로그인 요청은 인증 도중 만료됐다. 차곡찬에서 새 요청을 시작해 지정 Google 계정으로 진행했고 기존 HTTPS 배포의 `/signup`에서 만 19세 이상 확인 화면을 확인했다. 서버는 검증된 인증 세션과 가입 필요 상태를 확인한 뒤 이 화면을 표시한다. 가입 제출이나 활성 앱 세션 수락은 미실행이다. TC-AUTH-001·TC-AUTH-004의 전체 통과는 후속이다. [검사 근거](../quality/reports/w12-c2b4-staging-google-return-2026-12-11.json) · [진행표](../development/backlog.md)

웹 인증·배포 세션·가입 API 단위 검사 44건과 산출물 교차 참조 검사에 통과했다.
