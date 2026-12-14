# 개인정보 안내 통합 검토 메모

공개 개인정보 안내의 정본은 `privacy/index.html`입니다. 날짜별 과거 원문은 `privacy/2026-11-25.html`(세 언어)과 `privacy/2026-08-13.html`(영문)에 보존하며 현재 안내의 각 언어에서 연결합니다. 이 메모는 개정마다 변경 근거와 검증 범위를 기록합니다.

## 2026-12-15 개정: 앱 1.2.0 출시 반영

- [확정 26-12-15] 사용자가 "필요한 작업 모두 포함해서 처리방침등 문서를 직접수정"하라고 요청했습니다. 앱 1.2.0에서 Singular 설치 측정과 일본 출시가 처음 나가므로 그에 맞춰 고쳤습니다.
- [사실: 앱 저장소 doyoonear/cyber-mallangi main 2bd4d8b] Singular Kids SDK 12.16.0, 동의 전 미실행·만 18세 확인·설정의 측정 끄기(`InstallationMeasurementCoordinator.swift`), PostHog 3.69.5 설정과 이벤트(`AnalyticsService.swift`), PostHog 호스트 `https://us.i.posthog.com`(`AnalyticsConfiguration.swift`), 앱이 여는 주소 `https://doyoonear.github.io/mallangi/privacy/`(`AppText.swift`, 언어 구분 없음), 일본어 앱 이름 もちもちスクイーズ(`config/app-store-branding.json`), 스토어 카테고리 LIFESTYLE·ENTERTAINMENT(아동 카테고리 아님, `fastlane/metadata/*category.txt`)를 확인했습니다.
- [사실: 2026-12-15 공개 문서 조회] Singular 개인정보 처리방침·약관(2026-07-12 갱신)에서 Singular Labs, Inc.의 처리자 지위, privacy@singular.net, 하위 처리자 AWS(미국), 보관은 Service Entitlement 기간·계약 종료 시 삭제를 확인했습니다. PostHog 문서에서 요금제별 이벤트 보관 기간(1년~최대 7년)과 IP 저장·GeoIP 기본 동작을 확인했습니다. PostHog 법인 주소·개인정보 연락 메일은 확인하지 못해 개인정보 안내 페이지 링크로 대신했습니다.
- 바뀐 내용: "향후 버전" 표현을 1.2.0 제공으로 바꾸고, 한국 개인정보 보호법의 처리방침 항목(보유 기간과 파기, 처리 위탁·국외 이전의 받는 자·시기·방법·거부 방법, 권리 행사, 안전성 확보 조치, 보호책임자, 권익 침해 구제, 변경)과 일본 개인정보보호법의 외국 제3자 제공 정보(국가, 미국 제도 정보, 받는 자의 조치)를 넣었습니다. 일본어판 제품명을 もちもちスクイーズ로 맞추고, 주소에 언어 표시가 없을 때 기기 언어의 본문으로 이동하는 인라인 스크립트를 넣었습니다.
- 넣지 않은 내용(확인 필요): PostHog 처리의 법적 근거, 실제 PostHog 요금제 보관 기간, Singular 계약의 실제 보관 기간, 광고 매체(X 등) 연결 여부, 일본 사업자 주소 공표 여부, 문의 메일 보관 기간, 관리 화면 접근 통제.
- [선택 26-12-15] 사용자가 개인정보 보호책임자와 일본법상 사업자 이름을 "App Store 판매자로 표시되는 개발자 이름 + 기존 문의 메일"로 표기하고 실명을 따로 쓰지 않기로 했습니다. 이름은 앱 저장소 `fastlane/metadata/copyright.txt`의 "© 2026 Doyoon Lee"를 근거로 Doyoon Lee로 적었습니다.

## 2026-12-10 통합(PR #2): 요청과 적용 범위

- [선택 26-12-09] 사용자가 “conflict 해결해서 머지해”라고 요청했습니다. 이전의 PR 게시까지라는 범위를 갱신하여 충돌 해결과 main 병합을 진행합니다.
- [사실: `.github/workflows/pages.yml`] main에 push되면 기존 GitHub Pages 배포 workflow가 자동 실행됩니다. 이 workflow는 이번 작업에서 수정하지 않았습니다.
- [사실: 이번 작업 범위] 공개 안내 사이트만 통합합니다. 앱 코드·계정 설정을 변경하거나 앱을 공개 출시하거나 광고를 시작·예약하지 않았습니다. 페이지 병합은 실제 Singular 수신이나 X 설치 측정 성공을 확인한 결과가 아닙니다.

## 충돌과 통합 근거

항목 | 확인한 내용
--- | ---
저장소 / PR | doyoonear/mallangi / https://github.com/doyoonear/mallangi/pull/2
작업 브랜치 | doyoonear/mallangi-privacy-measurement-ready
기존 PR 커밋 | 50cae7354230c23ab9783b6061a376d9ea4beaa6
통합한 main | c4f0c8d799d5807903f7990f805bd47f1cdb62e5
충돌 해결 커밋 | 1a735ddd4490bf2c8a9569dbf40ba98bb5172c43
확인일 | 2026-12-10

[사실: main의 `privacy/index.html`과 커밋 c4f0c8d] 기존 PR 작성 후 main에 수집 항목과 IP 처리 안내가 갱신되었습니다. main은 2026-11-25 적용 안내이며, PostHog가 각 이벤트의 네트워크 IP 주소를 받아 저장하고 국가·지역·도시 수준의 대략적인 위치를 추정한다고 설명합니다. 위치 서비스를 사용하지 않는다는 안내와 GPS 기반의 정확한 위치를 수집하지 않는다는 설명도 포함되어 있습니다. 이전 초안의 IP 폐기 설명은 현재 안내에서 제거하고 main의 내용을 세 언어에 반영했습니다.

[사실: main의 수집 항목과 충돌 해결 결과] 앱 열기, 조작 범주(누르기·끌기·늘리기), 대략적인 터치 영역(가운데·왼쪽·오른쪽·위·아래), 터치 수·지속 시간 구간, 말랑이 종류·색상 변경, 소리 설정 변경, 설정·지원 링크 열기, App Store 평점 요청 시점 설명을 세 언어에 보존했습니다. 기술 정보·임의 설치 식별자와 미국 처리 설명도 유지합니다.

[사실: 통합한 PR 안내] PostHog 품질 분석과 향후 버전의 선택적 Singular 설치 측정을 구분합니다. Singular에 대한 성인 확인과 명시적 동의, 거부해도 전체 기능 이용, 동의 전 SDK 미실행, 설정 철회와 이후 전송 중단을 설명합니다. Singular 선택·철회가 기존 PostHog 분석을 끄지 않는다는 점, 자동 삭제와 서비스별 삭제 문의 절차의 차이도 세 언어에 유지합니다. 일본어 제품명은 Mallangi입니다.

[사실: 과거 원문 파일] 2026-08-13 영문 원문은 당시 정책의 사본입니다. SHA-256은 `ab449e2e55d164c6d47b222f0860bdc8be39e8d44a6c2b66e45c422a4b44d82f`이며, 이번 통합에서 내용은 바꾸지 않았습니다. 현재 공개 안내와 같다는 이전 메모의 표현은 이 과거 사본에 대한 설명으로 정정했습니다.

## 앱 문서 대조 범위

[사실: 2026-11-12 문서 대조] 당시 앱 실행 규칙은 `/Users/doyoonlee/orca/workspaces/cyber-mallangi/mallangi-install-consent-ready/docs/operations/installation-measurement.md`에서 확인했습니다. Singular Kids SDK 12.16.0, 성인 확인·명시적 동의 전 미초기화, 설정의 설치 경로 측정 → 측정 끄기에서 `stopAllTracking()` 호출, 철회 후 재실행 차단, 생년월일 미수집, UserDefaults에 성인 확인·선택 상태·동의 안내 버전을 저장하는 계약을 대조했습니다.

같은 문서는 PostHog 유지, 커스텀 조작·매출 이벤트·딥링크·리타겟팅 미추가, IDFA 요청 코드 미추가, 자동 구매 수집·클립보드 귀속·ODM 끄기도 설명했습니다. 이 기록은 당시 문서와의 대조이며 현재 배포 앱·실제 SDK 전송·계정 설정을 다시 검증했다는 의미는 아닙니다. 페이지의 Singular 안내는 설치 측정 선택 화면을 제공하는 버전에 한정됩니다.

## 검증 결과

[사실: 2026-12-10 통합 후 정적 검사]

- 전체 HTML의 UTF-8 엄격 디코딩, 태그 짝, ID 중복, 로컬 링크·앵커 대상과 충돌 표지 부재를 확인했습니다.
- 한국어·영어·일본어에 동일한 6개 주제와 언어 속성, 제목 계층을 유지했습니다.
- 각 언어에서 main의 IP 저장·대략적 위치 추정·GPS 구분·추가 이벤트 항목과 Singular 동의 범위 설명을 확인했습니다. 현재 안내에는 이전 IP 폐기 단정이 없습니다.
- 기존 정책 사본의 해시가 유지됩니다. 스타일은 기존 PR과 동일하고 외부 스크립트는 0개입니다.
- 통합 후 일회성 로컬 서버에서 홈·지원·현재 안내·과거 원문 네 경로의 HTTP 200, HTML MIME·UTF-8을 확인하고 서버를 종료했습니다.
- 저장소에는 package.json이나 프로젝트 전용 lint·typecheck·test·build 명령이 없습니다. 공통 workflow가 Git 범위·비밀값·통합 상태와 게시 대상 HEAD를 검사합니다.

[사실: 이전 PR 검증] 로컬 정적 서버에서 홈·지원·개인정보 안내·과거 원문 네 경로의 HTTP 200과 HTML MIME·UTF-8을 확인했습니다. 코디네이터는 한국어 375px·영어 320px·일본어 375px에서 실제 렌더링과 가로 넘침 없음, 외부 스크립트 0개를 보고했습니다. 과거 화면 점검 캡처는 일회성 자료이며 이 문서의 정본 근거로 임시 경로를 유지하지 않습니다. 이번 통합은 문구를 바꾸고 레이아웃은 유지합니다. 실제 키보드·스크린리더 동작의 재검증은 수행하지 않았습니다.

## 남은 앱 출시 검토

[사실: 이번 작업에서 미검증] 다음 계정·앱 상태는 이 사이트 통합으로 확인되지 않았습니다. 이전 초안의 페이지 병합 차단 문구는 사용자의 새 병합 요청에 맞게 정리했으며, 미확인 내용을 완료된 것으로 바꾸지 않았습니다.

- 계정 Service Entitlement의 실제 보관기간, 원본 로그·집계 보고·백업·외부 반출의 보관·삭제 범위, 설치 데이터 식별과 서비스별 삭제 처리 절차.
- 파트너별 Restriction Type, 개인정보 공유 제한, 확률 기반 귀속 방지, 실제 수신자와 데이터. `limitDataSharing(true)`만으로 파트너 공유가 차단됐다고 판단하지 않았습니다.
- X MACT 파트너 연결, 집계 SKAdNetwork 호환성과 실제 API 수신, 개인별 설치 claim과 집계 측정의 구분.
- 최종 앱의 동의 전·거부·동의·철회·재실행 및 제외 항목 검증, 실제 설정 화면과 App Store 개인정보 표시, 국외 처리 고지, Singular 기능의 적용 버전·날짜.
- 일본 판매 지역. 일본어 정책 제공 자체가 일본 판매 가능 상태를 뜻하지 않습니다.

[제안] 신규 측정 기능의 앱 공개 출시나 광고 집행 준비를 판단할 때 위 항목을 실제 앱·계정 근거로 확인하고, 달라진 수신자·보관·선택권은 세 언어 안내에 함께 반영합니다.

## 확인 근거

- [main의 IP·위치 안내 변경](https://github.com/doyoonear/mallangi/commit/c4f0c8d799d5807903f7990f805bd47f1cdb62e5): 이번 통합에서 유지한 PostHog 설명의 직접 근거입니다.
- [공개 개인정보 페이지](https://doyoonear.github.io/mallangi/privacy/): main의 배포 대상입니다. 과거 원문과 현재 안내의 역할을 구분합니다.
- [Singular Data Processing Agreement](https://www.singular.net/terms/), [Singular 개인정보 처리방침](https://www.singular.net/privacy-policy/): 2026-11-12 조사에서 미국 처리·AWS 저장·계약 기준 보관과 개인정보 문의 주소를 확인했습니다. 계정별 실제 보관기간은 별도 확인 대상입니다. Singular 자체 웹 방문자·기업 고객의 정보와 앱 고객의 처리 데이터를 구분했습니다.
- [Export Logs FAQ](https://support.singular.net/hc/en-us/articles/360001216992), [Limit Data Sharing FAQ](https://support.singular.net/hc/en-us/articles/21629226722203), [X SKAdNetwork 안내](https://support.singular.net/hc/en-us/articles/360058891672): 2026-11-12 조사에서 기본 로그 보관값·파트너별 제한·API 기반 집계 경로를 확인한 근거입니다. 현재 계정의 확정 삭제기한이나 공유 차단·X 실제 수신 완료로 확대하지 않았습니다.
