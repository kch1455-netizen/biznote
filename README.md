# 비즈노트 (BizNote) — 국내 트랙 A 법인 실무 가이드 사이트

사장님·1인 법인·소기업의 카드·경비, 차량·세제, 세금·신고 실무를 공식 규정과 숫자로 정리하는 한국어 정적 사이트입니다.
`side-hustle/kr-blogs-plan.md`의 **트랙 A(1인 법인·소기업·자영업자 실무 해결사)** 초기 버전으로, 초기 가이드 5편과 후속 5편(임원 보수·가지급금·급여와 배당·4대보험·부가세 매입세액 불공제)까지 총 10편, 사이트 뼈대·법적 페이지를 포함합니다.

- 브랜드(가칭): **비즈노트 (BizNote)** — "사장님·1인 법인 실무 가이드"
- 기준일 / 확인일: **2026-12-19**(10호), 2026-12-18(9호), 2026-12-17(8호), 2026-12-16(1~7호)
- 도메인(라이브): `https://biznote.kch1455.workers.dev` (2026-12-17부터 모든 기준 URL을 이 주소로 통일). `biznote.kr`은 2026-12-16 확인 결과 다른 운영자의 Blogger 블로그가 사용 중이므로 쓰지 않습니다. 도메인을 새로 등록하면 아래 "도메인 바꾸기" 참고
- 문의 메일(가칭): `hello@biznote.kr` (도메인 미등록 — 실제 수신은 확인 필요)

## 폴더 구조

```
kr-biz-site/
├─ index.html                       홈
├─ guides.html                      실무 가이드 목록(주제별 + 예정 주제)
├─ about.html                       소개·편집 정책(#editorial)
├─ contact.html                     정정 요청·문의
├─ privacy.html                     개인정보처리방침(쿠키·Google AdSense 고지 포함)
├─ disclaimer.html                  면책 고지(세무사법·변호사법·금소법 한계)
├─ 404.html                         없는 페이지(루트 경로 링크)
├─ styles.css                       스타일(네이비/슬레이트 + 청록 포인트, 모바일 반응형)
├─ script.js                        모바일 메뉴, 목차 스크롤 추적, 체크리스트 저장(localStorage), 복사 버튼
├─ sitemap.xml / robots.txt / rss.xml
├─ _headers                         Cloudflare Pages·Workers 보안 헤더
├─ .nojekyll                        GitHub Pages Jekyll 처리 생략
├─ assets/
│   ├─ favicon.svg
│   ├─ og-default.png               1200×630 OG 이미지
│   └─ images/articles/             글 대표 일러스트 10장(1200×675)·카드 썸네일 10장(640×360)
├─ articles/<slug>/index.html       가이드 10편
└─ _tools/                          재빌드·검증 스크립트(정적 배포에는 영향 없음)
    ├─ build_site.py                페이지 셸·허브·법적 페이지·sitemap·RSS 생성
    ├─ content_a.py                 글 1~2편 본문 데이터
    ├─ content_b.py                 글 3~5편 본문 데이터
    ├─ content_c.py                 글 6~7편 본문 데이터(임원 보수·퇴직금, 대표이사 가지급금)
    ├─ content_d.py                 글 8편 본문 데이터(대표 급여와 배당)
    ├─ content_e.py                 글 9편 본문 데이터(4대보험 요율·취득신고·두루누리)
    ├─ content_f.py                 글 10편 본문 데이터(부가세 매입세액 불공제·공통매입세액 안분·가산세)
    ├─ validate.py                  HTML 태그 균형·내부 링크·JSON-LD·sitemap 검증
    └─ image_sources/               대표 일러스트 원본 PNG(배포 제외)
```

## 가이드 10편

| # | slug | 제목 | 주제 |
|---|------|------|------|
| 1 | `small-business-corporate-card-guide` | 소기업확인서로 법인카드 연회비·한도 우대받는 방법 (2026) | 카드·경비 |
| 2 | `corporate-card-usage-history-check` | 개인명의·법인명의 우리카드/신한/국민 법인카드 사용내역 조회 방법 (2026) | 카드·경비 |
| 3 | `corporate-car-logbook-tax-limit-2026` | 법인차·업무용승용차 운행일지 작성 기준과 1,500만 원 비용 인정 한도 (2026) | 차량·세제 |
| 4 | `corporate-car-green-payment-parking` | 법인차 바로녹색결제·공영주차장·다자녀 감면 적용 여부 정리 (2026) | 차량·세제 |
| 5 | `tax-invoice-deadline-penalty-2026` | 전자세금계산서 발급 기한·수정발급·가산세 한눈에 정리 (2026) | 세금·신고 |
| 6 | `executive-bonus-severance-tax-2026` | 임원 상여금·퇴직금 손금산입 요건과 정관·주주총회 정비 (2026) | 인사·급여 |
| 7 | `ceo-provisional-payment-tax-2026` | 대표이사 가지급금 — 인정이자 4.6%, 지급이자 손금불산입, 상여처분까지 (2026) | 세금·신고 |
| 8 | `one-person-corp-salary-vs-dividend-2026` | 1인 법인 대표 급여 vs 배당 — 2026년 법인세·건보료까지 넣은 손익분기 | 세금·신고 |
| 9 | `corp-four-major-insurance-rates-2026` | 2026년 1인 법인·소기업 4대보험 요율과 취득신고 — 무보수 대표 건보료, 입사 신고 14일, 두루누리까지 | 인사·급여 |
| 10 | `corp-vat-input-tax-deduction-trap-2026` | 법인 부가가치세 매입세액 불공제 함정 — 승용차·기업업무추진비·토지·공통매입세액 안분, 가산세까지 (2026년 2기 확정신고) | 세금·신고 |

모든 글에 공통으로 들어간 것:
- 상단 일반 정보 고지 + 하단 면책 문구: "본 글은 공개된 법령과 공식 안내를 바탕으로 정리한 일반 정보이며, 개별 세무·법률·금융 자문이나 신고 대행이 아닙니다."
- 확인일(글별 `check_date_ko`·최종 수정일), 읽는 시간
- 공식 출처 2개 이상(법령·기관 공시·카드사 공시·보도자료) 링크 목록
- 비교표 1개 이상, 계산 예시(`.calc-box`) 1개 이상, 자주 하는 실수, FAQ 6문항
- JSON-LD: `Article` + `BreadcrumbList` + `FAQPage`
- 관련 글 내부 링크 2개

## 재빌드·검증

```bash
cd side-hustle/kr-biz-site
python3 _tools/build_site.py     # HTML·sitemap·rss 재생성
python3 _tools/validate.py       # 태그 균형·내부 링크·앵커·JSON-LD·sitemap·면책 문구 검사
```

`validate.py`가 `ALL CHECKS PASSED`를 내면 통과입니다. 글을 추가할 때는 `_tools/content_a.py`(또는 `content_b.py`·`content_c.py`)의 `ARTICLES` 목록에 글 데이터(slug, title, toc, body, faq, sources, related)를 넣고 `build_site.py`를 실행합니다.

## 도메인·메일 바꾸기 (등록 후)

도메인이 정해지면 다음을 새 값으로 바꿉니다.

1. `_tools/build_site.py`의 `BASE`(현재 `https://biznote.kch1455.workers.dev`), `EMAIL`(현재 `hello@biznote.kr`) — canonical·og:url·JSON-LD·sitemap·rss·본문 메일 링크에 일괄 반영됩니다. `SITE_HOST`는 `BASE`에서 자동으로 따라갑니다.
2. `robots.txt`의 `Sitemap:` 줄, `assets/og-default.png`의 하단 도메인 문구(다시 생성하거나 이미지만 교체).
3. `python3 _tools/build_site.py && python3 _tools/validate.py` 재실행.

## 아직 하지 않은 것 (다음 단계)

- GitHub 저장소 생성·푸시, Cloudflare Pages/Workers 연결 (계획서상 철환님 단계)
- Google Search Console·네이버 서치어드바이저 소유확인 및 sitemap·RSS 제출
- Google AdSense 신청 및 승인 후 `ads.txt`·광고 코드 삽입 (현재 광고 코드 없음)
- 카드사·상품 데이터베이스(템플릿 A1), 세무 캘린더(템플릿 A2) 확장 및 Astro 전환(글 20~30편 이후)

## 주의

- 카드 연회비·적립률·약관, 주차요금·감면, 법령 시행일은 바뀔 수 있습니다. 각 글의 확인일과 출처를 주기적으로 재검증하세요(계획서 기준 6개월).
- 특정 회사명·차량번호·개인정보는 글에 쓰지 않았습니다. 카드사·기관 상호는 사실적 비교·설명 목적으로만 사용했습니다.
