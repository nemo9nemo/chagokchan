# 차곡찬 프로젝트 개발 인계

2026-12-11 W12-C2b4: 무료 스테이징 Supabase의 일시 중지를 재개했다. 실제 브라우저의 첫 Google 로그인 요청은 만료됐고 새 요청은 네모동 계정의 Google 인증을 거쳐 보호된 기존 배포 0143902의 `/signup`에 도달했다. 서버가 확인한 가입 필요 상태에서 만 19세 이상 확인 화면을 표시했다. 가입 제출과 활성 세션·기기·제품 수락은 W12-C2b에 남아 있다. [근거](../quality/reports/w12-c2b4-staging-google-return-2026-12-11.json)

2026-12-11 W14-B1: 사용자 승인으로 기존 보호된 Vercel 스테이징을 네모동 전용 `nemodongstudio-5120` 팀으로 이전했다. 기존 프로젝트 ID·주소·Ready 배포·All Deployments 접근 보호를 유지했고, 현재 팀 Hobby와 익명 302, 환경 변수 이름 9개를 재조회했다. 이후 스테이징 접근은 네모동 Vercel 계정을 사용한다. 새 소스 업로드·배포는 보류 상태다. [근거](../quality/reports/w14-b1-staging-vercel-transfer-2026-12-11.json)

2026-11-24 W12-C2b3: 사용자 승인으로 Google Cloud의 `Chagokchan Staging Web`을 발급해 스테이징 Supabase Google 제공자에 저장했고, 제공자 활성화와 HTTPS 기본 주소·두 콜백의 재조회를 확인했다. 기존 스테이징 0143902의 ‘Google로 계속하기’가 지정 스테이징 Supabase 콜백을 사용하는 Google 로그인 화면에 도달했다. 실제 Google 계정 로그인·앱 복귀 및 제품 수락을 W12-C2b에서 이어서 검증한다. [근거](../quality/reports/w12-c2b3-staging-google-oauth-2026-11-24.json)

2026-11-23 W12-C2b2: 새 Chagokchan 프로젝트에서 사용자 정책 동의 후 ‘OAuth 구성 생성됨’을 확인했다. 브랜딩에 차곡찬과 공개 지원 주소 nemodong.studio@gmail.com이 저장되어 있고 대상은 외부, 게시 상태는 테스트 중이다. 스테이징 웹 클라이언트 폼의 웹 주소와 Supabase 콜백을 확인했다. 기존 Vercel 스테이징에는 0143902가 배포되어 있다. W12-C2b의 남은 근거는 클라이언트 발급, 스테이징 제공자 설정, 실제 HTTPS 로그인 및 제품 수락이다. [근거](../quality/reports/w12-c2b2-google-oauth-consent-2026-11-23.json)

2026-11-18 W12-C2b1: 사용자 요청으로 nemodong.studio@gmail.com 계정에 신규 Google Cloud 프로젝트 **Chagokchan / chagokchan / 194930525268**을 생성하고 완료 알림·계정·대시보드 접근을 확인했다. 기존 ninth-expanse-514206-u0는 새 계정에 접근 권한이 없어 변경하지 않았다. 과금 계정 연결·무료 체험·유료 API/컴퓨트 생성은 수행하지 않았다. 다음은 이 새 프로젝트의 동의 화면·OAuth 웹 클라이언트·Supabase Google 설정과 실제 인증 수락이다. 프로젝트 등록을 실제 로그인 검증 완료로 표시하지 않는다. 외부 소스 업로드/새 웹 배포 보류는 유지한다. [근거](../quality/reports/w12-c2b1-google-project-registration-2026-11-18.json).

2026-11-17 최신 후속: 공개 운영자 **네모동**, 공통 지원·Google 계정 **nemodong.studio@gmail.com** 최종 확정. 기존 Vercel chagokchan-staging의 두 공개 환경값 저장/재조회·입력 검증 완료. 새 웹 배포는 미실행이다. 202개 공개 소스의 바이트 일치 증거를 준비했지만 업로드 자동 검토가 57개에서 다시 차단했고 사용자가 **외부 업로드·배포 보류**를 선택했다. 이 보류는 이후 Google 설정 재개와 별개로 유지한다. Google은 한 차례 유예 뒤 지정 계정으로 재개됐으며 사용자 로그인/프로젝트 접근 확인 중이다. 개인 로그인 이메일을 공개 지원 주소로 대입하지 않는다. [상태](public-contact-settings.md).

복원 PR #40(34c083f)은 quality 44099639703 성공 뒤 main 342d96e에 병합됐다. 운영 DB 잔여 29개 재개는 공급자 실행 확인이 두 차례 만료돼 계속 27/56개다. 각 시도 finally에서 임시 Supabase 권한을 inherit으로 복구/재조회했다. 사용자 승인을 다시 요청하거나 다른 SQL 경로로 우회하지 않았다. [재개 근거](../quality/reports/w14-d1-production-resume-check-2026-11-17.json). 스테이징은 ACTIVE_HEALTHY·57이력/58소스이고 로컬은 58개다. 현재 보호된 웹은 기존 배포이며 신규 프로필 UI가 호스팅에 반영됐다고 기록하지 않는다.

2026-11-17 W14-C2b: 실제 비탈퇴 사용자 로그아웃 뒤 과거 백업 세션 재등장을 재현했다. 미노출 임시 복원 DB에서 모든 세션·갱신 토큰·인증 흐름·일회용 토큰·재인증 grant를 무효화하고 발급 세션 메타데이터의 guard 거절, 최신 삭제 원장 재적용·대조 목표/칭찬 보존·원본/역할 보존·정리 9건과 check/unit 271 통과. 호스팅 원장/주기·목표/취소 원장·실제 Google/운영 복원은 미완료다. [근거](../quality/reports/w14-c2b-restore-session-check-2026-11-17.json). 프로필 PR #39는 quality 44098179534 통과 뒤 main 7010586으로 병합됐다.

2026-11-17 W12-E: 본인 프로필 PATCH /me·최소 권한 RPC·동명이인 보조 표시를 로컬 구현/검증했다. unit 271·pgTAP 437·실제 로컬 Auth 프로필 9/기존 연결 13·A/B/C 연결 API 36·합성 브라우저 72·production 보안 HTTP 21·check/build 통과. SQL은 2개 추가해 로컬 총 58개다. 기존 미리보기 RPC 두 필드를 보존하는 후속 SQL을 포함하며 호스팅에 두 신규 파일을 원자적으로 준비하기 전 의존 웹을 배포하지 않는다. 스테이징 DB를 재개하고 신규 SQL 2개를 단일 트랜잭션으로 적용했다(57개 이력/58개 소스). 신규 RPC 2개 최소 권한·RLS 18·기존 응답 호환 카탈로그 통과. 실제 Google/호스팅 BFF 수락은 미완료. [근거](../quality/reports/w12-e-profile-settings-check-2026-11-17.json). W09-F는 PR #38·quality 44073459547 성공 뒤 main 0ef5802로 병합됐다.

2026-11-17 W09-F: 초대 전송 중/재시도 보유 상태와 동기 가드를 분리하고 확인한 초대 스냅샷에 요청을 고정했다. 코드 변경 후 재확인·늦은 미리보기 무시·불확실 요청 닫기 확인·별도 발급 초대 보존을 검증했다. 브라우저 합성 API 54(초대 28+공유 26)·unit 264·로컬 연결 RPC 13·check/build 통과. [근거](../quality/reports/w09-f-invite-request-recovery-check-2026-11-17.json). W09-E는 기능 36fbfaf·PR #37·필수 quality 44071061315 성공 후 main 4ad747d로 병합됐다. 다음은 W12-E 본인 프로필/상대 구분이며 실제 Google/HTTPS/기기 수락·운영 DB/원장·분산 제한·공개는 계속 남는다.

2026-11-17 W09-E: F-01과 G-07의 최소 초안 보호를 구현했다. 판별 메모리 상태·판 ID/본문/키 고정·동기 submit 가드·늦은 응답 무시·권한 회수 오류 보존. 브라우저 합성 API 26·unit 264·DB 426·로컬 공유 RPC/판/개인 칭찬/연결 API·빌드·보안 HTTP 20 통과. 실제 Google/HTTPS/기기 수락은 별도다. [근거](../quality/reports/w09-e-shared-praise-recovery-check-2026-11-17.json). 다음은 W09-F 초대 재시도, W12-E 프로필, 기존 W14/W15/W12 실제 수락 순서다. 기존 W09-A~D 완료 기록은 보존한다.

2026-11-17 W14-D1: 사용자 작업 승인과 Supabase 임시 전체 허용 후 원복 승인을 받았다. 같은 권한·대상·검토 목록의 승인을 다시 묻지 않는다. 실제 운영 DB는 27/56개까지 적용됐고 다음 20261008023100 SQL의 공급자 확인이 10분 뒤 만료되어 29개 남았다. 사용자에게 별도 확인 창이 보이지 않는다는 답변을 받았다. 재개 전과 마지막 실행 finally의 권한 원복을 조회 확인했다. 처음 중단 시 즉시 원복은 미관측이다. readonly catalog에서 운영/staging 27/56, 양쪽 RLS 18/18·직접 DML/익명 definer/내부 역할 전환 0을 확인했고 운영 worker 구성은 아직 없다. [근거](../quality/reports/w14-d1-production-progress-check-2026-11-17.json) · [잔여 순서](release-next-steps.md). 지원 이메일과 실제 Google, 호스팅 원장/백업/복원·분산 제한·공개 수락은 남는다. main의 기존 기능/로컬 복원 변경은 PR #35까지 병합된 2ade280 기준이다.

2026-11-11 W14-C2a: 암호화 전체 로컬 백업을 별도 임시 DB로 복원하고 최신 계정 삭제 원장을 재적용하는 통합 7건·암호화 4건(전체 unit 264)을 통과했다. 원본 데이터/세션/키/gate/역할과 다른 계정 보존·임시 DB/파일 제거 확인. 호스팅 복원/백업 주기·목표/취소 원장·작업자 재개는 미완료이며 TC-DELETE-004는 not_run이다. [근거](../quality/reports/w14-c2a-account-restore-check-2026-11-11.json). W14-C1 PR #34(08cf6ea)는 quality 42838520121 성공 뒤 main 7740bde로 병합했다. 스테이징 SQL 56개 적용/파기 gate false. 운영 DB는 SQL 3개 뒤 세션 검사 BYPASSRLS 역할/메타데이터 권한 추가를 자동 승인 검토가 거절하여 명시적 승인을 요청했다. 재시도/다른 도구 우회는 하지 않았고 사용자 0명·운영 웹 배포 없음이다. 지원 메일은 계속 입력 대기다.

2026-11-10 W14-C1: 별도 삭제 worker·private lease/완료 ACK·로컬 암호화 원장 어댑터를 구현했다. 전체 unit 260·DB 426·실제 로컬 Auth 삭제/장애 재시도 8·build 통과. 로컬 SQL은 56개이며 호스팅 staging은 55개다. 다른 계정·기존 데이터/키/gate 보존을 확인했다. [증거](../quality/reports/w14-c1-deletion-worker-check-2026-11-10.json). 호스팅 원장/스케줄·접수 직후 write-ahead 경계·전체 복원은 미완료이고 실제 배포 삭제 gate는 false다. TC-DELETE-003/004는 미실행으로 유지한다. 별도 무료 서울 운영 DB kwzncrefatofwjzrqpma는 생성/빈 상태만 확인했다.

2026-11-10 현재: PR #25 보안/Git 검사·#32 공개 안내 화면·#33 보호된 HTTPS staging 기록을 병합했고 main 8eeef9c다. HTTPS staging의 모든 주소는 Vercel 인증 보호이며 실제 Google 수락은 0이다. 지원 메일은 사용자가 공통 주소 생성 후 제공하기로 했다. 개인 메일/Git 작성자 이메일을 공개 문의처에 자동 대입하지 않는다. 과거 W19 6개 로컬 커밋/stash는 검증한 로컬 bundle로 보관하며 공개 업로드 자동 승인 거절로 해당 과거 초안의 공개 승인만 대기한다. 현 출시 기능과 병합하지 않는다. 다음은 W14-C2 독립 원장/스케줄/백업 복원·W15 분산 제한과 Google 실제 수락이다. 아래 예전 입력 대기/배포 0건/SQL 수치는 각 기록 당시 상태다.

2026-11-09 W12-D1: 목적별 HKDF/HMAC 서버 증명과 비로그인 최소 권한 DB grant 발급을 구현했다. 로컬 SQL은 55개(신규 2)이며 최초 함수 실행 권한 누락을 실제 소유 역할의 후속 grant로 보완했다. 전체 unit 235·DB 419·실제 로컬 Auth 기반 12 통과. 검사 키/사용자/세션/제품 데이터 정리와 기존 상태 보존을 확인했다. [증거](../quality/reports/w12-d1-reauth-proof-check-2026-11-09.json). Google 결과는 합성한 것이므로 실제 Google 수락은 0이다. 다음 W12-D2는 재인증 PKCE·같은 UUID 새 세션과 이전 세션 폐기·탈퇴 API/UI다. 배포 키 설정과 원장/worker/복원은 W14이며 현재 스테이징 SQL은 53개로 로컬 55개와 구분한다. W12-C2a는 커밋 ed296eb·PR #22·quality 42584017524를 통과해 main ddffdf6에 병합했다. 지원 이메일/Google 설정·Vercel 팀 승인 입력은 계속 대기다.

2026-11-09 W12-C2a: Google 시작/PKCE 쿠키/콜백·성인 가입 UI·같은 사용자/세션 갱신·현재/전체 로그아웃 메뉴·초대 복귀·탭 간 계정 경계를 구현했다. 전체 unit 231·check/build·격리 HTTP 13·실제 로컬 Auth/DB 8·로그아웃 회귀 6·비로그인 화면 2개 폭을 확인했다. Google 교환은 대체했으므로 실제 Google 통과는 0이다. [증거](../quality/reports/w12-c2-google-web-auth-check-2026-11-09.json). W12-C2 전체는 진행 중이다. 다음은 W12-C2b의 Google 지원 이메일/클라이언트·Supabase 제공자·Vercel 팀 접근/HTTPS 수락과 독립적인 W12-D·W27-C다. Google Cloud 차곡찬 프로젝트와 브랜드 이름을 준비했으며 지원 주소는 입력 대기다. Vercel 팀 접근은 공급자 승인 대기다. Docker 소켓 장애는 DB 파일을 보존해 복구했으며 로컬 Supabase가 loopback에서 실행된다. 아래 이전 미완료 목록은 각 기록 시점의 상태다.

2026-11-09 재개: W27-B의 Node 24.22.1 보안 하한·Next 16.4.5·webpack/정책 JSON 번들·배포 host/PORT를 구현·검증했다. unit 206·build·격리 보안 HTTP 10·audit 근거는 [보고서](../quality/reports/w27-b-runtime-security-check-2026-11-09.json). 사용자 후속 결정은 개인 운영·무료 우선·도메인 없음·계정 보유·초기 Google 로그인만이다. 스테이징 DB 53개 SQL을 새 환경에 적용했으며 RLS 18/18·직접 DML 권한 0·위험 함수 소유자/고정 search_path 누락 0을 확인했다. 실제 로그인·탈퇴 UI/분산 제한·원장/복원·제품 수락·공개 배포는 남아 있다. 다음은 W12-C2다. 아래 미정 입력·24시간 일정은 당시 기록이다.

2026-11-03 W27-A: 사용자가 웹앱 출시 전환을 확정했다. PC·모바일 브라우저의 반응형 웹앱·PWA 선택 설치로 변경하고 W23/W24 스토어 순서를 사용자 재요청 전까지 해제했다. 서버/DB·메일·제한·백업/원장을 공식 자료로 재조사했으며 Vercel + Supabase를 우선 검증 후보로 권고했다. 운영/지원/도메인/월 상한/공급자·서비스 개설·과금·배포는 미정/미실행이다. 다음은 W27-B 배포 Node/실행 호환성과 W12-C/D, W14·W27-C, W13/W15→W17이다. 문서 완료와 실제 인증/기능/공개 수락을 구분한다. [ADR-0010](../decisions/ADR-0010-webapp-release.md) · [조사](../webapp-infrastructure-research-2026-11-03.md) · [증거](../quality/reports/w27-a-webapp-transition-check-2026-11-03.json). 아래 10-29 W22-D의 조건부 결론과 예전 스토어 순서는 당시 기록이다.

2026-10-29 W22-D: 사용자의 조건부 웹 전용 출시 질문을 검토했다. Next.js 웹/API·Supabase 구조 재사용, 실제 인증·운영 DB·배포/삭제 스케줄·백업/복원·공개 페이지 준비를 정리하고 Tally/Linear/Plausible의 당사자 회고와 공식 운영/가격 자료를 확인했다. 로컬 HTTP 3·읽기 전용 DB 카탈로그(17.11·53 migrations·18/18 RLS forced·테이블 직접 DML 0)·선별 unit 46·문서 정적 검사 통과. [검토](../web-only-launch-review.md) · [증거](../quality/reports/w22-d-web-launch-assessment-2026-10-29.json). 문서 검토 완료이며 웹 전용 전환 결정·기능·정책·기존 플랫폼 순서·공개 수락 상태는 변경하지 않았다. 개발의 다음 작업은 여전히 W12-C/D·W14·W13/W15·W17이다.

2026-10-26 W25-E: 사용자 화면 주석 4건의 칩 삭제 여백·태그/입력칸 공통 12px 간격·메모/자동 정보의 배지 정렬을 보완했다. 작성·수정의 공통 TagInput을 사용하고 CSS 삭제 영역은 44×44px을 유지한다. lint/typecheck·unit 199·산출물·build와 Codex 소스 검토를 통과했다. 브라우저 주소 접근 정책 차단으로 실제 렌더링·조작 영역 실측은 미실행이다. W15의 TC-PRAISE-TAG-003·TC-UX-001 수락 상태는 유지한다. [증거](../quality/reports/w25-e-praise-spacing-check-2026-10-26.json). 다음 개발은 기존 W12-C2·W14·W15 기준을 따른다.

2026-10-26 W12-C1: 활성 Auth 세션의 current/all 로그아웃 서버 API를 구현했다. 사용자 JWT/Auth·DB 현재 문맥·CSRF/scope·쿠키 제거·실패 보존을 확인했다. unit 199(신규 11)·새 로컬 Auth 사용자 2명/발급 세션 4개의 통합 6·production HTTP 10·build 통과. 기존 제품 행·Auth 사용자/세션 보존과 검사 데이터 정리도 통과했다. [증거](../quality/reports/w12-c1-logout-check-2026-10-26.json). 실제 로그인/가입·갱신 경합·로그아웃 UI·재인증/탈퇴·운영/분산 제한·최종 수락은 미완료다. 다음 W12-C2는 Google/OTP·PKCE/공유 제한·갱신 경합과 UI를 연결하되 외부 개설/과금은 미정 입력을 임의 확정하지 않는다.

W26 원격 완료: [PR #16](https://github.com/nemo9nemo/chagokchan/pull/16) 병합, 기능 소스 bc9f129·main 47dd621·[main quality 통과](https://github.com/nemo9nemo/chagokchan/actions/runs/40298227279). 실제 브라우저/운영 부하 수락은 별도다.

2026-10-26 W26-A 로컬 성능 개선: 소유자 일괄 개요 RPC/API·카드 HTTP N+1 제거·현재 회차 우선 표시·과거 회차 비동기/경합 처리·개발 GET 워밍업을 추가했다. 기존 SQL은 보존하고 새 SQL 1개만 적용(총 53). unit 188·DB 406·실제 Auth A/B/C 통합 6·build·production 보안 HTTP 7 통과. 기존 판 1개·준비된 로컬 경로 8회 중앙값은 카드 165→77.3ms, 현재 판 준비 175→98.1ms이며 실제 브라우저 페인트/운영 부하 수치가 아니다. computer-use 앱 제어 승인 시간 초과로 브라우저 확인은 미실행. [증거](../quality/reports/w26-board-loading-check-2026-10-26.json). 다음은 외부 제공자 설정과 독립적인 W12-C 로그아웃 서버 경계부터 진행한다. 개발 무로그인은 유지한다.

W15-A 원격 근거: [PR #15](https://github.com/nemo9nemo/chagokchan/pull/15), 기능 소스 `43920a2`, [필수 quality 통과](https://github.com/nemo9nemo/chagokchan/actions/runs/39423060892). 최종 PR 검사·병합 상태는 GitHub 기록을 따른다.

2026-10-20 W15-A 보안·완료 여부 점검: 공개 출시 미완료를 확인했다. Next.js 16.4.0의 공식 보안 권고를 확인해 16.4.2로 교체하고, 누락된 요청별 nonce CSP·no-referrer·운영 HSTS·기기 권한 헤더 및 CI 의존성/HTTP 검사를 추가했다. unit 175·DB 390·로컬 세션 5·태그 HTTP 17·production HTTP 헤더 7·build 통과. Git 비밀 패턴 검사와 실제 DB 권한 카탈로그도 점검했다. TC-WEB-001/002·분산 제한/CAPTCHA·실제 로그인/로그아웃/탈퇴·운영/실기기/복원/부하 수락은 미완료다. W15는 부분 진행이며 다음은 W14 입력과 병행한 W12-C다. [보고서](../quality/reports/security-completion-audit-2026-10-20.md). 과거의 단위 검사 159·DB 350 수치와 현재 175·390을 구분한다.

W25 원격 완료 증거: [PR #13](https://github.com/nemo9nemo/chagokchan/pull/13) 병합(기능 커밋 2757d45, 기능 병합 fd57bed), PR 및 [main CI](https://github.com/nemo9nemo/chagokchan/actions/runs/39397395230) 통과. W25-A~D의 로컬 구현·검사 완료와 W15 수락 대기를 구분한다. REQ-003의 실행 문구·TC 연결과 이 완료 기록은 후속 문서 커밋에 동기화한다.

2026-10-20 W25 구현: 사용자 직접 #태그·공백 칩 확정·여러 태그 작성/수정/삭제를 연결했다. 새 SQL 2개만 적용해 총 52개이며 기존 데이터·태그·요청 해시를 보존했다. unit 170·DB 390·태그 API 17·실제 로컬 Auth RPC 7(동시 요청·다른 사용자·세션 폐기)·브라우저 11항목 통과. 최종 check·UI 보완 뒤 build까지 통과했다. PR 필수 CI·병합의 실제 상태는 GitHub 기록을 따른다. 실제 OS IME·VoiceOver/TalkBack·브라우저 장애 재시도는 W15 TC-PRAISE-TAG-003 미실행이다. [검사](../quality/reports/w25-custom-tags-check-2026-10-20.json). W20/W25의 과거 단일 태그 기획과 현재 배열 실행본을 구분한다.

현재 인계(2026-10-19): W12-A는 PR #10 병합(main b896e14) 완료. W12-B의 명시적 성인 확인·원자적 가입·Auth 상태 RPC/API도 구현·검증했다. 새 SQL 2개만 로컬 적용해 총 50개이며 기존 SQL 파일·데이터는 보존했다. unit 159·DB 350·로컬 가입 10·가입 HTTP 24·세션 회귀 5·빌드 통과. 실제 Google/OTP·가입 UI·갱신/로그아웃·재인증/탈퇴·운영 정리·전체 수락·배포는 미완료다. 다음은 W14 운영/제공자 입력을 확인하며 W12-C를 진행한다. 운영 형태·지원·도메인·월 상한·개발자 계정은 모두 미정. 출시가 주목표, 수익화는 부차 목표이며 Codex가 직접 리뷰·PR·필수 CI·병합까지 진행한다. [진행표](backlog.md) · [W12-B](../quality/reports/w12-b-registration-check-2026-10-19.json). W06 미적용 초안과 현재 적용본을 구분한다.


기준일: 2026-10-08. 사용자가 Git 연결 후 Codex의 프로젝트에서 남은 작업을 이어가기로 했다. 이 문서는 확인한 상태와 다음 절차를 보존한다. 실제 작업 상태의 기준은 [진행표](backlog.md)이며 이후 완료 때 함께 갱신한다.

## 작업 공간과 원격

2026-10-16 W20 완료 인계: W20-A(셀프 칭찬 태그 DB/API)와 W20-B(목업 기반 화면)를 구현·리뷰했다. W20-B는 B01~B07 화면, 1~100알 포도 그래픽, 태그·메모 칭찬 시트, 공유 패널을 담는다. Claude가 샌드박스 밖에서 다음을 통과시켰다: build:check, API 통합 4종, 5개 폭 넘침·44px·양 테마 대비, 저장 실패 시 입력 보존과 같은 키 재시도. TC-UI-MOCKUP-001의 나머지 브라우저 단계(성공 pop, reduced-motion, 생성·초대 흐름, UI06/UI08/UI10 폭)는 W15에서 실행한다. W10-D의 UI09는 아래 2026-10-16 구현 인계 기준으로 진행하며 다음은 Claude의 샌드박스 밖 검사·리뷰다. 연결 API가 초대 오류 세부 사유를 하나로 묶는 한계는 별도 서버 작업으로 남는다. [W20-B 브리프](../plans/W20-B-mockup-ui.md) · [증거](../quality/reports/w20-b-mockup-ui-check-2026-10-15.json)

- 프로젝트 폴더: `C:\Users\love0\nemo9Dev\chagokchan`
- GitHub: [nemo9nemo/chagokchan](https://github.com/nemo9nemo/chagokchan), 공개(public)
- 로컬 기본 브랜치: `main`, 원격: `origin`, 업스트림: `origin/main`
- 인계 작성 전 검증된 로컬·원격 HEAD: `229056f66a1534e479584b626af6e4bcff783076`
- 원격 연결·이력 보존·업스트림·비밀 제외 검사는 [연결 증거](../quality/reports/git-remote-connection-2026-10-08.json)에 기록했다. 이 문서의 커밋도 별도로 업로드한다.
- W16-C GitHub Actions CI 워크플로와 main 브랜치 보호를 적용·검증했다. PR 필수·strict `quality`·관리자 포함·강제 push/삭제 금지; 1인 개발 기준 승인 리뷰 0명. 클라우드 서비스·공개 배포는 미설정이다.

2026-10-08 조회 시 이 폴더는 Codex의 저장된 프로젝트 목록에 없었다. 현재 도구에는 로컬 프로젝트 등록과 이 대화의 작업 경로 변경 기능이 없다. 앱에서 로컬 프로젝트를 추가하고 위 폴더를 기본 폴더로 지정한 뒤 프로젝트 대화에서 이어간다. 프로젝트·대화의 이동 완료로 기록하지 않는다. 폴더가 준비되어 있으므로 해당 폴더를 그대로 사용한다.

프로젝트의 기본 폴더가 새 대화의 작업 경로와 Git·AGENTS.md 탐색 기준이 된다는 설명은 [OpenAI 공식 문서](https://learn.chatgpt.com/docs/projects#use-local-projects-for-folders-and-codebases)를 확인했다. 현재 대화의 기록된 작업 경로는 `C:\Users\love0\Documents\Codex\2026-10-07\new-chat`이다. 이 이전 폴더는 임시 작업 도구에만 사용했다.

## 새 프로젝트 대화에서 읽을 순서

1. [작업 규칙](../../AGENTS.md)
2. 이 인계 문서와 [진행표](backlog.md), [등록부](artifact-register.json)
3. [요구사항](../requirements/mvp-requirements.md), [제품 정책](../../policies/app-policy.json), [개발 정책](../../policies/development-policy.json)
4. [ERD](../data-erd.md), [API 계약](../../contracts/openapi.json), [물리 DB 실행 방법](database-foundation.md)
5. [기능 단위 커밋 규칙](git-workflow.md), [검증 계획](../quality/verification-plan.md)

한국어로 소통하고 이미 정한 요구를 유지한다. 성인 개인 사용자 중심, 만 19세 이상 자기 확인, 목표별 개인판과 선택 공유판의 독립 집계, 연결과 판 권한의 분리가 기준이다. 지인이 내 목표의 공유판에 칭찬을 준다. 차곡찬/Chagokchan은 포도 표현 테마와 독립적이며 테마 교체로 기록·개수·권한을 변경하지 않는다.

개발 중 사용자는 로그인 화면 없이 이용한다. 서버가 준비하는 로컬 A/B/C의 실제 Auth 세션으로 같은 RPC·RLS를 검사한다. JWT를 만들거나 일반 요청에 service role을 사용해 권한을 우회하지 않는다. 실제 Google·이메일 OTP 연동과 제공자 로그인·실사용 검사는 W12/W13, 오픈 준비 시점에 진행하며 공개 전 필수다. 로컬 세션 검사로 실제 로그인 완료를 대체하지 않는다.

## 확인한 완료 범위

| 작업 | 상태 | 근거 |
| --- | --- | --- |
| W00~W03 | DONE | 작업 공간 이전·요구·정책·논리 설계·개발 무로그인 정책 |
| W04 | DONE | 앱 기반·로컬 DB·소스 27개·빌드·loopback HTTP. [증거](../quality/reports/foundation-check-2026-10-08.json) |
| W05 | DONE | 18테이블·38FK·68인덱스·RLS·합성 A/B/C. 물리 DB 51개·소스 단위 32개·빌드. [증거](../quality/reports/physical-database-check-2026-10-08.json) |
| W06 | DONE | **W06-A~D2 완료**. 전체 DB 213/213·RPC 162/162, D1 세션 통합 4/4·D2 세션/Auth Admin 통합 6/6. 외부 원장·BFF/API·실제 로그인·제품 수락은 미완료. [D1 증거](../quality/reports/w06-d1-news-and-purge-check-2026-10-08.json), [D2 증거](../quality/reports/w06-d2-account-deletion-check-2026-10-08.json) |
| W07 | DONE | local Auth session·GET /me·CSRF/Origin/JSON/32KB guard 기반 구현. A/B/C 통합·보안 단위·배포 빌드 경계 검사 완료 |
| W08 | DONE | W08-A/B1/B2/C API와 W08-D 기본 UI 완료. unit 82/82·build-check·조회 전용 브라우저 smoke 통과. 실제 UI mutation submit E2E·제품 수락은 미실행으로 남김. [W08-D 증거](../quality/reports/w08-d-goal-record-ui-check-2026-10-08.json) |
| W09 | DONE | W09-A~C 연결 API·판 권한/칭찬 API·UI06~UI08 완료. 공유판 디렉터리 013 pgTAP 5/5·실제 Auth 공유 RPC 8/8·A/B/C board API 각 14/14·unit 100/100·전체 DB 252/252. 다음 W10 소식/삭제·정리 |
| W10 | IN_PROGRESS | W10-A/B/D 완료(2026-10-16 W10-D UI09 소식·보낸 칭찬 화면 구현·리뷰·브라우저 확인). 남은 W10-C 계정 탈퇴 재인증은 W12/W13으로 유예한다. [W10-D 브리프](../plans/W10-D-news-sent-ui.md) |
| W11 | DONE | 2026-10-13 로컬 구현·검사 범위로 마감했다. W11-A·B1 완료. W11-B2에서 로컬 Supabase에 49개 마이그레이션 적용·합성 A 세션 API 15/15를 확인하고, 6개 콘텐츠 폭에서 목표 목록·상세·연결·받은 공유판·휴지통 30/30 화면을 검사했다. 작은 폭 넘침을 제거하고 앱 조작 영역을 45px로 보완했다. W11-C PWA 매니페스트·정적 캐시·오프라인 단위 검증도 통과했다. 실기기 확대·VoiceOver/TalkBack·터치 TC-WEB-006, A/B 계정 전환·실제 오프라인 TC-CACHE-001은 not_run 그대로 W15로 이관했다. [모바일 검사](../quality/reports/w11-b2-mobile-emulation-check-2026-10-09.json) · [W11-C 증거](../quality/reports/w11-c-pwa-cache-check-2026-10-08.json) · [기존 W11-B2 증거](../quality/reports/w11-b2-small-screen-contrast-check-2026-10-08.json) |
| W12/W13 | DEFERRED | 오픈 준비 시 실제 로그인 구현·검증 |
| W14/W15 | TODO | 운영 입력·별도 스테이징·통합/보안/복원/부하 |
| W16-A/W16-B | DONE | 기능별 로컬 커밋·원격 이력 업로드 |
| W16-C | DONE | `.github/workflows/ci.yml` lint/type/unit/artifact/build 검증. 로컬 check 115/115, 원격 run `37783463500`·`37783959708`의 `quality`와 build 통과. main PR·strict `quality`·관리자 보호·강제 push/삭제 금지를 적용하고 API로 재확인. [검사 증거](../quality/reports/w16-c-ci-check-2026-10-08.json) |
| W17 | TODO | 공개 배포·관찰 |

화면은 준비 화면이다. W07-A/B에서 GET /api/v1/me, 개발용 GET /api/v1/auth/csrf와 변경 요청 guard 기반을 구현했고, W08-A에서 목표 생성·상세·설명 수정 API를 연결했다. W08-A는 unit 8/8, A/B/C 비파괴 API 각 3/3, 전체 check 61/61, build:check 통과다. 실제 mutation의 route→DB 성공 통합 검사는 아직 하지 않았고 기존 DB RPC 검증은 W06 결과를 유지한다. 배포 CSRF flow/session binding 및 실제 Google/OTP 로그인은 W12/W13에서 검증한다. 36개 제품 수락 TC는 계속 미실행이다.

## 현재 런타임과 DB

Node `24.19.0`, pnpm `11.19.0`, Next `16.4.2`(2026-10-20 보안 패치), React `19.3.0`, TypeScript `5.9.3`, Biome `2.5.15`, Supabase CLI `2.120.0`, SDK `2.117.3`를 고정했다. PATH 기본 Node는 `22.14.0`이라 그대로 쓰면 환경 검사가 실패한다. 저장소의 `scripts/project.ps1 -Task ...`가 고정 Node를 선택한다. [환경 실행 방법](runtime-setup.md)을 따른다.

Docker 엔진 `29.1.3`, 실제 로컬 PostgreSQL `17.11`이다. 프로젝트 서비스 7개를 사용한다. DB 컨테이너는 `supabase_db_chagokchan`, API 게이트웨이는 `supabase_kong_chagokchan`이다. API 54321·DB 54322·Studio 54323·메일함 54324는 127.0.0.1에 바인딩한다. 프로젝트의 loopback 프록시를 포함한 `db:start` 실행 경로를 유지한다.

적용 완료 SQL은 `20261008013000_product_schema.sql`, W06-A `20261008020500`~`20261008020900`, W06-B1 `20261008021000`~`20261008021300`, W06-B2 `20261008021400`~`20261008021700`, W06-C1 `20261008021800`~`20261008022100`, W06-C2 `20261008022200`~`20261008022900`, C1 페이지 보완 `20261008023000`, W06-D1 `20261008023100`~`20261008023400`, W06-D2 `20261008023500`~`20261008024200`, W08 API 보완 `20261008024300`~`20261008024600`, W09-B peer moderation `20261008024700`, W09-C shared-board directory `20261008024800`이다. **적용한 SQL은 수정하지 않는다.** Auth 테이블은 Supabase 관리 영역이고 스키마 변경은 하지 않는다. 기존 합성 계정·앱 데이터를 자동으로 초기화하거나 삭제 작업 중인 계정을 재활성화하지 않는다.

`.env.development.local`, `private-data/local-fixtures.json`은 현재 폴더에 존재하며 Git에서 제외한다. 인증 값은 읽어 출력하거나 문서·로그에 기록하지 않는다. 로컬 fixture 파일은 현재 사용자와 SYSTEM만 접근하도록 제한했다. `db:seed`는 명시적으로 준비하며 재실행 시 기존 제품 데이터를 덮어쓰지 않는다. 서버 실행·빌드에서 자동 seed를 하지 않는다.

원격 첫 업로드는 GitHub CLI의 기존 인증을 프로세스 한정 credential helper로 사용했다. 글로벌 Git 설정은 바꾸지 않았다. 후속 push가 로컬 인증 설정 때문에 실패하면 `gh auth status`로 상태를 확인하고 토큰을 출력하지 않는 GitHub CLI credential helper를 사용한다. 강제 push로 원격 이력을 덮어쓰지 않는다.

## W06-A~W06-D2와 W07-A/B 완료 범위

`tmp/w06-draft/source/`와 `tmp/w06-draft/manifest.json`은 초안 복사 당시 상태를 보존하는 Git 제외 자료다. manifest의 `draft_unapplied_untested`는 복사 당시 사실이며 현재 적용 상태가 아니다. 기능 소스는 저장소의 정식 경로에서 후속 검토·수정했다.

| 초안에서 시작한 정식 산출물 | 현재 상태 |
| --- | --- |
| `supabase/migrations/20261008020500_session_rpc_boundary.sql` | 적용. NOLOGIN 역할·현재 Auth 세션/앱 계정 확인·본인 get_me·참조 종류/정체성 트리거 |
| `supabase/migrations/20261008020600_grant_auth_schema_usage.sql` | 적용 이력 보존. 프로젝트 마이그레이션 역할은 관리 `auth` 스키마 사용 권한을 부여할 수 없어 실효 권한을 만들지 못했음 |
| `supabase/migrations/20261008020700_isolate_auth_session_reader.sql` | 적용. Auth 메타데이터 전용 비로그인 역할과 고정 경로 세션 함수 추가 |
| `supabase/migrations/20261008020800_revoke_auth_columns_from_guard.sql` | 적용. 앱 상태 guard의 불필요한 Auth 열 권한 회수 |
| `supabase/migrations/20261008020900_revoke_auth_schema_from_guard.sql` | 적용. 다른 마이그레이션 소유권 구성에서도 앱 상태 guard가 Auth 스키마에 접근하지 않도록 회수 |
| `supabase/tests/001_physical_integrity.test.sql`, `supabase/tests/002_rpc_boundary.test.sql` | 물리 회귀 51/51·W06-A 경계 21/21 통과 |
| `scripts/test-local-rpc.mjs` | Auth가 발급한 A/B/C 세션, 최소 본인 응답, 직접 접근/세션 폐기/계정 상태, 관리 스키마 비노출과 정리 27/27 통과 |
| `supabase/migrations/20261008021000_goal_rpc.sql`~`20261008021300_receipt_retry_lock_privilege.sql` | 적용. 목표·개인판·명시 공유 프로필 원자 생성, 상세 조회, revision 수정·완료/보관/재개, 중복 영수증·사용자별 상한 경합 |
| `supabase/tests/003_business_rpc.test.sql`·`scripts/test-local-goal-rpc.mjs` | 권한/RLS 18/18·실제 발급 소유자/타인 세션 목표 통합·10개 중복 병렬·20개 상한 경합 12/12. 앱 fixture 보존·probe 계정/세션 정리 |
| `supabase/migrations/20261008021400_personal_praise_cycle_rpcs.sql`~`20261008021700_notification_conflict_select_policy.sql` | 적용. 개인 칭찬·메모 수정/취소·회차 snapshot·집계·완성 알림·쿼터와 ON CONFLICT 충돌 키에 필요한 수신자 한정 SELECT RLS. 앞서 적용된 migration은 수정하지 않음 |
| `supabase/tests/004_business_rpc_praise.test.sql`·`scripts/test-local-personal-praise.mjs` | 업무 RPC 권한/RLS 26/26·실제 Auth 발급 소유자/타인 세션 통합 12/12. 회차 경계 병렬 부여·20/분·300/일·실패 롤백·fixture 보존·계정/세션 정리 |
| `supabase/migrations/20261008021800_connection_invite_request_rpcs.sql`~`20261008022100_acceptance_notification_target.sql` | 적용. 해시형 링크/코드 초대·미리보기·요청 멱등성·승인/거절/취소·연결 세대·해제·차단/해제와 200 연결 상한을 구현. 미적용 파일을 수정한 것이 아니라 후속 219/220/221을 순서 적용 |
| `supabase/tests/005_business_rpc_connections.test.sql`·`scripts/test-local-connection-rpc.mjs` | 관계 RPC 권한/RLS 19/19·실제 Auth 발급 세션 통합 13/13. 일회 초대 소비·역방향/동일 초대 병렬 요청·상한 200 경합·블록·재연결·기존 fixture 보존·합성 계정/세션 정리 |
| C1 페이지 보완 `supabase/migrations/20261008023000_connection_list_cursor_boundary_fix.sql` | 네 관계 목록이 lookahead 행을 건너뛰지 않고 마지막 반환 행 뒤부터 이어지도록 고쳤다. pgTAP 20/20·전체 DB 161/161·RPC 110/110·실제 Auth 발급 세션 통합 13/13. 1/50행 페이지 탐색에서 초대·요청·연결·차단 ID의 중복/누락 없음. [증거](../quality/reports/w06-c1-cursor-pagination-check-2026-10-08.json) |
| `supabase/migrations/20261008022200_shared_board_access_and_peer_praise.sql`~`supabase/migrations/20261008022900_shared_list_cursor_boundary_fix.sql` | 적용. owner grant/revoke·관계 세대 검증·역할별 safe projection·공유 칭찬/영수증/회차/알림·판/일일/분당 quota·50명 상한·revoke/disconnect/block 경합을 구현. cursor 인코딩 줄바꿈과 공유 목록 경계를 후속 migration으로 수정 |
| `supabase/tests/006_business_rpc_shared_board.test.sql`·`scripts/test-local-shared-board-rpc.mjs` | 공유판 pgTAP 25/25·실제 Auth 발급 세션 통합 6/6. grant/projection·독립 집계·멱등/롤백·상한 경합·권한 회수 경합·재연결 시 재 grant 확인, 기존 fixture 보존·probe 세션/계정 정리 |
| W06-D1 `20261008023100`~`20261008023400`, `supabase/tests/007_business_rpc_lifecycle.test.sql`, `scripts/test-local-lifecycle-rpc.mjs` | 적용. 수신자 최소 소식 목록/읽음·마지막 반환행 커서, 연결 해제 뒤 보낸 peer praise, 목표 soft-trash/복구·grant 미복원·만료 후 복구 거절, 전용 worker의 FK 순서 purge를 추가했다. DB 권한 검사 20/20·실제 발급 Auth 세션 통합 4/4, 기존 fixture 보존·probe 정리 통과. purge gate는 독립 삭제 원장이 설정될 때만 열리며 로컬 검사에서만 합성 참조를 사용했다. [증거](../quality/reports/w06-d1-news-and-purge-check-2026-10-08.json) |
| W06-D2 `20261008023500`~`20261008024200`, `supabase/tests/008_business_rpc_account_deletion.test.sql`, `scripts/test-local-account-deletion.mjs` | 적용. 현재 발급 세션의 10분 reauth를 한번 소비하고 deleting/요청을 원자 처리한다. worker는 원장 reference로 재시도를 고정하며 작성자 탈퇴에서 다른 판의 유효 칭찬 이벤트를 보존하고 actor·본문·날짜·receipt 입력을 제거한다. 수신자 탈퇴는 목표/받은 칭찬/소식/연결/프로필을 정리한다. DB pgTAP 32/32·발급 Auth 세션/Auth Admin 통합 6/6, 강제 실패 전체 rollback·Auth 삭제 checkpoint 재시도·UUID 재가입 차단·기존 fixture 보존 통과. 외부 원장 미설정으로 gate는 기본 차단, 로컬에서만 합성 reference로 동작을 검증했다. [증거](../quality/reports/w06-d2-account-deletion-check-2026-10-08.json) |
| W07-A `src/server/local-user-session.mjs`, `src/app/api/v1/me/route.ts`, `scripts/test-local-me-api.mjs` | 구현. 서버 환경 actor만 허용하고 private fixture로 실제 Auth 세션을 발급·검증한 뒤 `get_me` RPC/RLS를 호출한다. OpenAPI Me allowlist·no-store·request ID를 적용하고 client actor/Authorization 입력은 무시한다. local API integration은 A/B/C 각각 5개 확인 통과. [증거](../quality/reports/w07-a-local-me-api-check-2026-10-08.json) |
| W07-B `src/server/api-security.mjs`, `src/app/api/v1/auth/csrf/route.ts`, `scripts/api-security.test.mjs` | 구현. 로컬 전용 signed CSRF 이중 제출과 HttpOnly/SameSite 쿠키 발급, Origin·Fetch Metadata·JSON object·실제 32KB body guard를 제공한다. deployed mode는 CSRF secret 32바이트 이상을 요구하고 local manifest/key를 거절한다. 보안 unit 14/14·A/B/C CSRF API 확인 통과. 배포 session-bound flow는 W12로 유예. [증거](../quality/reports/w07-b-api-security-check-2026-10-08.json) |
| W08-A `src/server/goal-api.mjs`, `src/app/api/v1/goals/`, `scripts/goal-api.test.mjs`, `scripts/test-local-goal-api.mjs` | 구현. create/get/update goal RPC 연결, 입력·응답 allowlist, 멱등 키·CSRF·no-store를 적용했다. 단위 8/8, 실제 A/B/C 세션으로 비소유 404·malformed ID·CSRF 거절 각 3/3. API handler의 실제 성공 DB 쓰기/수정은 미실행이며 검사 중 DB 쓰기가 없었다. [증거](../quality/reports/w08-a-goal-api-check-2026-10-08.json) |

당시 인계의 다음 작업은 W08-B2였으며 현재 W08-B2는 완료됐다. 이어서 진행표의 W08-C 개인 칭찬 생성·수정·취소 및 회차 API를 구현한다. 새 변경 route는 `validateMutationRequest`를 업무 검증 전에 사용한다. 배포 session-bound auth/CSRF flow는 사용자 결정에 따라 W12에서 진행한다.

Auth 관리 테이블은 RLS가 켜져 있고 앱 정책이 없다. 그 때문에 전용 reader만 `BYPASSRLS`를 가지며 조회 가능한 Auth 열을 제한했다. 이 역할은 `NOLOGIN`, 제품 테이블 권한 없음, API 역할이 assume 불가이고, 고정 `search_path`를 가진 세션 검사 함수만 소유한다. 결정 근거와 제한은 [ADR-0005](../decisions/ADR-0005-local-auth-session-reader.md)에 있다. 일반 get_me 호출은 publishable key와 실제 발급된 사용자 세션을 사용한다. 관리 API 키는 검사용 임시 계정 생성·삭제에만 쓴다.

1. W06 전체 DB 213/213·RPC 162/162, W06-D1 발급 세션 통합 4/4·W06-D2 발급 세션/Auth Admin 통합 6/6을 통과했다. 기존 fixture 보존·probe 계정/세션 정리도 통과했다. 실제 Google/OTP 로그인과 BFF/API는 실행하지 않았다.
2. W07-A/B 기반과 W08-A/B1/B2 목표 생성·조회·수정·상태·판·회차 API를 구현했다. 다음은 W08-C 개인 칭찬 API와 W08-D 화면이며 실제 Google/OTP 로그인을 W12/W13까지 미룬다.
3. `OPS-INPUT-02` 독립 삭제 원장 저장소는 미설정이다. 이를 구성하기 전 스테이징/운영 purge 및 계정 erasure worker gate는 닫아 둔다.

## 프로젝트에서 사용할 재개 메시지

## 2026-10-08 이어서 진행한 W08

기존 W08 인계 초안은 당시 W08-A까지만 실제 완료라고 구분했으며, 미적용 W06 초안은 적용 이력으로 간주하지 않았다. 이번 작업은 새 순서형 목표 목록인 W08-B1을 추가로 구현했다. 마이그레이션 `20261008024300`을 로컬 DB에 적용한 뒤 PostgreSQL base64 줄바꿈 문제를 발견해 적용 SQL은 수정하지 않고 후속 `20261008024400`으로 cursor 인코딩을 보완했다.

`list_goals`는 실제 Auth 세션의 소유자만 볼 수 있고 삭제되지 않은 목표 요약 allowlist만 반환한다. 기본 20·최대 50개, created_at/ID 역순 keyset 페이지, status 필터에 묶인 cursor를 사용한다. GET `/api/v1/goals`와 OpenAPI·TC-API-004를 연결하고 전체 DB 222/222, RPC 경계/업무 171/171, `009_business_rpc_goal_list.test.sql` 9/9, 실제 로컬 Auth 세션 페이지/권한 통합 5/5, A/B/C API 각 3/3을 통과했다. 전체 unit/build/산출물 확인도 커밋 시점에 기록한다. 검사는 synthetic probe를 사용하고 기존 fixture 데이터는 보존했다. [W08-B1 검사 증거](../quality/reports/w08-b1-goal-list-check-2026-10-08.json)

해당 W08-B1 시점에는 W08-B2·W08-C·W08-D가 남아 있었다. 목표 상태 전이·판 설정·회차 API를 추가한 현재 결과는 아래 후속 기록을 따른다.

## W08-B2 후속 완료 기록

`20261008024500_bunch_list_rpc.sql`을 순서대로 로컬 DB에 적용했다. `list_bunches`는 본인 판 또는 현재 유효한 공유판 구성원에게만 판 소속 회차 요약을 반환하며, cycle_no/ID keyset cursor는 board ID에 결합된다. cursor 형식 오류·다른 판 cursor·직접 table read를 거절한다. 적용 migration은 수정하지 않는다.

완료·보관·재개 POST, 판 설정 PATCH, 회차 목록 GET route를 기존 `complete_goal`/`archive_goal`/`resume_goal`/`update_board`와 새 `list_bunches` RPC에 연결했다. pgTAP 9/9·전체 DB 231/231·RPC 180/180·실제 Auth 세션 lifecycle/history 통합 6/6·A/B/C API 각 8/8·unit 69/69·build:check가 통과했다. probe 사용자/세션 정리 및 기존 fixture 데이터 보존을 확인했다. 최종 `check`와 소스 해시는 [검사 증거](../quality/reports/w08-b2-goal-lifecycle-api-check-2026-10-08.json)에 기록한다.

당시 W08-A/B1/B2가 완료됐고 W08-C 개인 칭찬 API와 W08-D 화면이 남아 있었다. 이후 결과는 아래 W08-C/D 후속 기록을 따른다. 실제 Google/OTP 로그인과 제품 수락 TC는 별도 단계에 둔다.

## W08-C 후속 완료 기록

칭찬 API는 GET/POST `/api/v1/boards/{board_id}/praises`, PATCH `/api/v1/praises/{praise_id}`, POST `/api/v1/praises/{praise_id}/cancel`이다. 요청은 공통 CSRF/Origin/JSON 검사를 먼저 거치고 개인 메모·실천일 입력 및 응답 allowlist를 적용한다. 조회는 owner/contributor projection을 구분해 개인정보와 moderation state를 한정한다. 개인판 생성·수정·취소는 기존 업무 RPC를 사용하며 shared peer create·hide·unhide·exclude는 W09 범위로 둔다.

기존 `create_praise`가 id/replayed만 반환해 API 계약의 bunch_id를 채우지 못하므로 기존 적용 migration을 수정하지 않고 `20261008024600_personal_praise_result_rpc.sql`에 wrapper를 추가했다. 기존 트랜잭션을 호출한 뒤 같은 인증 actor·board·self praise 행에서 정확한 bunch_id를 조회해 응답한다. 새 pgTAP 6/6·전체 DB 237/237·RPC 186/186, 실제 Auth session probe 3/3, A/B/C API 각 10/10, unit 79/79, build:check 통과. probe 계정·세션 정리와 기존 fixture 보존을 확인했다. 세부 명령·source hashes는 [W08-C 검사 증거](../quality/reports/w08-c-personal-praise-api-check-2026-10-08.json)에 있다.

이 문단은 W08-C 완료 당시의 다음 작업 기록이다. 이후 W08-D 기본 화면은 아래 후속 기록을 따른다. 공유 칭찬 생성 및 숨김/제외 UI는 W09가 연결될 때 진행한다.

## W08-D 목표·개인 기록 기본 UI 후속 기록

UI02~UI05 기본 화면을 `src/app/client-app.tsx`에 구현했다. 목표 목록·생성·설명 수정, 개인/공유판 회차 목표 설정, 완료·보관·재개, 현재/과거 회차 조회, 개인 칭찬 생성·수정·취소, 받은 공유 칭찬 읽기를 서버 API에 연결했다. 개인/공유판의 개수와 기록은 화면에서도 분리한다. 공유 칭찬 생성·숨김·제외 UI는 W09 이후다.

응답 성공 전에 진행 개수를 바꾸지 않는다. 네트워크/서버에서 결과를 확인할 수 없으면 입력 본문과 Idempotency-Key를 보존해 같은 요청으로 재확인한다. 첫 회차가 아직 생성되지 않은 목표도 개인 칭찬을 입력할 수 있도록 폼을 노출하고, 첫 성공 뒤 서버가 반환한 bunch ID로 새 회차를 읽는다. 로컬 Auth A 세션 브라우저 smoke에서 목표 목록·상세·회차/기록 조회, 개인/받은 칭찬 전환, 빈 회차 폼, 선택 공유판 입력, 목표 설정 폼을 확인했다. 제품 fixture 변경 제출은 수행하지 않았다.

`check`의 unit 82/82, Biome, typecheck, 정적 산출물 검사 및 `build:check`가 통과했다. `TC-UI-003`은 읽기 전용 화면 smoke 범위로만 통과 처리한다. 실제 UI submit→성공 화면·네트워크 불확실 재시도 E2E, 제품 수락·기기/접근성 검사는 미실행이다. 성공 submit 경계는 W08-C 실제 Auth/RPC 검사, 재사용 멱등 키는 W08-D unit 검사로 별도 근거가 있다. [W08-D 검사 증거](../quality/reports/w08-d-goal-record-ui-check-2026-10-08.json)

다음 작업은 W09 연결·판 권한·공유 칭찬이다. 실제 UI mutation submit E2E, 제품 수락 TC, 기기/접근성 검사는 W08-D 읽기 smoke의 근거에 포함하지 않았다.

## W09-A 연결·초대·요청·차단 API 후속 완료 기록

14개 HTTP method endpoint를 기존 W06-C1 Auth-scoped RPC에 연결했다: 본인의 연결·초대·요청·차단 목록, 일회 초대 발급/미리보기/폐기, 초대 요청 생성/수락/거절/철회, 연결 해제, 차단/해제. 목록은 최소 프로필·상태 필드만 allowlist하고, 초대 비밀은 1회 발급 응답에만 반환한다. mutation은 동일 출처·CSRF·JSON 본문 guard 뒤 고정 RPC 인자를 전달한다. 연결 수락은 공유판 권한 부여를 자동으로 만들지 않는다.

`scripts/connection-api.test.mjs` unit 8/8과 `scripts/project.ps1 -Task api:connection-test` A/B/C 각각 12/12가 통과했다. API smoke는 목록 읽기, cursor/query 검증, no-CSRF 차단, malformed 초대/요청/차단 입력, 임의 연결 404/no-store를 확인했으며 제품 fixture 쓰기 0건이다. 관계 RPC의 실제 Auth session 13/13 근거는 W06-C1 보고서를 따른다. 유효 초대 발급·소비/수락을 통한 route→DB 성공 검증은 제품 fixture를 보존하기 위해 실행하지 않았다. 전체 check/build와 SHA-256 source 근거는 [W09-A 검사 증거](../quality/reports/w09-a-connection-api-check-2026-10-08.json)에서 추적한다.

## W09-B 공유 권한·peer 칭찬 API 완료 기록

`GET /api/v1/boards/{board_id}`와 `/members`, `PUT/DELETE /members/{user_id}`를 기존 역할별 보드·멤버 RPC에 연결했다. 판 응답은 owner와 contributor의 필드 allowlist를 분리해 contributor에게 goal ID·비공개 설명·owner 목표 설정을 반환하지 않는다. 공유판 칭찬 생성은 현재 유효한 contributor만 `create_peer_praise`로 연결하고 실천일 입력을 받지 않는다. peer 수신자의 숨김·해제·제외 route는 `hide_peer_praise`, `unhide_peer_praise`, `exclude_peer_praise`로 연결했다. 숨김은 목록 표시만 바꾸고 제외는 같은 트랜잭션에서 회차 유효 개수·완료 상태를 다시 계산한다. 마이그레이션 `20261008024700`은 적용된 SQL의 후속 마이그레이션이며 RLS recipient/peer 조건과 제한된 업데이트 필드를 둔다.

pgTAP W09-B 10/10, 전체 DB 247/247을 통과했다. 실제 Auth 발급 owner/contributor/outsider 세션 기반 공유판 검사는 7/7이며 숨김·해제·제외 재시도, 집계 감소, 부정 역할, grant 상한/연결 회수 경합을 확인했다. 합성 계정·세션 제거 후 제품 fixture와 기존 세션 수를 보존했다. 전체 unit 99/99·A/B/C route 경계 각 12/12·`build:check`도 통과했다. 로컬 API 검사와 경로→RPC unit은 제품 fixture를 변경하지 않는다. 실제 route mutation→DB 성공, 제품 수락 E2E, 실제 Google/OTP 로그인, 기기·접근성은 범위에서 제외했다. [W09-B 검사 증거](../quality/reports/w09-b-shared-board-praise-api-check-2026-10-08.json)

## W09-C 연결·공유 UI06~UI08 완료 기록

UI06 연결 센터에서 초대 발급(비밀은 1회 응답으로 탭 상태에만 보관)·코드/링크 미리보기·요청 수락/거절/철회·연결 해제·차단/해제를 제공한다. fragment 초대 token은 읽은 뒤 주소에서 제거하고, 요청 생성 성공 또는 취소 시 클라이언트 상태를 비운다. UI07은 목표 설정의 공유판별 관리에서 활성 연결만 contributor로 부여/회수하며 연결만으로는 공유되지 않는다는 점과 재연결 뒤 예전 grant가 돌아오지 않는 점을 안내한다. UI08은 현재 grant가 유효한 공유판 목록, 안전한 제목/owner/current bunch projection, 내 peer 칭찬 목록·작성 폼을 제공한다. 개인 기록·상대의 다른 칭찬은 기여자 화면에 추가하지 않는다.

목록 검색 경로 부재를 해소하기 위해 후속 마이그레이션 `20261008024800_list_my_shared_boards_rpc.sql`과 GET `/api/v1/shared-boards`를 추가했다. 현재 Auth actor의 연결 generation·양방향 차단·현재 grant·삭제 goal 상태를 DB에서 재검사하며 50개 cursor page와 contributor allowlist만 반환한다.

검사는 `scripts/project.ps1 -Task db:migrate` 적용 성공, pgTAP 013 5/5·전체 `db:test` 252/252, 발급 Auth 세션 `db:shared-test` 8/8(기존 fixture snapshot·Auth session 수 보존), A/B/C `api:board-test` 각각 14/14(제품 fixture 쓰기 0), 전체 unit 100/100, Biome·typecheck·artifact check·`build:check`로 기록한다. 로컬 UI06 초대 진입은 불량 synthetic token을 사용한 읽기 전용 화면 smoke로 확인했다. 실제 초대 발급·연결 변경·grant/revoke·칭찬 작성을 브라우저로 전송하지 않았다. 제품 수락 E2E, UI mutation 성공/불확실 재시도 E2E, 기기/스크린리더·실제 로그인은 W13/W15에 남긴다. [W09-C 검사 증거](../quality/reports/w09-c-shared-board-ui-check-2026-10-08.json)

W09-C 완료 당시 다음 단계였던 W10에 착수해 W10-A를 완료했다. W11 테마/접근성/PWA, 오픈 준비의 W12 실제 로그인, 공개 전 W13 실제 로그인 검증, W14 운영 입력, W15 제품 수락/기기/복원/부하 검사도 남아 있다.

## W10-A 소식·보낸 peer 칭찬 API 완료 기록

`GET /api/v1/notifications`, `PATCH /api/v1/notifications/{notification_id}`, `GET /api/v1/sent-praises`를 W06-D1의 `list_notifications`, `mark_notification_read`, `list_sent_praises` RPC에 연결했다. 소식은 type·created_at·read_at·허용 target만, 보낸함은 작성자 본인 peer 칭찬의 본문·기록 시각·취소 상태만 반환한다. 목록은 cursor/limit 1~50과 no-store를 적용한다. 읽음 PATCH는 CSRF 검증 뒤 `{read:true}`만 허용하며 반복 실행의 `replayed` 결과를 전달한다.

신규 `TC-API-010` handler unit 7/7, A/B/C 실제 local Auth API 각 11/11, W06-D1 실제 Auth session RPC 회귀 4/4, 전체 DB 252/252를 확인했다. 로컬 API 검사는 제품 fixture를 쓰지 않았고, lifecycle probe cleanup·fixture snapshot 보존을 확인했다. check/build 및 SHA-256은 [W10-A 검사 증거](../quality/reports/w10-a-news-sent-api-check-2026-10-08.json)에 기록한다. 실제 route mutation의 성공 쓰기·UI09 제품 E2E는 미실행이다.

다음은 W10-B 본인 목표 휴지통·복구 API/UI다. 계정 탈퇴 API의 실제 재인증·세션 폐기는 W12/W13에 구현한다.

## W10-B 목표 휴지통·복구 API/UI 완료 기록

기존 적용 migration을 수정하지 않고 `20261008024900_goal_delete_retry_is_idempotent.sql`을 추가했다. 목표가 이미 삭제된 경우 revision 비교보다 먼저 소유자·삭제 상태를 확인해 같은 원래 revision의 재요청을 replay한다. 삭제 시각·30일 purge 기한·revision은 그대로 유지하고, 최초 삭제 때 회수한 공유판 권한은 복구하지 않는다.

DELETE `/api/v1/goals/{goal_id}`, POST `/api/v1/goals/{goal_id}/restore`, GET `/api/v1/trash/goals`를 기존 Auth-scoped 업무 RPC에 연결했다. 목록은 제목·삭제 시각·파기 예정 시각·revision만 cursor로 반환한다. UI10에서 목표 휴지통 이동·목록·복구, 30일 정책과 권한 미복구 안내, 삭제 응답 불확실 시 같은 revision 재시도, 복구 응답 불확실 시 목록 재조회와 revision 갱신을 제공한다.

검사는 신규 `TC-API-011`, handler unit 포함 전체 unit 109/109, 새 pgTAP 014 5/5·전체 DB 257/257, W06-D1 실제 Auth session lifecycle 4/4, A/B/C local Auth trash API 각 11/11(제품 fixture 쓰기 0), 정적 산출물 검사, Biome, typecheck, `build:check`로 기록한다. UI 화면은 로컬 Auth에서 휴지통 navigation·빈 목록·기한 안내를 읽기 전용 smoke로 확인했다. 브라우저의 목표 삭제·복구 submit은 기존 fixture를 바꾸므로 미실행이다. 실제 Google/OTP 로그인·운영 독립 삭제 원장·백업 복원도 통과로 간주하지 않는다. [W10-B 검사 증거](../quality/reports/w10-b-goal-trash-api-ui-check-2026-10-08.json)

W10-A/B 기능은 완료했다. W10-C 계정 탈퇴 HTTP 재인증 orchestration은 사용자의 actual-login schedule에 따라 W12/W13으로 유예한다.

## W11-A 테마 분리 완료 기록

전역 색상 토큰을 의미 중심으로 바꾸고 정원·포도 팔레트를 추가했다. 화면 테마 스위치는 현재 탭 메모리 상태와 `data-theme` 표시에만 연결한다. theme preference는 브라우저 저장소·쿠키·API에 기록하지 않으며 브랜드명·목표·개인/공유 진행 수·권한과 분리된다.

키보드 Space로 테마를 양방향 전환했고 `aria-pressed` 값 변경과 화면 팔레트 변화를 확인했다. 목표 제목 “오늘의 작은 수고”와 개인/공유판 0/20 개수는 동일했다. 서버 로그에 전환 이후 업무 API 쓰기는 없었고 `client-app.tsx`의 `localStorage`·`sessionStorage`·쿠키 참조는 없다. [W11-A 검사 증거](../quality/reports/w11-a-theme-switch-check-2026-10-08.json)

## W11-B1 키보드 이동·비동기 상태·조회 오류 재시도

앱 첫 키보드 Tab에 “본문으로 건너뛰기” 링크를 표시하고 Enter로 목표·기록 영역에 초점을 이동한다. 목표 목록과 연결·공유·휴지통 비동기 화면의 root에 `aria-busy`를 연결하고, 로딩 문구는 status로 안내한다.

로컬 fixture 브라우저에서 키보드 링크의 첫 포커스와 본문 도착 초점을 확인했다. 로컬 Supabase API 게이트웨이만 중단했을 때 연결 GET이 401/503을 반환하고, 화면 접근성 트리에 오류 문구와 “다시 불러오기” 버튼이 나타났다. 게이트웨이 복구 후 버튼을 눌러 다섯 연결 조회가 GET 200으로 복구되고 오류가 사라지는 것을 확인했다. POST/PUT/DELETE 제품 요청은 없었다. 브라우저 AX 출력이 `aria-busy` attribute 자체를 표시하지 않아 네 영역의 source attribute를 별도로 확인하고, 로딩 status는 AX tree에서 확인했다. [W11-B1 검사 증거](../quality/reports/w11-b1-accessibility-recovery-check-2026-10-08.json)

## W11-B2 작은 화면·대비 브라우저 검사

320px·640px 뷰포트에서 목표 목록/상세·연결·받은 공유판·휴지통을 확인했다. 모바일 주요 메뉴를 2열로 바꾸고 네 항목을 모두 보이게 했으며 44px 높이를 확보했다. 초대 버튼은 좁은 화면에서 헤더 아래에 놓이도록 조정했다. 두 테마의 렌더링 글자 대비를 확인해 낮은 보조 문구 색상을 어둡게 했고, 브라우저 측정 대상에는 기준 이하 텍스트가 없었다. [기존 검사 증거](../quality/reports/w11-b2-small-screen-contrast-check-2026-10-08.json)

후속 검사에서는 합성 로컬 fixture를 사용하는 폭 320/345/360/375/412/641px에서 목표 목록·상세·연결·받은 공유판·휴지통 30/30 화면을 확인했다. 로컬 Supabase 49개 마이그레이션 적용과 합성 A 세션 API 15/15 통과 후, 메뉴 이동·빈 상태·가로 넘침·조작부 크기를 확인했다. [후속 검사 증거](../quality/reports/w11-b2-mobile-emulation-check-2026-10-09.json) · [변경 기록](../changes/2026-10-09-w11-b2-mobile-screen-check.md)

이 로컬 브라우저로 실제 200% 확대 조작, VoiceOver/TalkBack, 기기 터치를 실행하지 않았다. 해당 검사는 `TC-WEB-006`으로 `not_run` 상태에 두고 2026-10-13 W15로 이관해 추적한다.

## W11-C PWA 정적 캐시·오프라인 구현

App Router 매니페스트와 180/192/512 PNG 아이콘 경로를 추가했다. 앱 홈 문서는 dynamic·`private, no-store`, 서비스 워커 스크립트는 `no-cache, no-store`로 응답한다. 서비스 워커는 immutable `/_next/static/` 성공 응답과 명시한 아이콘만 100개까지 캐시하고 설치 시 공개 오프라인 안내 문서와 앱 아이콘만 선저장한다. API/RSC/초대/query string/변경 요청은 `respondWith`로 처리하지 않으며 요청 큐나 오프라인 성공 처리는 만들지 않았다. 홈 이동이 오프라인이면 사용자 데이터를 갖지 않는 정적 안내 문서만 제공한다. 화면은 연결 상태를 알리고 전송이 확인되지 않으면 성공으로 처리하지 않는다.

`TC-CACHE-002` 서비스 워커 격리 테스트 6/6, 전체 check 115/115·artifact check·build:check 40 route entries, loopback 매니페스트·서비스 워커·PNG 응답 확인을 통과했다. artifact check는 test case 74개와 local markdown link 488개를 확인했다. `/api/v1/me` 정적 smoke는 503/no-store였으며 응답 본문은 확인하지 않았다. 테스트는 VM 기반 요청/Cache API 모의 검사이며 실기기 PWA 설치, A/B 로그아웃·계정 전환, 실제 오프라인 write는 실행하지 않았다. 그 기기/계정 수락은 `TC-CACHE-001`에서 수행한다. [변경 기록](../changes/2026-10-08-w11-c-pwa-cache.md) · [검사 증거](../quality/reports/w11-c-pwa-cache-check-2026-10-08.json)

## W11 마감과 실기기 검사 이관 (2026-10-13)

W11-A/B/C의 로컬 구현·검사 범위를 완료로 마감했다. 실기기 확대·스크린리더·터치 `TC-WEB-006`과 A→B 계정 전환·기기 오프라인 `TC-CACHE-001`은 지금 환경에서 실행할 수 없다. 로컬 무로그인 모드는 loopback에만 바인딩되어 휴대폰이 접속할 수 없다. 서비스 워커는 production 빌드에서만 등록되는데 그 빌드에서는 가상 로그인이 차단된다. 로그아웃·로그인은 W12 범위다. 사용자 결정으로 두 TC를 `not_run` 상태 그대로 W15로 이관했다. 통과로 기록하지 않는다. 다음 로컬 작업은 W10의 UI09 소식·보낸함 화면이다. [변경 기록](../changes/2026-10-13-w11-close-device-acceptance-to-w15.md)

## 프로젝트에서 사용할 재개 메시지

```text
차곡찬 개발을 이어서 진행해. AGENTS.md와 docs/development/codex-project-handoff.md, 진행표·등록부를 읽고 W06부터 재개해. 개발 중 로그인 화면 없이 이용하고 실제 로그인은 오픈 준비 때 적용한다. 기능별 검증·문서·상태 갱신·작업과 이유가 드러나는 커밋을 함께 진행하고 원격에 반영해.
```


## W10-D 소식·보낸 칭찬 화면 구현 인계 (2026-10-16)

소식 메뉴와 미읽음 점, 받은 소식/보낸 칭찬 전환·커서 목록, 읽음·연결 관리 이동, can_cancel 확인 시트·취소 후 재조회를 구현했다. 응답은 메모리에만 두며 상대 정보·판·개수는 표시하지 않는다. 열어 둔 페이지는 변경 성공 후 다시 조회하고, 늦게 끝난 과거 조회는 순번으로 무시한다. 신규 순수 문구/이동 함수 검사 6개를 포함해 unit 132/132, lint·typecheck·산출물 검사를 통과했다.

W10-D는 2026-10-16 완료했다. Claude가 샌드박스 밖에서 build:check·api:news-test·api:praise-test를 통과시켰다. 브라우저에서는 5개 폭, 읽음 표시, 연결 이동, 취소, 오류 재시도, 더 보기를 합성 응답으로 확인했다(DB 쓰기 없음). [검사 증거](../quality/reports/w10-d-news-sent-ui-check-2026-10-16.json)
# 2026-11-09 웹 출시 재개 후속

Google 웹 BFF/가입·갱신·로그아웃 기반과 재인증 증명 발급은 각각 PR #22/#23으로 main에 반영됐다. 새 Google 재인증·탈퇴 BFF/확인·접수 화면은 [변경 기록](../changes/2026-11-09-google-reauth-deletion-web.md)과 [검사 증거](../quality/reports/w12-d2-deletion-web-check-2026-11-09.json)를 따른다. 실제 로컬 Auth/DB 검사 8개·unit 249·격리 HTTP 15·빌드가 통과했으며 실제 Google·HTTPS·브라우저 삭제 submit/다중 탭·운영 파기는 미실행이다. W12-D2a의 기반 완료와 W12-D2/W12 전체 완료를 구분한다.

스테이징 dsjrqipbakluvdvgxide에는 검토된 SQL 55개를 적용했다. 사용자 계정과 검증 키는 0개다. 기존의 53개 상태 보고서는 해당 당시의 근거다. 현재 원장은 미구성이고 production 프로젝트/배포도 아직 없다. Vercel 팀 접근은 사용자가 승인해 조회가 정상화됐다. 플랜 필드를 연결 응답이 제공하지 않아 무료 플랜은 추가 확인해야 한다. 사용자 의사에 따라 지원 메일은 차곡찬 전용이 아닌 여러 앱 공통 주소로 생성하며 실제 주소 입력 대기다.

다음은 공통 지원 이메일·Google 제공자 설정, 무료 플랜 확인과 HTTPS 스테이징, 실제 인증/브라우저 수락, W14 독립 삭제 원장/worker·복원과 W27-C 공개 정책/지원 페이지다. 로컬 DB 검사의 Docker 장애는 전용 프로세스/WSL 재시작과 일시 소켓 폴더 보존으로 복구했으며 DB 초기화는 하지 않았다.
