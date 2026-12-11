# 개발 순서와 진행표

갱신일: 2026-11-18 / 개발 기준 경로: `C:\Users\love0\nemo9Dev\chagokchan`

이 표가 **작업별 상태의 기준**이다. 완료할 때마다 상태·결과·근거를 갱신하고 사용자에게 표를 보여준다. 설계 작업의 DONE은 문서와 해당 정적 검사의 완료다. DB 적용·앱 기능·실제 로그인 검증은 각각의 구현 행에서 따로 완료한다.

2026-11-03 사용자 결정: **1차 로컬 무로그인 마무리 완료**, **2차는 실제 로그인과 반응형 웹앱 공개**다. PC·모바일 브라우저로 이용하고 PWA 설치는 선택이다. W23/W24 스토어 작업은 사용자 재요청 전까지 범위 밖이다. 수익화는 부차 목표이며 광고·결제를 출시 조건으로 두지 않고 Codex 직접 리뷰·PR·CI·병합까지 진행한다. [ADR-0010](../decisions/ADR-0010-webapp-release.md) · [서버·DB 재조사](../webapp-infrastructure-research-2026-11-03.md) · [실행안](../launch-and-growth-plan.md)

W01~W03의 설계 완료 기준일은 2026-10-08이며 상호 참조 확인은 [이번 산출물 검사](../quality/reports/artifacts-check-2026-10-08-workspace.json)에 기록한다. 설계 완료 후 정책을 바꾸면 해당 검사도 다시 실행한다.

| 상태값 | 의미 |
| --- | --- |
| TODO | 대기. 선행 작업 후 착수 |
| IN_PROGRESS | 진행 중 |
| DONE | 해당 행의 완료 기준과 관련 검사 충족 |
| BLOCKED | 착수했지만 외부 입력·환경 문제가 있어 중단. 원인·해결할 다음 행동 기록 |
| DEFERRED | 사용자 요청에 따라 정해진 후속 시점에 진행 |

| ID | 순서·작업 | 상태 | 선행·시점 | 산출물·완료 기준 | 현재 결과·근거 |
| --- | --- | --- | --- | --- | --- |
| W00 | 개발 작업 공간 지정·산출물 이전 | DONE | 사용자 지정 경로 | 기존 산출물 복사·SHA-256 일치·새 경로 검사 | **이전 완료 2026-10-08**. 복사 파일 해시 일치. [이전 검사](../quality/reports/workspace-transfer-2026-10-08.json) |
| W01 | 사용자 범위·MVP 요구·제품 정책 | DONE | 구현 전 | 요구 ID·수락 기준·권한·상태·집계·삭제 정책 | **설계 완료**. [요구](../requirements/mvp-requirements.md)·[제품 정책](../../policies/app-policy.json) |
| W02 | DB 논리 설계·API·화면·검증 설계 | DONE | W01 | ERD·키/관계·계약·화면·TC 상호 참조 | **설계 완료**. [ERD v0.3](../data-erd.md)·[OpenAPI](../../contracts/openapi.json). SQL·실제 DB는 W05 |
| W03 | 개발 중 무로그인 사용 정책 | DONE | 사용자 결정·W01 | 로컬 가상 사용자·배포 분리·실제 로그인 적용 시점 | **설계 완료**. [개발 정책](../../policies/development-policy.json)·[로컬 개발](local-development.md)·[ADR-0004](../decisions/ADR-0004-local-development-auth.md). 실행 코드는 W07 |
| W04 | 개발 환경·앱 기반·로컬 DB 준비 | DONE | W02, W03. 다음 작업 | 고정 Node/pnpm·package/lock·타입/린트·Supabase 설정. 앱 빌드·DB 기동 재현 | **완료 2026-10-08**. 설치·린트·타입·환경/포트 27/27·빌드·HTTP·PostgreSQL 17.11·Auth/REST·포트 127.0.0.1 확인. [검사 증거](../quality/reports/foundation-check-2026-10-08.json) |
| W05 | DB 물리 설계·마이그레이션·가상 데이터 | DONE | W04 | ERD를 SQL·제약·인덱스로 구현. 빈 로컬 DB 적용·A/B/C 초기 데이터 재현 | **완료 2026-10-08**. 빈 DB 적용·18테이블/ERD 컬럼·A/B/C·DB 51/51·준비 재실행 보존/환경 차단·소스 32/32·빌드. [DB 검사 증거](../quality/reports/physical-database-check-2026-10-08.json) |
| W06 | 업무 RPC·RLS·트랜잭션·DB 검사 | DONE | W05 | 직접 접근 거절·집계·중복·동시성·권한 회수·삭제 상태 검사 통과 | **완료 2026-10-08.** W06-A~D2의 DB RPC·RLS와 삭제 경계를 검증했다. 전체 DB 213/213(물리 51·RPC 경계 21·업무 RPC 141), RPC 전용 162/162, D1 실제 세션 통합 4/4, D2 실제 세션/Auth Admin 통합 6/6. BFF/UI·제품 수락·실제 Google/OTP 로그인·운영 원장은 미완료. [D1 증거](../quality/reports/w06-d1-news-and-purge-check-2026-10-08.json)·[D2 증거](../quality/reports/w06-d2-account-deletion-check-2026-10-08.json) |
| W07 | 서버 API 기반·로컬 사용자 연결 | DONE | W03, W06 | 로그인 화면 없이 A 사용, B/C로 같은 RPC/RLS 검사. 입력·CSRF·응답 제한·배포 차단 검증 | **완료 2026-10-08.** W07-A/B에서 local Auth session·`/me`·CSRF/Origin/JSON/32KB guard 기반을 구현하고 A/B/C API·unit·배포 build 차단을 검증했다. 제품 route는 W08부터 붙인다. 배포 session-bound login은 W12로 유예. [W07-B 검사](../quality/reports/w07-b-api-security-check-2026-10-08.json) |
| W08 | 개인 목표·셀프 칭찬·회차·정리 | DONE | W07 | 목표→개인 칭찬→완성→지난 회차·취소. REQ-002/003/007/012 검증 | W08-A/B1/B2/C/D 완료. W08-D 기본 UI와 조회 smoke, unit 82/82 및 build:check 통과. 브라우저의 실제 mutation submit E2E와 제품 수락 검사는 W15 범위에서 계속 미실행으로 추적한다. [W08-D 검사](../quality/reports/w08-d-goal-record-ui-check-2026-10-08.json) · [W08-C 검사](../quality/reports/w08-c-personal-praise-api-check-2026-10-08.json) |
| W09 | 사람 연결·판 권한·공유 칭찬 | DONE | W07, W08 | 초대→요청→수락→판 grant→칭찬. 연결만 된 B·무관한 C 거절 | **W09-A~F 로컬 범위 완료.** 2026-11-17 W09-E/F에서 공유 칭찬 대상·초안 및 초대 재시도/미리보기 혼선을 수정하고 브라우저 합성 API 54건을 통과했다. 2026-10-16 W09-D에서 공유판 집계와, 권한이 끝난 작성자의 취소 결함을 고쳤다. 제품 수락·실제 로그인·기기/접근성 E2E는 W13/W15. [W09-D 브리프](../plans/W09-D-shared-count-cancel-fix.md) |
| W10 | 소식·보낸함·삭제·정리 작업 | IN_PROGRESS | W08, W09 | 최소 응답·재시도·파기·FK·접근 중단 검사. 실제 재인증 수락은 W12/W13 | **W10-A/B/D 완료.** 2026-10-16 W10-D UI09 소식·보낸 칭찬 화면까지 구현·검증했다. 남은 W10-C(계정 탈퇴 재인증·접근 중단)는 실제 로그인과 함께 W12/W13으로 유예한다. [W10-D 브리프](../plans/W10-D-news-sent-ui.md) |
| W11 | 테마 분리·오류 UX·접근성·PWA | DONE | W08~W10 | 테마 교체 시 기록 불변, 목록 대안·작은 화면·정적 캐시·개인정보 no-store 검사 | **로컬 구현·검사 범위 완료 2026-10-13.** 실기기 수락 TC-WEB-006·TC-CACHE-001은 로컬 무로그인 모드가 loopback 전용이고 서비스 워커가 가상 로그인이 차단된 production 빌드에서만 등록되어 지금 실행할 수 없으므로 사용자 결정으로 W15로 이관했다(미실행, 통과 아님). W11-A·W11-B1 완료. W11-B2에서 로컬 DB의 합성 fixture API 성공 경로를 붙여 320/345/360/375/412/641px 콘텐츠 폭으로 목표 목록·상세·연결·받은 공유판·휴지통 30/30 화면을 확인했다. 가로 넘침이 없고 노출된 앱 조작부가 모두 44px 이상임을 측정했다. 실제 기기 확대·읽기 도구·터치 TC-WEB-006, A/B 계정 전환·실제 오프라인 TC-CACHE-001은 미실행이다. [W11-B2 모바일 검사](../quality/reports/w11-b2-mobile-emulation-check-2026-10-09.json) · [W11-C 검사](../quality/reports/w11-c-pwa-cache-check-2026-10-08.json) · [기존 W11-B2 검사](../quality/reports/w11-b2-small-screen-contrast-check-2026-10-08.json) |
| W12 | 실제 로그인 제공자·가입·세션 연동 | IN_PROGRESS | 2차 출시 준비, 운영 입력과 병행 | Google·가입·쿠키·갱신·로그아웃·재인증·초대 복귀 | Google BFF·가입/로그아웃 UI 기반·재인증 증명·탈퇴 BFF의 로컬 Auth 검증 완료. 실제 Google·HTTPS·브라우저 수락과 운영 파기는 남아 있다. 초기 베타 OTP는 유예. [탈퇴 검사](../quality/reports/w12-d2-deletion-web-check-2026-11-09.json) |
| W13 | 실제 로그인·여러 계정 권한 수락 검사 | TODO | 공개 전 필수, W09~W12·W14 | 실제 계정으로 연결·권한·세션 폐기·캐시·가입·삭제 검사 | 로컬 Auth 발급 세션 결과를 실제 Google/OTP 수락으로 대체하지 않음 |
| W14 | 운영 입력·공개 정책·스테이징 준비 | IN_PROGRESS | 코드 개발과 병행, 실제 공개 전 필수 | 운영 주체·지원·도메인·예산·처리방침·약관·독립 삭제 원장·별도 환경 | 개인·무료 우선·기본 도메인·지원 이메일 대기. 보호된 HTTPS staging 실제 배포·SQL 56개·재인증 검증 키 구성. 로컬 SQL 56개·삭제 worker 기반 검증은 W14-C1. 별도 무료 운영 DB는 승인 후 SQL 27/56개 적용, 공급자 확인 창 만료로 29개가 남았으며 운영 배포·원장/복원·실제 인증은 미완료. [HTTPS 근거](../quality/reports/w14-b-https-staging-check-2026-11-10.json) |
| W15 | 통합·보안·기기·복원·부하 검사 | IN_PROGRESS | W11, W13, W14 | 필수 TC 실행 증거·P0/P1 해결·복원·실측 성능·배포 차단 검사 | W15-A에서 출시 완료 여부·소스/DB/비밀 패턴/의존성을 점검하고 Next.js 보안 패치·nonce CSP·헤더·CI 검사를 추가했다. unit 175·DB 390·로컬 세션 5·태그 HTTP 17·production HTTP 헤더 7·build 통과. 전체 수락과 실제 제공자 로그인, 분산 제한/CAPTCHA·장애 차단, 실기기 TC-WEB-006·TC-CACHE-001·TC-PRAISE-TAG-003, 복원/부하/운영 검증은 미완료다. [점검 보고서](../quality/reports/security-completion-audit-2026-10-20.md) · [검증 계획](../quality/verification-plan.md) |
| W16 | Git 형상관리·CI 연결 | DONE | **사용자 지정 원격 연결 요청 2026-10-08** | 지정 저장소·문서/소스/lock/SQL/검사 함께 관리·CI 검증 | W16-A/B/C 완료. 기능별 커밋·원격 업로드, GitHub Actions `quality` CI, main PR 보호와 필수 검사·관리자 우회/강제 push/삭제 금지를 적용·확인했다. [W16-C 증거](../quality/reports/w16-c-ci-check-2026-10-08.json) |
| W17 | 운영 배포·공개·초기 관찰 | TODO | W12~W15. Git 연결 시 W16의 CI 사용 | 검증 소스·호환 DB 적용·운영 빌드·공개·오류/로그인 관찰·릴리스 기록 | 배포·공개 미실행 |
| W20 | 목업 기반 화면 재설계·칭찬 태그 | DONE | W08~W11 | W20-A 셀프 태그와 W20-B 화면 구현·검증 | **완료 2026-10-16.** W20-A 셀프 칭찬 태그 DB/API(pgTAP 297/297)와 W20-B 목업 기반 화면(B01~B07, 포도 그래픽, 칭찬 시트, 공유 패널)을 구현·리뷰했다. TC-UI-MOCKUP-001 전체 브라우저 수락은 W15. W20 기준을 적용하며 로컬 참고 브랜치 W18/W19와 구분한다. [W20-B 브리프](../plans/W20-B-mockup-ui.md) |
| W21 | 1차 로컬 무로그인 마무리·상태 동기화·회귀 | DONE | W08~W11, W20 / 실제 로그인 제외 | 로컬 검증·Codex 직접 소스 검토 | 단위 132/132·DB 336/336·RPC 세션 96/96·API 270개·브라우저 45화면·build:check 통과. 사용자 요청으로 Claude 대기 조건을 해제하고 Codex가 직접 검토. 전체 제품 수락·실제 로그인·공개 배포 완료는 아님. [1차 기록](phase-one-closeout.md) · [검사](../quality/reports/w21-local-closeout-check-2026-10-19.json) · [직접 검토](../quality/reports/w21-codex-review-check-2026-10-19.json) |
| W22 | 출시·수익화·마케팅 실행안과 준비 문안 | DONE | 사용자 직접 요청 2026-10-19 | 공식 자료·플랫폼 순서·비용·수익 비교·4주 실행 계획 | 문서 완료. 무료+선택형 보상 광고를 우선 검토안으로 추가. [실행안](../launch-and-growth-plan.md) · [무료·광고 비교](../free-with-ads-plan.md) · [마케팅 문안](../marketing/launch-kit.md). 실제 광고·결제·게시·매출 검증은 미실행 |
| W23 | Android 설치형 앱·스토어·결제 경로 | DEFERRED | 사용자 재요청 때 재검토 | 현재 웹앱 출시 범위 밖. 재착수 시 요구·검증 기준 재정의 | 2026-11-03 웹앱 전환으로 자동 후속 순서 해제. 코드·계정 결제·제출 미실행 |
| W24 | iOS 앱·로그인 대안·스토어 심사 | DEFERRED | 사용자 재요청 때 재검토 | 현재 웹앱 출시 범위 밖. 재착수 시 요구·검증 기준 재정의 | 2026-11-03 웹앱 전환으로 자동 후속 순서 해제. 네이티브·스토어 제출 미구현 |
| W25 | 직접 입력하는 여러 칭찬 태그 | DONE | 사용자 변경 요청 2026-10-20, W20 후속 | `#` 입력·공백 확정·위쪽 칩 표시, 배열 저장·기존 태그 보존 | W25-A~D 기획·구현·로컬 통합 검사 완료(unit 170·DB 390·태그 API 17·RPC 7·브라우저 11항목). 2026-10-26 W25-E 화면 주석의 간격/정렬 보완과 check(unit 199)/build·소스 리뷰 완료, 실제 렌더링 재확인은 미실행. PR/CI·병합은 GitHub 기록을 따른다. 실기기 수락 TC-PRAISE-TAG-003은 W15. [기능 검사](../quality/reports/w25-custom-tags-check-2026-10-20.json) · [W25-E 검사](../quality/reports/w25-e-praise-spacing-check-2026-10-26.json) |
| W27 | 웹앱 출시 전환·인프라 재조사·배포 호환성·공개 안내 | IN_PROGRESS | 사용자 2026-11-03 결정, W12/W14와 병행 | 출시 채널 정합성·공급자 비교·배포 런타임·공개/비공개 경계 검증 | W27-A 문서·시장조사 완료. W27-B 로컬 구현/검증 완료. W27-C 공개 안내와 실제 Google/운영 수락은 남음. 서비스/과금/배포·실제 수락 미실행. [조사](../webapp-infrastructure-research-2026-11-03.md) · [증거](../quality/reports/w27-a-webapp-transition-check-2026-11-03.json) |

W14는 서비스 개설을 준비할 때 진행하며 W16 Git/CI는 완료했다. 운영 입력 때문에 로컬 DB·기능 개발을 멈추지 않는다. 실제 로그인 없이 개발한다는 요구도 DB 권한·동시성 검사를 미루는 이유로 사용하지 않는다.

업무 ID를 이 순서로 재정리했다. 요구의 개발 작업 열은 같은 ID를 참조한다. 상위 S01~S08 단계·환경·산출물 존재 상태는 [등록부](artifact-register.json)에 기록하고, 이 표와 함께 갱신한다. 기록 양식은 [변경 기록](../templates/change-record.md)을 사용한다. 완료 표시는 산출물·관련 검사·완료 날짜의 근거를 남긴 뒤 변경하며 실제 로그인 TC는 공개 전에 반드시 실행한다.

## W04와 로컬 Git의 완료 범위

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W04-A | 고정 런타임·앱·환경 차단 검사 | DONE | 2026-10-08. 린트·타입·환경 20개·빌드·loopback HTTP 통과. [검사](../quality/reports/foundation-check-2026-10-08.json) |
| W04-B | Supabase CLI·로컬 설정 | DONE | 2026-10-08. CLI 2.120.0 실행·config.toml 생성 확인 |
| W04-C | Docker 엔진·로컬 DB·포트 제한 | DONE | PostgreSQL 17.11·Auth/REST 200·공개 포트 127.0.0.1·포트 회귀 7개 통과 |
| W16-A | 로컬 Git·기능 단위 커밋 | DONE | main·메시지 훅 적용. 작업·이유·검증·참조 본문 필수 |
| W16-B | 지정 GitHub 원격 연결·이력 업로드 | DONE | 2026-10-08. 공개 origin/main·기존 세 커밋 보존·SHA/업스트림 일치. [증거](../quality/reports/git-remote-connection-2026-10-08.json) |
| W16-C | CI·브랜치 보호 | DONE | GitHub Actions `quality` job에 Node·pnpm 잠금 설치·`pnpm check`·`pnpm build:check`를 구성했다. 첫 실행 오류를 수정한 뒤 원격 run `37783463500`와 기록 PR run `37783959708`의 `quality`·build가 통과했다. main에 PR 필수, strict `quality`, 관리자 포함, 강제 push·삭제 금지를 적용·재조회했다. 1인 개발 기준 승인 리뷰 요구는 0명이다. [검사 증거](../quality/reports/w16-c-ci-check-2026-10-08.json) · [CI 변경 기록](../changes/2026-10-08-w16-c-ci.md) |
| W16-D | 현재 개발 커밋·보관 이력·로컬 설정 원격 반영 확인 | DONE | 시작 시 HEAD/업스트림/origin main 219601f 일치·PR #24 병합 확인. 로컬 main fast-forward·개인 실행 설정 제외·앞으로의 작성자 noreply 적용. 예전 W19 6개 커밋은 로컬 bundle 검증/보관이며 공개 원격 업로드는 자동 승인 검토 거절로 확인 대기. [근거](../quality/reports/w15-b-security-git-check-2026-11-10.json) |
| W15-B | 전체 Git 비밀 탐지·의존성 지속 검사 | DONE | 전체 로컬 이력 96개·9개 과거 오탐 검토 뒤 잔여 0·합성 비밀 차단 확인. 취약점 알림/보안 수정 PR 켬·열린 경고 0. PR #25 quality 성공/병합·일일 Security audit 42766879058 성공. 전체 서비스 보안 수락과 구분. [근거](../quality/reports/w15-b-security-git-check-2026-11-10.json) |

## W05의 완료 범위

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W05-A | 물리 스키마·FK·인덱스·기본 RLS | DONE | 18테이블·38FK·68인덱스·ERD 컬럼 일치. 적용 SQL 변경 없음 |
| W05-B | 명시적인 합성 Auth·앱 초기 데이터 | DONE | A/B/C 3개. 비공개 준비 기록·재실행 불변·잘못된 환경 거절 |
| W05-C | 물리 제약·초기 접근 검사 | DONE | pgTAP 51/51·소스 단위 32/32·빌드 통과. 업무 RPC·동시성·세션은 W06/W07 |

## W06의 기능 단위 진행

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W06-A | 현재 Auth 세션·계정 경계·get_me·참조/정체성 트리거 | DONE | 2026-10-08. PostgreSQL 17.11에서 전체 DB 72/72, Auth 발급 A/B/C 세션 통합 27/27, 앱 데이터 보존·임시 계정/세션 정리 통과. [검사 증거](../quality/reports/w06-a-session-boundary-check-2026-10-08.json) |
| W06-B1 | 목표 생성·소유 조회·내용 수정·상태 전이 RPC | DONE | 2026-10-08. migration 4개·RLS/열 권한 18/18·전체 DB 90/90·발급 세션 통합 12/12·W06-A 세션 회귀 27/27·lint/type/build 통과. 같은 키 재시도·상한 경합·데이터/세션 보존 확인. [검사 증거](../quality/reports/w06-b1-goal-rpc-check-2026-10-08.json) |
| W06-B | 목표·개인 칭찬·회차 업무 RPC와 원자적 집계·취소·재시도 | DONE | W06-B1 목표 생성·소유 조회·revision 상태와 W06-B2 개인 칭찬·회차. DB 116/116·RPC 경계/업무 권한 65/65·발급 세션 목표 12/12·개인 칭찬 12/12·W06-A 세션 회귀 27/27·lint/type/unit/build 통과. 개인/회차 기술 TC 3개 통과. [W06-B2 증거](../quality/reports/w06-b2-personal-praise-check-2026-10-08.json) |
| W06-B2 | 개인 칭찬·회차·완성 소식·제한·롤백 | DONE | 2026-10-08. 적용 마이그레이션 20261008021400~20261008021700. 실제 발급 세션 12/12: 편집·취소·중복, 마지막 단위 동시 부여·회차 이동·수신자 RLS·목표 snapshot·20/분·300/일·강제 실패 전체 롤백. 기존 적용 SQL은 수정하지 않음. [검사 증거](../quality/reports/w06-b2-personal-praise-check-2026-10-08.json) |
| W06-C | 연결·초대·요청·판 grant·공유 칭찬 RPC와 권한 회수 경합 | DONE | 연결·공유 기능의 모든 단위 완료 | **완료 2026-10-08**: W06-C1 관계 수명주기와 W06-C2 공유판 권한·공유 칭찬을 구현하고 관계/공유 쓰기 경합을 검사했다. 전체 DB 161/161·RPC 110/110·관계 세션 13/13·공유판 세션 6/6. [W06-C1 커서 보완](../quality/reports/w06-c1-cursor-pagination-check-2026-10-08.json), [W06-C2 증거](../quality/reports/w06-c2-shared-board-rpc-check-2026-10-08.json) |
| W06-C1 | 일회 초대·연결 요청·승인·해제·차단·재연결 | DONE | W06-B2 | 초대 미리보기/소비·단일 대기 요청·연결 세대·블록·상한 경합 | **완료 2026-10-08**. 적용 migration 20261008021800~20261008022100, 페이지 경계 후속 20261008023000. 최초 DB 135/135·RPC 84/84·pgTAP 19/19·실제 발급 세션 13/13. 커서 보완은 pgTAP 20/20·전체 DB 161/161·RPC 110/110·발급 세션 13/13이며 초대/요청/연결/차단 전체 페이지에서 ID 중복·누락 없음. [최초 검사](../quality/reports/w06-c1-connection-rpc-check-2026-10-08.json), [커서 보완 검사](../quality/reports/w06-c1-cursor-pagination-check-2026-10-08.json) |
| W06-C2 | 공유판 grant/revoke·안전 projection·공유 칭찬·권한 회수 경합 | DONE | W06-C1 | 오너만 권한 관리, 세대 snapshot·연결/차단 동시 회수·공유 칭찬/개인 집계 독립 | **완료 2026-10-08**. migration 20261008022200~20261008022900. DB 160/160·RPC 109/109·공유판 실제 발급 세션 6/6·공유판 pgTAP 25/25. 50명 grant 상한·공유/개인 집계 분리·재시도·롤백·revoke/disconnect/block 경합과 기존 fixture 보존을 확인. [검사 증거](../quality/reports/w06-c2-shared-board-rpc-check-2026-10-08.json) |
| W06-D | 소식·요청 결과·삭제/파기 RPC와 FK 정리 경계 | DONE | idempotency·계정 접근 중단·작성자/수신자 삭제·재시도 검사 | **완료 2026-10-08**: D1·D2 하위 기능·권한 경계와 재시도를 구현하고 로컬에서 검증했다. 외부 독립 삭제 원장과 실제 제공자 로그인은 운영/오픈 준비 단계에서 설정·검증한다. |
| W06-D1 | 소식·보낸 칭찬·목표 휴지통/복구·목표 파기 경계 | DONE | W06-C2 | 2026-10-08. DB pgTAP 20/20·발급 Auth 세션 통합 4/4: 최소 소식/커서·읽음 재시도·관계 해제 뒤 보낸함·소프트 삭제/권한 회수·복구·기한·외부 원장 gate·FK 정리. 기존 fixture 보존·probe 정리 통과. 원장 미설정으로 gate는 기본 차단. [증거](../quality/reports/w06-d1-news-and-purge-check-2026-10-08.json) |
| W06-D2 | 재인증·계정 접근 중단·작성자/수신자 파기·Auth 삭제 재시도 | DONE | W06-D1 | **완료 2026-10-08.** DB pgTAP 32/32·발급 Auth 세션/Auth Admin 통합 6/6 통과. 외부 원장 gate 차단·실패 rollback·동일 원장 참조 retry·작성자 기록 scrub/수신자 소유 데이터 제거·Auth 최종 삭제·UUID 재가입 차단·fixture 보존 확인. 독립 원장 미설정으로 gate는 기본 차단; 로컬에서만 합성 참조 사용. [검사](../quality/reports/w06-d2-account-deletion-check-2026-10-08.json) |

## W07 서버 API 기반·로컬 사용자 연결

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W07-A | 서버 전용 local fixture 세션과 GET /me | DONE | 개발 환경의 허용된 A/B/C만 서버에서 선택하고 Auth-issued local session으로 `get_me` RPC/RLS 호출. 응답을 OpenAPI Me allowlist로 제한·no-store. 현재 선택 actor에 대해 API 통합 검사 통과. [검사](../quality/reports/w07-a-local-me-api-check-2026-10-08.json) |
| W07-B | API 공통 요청 경계·CSRF·입력·오류 처리 | DONE | Origin/Fetch Metadata·signed double-submit·JSON·실제 32KB 상한·no-store 오류 응답 기반. unit 14/14·A/B/C CSRF API integration 확인. [검사](../quality/reports/w07-b-api-security-check-2026-10-08.json) |
| W07-C | 배포 Auth 세션 해석기와 일반 API client | DONE | W12-A에서 요청별 cookie/Auth/get_me 검증과 일반 API 어댑터 연결·로컬 Auth 통합 검증 완료. 실제 Google/OTP·발급/갱신 흐름 완료는 W12-C와 별개 |

## W08 개인 목표·셀프 칭찬·회차·정리

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W08-A | 목표 생성·상세·설명 수정 API | DONE | 로컬 fixture Auth 세션을 사용해 POST `/api/v1/goals`, GET/PATCH `/api/v1/goals/{goal_id}`를 기존 create/get/update RPC에 연결했다. body·멱등 키·응답 allowlist·no-store·CSRF·비소유자 비공개 404를 검사했다. 단위 8/8, A/B/C 각각 비파괴 API 3/3, build:check 통과. 실제 생성/수정의 route→DB 통합 검사는 fixture DB를 변경하지 않도록 미실행이며 별도 기록한다. [검사](../quality/reports/w08-a-goal-api-check-2026-10-08.json) |
| W08-B1 | 목표 목록·상태 필터·keyset cursor RPC/API | DONE | W08-A | 2026-10-08. 제한 요약 projection의 `list_goals` RPC와 GET `/api/v1/goals`를 연결했다. 소유자·삭제 제외, 1~50개 순서형 페이지, status-bound cursor, 잘못된 cursor/필터 거절. DB 전체 222/222·RPC 171/171·W08-B1 pgTAP 9/9·실제 Auth 세션 RPC 5/5·A/B/C API 각 3/3·unit 64/64·build:check 통과. 기존 fixture DB 변경 없음. [검사](../quality/reports/w08-b1-goal-list-check-2026-10-08.json) |
| W08-B2 | 목표 완료·보관·재개·판 설정 변경 및 회차 읽기 API | DONE | W08-B1 | 2026-10-08. `complete/archive/resume_goal`, `update_board`, `list_bunches`를 서버 API에 연결하고 회차 목록에 board-bound keyset cursor·현재 판 권한·요약 allowlist를 적용했다. pgTAP 9/9·DB 231/231·RPC 회귀 180/180·실제 Auth 세션 회차/전이 6/6·A/B/C API 각 8/8·unit 69/69·build:check 통과. 합성 계정 정리 및 기존 fixture 보존. [검사](../quality/reports/w08-b2-goal-lifecycle-api-check-2026-10-08.json) |
| W08-C | 개인 칭찬 생성·수정·취소·회차 API | DONE | W08-B2 | 2026-10-08. 목록·생성·수정·취소 API를 기존 업무 RPC에 연결하고, 회차 ID가 빠져 있던 기존 생성 RPC는 적용본을 유지한 채 원자적 결과 projection wrapper를 추가했다. pgTAP 6/6·전체 DB 237/237·RPC 186/186·실제 Auth 세션 3/3·A/B/C API 각 10/10·전체 unit 79/79·build:check 통과. 공유 peer 쓰기와 숨김/제외 route는 W09 대기. [검사](../quality/reports/w08-c-personal-praise-api-check-2026-10-08.json) |
| W08-D | 목표·개인 기록 기본 화면 | DONE | 화면 설계 UI02~UI05를 구현하고 성공 전 전송 상태·동일 키 재시도·빈/오류 상태를 검증한다. 접근성·PWA 세부 검사는 W11에 포함한다. | 목표 목록·생성·상세·목표/판 설정·완료/보관/재개·개인 기록·회차·받은 칭찬 읽기를 서버 API에 연결했다. 로컬 Auth A 브라우저 조회 smoke에서 판별 전환·빈 회차 첫 입력·선택 공유판 폼·설정을 확인했다. Biome·typecheck·unit 82/82·산출물 검사·build:check 통과, TC-UI-003 smoke 통과. 실제 UI mutation submit E2E와 기기·스크린리더·PWA는 미실행이며 제품 수락 TC로 완료 처리하지 않는다. [검사](../quality/reports/w08-d-goal-record-ui-check-2026-10-08.json) |

## W09 사람 연결·공유 기능

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W09-A | 연결 초대·요청·차단 API | DONE | 연결·초대·요청·차단 목록/수명주기 route 14개를 기존 Auth-scoped RPC에 연결했다. unit 8/8, A/B/C 각각 12/12 경계 API 검사, 기존 W06-C 관계 RPC 실제 세션 13/13 근거를 함께 확인했다. 기존 fixture 쓰기 0건. [검사](../quality/reports/w09-a-connection-api-check-2026-10-08.json) |
| W09-B | 공유판 권한·peer 칭찬 API | DONE | 2026-10-08. 판 상세/멤버 목록 역할 projection, owner grant/revoke, contributor 공유 칭찬 생성, recipient hide/unhide/exclude API를 기존 업무 RPC에 연결했다. pgTAP 10/10, 전체 DB 247/247, 합성 Auth 세션 7/7, A/B/C route 경계 각 12/12, unit 99/99, build:check 통과. 기존 fixture DB 보존. 실제 route mutation→DB 성공은 fixture 쓰기 없이 미실행이며 실제 로그인은 W12/W13. [검사](../quality/reports/w09-b-shared-board-praise-api-check-2026-10-08.json) |
| W09-C | 연결·공유판 화면 | DONE | UI06 초대 링크/코드·요청·연결/차단, UI07 공유판별 contributor grant/revoke, UI08 현재 권한 공유판·내가 보낸 칭찬을 구현했다. `20261008024800` `list_my_shared_boards`와 GET `/api/v1/shared-boards`는 현재 연결 generation·차단·grant를 확인하며 cursor page와 제한 projection을 제공한다. pgTAP 013 5/5·전체 DB 252/252·실제 Auth 세션 공유 RPC 8/8·A/B/C route 각 14/14·unit 100/100·lint/typecheck/build:check·UI06 연결 화면 로컬 렌더 확인. API 검사 중 제품 fixture 쓰기 0건, 합성 계정/세션 정리 및 fixture snapshot 보존. 실제 UI mutation submit·제품 수락·기기/스크린리더 검사는 W15. [검사](../quality/reports/w09-c-shared-board-ui-check-2026-10-08.json) |
| W09-D | 공유판 집계·권한 종료 후 작성자 취소 결함 수정 | DONE | 기여자가 여럿일 때 RLS 아래 재집계로 valid_count가 틀어지던 결함과, 연결이 끊긴 작성자가 취소하지 못하던 결함을 고쳤다. 전용 BYPASSRLS 집계 역할 chagokchan_counter와 헬퍼 2개(lock_praise_cycle, recount_bunch)를 두고, 취소의 잠금 순서를 goal→bunch→praise로 맞췄으며, 기존 회차 값을 다시 계산한다(ADR-0006). RLS 정책은 늘리지 않았다. Claude 재검증(2026-10-16, Docker 29.1.3, Node 24.19.0): 로컬 DB를 초기화(fixture 매니페스트 백업)한 뒤 loopback으로 다시 띄우고 시드를 넣었다. 마이그레이션 48개를 처음부터 적용했고, 헬퍼 ACL은 chagokchan_rpc만 실행 가능하다. pgTAP 336/336(016 39/39), db:shared·praise·praise-result·connection·lifecycle·deletion 통과, api:board-test A/B/C 각 14/14, api:praise-tag-test 통과, lint·typecheck·unit 126/126·build:check 통과. 초기화 직후 Auth 기동 중에 돌린 첫 회차에서는 db:praise-test·db:deletion-test가 실패했고, 다시 돌리자 같은 순서로 전부 통과했다. [브리프](../plans/W09-D-shared-count-cancel-fix.md) · [검사 증거](../quality/reports/w09-d-shared-count-cancel-check-2026-10-16.json) |

| W09-E | 공유 칭찬 대상·초안·늦은 응답 보호 | DONE | 2026-11-17 F-01/G-07 최소 범위. 브라우저 합성 API 26(데스크톱/모바일)·unit 264·DB 426·로컬 Auth 공유 RPC·A/B/C 판/연결 및 개인 칭찬 API·check/build·보안 HTTP 20 통과. 실제 Google/HTTPS/기기 수락과 별도. [브리프](../plans/W09-E-shared-praise-recovery.md) · [증거](../quality/reports/w09-e-shared-praise-recovery-check-2026-11-17.json) |
| W09-F | 초대 연결 요청의 전송·재시도 상태 분리 | DONE | 2026-11-17 코드/링크 동일 대상·키 재시도, 미리보기·중복/취소·별도 발급 초대 보존. 브라우저 합성 API 54(초대 28+공유 회귀 26)·unit 264·실제 로컬 연결 RPC 13·check/build 통과. 실제 Google/HTTPS 수락과 별도. [브리프](../plans/W09-F-invite-request-recovery.md) · [증거](../quality/reports/w09-f-invite-request-recovery-check-2026-11-17.json) |

## W10 소식·보낸함·삭제·정리

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W10-A | 소식·보낸 peer 칭찬 읽기 API | DONE | `GET /api/v1/notifications`, `PATCH /api/v1/notifications/{notification_id}`, `GET /api/v1/sent-praises`를 W06-D1의 recipient-scoped RPC에 연결했다. 응답 allowlist·cursor/limit·no-store·읽음 CSRF·idempotent RPC 결과를 적용했다. unit 107/107, A/B/C 실제 local Auth API 각 11/11, W06-D1 세션 회귀 4/4, 전체 DB 252/252. 제품 fixture 쓰기 0건. UI09·화면 submit E2E는 다음 화면 단위에서 진행한다. [검사](../quality/reports/w10-a-news-sent-api-check-2026-10-08.json) |
| W10-B | 목표 휴지통·복구 API/UI | DONE | 본인만 휴지통을 보고 기한 전 복구, 삭제/복구의 revision·권한 회수·이전 grant 미복구를 연결했다. unit 109/109·전체 DB 257/257·W06-D1 Auth 세션 회귀 4/4·A/B/C API 각 11/11·check·build:check 통과. 삭제 응답 재시도는 원래 revision으로 안전하고 purge_after를 연장하지 않는다. 실제 UI mutation E2E 및 운영 삭제 원장은 미실행. [검사](../quality/reports/w10-b-goal-trash-api-ui-check-2026-10-08.json) |
| W10-D | 소식·보낸 칭찬 화면 UI09 | DONE | UI09 소식·보낸 칭찬 화면을 구현했다. 메뉴 '소식', 받은 소식(타입별 문구·읽음 표시·연결 관리 이동)과 보낸 칭찬(취소 확인 시트)이 있다. 서버·계약은 바꾸지 않았다. Claude 리뷰 확인(2026-10-16, Node 24.19.0, Docker 29.1.3): lint 105파일·typecheck·unit 132/132·verify-artifacts·build:check 통과, api:news-test A/B/C 각 11/11·api:praise-test 통과. 브라우저(로컬 A): 실제 API에서 빈 상태 확인. 이어 GET 응답을 합성 목록으로 바꾸고 PATCH·POST는 가로채 DB 쓰기 없이 검사했다. 미읽음 점과 숨김 문구, 320/360/393/768/1280px 가로 넘침 0·44px 미만 조작부 0, 읽음 PATCH {read:true} 뒤 목록 재조회·배지 해제, 연결 관리로 이동, 취소 확인 시트 문구와 POST 뒤 재조회·'취소한 칭찬' 표시, 조회 503 오류 문구와 다시 불러오기 회복, 더 보기 cursor 요청과 항목 추가를 확인했다. [브리프](../plans/W10-D-news-sent-ui.md) · [검사 증거](../quality/reports/w10-d-news-sent-ui-check-2026-10-16.json) |
| W10-C | 계정 탈퇴 재인증·접근 중단 orchestration | DEFERRED | 실제 session-bound reauthentication과 쿠키/세션 폐기는 W12/W13에 함께 구현·검증한다. DB W06-D2 RPC 결과를 실제 로그인 완료로 간주하지 않는다. |

## W11 테마·오류 UX·접근성·PWA

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W11-A | 교체 가능한 테마 토큰·전환 | DONE | 정원/포도 팔레트와 의미 중심 CSS 토큰을 분리했다. 화면 전환은 현재 탭 상태만 바꾸며 로컬 저장·업무 API 쓰기를 하지 않는다. 키보드로 전환해 목표 제목·개인/공유 개수 유지와 `aria-pressed` 상태를 확인했다. [검사](../quality/reports/w11-a-theme-switch-check-2026-10-08.json) |
| W11-B | 오류·빈/로딩 상태·키보드/읽기 도구·작은 화면 | DONE | W11-A | W11-B1 완료. W11-B2 작은 화면 재배치·두 테마 대비에 더해 합성 fixture 성공 화면 30/30, 44px 이상 조작부와 무가로넘침을 브라우저에서 확인했다. 실제 기기 확대·읽기 도구·터치 TC-WEB-006은 W15로 이관했다(미실행). [B1 증거](../quality/reports/w11-b1-accessibility-recovery-check-2026-10-08.json) · [기존 B2 증거](../quality/reports/w11-b2-small-screen-contrast-check-2026-10-08.json) · [모바일 검사](../quality/reports/w11-b2-mobile-emulation-check-2026-10-09.json) |
| W11-B1 | 본문 건너뛰기·비동기 상태·조회 오류 재시도 | DONE | W11-A | 키보드 본문 이동, 4개 목록의 busy 상태, 연결 조회 실패·재시도를 읽기 전용 smoke로 검증한다. |
| W11-B2 | 작은 화면·대비·실기기 읽기 도구 | DONE | W11-B1 | 합성 fixture를 사용하는 320/345/360/375/412/641px 콘텐츠 폭에서 목표 목록·상세·연결·받은 공유판·휴지통 30/30 화면을 확인했다. 가로 넘침이 없고 노출된 앱 조작부가 44px 이상이며 빈 화면도 정상 렌더링됨을 확인했다. 실제 브라우저 확대·VoiceOver/TalkBack·기기 터치 `TC-WEB-006`은 미실행이며 2026-10-13 W15로 이관했다. [기존 재배치·대비 검사](../quality/reports/w11-b2-small-screen-contrast-check-2026-10-08.json) · [모바일 뷰포트·조작 영역 검사](../quality/reports/w11-b2-mobile-emulation-check-2026-10-09.json) |
| W11-C | PWA 설치·정적 전용 캐시·오프라인 안내 | DONE | PWA 매니페스트·PNG 아이콘·운영 모드 서비스 워커와 정적 오프라인 문서를 구현했다. immutable 정적 파일만 허용하고 사용자 HTML/RSC/API/초대/query secret/변경 요청은 가로채지 않는 단위 검사 `TC-CACHE-002` 6/6 및 build:check를 통과했다. 홈 문서·API는 no-store, 브라우저는 오프라인 경고와 미확인 기록 안내를 표시한다. A/B 계정 전환 및 실제 기기 오프라인 `TC-CACHE-001`은 실제 로그아웃·로그인(W12)이 필요해 미실행 상태로 2026-10-13 W15로 이관했다. [검사](../quality/reports/w11-c-pwa-cache-check-2026-10-08.json) |

## W26 판 로딩 성능 개선 (2026-10-26)

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W26-A | 판 로딩 측정·일괄 카드 조회·현재 회차 우선 표시 | DONE | 목록 카드 중앙값 165→77.3ms·현재 판 준비 175→98.1ms(기존 판 1개·로컬 HTTP/상태 전이 모형 8회, 실제 페인트 아님). 요청별 인증 유지·캐시 추가 없음. 새 SQL 1개(총 53)·unit 188·DB 406·실제 로컬 Auth A/B/C 6·build·보안 HTTP 7 통과. 앱 제어 승인 시간 초과로 실제 브라우저 확인은 미실행이며 W15에 남긴다. [증거](../quality/reports/w26-board-loading-check-2026-10-26.json) |

## W15 보안 점검 (2026-10-20)

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W15-A | 완료 범위 대조·소스/권한/의존성 점검·보안 헤더 | DONE | 로컬 점검·수정·검사 범위다. Next.js 16.4.2·nonce CSP·CI 감사/HTTP 검사 추가, unit 175·DB 390·세션 5·태그 HTTP 17·헤더 HTTP 7·build 통과. 전체 출시 수락과 실제 브라우저 CSP 집행은 미완료. [보고서](../quality/reports/security-completion-audit-2026-10-20.md) |

## W25 직접 입력 태그 변경 (2026-10-20)

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W25-A | 입력·화면·제약·저장·이행 기획 | DONE | [기획](../plans/W25-custom-praise-tags.md)과 관련 요구·정책 설명·화면·검증 계획을 연결했다. 문서 정적 검사 근거는 [변경 기록](../changes/2026-10-20-custom-tag-plan.md)에 기록한다. 실행 정책·기능 완료를 뜻하지 않음 |
| W25-B | 실행 정책·배열 DB/API·기존 요청 호환 | DONE | 새 SQL만 적용(총 52개), 기존 데이터·태그 변환 보존. DB 390(신규 40)·태그 HTTP 17·RPC 7 통과. 이전 해시·동시 요청·세션 폐기·개수·권한 유지 |
| W25-C | 작성·수정 태그 입력기·기록 표시 | DONE | 공백/Enter 칩 확정·삭제·중복/오류/상한·마지막 토큰 저장·목록/상세·수정을 브라우저로 확인. 320px 요청(실측 321px) 가로 넘침 0·삭제 영역 45.98px 이상. 실제 OS IME·읽기 도구·장애 복구 수락은 W15 TC-PRAISE-TAG-003 |
| W25-D | 통합 회귀·Codex 검토·PR/CI | DONE | TC-PRAISE-TAG-002 로컬 검사·직접 소스 리뷰·최종 check/build 완료. 조회 호환 결함을 새 SQL로 해결했다. [PR #13](https://github.com/nemo9nemo/chagokchan/pull/13) 병합, 기능 main fd57bed·PR/main quality 통과. 수락 TC-PRAISE-TAG-003은 W15 |
| W25-E | 칩 삭제 여백·입력 간격·라벨 배지 정렬 | DONE | 2026-10-26 화면 주석 4건 구현·소스 검토 완료. 공통 12px 간격·중앙 정렬·CSS 44px 삭제 버튼. lint/typecheck·unit 199·산출물·build 통과. 브라우저 주소 정책 차단으로 실제 렌더링/조작 영역 실측은 미실행이며 W15 수락은 유지한다. [검사](../quality/reports/w25-e-praise-spacing-check-2026-10-26.json). PR/CI·병합 상태는 GitHub 기록을 따른다 |

## W20 목업 기반 화면 재설계·칭찬 태그

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W20-A | 셀프 칭찬 고정 태그·DB/API | DONE | 셀프 칭찬 태그(5개 코드, 0~1개, 취소 시 삭제, peer 금지)를 새 마이그레이션·RPC·API·계약에 반영했다. r1 재검증: 마이그레이션 47개, pgTAP 297/297(015 태그 40/40), db:praise·praise-result·deletion 통과, api:praise-test 10/10, api:board-test A/B/C 각 14/14, build:check 통과. PR 리뷰 r2 수정: 태그 API 검사가 자기 증가분만 rate_usage에서 차감하고 동시 변경 시 실패하게 했으며, RPC 계약 5인자·칭찬 unit 18개 기록을 맞췄다. r2 재검증(Docker 29.1.3, Node 24.19.0): api:praise-tag-test 2회 연속 통과(9개 시나리오, 정리 성공, rate_usage 포함 전체 snapshot 보존), unit 120/120, lint·typecheck·산출물 통과. 화면 연결은 W20-B. [브리프](../plans/W20-A-praise-tags.md) · [검사 증거](../quality/reports/w20-a-praise-tag-check-2026-10-15.json) |
| W20-B | 목업 기반 목표 중심 화면 재설계 | DONE | B01~B07을 기존 UI02~UI05에 대응시켰다. 1~100알 포도 그래픽, 셀프 태그·메모 칭찬 시트(좁은 폭 하단 시트), 기록 상세·취소 시트, 연결 코드·판 권한 공유 패널, 기본 포도/정원 토큰을 구현했다. 서버·DB·계약은 바꾸지 않았다. 리뷰 r1 WARNING(일본어 문구)은 r2에서 한국어로 고쳤다. Claude 리뷰 확인(Node 24.19.0, Docker 29.1.3): lint·typecheck·unit 126/126·산출물·build:check 통과, api:praise-test·goal-test·connection-test·praise-tag-test 통과. 브라우저(로컬 A): 판 화면 320/360/393/768/1280px 가로 넘침 0·44px 미만 조작부 0·대비 미달 0, 정원 테마 393px 대비·넘침 통과, 393px 칭찬 시트·공유 패널 배치 확인, 저장 실패 시 입력 보존·같은 요청 키/본문 재전송·그래픽/개수 불변 확인(POST만 가로채 DB 쓰기 없음). TC-UI-MOCKUP-001의 나머지 단계(성공 저장 후 pop 1회·replay 미재생 브라우저 확인, reduced-motion, B02 생성·1/15/100알, 공유 코드 생성·복사·폐기, UI06/UI08/UI10 폭 측정)는 fixture 보존을 위해 미실행이며 W15 제품 수락에서 실행한다. [브리프](../plans/W20-B-mockup-ui.md) · [검사 증거](../quality/reports/w20-b-mockup-ui-check-2026-10-15.json) |

## W21 1차 로컬 마무리와 W22 출시 준비 (2026-10-19)

| ID | 범위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W21-A | 고정 도구·검사 격리 보완 | DONE | 선언된 pnpm/Node 선택, 임시 RPC cache 대기, 쿼터와 권한 경합 fixture 분리. 제품 API·RLS·SQL·상한 변경 없음 |
| W21-B | 로컬 회귀·화면 검증·기록 동기화 | DONE | unit 132·pgTAP 336·RPC 세션 96·API 270·브라우저 45화면 통과. 기존 fixture/쿼터 보존. 전체 제품 수락과 실기기/실제 로그인 통과를 뜻하지 않음 |
| W21-C | Codex 직접 소스 검토·1차 마감 | DONE | 사용자 2026-10-19 Claude 사용 중단 요청을 반영. f1d46fd의 3개 스크립트·호출 문맥·검사 근거를 직접 검토했고 해결되지 않은 변경 범위 결함을 발견하지 않음. 과거 Claude 403은 이력 보존. [검토 근거](../quality/reports/w21-codex-review-check-2026-10-19.json). PR·CI는 기존 절차 유지 |
| W22-A | 출시·수익화·마케팅 실행 문서 | DONE | 공식 자료·상호 참조·매출 산술 확인. 가격/전환율은 가설, 외부 개설·결제·게시·실제 매출 없음 |
| W22-B | 무료 이용·광고 수익 모델 비교 | DONE | 실제 노출/eCPM 산술·플랫폼 차이·선택형 보상·데이터 경계 문서 완료. 광고 SDK·보상 이용권·결제·실제 수익은 미구현·미검증 |
| W22-D | 웹 전용 출시 비교·DB/서버 점검·실제 사례 | DONE | 2026-10-29 검토 문서 완료. 로컬 HTTP 3·DB 읽기 전용 카탈로그·선별 단위 46·문서 정적 검사 통과. DB 18/18 RLS·53 migrations 확인. 웹 전용 결정·기능 변경·클라우드 개설/배포·전체 수락은 미실행. [검토](../web-only-launch-review.md) · [증거](../quality/reports/w22-d-web-launch-assessment-2026-10-29.json) |

[1차 변경 기록](../changes/2026-10-19-w21-local-closeout-and-launch-plan.md) · [직접 검토·광고 비교 기록](../changes/2026-10-19-codex-review-and-free-ads.md). 현재 2차는 반응형 웹앱 공개이며 실제 로그인과 공개 전 필수 TC는 W12~W15에서 구현·검증한다. 위 W22-A~D 결과는 당시 범위이며 현재 채널 결정은 W27-A를 따른다.

## W27 웹앱 전환과 운영 기반 (2026-11-03)

| ID | 범위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W27-A | 현재 상태 점검·웹앱 전환·서버/DB 시장조사 | DONE | 요구·개발 정책·설계 설명·검증 계획·진행표/등록부 동기화. Vercel/Cloudflare/Lightsail/Render·Supabase/Neon/직접 운영 비교. 문서 정합성·Codex 직접 검토 결과는 [증거](../quality/reports/w27-a-webapp-transition-check-2026-11-03.json). 공급자/예산 확정·서비스 개설·제품 수락과 구분 |
| W27-B | 배포 후보 빌드·런타임·환경 호환성 | DONE | Node 24.22.1 고정/배포 보안 하한, Next 16.4.5·잠금 파일, webpack·정책 JSON 정적 import, host/PORT·fixture 외부 제공 거절을 구현·검증했다. 전체 unit 206·check/build·격리 production 보안 HTTP 10·audit 통과. 실제 클라우드 빌드/Google/사용자 수락은 별도. [증거](../quality/reports/w27-b-runtime-security-check-2026-11-09.json) |
| W27-C | 웹 공개 안내·검색/캐시·정책/지원 동선 | IN_PROGRESS | C1의 공개 안내/문안 화면·개인 연락처 비대입·noindex/no-store 로컬 검증 완료. C2 최종 운영·공급자/정책·실제 공개 수락과 로그인 복귀는 후속 |
| W27-C1 | 공개 안내·연락처 경계·정책 문안 화면 기반 | DONE | 소개/도움말/개인정보/이용 안내/문의 5개 route 구현. unit 252·check/build·HTTP 20·데스크톱/모바일 10개 화면 검증. 개인 계정 연락처 자동 대입 없음. 정책은 공개 전 문안 표시이며 정식 공개 정책 완료와 구분. [근거](../quality/reports/w27-c1-public-information-check-2026-11-10.json) |
| W27-C2 | 최종 운영 연락처·처리방침·공개 수락 | IN_PROGRESS | 지원 주소 nemodong.studio@gmail.com·공개 운영자 네모동 확정/스테이징 환경 저장. 새 웹 배포는 사용자 보류. 실제 Google 전달 항목·공급자/국외 처리·시행일·운영 삭제/백업 검증 후 문안 확정. 초기 noindex 유지. 임의 개인 메일·허위 연락처 사용하지 않음 |
| W27-C2a | 확정 공개 연락처·스테이징 환경 설정 | DONE | **설정 저장/재조회·입력 검증 범위 완료.** 네모동·nemodong.studio@gmail.com. 새 배포와 실제 페이지 표시는 사용자 배포 보류로 미완료. [근거](../quality/reports/w27-c2a-public-contact-settings-check-2026-11-17.json) |
| W14-B | 무료·분리된 HTTPS 스테이징 배포/접근 보호 | DONE | Hobby/Active·서울 함수·Node24·검증 main 0143902의 실제 빌드 READY. All Deployments 인증 보호 적용 후 익명 요청 302 로그인 전환. 소유자 브라우저 홈/안내5·앱 세션 차단·CSRF 준비 확인. 실제 Google/제품 수락 0. 초기 기본 보호 범위의 운영 별칭 200과 수정도 기록. [근거](../quality/reports/w14-b-https-staging-check-2026-11-10.json) |
| W14-B1 | 네모동 Vercel 팀으로 스테이징 소유권 이전 | DONE | **이전 검증 완료 2026-12-11.** 대상 팀 Hobby, 동일 프로젝트와 배포 Ready, 기존 별칭, 환경 변수 이름 9개, All Deployments 보호·익명 302 확인. 유료 기능 선택 없이 이전했고 새 소스 배포는 보류 상태다. [근거](../quality/reports/w14-b1-staging-vercel-transfer-2026-12-11.json) |
| W14-C1 | 삭제 작업자·내부 예약·암호화 로컬 원장 검증 기반 | DONE | 로컬 SQL 56개·DB 426·전체 unit 260·실제 로컬 Auth/DB 8 통과. 원장 실패·Auth 장애·완료 확인 재시도·37일 보관·다른 사용자/기존 상태 보존 확인. 호스팅 원장/스케줄과 전체 백업 복원은 미구성. [범위](deletion-worker.md) · [근거](../quality/reports/w14-c1-deletion-worker-check-2026-11-10.json) |
| W14-C2 | 독립 운영 원장·정기 파기·백업/복원 | IN_PROGRESS | 실제 배포 gate는 false 유지. 계정 외 목표 파기/취소 내용의 복원 차단·요청 접수와 원장의 장애 경계·운영 스케줄·최신 원장 재적용/전체 복원 수락 필요. 운영 DB는 사용자 승인 후 27/56개 적용. 공급자 확인 만료로 29개 남음. 임시 플러그인 권한 원복/조회 완료 |
| W14-C2a | 암호화 전체 로컬 백업·삭제 계정 복원 경계 | DONE | pg_dump/pg_restore·실제 Auth 삭제·독립 원장 재적용 7건·전체 unit 264 통과. 원본/역할 보존·임시 DB/파일 정리 확인. 호스팅 백업/복원·스케줄 재개는 별도. [근거](../quality/reports/w14-c2a-account-restore-check-2026-11-11.json) |
| W14-C2b | 복원 사본의 전체 세션·인증 흐름 무효화 | DONE | **로컬 복원 안전성 보완 완료.** 백업 뒤 실제 로그아웃한 비탈퇴 사용자의 과거 세션 복원을 재현하고 전원 세션/토큰/인증 흐름·앱 grant 무효화·guard 거절·삭제 원장 재적용·원본/역할 보존/정리 9건·check/unit 271 통과. 호스팅 복원은 별도. [근거](../quality/reports/w14-c2b-restore-session-check-2026-11-17.json) |
| W14-D1 | 승인된 운영 DB 적용·권한 카탈로그·권한 원복 | BLOCKED | 운영 SQL 27/56·29개 남음. 사용자 승인 완료, 공급자 확인 창 만료로 중단. 읽기 전용 RLS 18/18·직접 DML/익명 definer/내부 역할 전환 0. 실제 Google/운영 수락과 별도. [재개 근거](../quality/reports/w14-d1-production-resume-check-2026-11-17.json) |

현재 다음 작업은 W14-C2 호스팅 원장/정기 실행·목표/취소 파기 복원, W15 분산 제한·직접 Auth 남용 방어, 실제 Google 로그인 이후 가입·세션·다중 계정 수락이다. 공개 연락처는 확정됐다. 로컬 SQL 58개, 스테이징은 57개 이력에 58개 소스가 대응한다. 운영 DB 기존 승인 목록은 27/56개로 공급자 확인 만료가 남아 있다. 새 소스 외부 업로드·배포는 사용자 요청으로 보류 상태다.

## W12 2차 출시 준비

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W12-A | 배포 요청별 서버 세션·쿠키·CSRF 문맥 | DONE | 암호화 Host 쿠키·관리 키 거절·요청별 Auth/get_me·32개 제품 route 공통 어댑터 전환. 새 단위 16개 포함 unit 148/148·로컬 Auth 5/5·고유 API 261/261·build:check 통과. [증거](../quality/reports/w12-a-session-check-2026-10-19.json) |
| W12-B | 가입 bootstrap·현재 인증 계정 문맥 | DONE | 새 SQL 2개·명시적 확인·정책 버전·원자적 계정/프로필·삭제 표시·최초 값 보존 RPC/API 완료. unit 159·DB 350·로컬 가입 10·A/B/C HTTP 24·세션 회귀 5·빌드 통과. 실제 Google/OTP·가입 UI·운영 정리 경합은 미완료. [증거](../quality/reports/w12-b-registration-check-2026-10-19.json) |
| W12-C | 실제 Google·갱신·로그아웃·초대 복귀 | IN_PROGRESS | 서버/로컬 Auth 검증 및 스테이징 HTTPS 단일 계정 실제 Google 복귀 확인. OTP는 사용자 결정으로 유예. 가입·활성 세션·다중 탭/사용자 수락·공유 제한/봇 방어는 후속. |
| W12-C2a | Google 웹 BFF·성인 가입·갱신·로그아웃 UI 기반 | DONE | 단위 231·check/build·격리 HTTP 13·실제 로컬 Auth/DB 8·로그아웃 회귀 6·비로그인 화면 2개 폭 확인. 기존 데이터 보존. Google 교환은 대체했으며 실제 Google 0. [증거](../quality/reports/w12-c2-google-web-auth-check-2026-11-09.json) |
| W12-C2b | 실제 Google 제공자·HTTPS 브라우저 수락 | IN_PROGRESS | 보호된 기존 배포(0143902)에서 지정 계정의 실제 Google 콜백과 가입 확인 화면 복귀를 검증했다. 가입 제출·활성 세션 갱신/로그아웃·다중 계정/기기·초대 복귀는 후속. |
| W12-C2b1 | 지정 계정 Google Cloud 프로젝트 등록 | DONE | **프로젝트 생성/접근 확인 범위 완료 2026-11-18.** Chagokchan / chagokchan / 194930525268. 생성 완료 알림·계정·대시보드 확인. OAuth/실제 로그인은 별도. [근거](../quality/reports/w12-c2b1-google-project-registration-2026-11-18.json) |
| W12-C2b2 | Google OAuth 동의 화면 등록 | DONE | **동의 화면 등록 범위 완료 2026-11-23.** 사용자 동의 후 ‘OAuth 구성 생성됨’, 앱 이름 차곡찬·지원 주소 nemodong.studio@gmail.com, 대상 외부·게시 상태 테스트 중을 확인했다. [근거](../quality/reports/w12-c2b2-google-oauth-consent-2026-11-23.json) |
| W12-C2b3 | 스테이징 Google 웹 클라이언트·제공자 연결 | DONE | **연동 설정 범위 완료 2026-11-24.** 웹 클라이언트 발급, 스테이징 제공자 활성화, 기본 주소와 로그인·재인증 복귀 경로 저장, Google 로그인 화면과 Supabase 콜백 일치 확인. [근거](../quality/reports/w12-c2b3-staging-google-oauth-2026-11-24.json) |
| W12-C2b4 | 스테이징 복구·네모동 실제 Google 콜백 | DONE | **2026-12-11.** 일시 중지된 Supabase 재개 및 정상 상태 확인. 첫 로그인 요청 만료 후 새 요청으로 Google 인증, `/signup` 복귀, 만 19세 이상 확인 화면과 미선택 상태를 확인했다. [근거](../quality/reports/w12-c2b4-staging-google-return-2026-12-11.json) |
| W12-C1 | 활성 Auth 세션 현재/전체 로그아웃 API | DONE | unit 199(신규 11)·새 로컬 Auth 사용자 2명/발급 세션 4개의 통합 6·production HTTP 10·build 통과. current/all 범위·다른 사용자 보존·폐기 JWT 재사용 거절·기존 데이터/사용자/세션 보존 확인. 갱신/만료 경합·로그아웃 UI·실제 제공자/HTTPS 브라우저 수락은 미완료다. [증거](../quality/reports/w12-c1-logout-check-2026-10-26.json) |
| W12-D | 재인증·계정 탈퇴 동선 | IN_PROGRESS | D1·D2a의 서버 증명/발급·재인증/탈퇴 BFF 로컬 검증 완료. 확인/접수 화면 구현. D2 브라우저·실제 제공자 수락과 W14 독립 원장/운영 파기는 후속 |
| W12-D1 | 서명한 재인증 증명의 최소 권한 grant 발급 | DONE | 새 SQL 2개(로컬 총 55)·서명 단위 4 포함 전체 235·DB 419(새 경계 13)·실제 로컬 Auth 기반 12 통과. 기존 데이터/키 설정 보존. 실제 Google 0. [증거](../quality/reports/w12-d1-reauth-proof-check-2026-11-09.json) |
| W12-D2 | Google 재인증·탈퇴 BFF/사용자 화면 | IN_PROGRESS | BFF·확인/접수 화면 구현. D2a 로컬 검증 완료. 실제 Google·HTTPS·브라우저 submit/다중 탭·계정 전환 수락은 미실행 |
| W12-D2a | 재인증/탈퇴 BFF·화면 기반과 로컬 Auth/DB 검증 | DONE | 전체 unit 249(새 경계 14)·check/build·격리 HTTP 15·실제 로컬 Auth/DB 8 통과. 다른 UUID 유지/보조 세션 폐기·동일 UUID 새 세션 grant/이전 폐기·삭제 접수/제품 접근 차단·기존 데이터/키 보존 확인. 실제 Google 0·물리 파기 미실행. [증거](../quality/reports/w12-d2-deletion-web-check-2026-11-09.json) |
| W22-C | 실제 출시 사례·출시 우선 실행안 | DONE | Daily·ABGT250·Linear의 당사자 회고와 최신 Play/TestFlight 문서 확인. 광고·유료 상품은 출시 후 비교 |

## W12-E 프로필 설정 후속

| ID | 기능 단위 | 상태 | 결과·다음 행동 |
| --- | --- | --- | --- |
| W12-E | 본인 표시 이름 설정·공유 상대 구분 | DONE | **로컬 구현·검증 완료.** PATCH /me·최소 권한 RPC·동명이인 보조 표시·구버전 미리보기 호환. unit 271·DB 437·실제 로컬 Auth 프로필 9/연결 13·연결 API 36·합성 브라우저 72·보안 HTTP 21·check/build 통과. 스테이징 SQL 2개 원자 적용·카탈로그 통과(57이력/58소스). 운영 DB 적용·새 웹의 실제 Google 수락은 별도 대기. [근거](../quality/reports/w12-e-profile-settings-check-2026-11-17.json) |

## W15-B 인증·초대 남용 방어 후속

실제 staging custom WAF 구성 없음·Google 시작 경로의 IP 공유 제한 미연결을 확인했다. 단일 관찰 규칙·단계별 검증·직접 Auth/지역별 카운터/15분 정책 경계를 [실행 초안](../plans/W15-B-auth-abuse-protection.md)에 정리했다. 외부 규칙 생성·게시·차단/부하 수락은 미실행이며 W15와 TC-RATE-001은 완료로 올리지 않는다.
