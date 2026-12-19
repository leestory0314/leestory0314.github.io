# GA4 실측 2026-12-19 22:11 KST (4차) — 수집 0건 수정(REQ-032) 뒤

- 왜: 2026-11-17 전에 관리 화면 태그 '구성 설정' 5값이 게시되며 자동 `page_view` 가 꺼졌고, 코드에는 직접 보내는 줄이 없어 수집이 0건이었다.
- 도구·조건: `node tools/ga4-check.mjs <puppeteer-core 디렉터리> --out docs/qa/runs/20261219-ga4`. 앞 회차와 같은 5개 시나리오, 실 gtag.js 원문 사용, 수집 요청은 204 로 차단. 원본 `ga4-check.json`.

| 단계 | page_view | 쿠키 범위 | 판정 |
|---|---|---|---|
| 수정 전 | 0건 | 쿠키 없음 | ❌ |
| 코드에 `gtag('event', 'page_view')` 추가, `cookie_domain=leestory.com` 게시 상태 | 1건 | `.leestory.com`(하위 도메인 포함) 60일 | ❌ |
| 위 코드 + `cookie_domain=none` 게시(22:11 실 원문에서 확인) | 1건 | `leestory.com` host-only 60.0일 | ✅ |

- 결과: 마지막 단계에서 **13항목 전부 ✅.** `npa=1`, 이탈 시 `user_engagement` 1건, CSP 위반 0, 스크립트 오류 0.
- 범위: 저장소 파일을 운영 주소로 대신 응답한 실측이다. 운영 라이브 확인은 배포 뒤에 한다.
