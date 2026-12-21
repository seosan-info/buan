# buan — 부안군 생활정보

## 배포·정비 (2026-12-21)

- GitHub `seosan-info/buan` 공개 저장소 개통 · GitHub Pages(`main /`) 활성화 · `https://seosan-info.github.io/buan/`
- `index.html` 인라인 DATA 를 `data/*.json` 으로 외부화(2MB 이하 경량화), `tools/gen_guide.py` 가 `data/*.json` 을 읽도록 패치
- 지도: Leaflet/OSM 제거 → NAVER Maps API v3(`ncpKeyId=rsoqu5pd31`), `naverBusUrl` 모바일(`m.map.naver.com/bus/search`)·PC 분기
- 9번째 탭 `🎁 무료퀴즈`(free-quiz 링크)로 통일, 2026-12-21 기준 만료 할인·종료 축제 정리·신규 할인 반영


전북특별자치도 부안군의 생활 정보를 한 장에 모은 정적 사이트입니다. 2026-12-13 로컬 구축 뒤 2026-12-21 GitHub 저장소 개통·Pages 배포·정비를 마쳤습니다.

- 주소: `https://seosan-info.github.io/buan/`
- 기준 템플릿: 최신 표준(대전 대덕구 2026-12-13 판) 구조 그대로 + 부안 데이터 전면 교체
- 기준점: 부안군청(부안읍 당산로 91) `35.73165599, 126.73301133` — 나들이·축제 거리 계산과 위치 기본값
- 탭 9개: 🏥 병의원·약국 / 🛒 마트·편의 / 💪 운동·체육 / 🛝 놀이터·키즈 / 🚗 나들이 /
  🎉 축제·공연 / 🎁 내주변할인 / 🚌 버스노선표 / 🎁 무료퀴즈 (맛집·전체 탭 없음)
- 상단: 천안 스타일 노란 띠배너(`.dealdock`, 앱 모드에서 `hotdeal/?app=1`) · `🏠 전북 통합생활정보` ·
  `☆ 0` 즐겨찾기 · 읍·면 필터(건수 많은 읍면이 왼쪽, 가로 1줄 스크롤)

## 데이터

| 탭 | 출처 | 건수 |
|---|---|---|
| 병의원·약국 | 건강보험심사평가원 공개자료(2026.9.) + 카카오맵 진료시간 교차확인 | 112 (의원 83 · 약국 29, 보건기관 23 포함) |
| 마트·편의 | 카카오맵 공개 검색(2026-12-13) + 영업시간 panel | 190 (편의점 64 · 동네마트 95 · 대형 23 · 전통시장 4 · 생활 4) |
| 운동·체육 | 같은 카카오맵 수집 | 75 (헬스 36 · 골프 18 · 공공체육 13 · 무예 6 · 요가 2) |
| 놀이터·키즈 | 카카오맵 공개 검색(공원·놀이터·키즈카페) | 22 (공원·놀이터 21 · 키즈카페 1) |
| 아이 나들이 | 인근 26개 지역 사이트 나들이 풀 + 부안 명소 22곳, 부안군청 출발 OSRM 도로 소요시간(×1.03) | 1,670 (1시간 420 · 1~2시간 900 · 2~3시간 350, 부안 자체 42) |
| 축제·공연 | 인근 지역 공식 안내 — 2026-12~2027-02에 끝나는 일정, 2026-12-21 만료 정리 | 264 |
| 내주변할인 | 라이브 사이트 12월 할인 브랜드 합집합 × 부안 매장 확인 | 33브랜드 50개 지점 |
| 버스노선표 | 부안군대중교통정보(buan-pti.kr) 노선정보 + 부안군청 시외버스 시간표 | 농어촌버스 164편(66개 노선) + 시외·고속·공항 14개 방면 |
| 실시간핫딜 | 공용 `hotdeal/deals.json` 을 그대로 읽어 렌더(할인율 강조 가로 리스트) | 12개 카드(전체 104개) |

개인 휴대전화(010-)는 싣지 않았고, 확인되지 않은 값은 "확인 필요"로 남겼습니다.

### 버스 — 부안군 TAGO 도시코드 35380

국토교통부 TAGO 공식 도시코드 목록(`getCtyCodeList`)에서 부안군은 **35380**입니다(2026-12-21 `BM_CITY` 교정, 이전 37140은 totalCount 0).
다만 구축(2026-12-13) 때는 노선별 정류소 `routes.json` 을 만들지 않았으므로
시내(농어촌)버스는 부안군 대중교통정보 노선정보 164편을 그대로 읽어 첫차·막차·경유지를 정리했고,
노선별 정류장 지도(`routes.json`·노선도 모달)와 정류장 실시간 도착은 넣지 않고
"부안군 대중교통정보에서 확인" 안내로 대체했습니다. 각 노선 카드에는 카카오맵 실시간 위치 버튼이 있습니다.

## 화면·기능

- 상단 노란색 띠배너(`.dealdock`, 천안 스타일) → `hotdeal/` (설치 앱 모드에서는 `hotdeal/?app=1`)
- 읍·면 필터(`.townrow`): 둥근 필(`border-radius:999px`)·가로 1줄 스크롤(`flex-wrap:nowrap; overflow-x:auto`),
  **건수 많은 읍면 우선**(부안읍 187 · 변산면 80 · 진서면 27 · 줄포면 24 …), 켜진 칩을 다시 누르면 전체
- `sw.js`·`manifest.webmanifest` 로 홈 화면 추가 지원, `?notrack=1`·`navigator.webdriver` 조회수 제외
- 상단 `🏠 전북 통합생활정보` 버튼은 현재 창에서 `https://seosan-info.github.io/jeonbuk/` 로 이동
- `/guide/` 23쪽(주제 9 + 읍·면 13 + 목차)과 `sitemap.xml`(24 URL) 포함
- 푸터 제보 알약(지역 프리필 `부안군`), 쿠팡파트너스 대가성 문구(핫딜 탭에서는 푸터 숨김)

## 다시 만들기

```bash
cd /workspace/work/buan-raw
SHARD=0/3 python3 collect.py 270    # 카카오맵 검색 수집(1/3·2/3 샤드도 함께)
python3 collect_extra.py            # 공원·관광지·보건기관 보강
python3 merge.py && python3 classify.py
python3 panel_fetch.py              # 카카오 place panel3 영업시간
python3 clinics.py                  # 심평원 병의원·약국
python3 build_places.py             # places.json (clinic/pharm/mart/fit/park)
python3 kids_build.py               # 나들이 풀 + OSRM (kids_drive.json 캐시)
python3 events_build.py             # 축제·공연 (부안군청 기준 차로 2시간)
python3 deals_build.py              # 할인 브랜드 부안 지점
python3 bus_data.py                 # 농어촌버스 164편 + 시외 14방면
python3 assemble.py                 # index.html · data-clinic.js · routes.json · manifest · sw · robots
cd ../buan && python3 tools/gen_guide.py --check
```

## 검증 결과 (2026-12-13)

- 인라인 JS 5블록 + `data-clinic.js` + `sw.js` esprima 문법 오류 **0**
- 정적 감사(`audit.py`) — 중복 id 0 · 데이터 정합 문제 0(좌표·읍면·전화·링크·할인 지점 부안·축제 3개월)
- quickjs + DOM 셰임(`jstest.py`) — 9개 탭 렌더, 읍면 필터(전체 112 → 부안읍), 검색, 야간진료 6, 시외 탭
- Playwright(Chromium) 360·384·390·412px — 문서 `scrollWidth == innerWidth` → **가로 넘침 0px**(9개 탭 전부), 콘솔·페이지 오류 0
- 탭 카드 렌더(384px): 병의원 112 · 마트 185 · 운동 75 · 놀이터 22 · 나들이 271 · 축제 428 · 할인 34 · 버스 164 · 핫딜 12
- `/`·`/guide/` 23쪽·`/sitemap.xml`·`/robots.txt`·`/manifest.webmanifest`·`/sw.js`·`/data-clinic.js`·이미지 모두 로컬 200
- 나들이 OSRM: 직선거리보다 짧은 도로거리 0건(계산 오류 제외 5건 버림), 최대 180분
- 화면 캡처: `verify-shots/` (root·clinic·mart·fitness·park·kids·events·deal·bus·hotdeal)

## 남은 것·주의

- **TAGO 부안군 자료 없음** — 실시간 정류장 도착·노선도는 자료가 등록되면 켤 수 있습니다.
- 시외버스 시각은 부안군 시간표(2026-10 확인)·시외버스 통합예매·코버스 조회(2026-12-06) 값이라
  출발 전 예매처 확인 안내를 화면에 넣었습니다.
- 부안군은 읍·면 13곳이고 모두 3만 미만이라 동·읍·면 개별 페이지 기준(인구 3만)에는 부안읍도 못 미치지만,
  `gen_guide.py` 기본값(수록 3건 이상)에 따라 13곳 모두 `/guide/dong/` 페이지가 만들어졌습니다.
