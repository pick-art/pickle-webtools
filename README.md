# 무료 실무 도구 모음 — 배포 안내

정적 파일만으로 동작합니다. 서버·DB·빌드 과정이 없습니다.

```
webtools-site/
├─ index.html                      허브 페이지 (SEO·애드센스 슬롯)
├─ tools/
│  ├─ severance-unemployment-2027.html  2027 퇴직금·실업급여 계산기 (v3 · 2/29 입사 1년 판정 보정 · 단일 HTML, 외부 요청 0 · 원본: revenue/templates/2027-01-01-severance-unemployment-calculator/index.html)
│  ├─ annual-leave-2027.html      2027 연차 유급휴가·연차수당 계산기 (v2.2 · engine al2027-v2.2 · 단일 HTML, 외부 요청 0 · 원본: revenue/templates/2026-12-31-annual-leave-allowance-calculator/index.html)
│  ├─ smallbiz-2027-ics-calendar.html  2027 소상공인 세무·마감 일정 캘린더 .ics 생성기 (단일 HTML, 외부 요청 0 · 원본: work/dec29-v2.1-2026-12-30/webtool/index.html)
│  ├─ vat-evidence-checklist-2027.html  2027년 1월 부가세 확정신고 증빙 준비 체크리스트 (+ vat-evidence-checklist-A4.pdf 체크리스트 A4 1페이지 PDF)
│  ├─ seollal-notice-generator-2027.html  2027 설 연휴 매장 공지 문구 생성기 (+ seollal-notice-checklist-A4.pdf 체크리스트 A4 1페이지 PDF)
│  ├─ yearend-missing-docs-2026.html  2026년 귀속 연말정산 간소화 미조회분 체크리스트
│  ├─ rent-credit-2026.html       2026년 귀속 월세 세액공제 자격·공제액 계산기
│  ├─ card-threshold-2026.html    2026년 연말정산 카드 소득공제 25% 문턱 계산기
│  ├─ car-tax-calculator.html      2027 자동차세 연납 계산기
│  ├─ parttime-wage-calculator.html 2027 알바 인건비·주휴수당 계산기
│  ├─ facility-checklist.html      일일 시설 점검 체크리스트
│  ├─ invoice-generator.html       견적서·청구서 생성기
│  ├─ subscription-calculator.html 구독료 계산기
│  ├─ tax33-calculator.html        프리랜서 원천세 2.2% 계산기 (2027 지급분) — 2026년 3.3% / 2027년 2.2% / 2027년 예외 직종 3.3% · 실수령액 역산 · 5월 종합소득세 참고 시뮬레이터 (v2.2, 2026-12-31)
│  ├─ yearend-dual-income.html     맞벌이 연말정산 몰아주기 비교 계산기
│  ├─ simplified-vat-calculator.html 간이과세자 1월 부가세 계산기
│  ├─ store-margin-calculator.html 매장 하루 매출·마진 계산기
│  └─ reorder-calculator.html      발주점·적정 발주량 계산기
├─ assets/
│  ├─ severance_unemployment_thumb.png  2027 퇴직금·실업급여 계산기 (og:image 겸 허브 카드 썸네일 1600×1000)
│  ├─ annual_leave_thumb.png       2027 연차 유급휴가·연차수당 계산기 (og:image 겸 허브 카드 썸네일 1600×1000)
│  ├─ smallbiz_ics_thumb.png      2027 소상공인 세무·마감 일정 캘린더 .ics 생성기 (og:image 겸 허브 카드 썸네일 1600×1000)
│  ├─ invoice.png                  썸네일
│  ├─ subscription.png
│  ├─ tax33.png
│  ├─ yearend_dual.png             썸네일
│  ├─ yearend_dual_mobile.png      모바일 화면
│  ├─ vat_thumb.png · vat_preview.png · vat_mobile.png    간이과세 부가세 계산기
│  ├─ store_margin_thumb.png · store_margin_preview.png · store_margin_mobile.png   매장 마진 계산기
│  ├─ reorder_thumb.png · reorder_preview.png · reorder_mobile.png   발주점·발주량 계산기
│  ├─ facility_thumb.png · facility_preview.png · facility_mobile.png   일일 시설 점검 체크리스트
│  ├─ parttime_thumb.png · parttime_preview.png · parttime_mobile.png   2027 알바 인건비·주휴수당 계산기
│  ├─ car_tax_thumb.png            2027 자동차세 연납 계산기
│  ├─ card_threshold_thumb.png     2026년 연말정산 카드 소득공제 25% 문턱 계산기
│  ├─ rent_credit_thumb.png        2026년 귀속 월세 세액공제 자격·공제액 계산기
│  ├─ vat_checklist_thumb.png      2027년 1월 부가세 확정신고 증빙 준비 체크리스트
│  ├─ seollal_notice_thumb.png     2027 설 연휴 매장 공지 문구 생성기
│  ├─ yearend_missing_docs_thumb.png  2026년 귀속 연말정산 간소화 미조회분 체크리스트
│  └─ preview.png                  전체 화면 미리보기
├─ sitemap.xml
└─ robots.txt
```

## 1. 배포 전에 바꿨던 것 (이미 반영됨)

1. **도메인**: `index.html`·`tools/*.html`의 `link rel=canonical`, `og:url`, `og:image`, JSON-LD URL 과 `sitemap.xml`, `robots.txt` 를 실제 주소 `https://pick-art.github.io/pickle-webtools/` 로 바꿨습니다.
2. **광고 코드**: `index.html`·`tools/*.html` 의 `<div class="ad-slot">` 안에 애드센스(또는 제휴 배너) 코드를 넣습니다. 지금은 자리 표시 안내문만 있습니다.
3. **문의 메일**: 아직 공개 연락처를 넣지 않았습니다(푸터는 `© 2026 피클 상점`만 표시). 연락처를 공개할 때 푸터에 추가합니다.

## 2. GitHub Pages 배포 (완료)

저장소: `https://github.com/pick-art/pickle-webtools` (public, main / root 에서 배포)
사이트 주소: **https://pick-art.github.io/pickle-webtools/**

수정한 내용을 올리려면:

```bash
cd revenue/webtools-site
git add -A && git commit -m "사이트 수정" && git push
```

1~2분 뒤 사이트에 반영됩니다.

## 3. Cloudflare Pages로 올리기

1. Cloudflare 대시보드 → **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. `webtools-site` 폴더를 통째로 업로드 (빌드 명령·출력 디렉터리 없음)
3. 배포 후 `*.pages.dev` 주소가 나옵니다. 도메인을 연결하면 그 주소로 canonical을 바꿉니다.

## 4. 배포 후 확인

- `/` — 허브 페이지가 열리고 네 도구 카드가 보이는지
- `/tools/invoice-generator.html` — 품목 입력 → 합계 계산 → 인쇄 미리보기
- `/tools/subscription-calculator.html` — 초기 예시값과 합계 계산
- `/tools/tax33-calculator.html` — 프리랜서 원천세 2.2% 계산기 v2.2: 지급일 기준 세율 선택 3종(`2026년 지급분 · 3.3%`(2026-12-31까지 지급) / `2027년 지급분 · 2.2%`(2027-01-01부터, 기본) / `2027년 예외 직종 · 3.3%`) → 세전·실수령액 계산, 실수령액 → 세전 계약금액 역산, 2026년 vs 2027년 같은 금액 비교, 예시 3종(100만 → 978,000원 · 300만 → 2,934,000원 · 1,000만 → 9,780,000원), 5월 종합소득세 참고 시뮬레이터(누진세율 6~45%), FAQ 4문항, `.ics` 캘린더 도구 링크. v1 공유 링크(`yr` 없음)는 2026년 3.3%로 열림. 자동검증 833/833 PASS(2026-12-30)
- `/tools/yearend-dual-income.html` — 부부 총급여 입력 → 세 시나리오(남편/아내/절반) 결정세액 비교
- `/tools/severance-unemployment-2027.html` — 2027 퇴직금·실업급여 계산기 (v3 · 자동검증 3,509/3,509 PASS): 입사일·퇴직일·최근 3개월 임금으로 퇴직금(평균임금·통상임금 중 큰 금액, 1년 이상·주 15시간 이상 판정)과 실업급여(구직급여: 기초일액 평균임금·통상임금 중 큰 금액, 2027-01-01 이직 기준 하한 68,480원·상한 70,568원·2026년 이직 기준 66,048원·68,100원 자동 구분, 소정급여일수 120~270일)를 탭 3개(퇴직금/실업급여/함께 보기)로 함께 계산. 재직일수·퇴직 전 3개월 총일수 자동 계산, 2/29 입사자 1년 판정 보정(2025-02-27 365일 대상 아님 / 2025-02-28 366일 대상), 빠른 예시 3건, 결과 링크·요약 복사, A4 인쇄, localStorage 저장, 예상 참고용 고지. 기본 예시 퇴직금 5,741,627원·구직급여 10,272,000원·합계 16,013,627원
- `/tools/annual-leave-2027.html` — 2027 연차 유급휴가·연차수당 계산기 (v2.2 · engine `al2027-v2.2` · 자동검증 4,217/4,217 PASS): 입사일·기준일(기본 2027-01-01)·통상임금(시급/월 통상임금)·1일/주 소정근로시간·사용한 연차·5인 이상/미만·출근율 80% 이상/미만(개근한 달 수)·단시간 비례(주 40시간 미만, 시간 단위·1시간 미만 올림) → 발생 연차 일수(1년 미만 1개월 1일 최대 11일 · 1년 이상 15일 · 3년 이상 2년마다 1일 가산 최대 25일)·미사용 연차·연차수당 즉시 계산. 2027 최저임금 10,700원 넣기 버튼·최저임금 미달 경고, 계산 내역 4단계, 결과 링크·요약 복사, A4 인쇄, localStorage 저장, 예상 참고용 고지. 기본 예시(2022-04-01·2027-01-01·시급 12,000·사용 6일 → 16일/10일/96,000원/960,000원)
- `/tools/smallbiz-2027-ics-calendar.html` — 2027 소상공인 세무·마감 일정 캘린더 .ics 생성기 (v2.1): 사업자 유형 3종(개인 일반과세자·개인 간이과세자·면세사업자) × 6개 옵션(상용 직원·일용직·프리랜서·지방세·성실신고·분납) → 기본 49개·모든 옵션 83개 일정을 RFC 5545 `.ics`(Asia/Seoul, 09:00, 알림 4종)로 브라우저에서 생성·다운로드. 프리랜서 원천세 2027-01-01 지급분부터 2.2% 안내, 12개월 미리보기·일정 목록 복사·공유 링크(`?t=…`), 외부 요청 0·입력값 서버 전송 0. 자동검증 601/601 PASS
- `/tools/vat-evidence-checklist-2027.html` — 2027년 1월 부가세 확정신고(2027-01-25(월) 기준, 기준일 2026-12-27) 전 매출·매입 증빙 체크리스트. 개인 일반과세자(§49 · 2026년 제2기 7~12월) / 개인 간이과세자(§67 · 2026년 1~12월) 탭 분리 · 유형별 16항목 · 상태 4종(준비됨·확인중·미수령·해당없음)·진행률(해당없음 제외) · 상태·구분 필터 · 메모 120자(가명·약칭) · 요약 복사 · A4 1페이지 인쇄·PDF(`/tools/vat-evidence-checklist-A4.pdf` 템플릿) · 전체 초기화 · localStorage 저장 · 금액·주민번호 입력 칸 없음 (간이과세자 1월 부가세 계산기와 상호 링크)
- `/tools/seollal-notice-generator-2027.html` — 2027 설 연휴 매장 공지 문구 기본형 3종(카드용 짧은 버전·캡션) 자동 생성, 날짜·요일·휴무 일수 계산, 운영 준비 체크리스트 12항목, A4 인쇄·PDF, localStorage 저장 (`/tools/seollal-notice-checklist-A4.pdf` 체크리스트 A4 1페이지 PDF)
- `/tools/yearend-missing-docs-2026.html` — 간소화에 안 나올 수 있는 자료 12항목 체크리스트(먼저 확인 ⑪ 부양가족 자료제공 동의, 5단계 상태·메모·진행률(해당 없음 제외), 오공제 주의 3가지, 2027년 1월 일정, A4 인쇄·PDF 1페이지, localStorage 저장)
- `/tools/rent-credit-2026.html` — 총급여·종합소득금액·월세 입력 → 자격 요건 7항목·공제율(17%·15%)·연 1,000만 원 한도(부부 합산·배우자 추가공제)·예상 세액공제액
- `/tools/simplified-vat-calculator.html` — 업종·공급대가 입력 → 예상 납부세액·4,800만 원 면제 판정 (부가세 확정신고 증빙 준비 체크리스트로 이동 링크 포함)
- `/tools/store-margin-calculator.html` — 오늘 매출·카드 비중·수수료율·원가·월 고정비 → 오늘 순수익·손익분기 매출
- `/tools/reorder-calculator.html` — 현재고·일평균 판매량·리드타임·안전재고 → 발주점(ROP)·소진 예상일·권장 발주량·예상 발주금액
- `/tools/facility-checklist.html` — 프리셋 선택 → 정상·이상·해당없음 토글 → 점검률·미조치 KPI·요약 복사·CSV/JSON·A4 인쇄
- `https://<도메인>/sitemap.xml` — URL 목록이 보이는지
- Google Search Console / 네이버 서치어드바이저에 사이트·사이트맵 제출

## 5. 유지보수 메모

- 도구를 수정하면 원본(`revenue/templates/…`)을 고치고 `tools/`로 다시 복사합니다. (원본과 사이트 사본이 갈라지지 않게)
- 사이트 사본에는 하단에 `← 무료 도구 모음` 링크가 추가되어 있습니다. 원본 템플릿에는 없는 링크이므로 복사 후 다시 넣어야 합니다.
- 새 도구를 추가하면 `index.html`의 카드, `sitemap.xml`, 두 도구 하단 내비게이션을 함께 갱신합니다.
