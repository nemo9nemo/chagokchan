# HTTPS 스테이징

2026-11-10 / W14-B / 접근 권한이 있는 운영자용 검증 환경

주소는 https://chagokchan-staging.vercel.app 이다. 2026-12-11 사용자 승인으로 스테이징 프로젝트 `prj_fpIFXdqLYrIKI5JgkpCFcVUPrZ4Z`를 개인 Vercel 팀에서 네모동 전용 팀 `nemodongstudio-5120`(`team_pDAylH2TkAAZAY7jVYSsjE5I`)으로 이전했다. 이전 대상은 이 스테이징 프로젝트 한 개다. 새 팀의 Hobby 요금제, 기존 배포의 Ready 상태, 기존 별칭, All Deployments 보호 및 익명 요청의 Vercel 로그인 전환을 확인했다. [이전 검사 근거](../quality/reports/w14-b1-staging-vercel-transfer-2026-12-11.json)

배포 소스는 PR #32까지 병합한 `0143902993861df83e1d0ef5def78db3f2f1d4e1`, 배포 ID는 `dpl_AcXo4dJtMAMN9fYsxnzbSsByZnnr`다. 앱 환경은 staging이며 Vercel 프로젝트의 production target을 고정 스테이징 주소로 사용한다. 운영 DB를 연결한 공개 production 배포를 뜻하지 않는다. Node 24.x·프로젝트의 Node 24.22.1 하한·pnpm 11.19.0·서울 함수 배치로 실제 빌드가 완료됐다.

`APP_AUTH_MODE=supabase_session`을 사용하며 로컬 가상 로그인 설정은 없다. 서울 Supabase staging `dsjrqipbakluvdvgxide`의 URL·publishable key를 사용한다. 세션 암호화/CSRF 키는 스테이징 전용 난수로 생성해 Vercel sensitive 변수로 설정했다. 원문을 Git·문서·로그·브라우저에 넣지 않는다. DB에는 목적별 HKDF 재인증 검증 키만 별도로 구성했다. 이전 후 CLI 환경 변수 목록에서 필요한 이름 9개를 확인했다. 스테이징 Google 제공자와 로그인·재인증 복귀 주소는 2026-11-24에 설정했다. [Google 연동 근거](../quality/reports/w12-c2b3-staging-google-oauth-2026-11-24.json)

2026-12-11 무료 Supabase 프로젝트 일시 중지로 로그인 중 DNS 오류가 발생했다. 기존 프로젝트를 재개해 `ACTIVE_HEALTHY`와 Google 인증 이동을 확인했다. 첫 브라우저 인증 요청은 만료됐으며, 새 요청에서 네모동 계정으로 Google 인증을 완료해 기존 배포의 `/signup`으로 정상 복귀했다. 화면에 만 19세 이상 확인이 표시됐고 가입 제출은 미실행이다. [실제 복귀 근거](../quality/reports/w12-c2b4-staging-google-return-2026-12-11.json)

접근 보호는 Vercel Authentication의 **All Deployments**다. 프로젝트 생성 시 기본 범위 `all_except_custom_domains`로 시작한 첫 배포의 운영 별칭이 익명 GET 200으로 응답하는 것을 확인했다. 기본 범위가 운영 별칭을 제외하므로 즉시 `all`로 강화했다. 이후 독립적인 무쿠키 요청은 Vercel 로그인으로 302 전환됨을 확인했다. 당시 앱 계정은 0개, Google 미설정 상태였으며 전체 보안 수락이나 접근 로그 전수 조사 완료를 주장하지 않는다. 이 사건을 가리거나 처음부터 모든 주소가 보호됐다고 기록하지 않는다. [2026-09-09 무료 전체 보호 변경](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan).

2026-11-10 초기 배포 검사는 기존 소유자 브라우저의 로그인 화면, 공개 안내 5개, 앱 로그인 없는 `/api/v1/auth/session`의 AUTH_REQUIRED, 실제 CSRF 준비 응답 범위였다. 가입·초대·권한·재인증·탈퇴·다중 탭·기기 수락은 후속이다. [초기 배포 검사](../quality/reports/w14-b-https-staging-check-2026-11-10.json)

스테이징은 운영자 접근용이다. 독립 원장·삭제 worker·백업/복원·분산 요청 제한을 구현·검증한다. 운영 공개 전에는 운영 환경에 분리된 비밀과 DB를 설정하고 검증 소스를 해당 환경에서 다시 빌드한다.
