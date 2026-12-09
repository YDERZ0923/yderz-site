# GTA 6 공략 지도 — 배포 안내

YDERZ(와이더즈) GTA 6 공략 모음 정적 페이지입니다. `index.html` 한 장 + 지도 이미지 2장이면 그대로 배포됩니다.

## 2026-12-09 지도 전면 교체 — YDERZ 오리지널 고화질 레오니다 지도

- **무엇**: 1배 바탕 `map-leonida-low.jpg`를 **2400×3346**(비율 3000:4182 유지, q86 4:2:0, 1.44MB)으로 새로 그리고, 80배 벡터 캔버스(`map-vector.js`)의 팔레트·수심을 같은 톤으로 맞췄습니다. 락스타 공식 포스터 픽셀은 한 점도 쓰지 않고, `Open GTA 6 Map`(CC BY 4.0)의 `land / surface / roads / places` 벡터만으로 `work/gta6-map-original/render_v2.py`에서 처음부터 렌더했습니다(렌더 해상도 1.2배 슈퍼샘플 → 2400px, LANCZOS + 약한 언샤프).
- **바다·수계**: 해안선까지의 거리장(distance transform)으로 **수심 5단 밴드**(연안 청록 #2a6c68 → #235f60 → #1c5259 → #16424d → 외해 딥틸 #102d3a, 그 바깥 #0b1b29)를 칠하고, `shallow` 폴리곤(여울·석호)은 10%만 밝혀 평평한 판처럼 보이지 않게 했습니다. 수면에는 9·38·260px 스케일의 아주 옅은 노이즈를 더해 결을 살폈습니다.
- **지형·질감**: 육지는 #6d9463 바탕에 저주파 음영(±8%)과 미세 그레인, 해안을 따라 모래 테두리(내륙 침식 3px), 숲(#4a764e)은 스티플 질감, 도시는 #b8b5aa 바탕에 건물 #a4a39b + 윤곽선, 공항 활주로면(paved)은 미세 해치. 도로는 골목 #e2dfd5 1.0 → 일반 #eee9dd 1.45 → 간선 #f8f2e2 1.95(+케이싱) → 고속도로 #ffeab4 2.85(+케이싱)로 계층을 나눴습니다.
- **벡터 캔버스**: 같은 팔레트로 땅·숲·모래·도시·건물·도로를 맞추고, 수심 밴드를 `map-vector.js`의 `sea.s1~s5`로 넣었습니다(RETR_CCOMP로 구멍 포함, even-odd 채움, 육지 마스크를 2단위 침식해 밴드가 해안까지 닿게). 해안 모래 테두리도 캔버스에 추가. 2.6배 전환에서 물·땅 색이 튀지 않습니다.
- **한국어 지명**: 바이스 시티·포트 겔혼·엠브로시아·햄릿·키 렌토·바이스 비치·왓슨 베이·카프리·웨이닝 샌즈·글라리아나 키·그라스리버스·레오니다 호수·레오니다 해협 13개를 **화면 좌표 고정 크기**로 그립니다(`drawMapLabels`). 확대해도 글자가 커지지 않고, 배율 7.2 이상에서는 사라집니다. 좌표는 `places.json` 게임 좌표 → 퍼센트 변환값입니다.
- **핀·필터·드롭다운·모바일 390px**: 좌표계는 그대로(퍼센트 공간)라 8,704핀·방탄차 3대·랜디 17대 위치는 바뀌지 않았습니다. 390px·1440px 렌더에서 콘솔 오류 0, 가로 넘침 0.
- **되돌리기**: 이전 바탕은 `work/gta6-map-original/map-leonida-low-2026-12-08.jpg`, 이전 벡터는 `map-vector-2026-12-08.js`. `index.html`의 `mapImg width/height`를 1900/2648로 되돌리고 두 파일을 되돌리면 이전 지도로 복귀합니다(이전 팔레트는 `drawVecScene`의 VC 값도 함께 되돌려야 함).
- **검증(2026-12-09)**: 라이브 `https://yderz.com/gta6/` 1배·10배(도심/해변)·80배(골목)·390px 캡처, 전환 2.55↔2.65 비교. 캐처: `work/gta6-map-original/shots/`.

## 2026-12-09 아코디언 기본 접힘 · 화살표 확대

- **왜**: 사용자가 "아직도 공략 가이드 보면 드롭다운 되어있어 챕터1", "드롭다운 화살표 아이콘 좀 더 키워줘 잘 안보인다"라고 지적.
- **기본 접힘**: `/gta6/guides/`의 챕터 1 아코디언(`#ch1-missions`)에 붙어 있던 `open` 속성을 제거 — 챕터 1~5·위치·읽는 방법 **7개 모두 기본 접힘**. 상단 점프 칩을 누르거나 `#ch3-missions` 같은 해시로 들어오면 해당 아코디언이 자동으로 열립니다(기존 `hashchange` 처리 + 점프 칩 클릭 핸들러 추가: 같은 칩을 다시 눌러도 열림). 아코디언에 `scroll-margin-top:64px`를 넣어 열린 제목이 붙박이 상단 메뉴에 가리지 않습니다.
- **화살표**: 두 페이지 모두 11px `▾` 글자 → **28px 원형 배지 + 17px 굵은 셰브론(SVG, 시안 #38e1c4)**. `/gta6/guides/` `.gacc summary`, `/gta6/` `.sacc summary`. 열리면 180° 회전하고 배지·테두리가 밝아짐. 390px 모바일에서 한눈에 보이는 크기.
- **검증(2026-12-09)**: 390px·1280px 로컬 렌더에서 7개·5개 아코디언 모두 `open:false`로 시작, 칩 클릭 시 열림, 해시 진입 시 열림, 콘솔 오류 0. 캐처: `documents/yderz-dropdown-fix-2026-12-09/`.

## 2026-12-09 두 축으로 정리 — 공략 지도 + 공략 가이드

- **왜**: 사용자가 “난잡하다 지금”이라며 `/gta6/`에 미션 목록까지 겹쳐 있는 것을 지적하고, **“둘로만 쪼개자”**고 확정.
- **역할 분리**:
  - `/gta6/` = **공략 지도** — 인터랙티브 지도(핀·필터 칩) + 히든 차량·무기 팁 카드 + 핵심 바로가기 4개(공략 가이드 99편 · 놓치면 못 하는 미션 · 위치·차량 9편 · 랜디 17대).
  - `/gta6/guides/` = **공략 가이드** — 챕터 1~5 메인 미션 99편(챕터 5 엔딩 9편 포함) + 선택 임무 5편 + 위치·차량 9편을 한 페이지에서 아코디언으로.
- **허브에서 걷어낸 것**: 스토리 90편 카드 그리드(#story), 공략 가이드 100편 중첩 아코디언(.guides-strip), 상단 탭(전체/스토리/차량/팁/지도). `hub.js`에서 `renderStory`·`renderChapterChips`·`renderSections`와 탭 핸들러를 지웠고, 진행률(`발견 N/총`)은 화면에 남은 카드·핀만 센다.
- **가이드로 옮긴 것**: `/gta6/guides/story/`의 검증본(`⚠️ 놓치면 소멸` 앰버 줄 + `🚧 마감선` + 모바일 640px 이하 카드형 `table.mt`)을 `/gta6/guides/` 챕터 1~4 아코디언에 그대로 옮겼습니다. 표 머리글은 `해금 조건`(챕터 4는 `선행 조건`), `필수` 배지는 소음이 커서 뺐습니다. 챕터 2 선택 임무 5개는 별도 표를 없애고 커피타임 뒤 앰버 줄로만 남기고, `#ch2-side` 앵커는 안내 문단이 받습니다.
- **남긴 것**: `/gta6/guides/story/` URL은 404 방지를 위해 내용 그대로 두고 상단에 “공략 가이드로 통합했습니다” 배너만 넣었습니다. 개별 미션·차량 URL, `/gta6/guides/missables/` 체크리스트도 그대로.
- **내비게이션**: 전 페이지 상단 메뉴·브레드크럼·푸터의 `공략 허브` → **`공략 지도`**, `웹 공략 가이드` → **`공략 가이드`**(120개 파일 일괄 치환). 푸터의 `메인 미션 공략`은 `/gta6/guides/#ch1-missions`로 연결.
- **검증(2026-12-09)**: `https://yderz.com/gta6/`·`/gta6/guides/`·`/gta6/guides/story/` 모두 200, `sitemap.xml` 119개 URL 정상, 내부 링크·앵커 누락 0(전 사이트 자체 검사). 캐처: `documents/yderz-two-pillars-2026-12-09/`.

## 폴더 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(HTML·CSS·JS 한 파일). 외부 CDN 없음. 수집품·활동 핀 데이터도 이 안에 내장 |
| `map-leonida-low.jpg` | 지도 배경(저배율) — 2026-12-09 YDERZ가 Open GTA 6 Map 벡터로 새로 그린 **2400×3346**(q86, 1.44MB). 배율 2.6 미만에서만 쓰고, 그 위는 벡터 레이어가 대신 그립니다 |
| `map-vector.js` | 지도 벡터 데이터 — Open GTA 6 Map(CC BY 4.0) land·surface·roads + 수심 밴드(sea.s1~s5)를 3000×4182 퍼센트 공간으로 변환한 4.6MB(압축 약 1.6MB). 확대 시 브라우저가 직접 그립니다 |
| `map-leonida-clean.jpg` | 지도 배경 원본 — **HUD 없는 순수 지도**(Open GTA 6 Map 벡터를 촬영본 좌표계에 맞춰 렌더, 3600×5018). 2026-12-09 교체 |
| `map-leonida-ingame.jpg` | (이전) 직접 촬영 영상 합성 지도 3000×4182 — 게임 POI 아이콘·빨간 수배구역·한글 지명이 찍혀 있어 롤백용으로만 남김 |
| `map-leonida.jpg` | (이전) Rockstar 공식 포스터 지도 2400×3353 — 롤백용으로만 남겨 둠 |
| `map-ambrosia.jpg` | 방탄차 핀 상세에 쓰는 인게임 지도 캡처(엠브로시아 일대) |
| `README.md` | 이 문서 |

## 2026-12-08 통합 — Open GTA 6 Map

- **데이터**: [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) (CC BY 4.0)의 `locations.json` **8,555개 핀**을 한국어 카테고리 44종으로 분류해 지도에 얹었습니다.
  - 그룹: 수집품 · 활동 · 범죄 · 장소 · 기타 (카테고리 44종, 예: 히든 패키지 285 · 수집 카드 603 · 코카인 플라밍고 124 · 스턴트 점프 130 · 다리 밑 통과 202 · 랜덤 이벤트 845)
  - 원본 설명(영문)은 100자까지만 줄여 핀 상세에 넣었습니다.
- **좌표 보정**: 원본은 게임 지도 격자(x 176~631, y 218~774, 좌상단 원점)를 씁니다. 이걸 `map-leonida.jpg` 픽셀에 맞추려고
  1) 해안선 마스크로 1·2차 정합 → 2) 도로망(`roads.json`) 블록 상관 매칭 4회 반복으로 **3차 다항식 변환**을 구웠습니다.
  포스터의 지명 글자 위치는 실제 중심과 최대 100px 어긋나서 글자가 아니라 도로·해안 형상 기준으로 맞췄고, Vice City·Key Lento·Port Gellhorn·Hamlet·북부 5개 지역을 확대해 도로선이 포스터 도로 위에 얹히는 것을 눈으로 확인했습니다.
- **표시 방식**: 수천 핀을 DOM으로 만들면 느려서, 수집·활동 핀은 **캔버스 레이어**(`#pinCanvas`)에 그리고 탭하면 가장 가까운 핀을 찾아 상세를 엽니다. YDERZ 검증 핀 11개는 기존처럼 DOM 핀(라벨·발견 체크)으로 남겨 두었고, 그 주변 15px은 데이터 점을 비워 서로 가리지 않습니다.
- **기본 화면**: 처음에는 **YDERZ 공략 11핀만 켜져 있습니다.** 지도 위 `수집품 · 활동 · 장소 지도` 패널의 빠른 토글(**히든 패키지 · 스턴트 점프 · 다리 밑 통과 · 코카인 플라밍고 · 보물**)을 누르면 그 레이어만 켜지고, `카테고리 44종 전체 선택`을 펼치면 그룹·카테고리 칩과 `전체 켜기/끄기`가 나옵니다.
- **검색**: 상단 검색창은 블로그 공략과 동시에 전체 핀을 한글/영문으로 찾습니다. 결과는 지도 위 `~ 지도 핀 N개` 목록에 뜨고, 누르면 해당 핀으로 이동해 상세가 열립니다(꺼 둔 카테고리도 자동으로 켜짐).
- **출처 표기(CC BY 4.0)**: 지도 패널 상단·지도 범례·푸터에 `Map data: Open GTA 6 Map (CC BY 4.0) · 한국어 번역·좌표 보정`과 원 저장소 링크를 넣었습니다. 라이선스상 이 표기는 지우지 마세요.


## 2026-12-09 인벤 수준 초고배율 — 벡터 캔버스 레이어

- **왜**: 사용자가 인벤 지도(`gta6.inven.co.kr/db/map`)를 보며 "얘만큼 확대 돼야해"라고 함. 기존 구현은 `<img>` 1장(3600×5018)에 CSS `transform: scale()`을 걸어 최대 10배까지만 확대했고, 브라우저가 레이아웃 크기(PC 668px)로 래스터화한 그림을 늘리는 방식이라 최대 배율에서 흐릿했습니다.
- **인벤 지도 실측(2026-12-09 06:40)**: Leaflet+CRS.Simple, `maxZoom 7`, world 2200×2430, 타일 `.../tile/day/{z}/{y}_{x}.webp`(webp 1024px 원본을 256 CSS px로 4배 슈퍼샘플). 최대 줌에서 화면 폭에 지도 전체의 **0.68%** 만 보입니다(그래서 배율 환산 ≈147배).
- **방식**: 같은 Open GTA 6 Map 벡터 데이터를 브라우저 캔버스로 직접 렌더.
  - `map-vector.js` — `work/build_vec.py`로 생성. land 762 / shallow 112 / sand 185 / park 192 / urban 217 / paved 4 / building 2,634 폴리곤 + 도로 6,337줄(highway·main·minor·street)을 3000×4182 퍼센트 공간에 1/20px 정수로 저장(도로·폴리곤은 Douglas-Peucker 0.05px 단순화).
  - 배율 2.6 미만은 기존 래스터(`map-leonida-low.jpg`) → 그 위는 `#vecCanvas`가 배경을 대신 그림. 드래그·핀치 중에는 마지막 그림을 변환만 해 보여주고, 손을 뗀 뒤 140ms 후 현재 배율로 다시 그립니다(선명도·속도 양립).
  - 해안선은 land 조각마다 생기는 이음매를 피하려고 land 채우기 **아래**에 스트로크를 깔았고, 확대 시(fx>1.6) 건물 윤곽을 0.8px로 그립니다.
  - 도로 굵기는 `max(기본폭, 3000공간 최소폭) × 배율`에 종류별 상한(10·13·17·22px)을 둬 인벤처럼 확대해도 과하게 굵어지지 않습니다.
- **최대 배율**: `MAX_SCALE` 10 → **80**. 인벤 최대 줌(z=7)은 같은 지점에서 화면에 지도 폭 약 1.6%(약 60배 상당)를 보여 주므로 그보다 조금 더 깊습니다. 줌 버튼 1회 1.8배, 휠 1.2배, 핀치 최대 80.
- **좌표**: 핀 좌표계(퍼센트)는 그대로이고 배경만 같은 변환식으로 그리므로 8,584핀·랜디 17·방탄차 3 필터 위치는 1px도 바뀌지 않습니다(래스터↔벡터 50% 블렌드로 도로·해안 일치 확인).
- **진입 뷰**: 블로그에서 `?pin=`으로 들어오거나 핀을 누르면 배율 16(지도 폭 6%)으로 이동해 **목적지와 진입로가 함께** 보입니다. 핀 상세의 `지도 확대`는 45(골목 단위)로 더 들어가고, 거기서 80까지 확대할 수 있습니다.
- **로딩**: 지도 섹션이 화면 600px 앞에 오면 idle 시점에 `map-vector.js`를 미리 받습니다(첫 확대가 즉시 선명). 파일이 없거나 실패하면 기존 래스터로 그대로 동작합니다.

## 2026-12-09 지도 교체 — HUD 없는 순수 지도

- **배경**: 인게임 화면에 원래 떠 있던 차고·상점·미션 아이콘, 빨간 수배 구역, 한글 지역명이 지도 바탕에 그대로 찍혀 사이트 핀과 섞여 보였습니다. 원본 4K 영상은 Google Drive 다운로드 한도(`Quota exceeded`)로 받지 못해, 사진에서 아이콘만 지우는 방식은 회색 번짐이 남아 채택하지 않았습니다.
- **방식**: `downloads/gta6-map-clean/render.py` — Open GTA 6 Map(CC BY 4.0)의 `land / surface(sand·park·urban·paved·building) / roads` 벡터를 **촬영본과 같은 좌표계**(게임 격자 → 퍼센트 아핀, `s = 3.7863 px/unit`)로 3000×4182 공간에 렌더 → 3600×5018 JPEG(2.3MB).
- **결과**: 아이콘·수배구역·지역명 0개, 10배 확대에서도 선명. YDERZ 핀 15개와 Open GTA 6 Map 8,555핀은 같은 변환식을 쓰므로 좌표가 그대로 맞습니다.
- **출처 표기**: 이제 지도 바탕도 Open GTA 6 Map 데이터이므로 범례·푸터에 `지도 바탕·핀 © Open GTA 6 Map (CC BY 4.0) · 원작 © Rockstar Games`로 적었습니다. **CC BY 4.0 표기는 지우지 마세요.**
- **롤백**: `index.html`의 `id="mapImg"` `src`를 `map-leonida-ingame.jpg`, `width/height`를 `3000/4182`로 되돌리면 2026-12-08 촬영본 지도로 복귀.

## 2026-12-09 지도 필터 — 🛡️ 방탄차 3대 따로 보기

- **무엇**: 지도 필터 줄(`🚗 차량·장비`·`🎯 스토리`·`🔫 팁·무기`·`🏁 랜디 17대`) 옆에 **`🛡️ 방탄차 3대 3`** 칩을 붙였습니다. 누르면 방탄차 3대(데빌즈 로프 건틀렛·버번 윈저·쓰나미 조루쏘) 핀만 남기고 다른 차량·스토리·팁 핀과 수집품·활동 점(캔버스 레이어)을 모두 숨깁니다. 같은 칩을 다시 누르면 누르기 전 필터 상태 그대로 돌아옵니다.
- **따로 빼는 방식**: 랜디 17대처럼 `grp:"bulletproof"` 그룹으로 묶고, `state.solo`가 켜져 있는 동안 `pinVisible()`이 그 그룹만 통과시킵니다(`p1`·`p10`·`p11`). 핀은 금색 🛡️·26px로 다른 차량 핀과 구분됩니다. 다른 필터 칩을 누르거나 검색어를 입력하면 자동 해제.
- **상태 표시**: `aria-pressed`, `.map-filters.solo`(다른 칩 흐리게), 필터 아래 `#soloPanel` — 3대 이름·위치 목록(누르면 해당 핀으로 이동)과 `블로그 총정리` 링크가 뜹니다.
- **블로그 링크 최신화**: 세 방탄차 카드·핀 상세에 `총정리` 줄로 `https://blog.naver.com/yderz/224509263024`(GTA 6 방탄차 3종 총정리), 랜디 위시리스트 카드·전시장 핀에 `https://blog.naver.com/yderz/224509241523`(GTA 6 랜디 위시리스트 총정리)을 연결했습니다. 카드 하단에도 `총정리 ↗` 보조 링크 추가.
- **16대 → 17대**: 허브(가이드 목록·수집 카드·전시장 핀)와 가이드 목록 카드의 표기를 `17대`로 통일. 가이드 본문의 `보드 16대 + 맘바 GT 1대 = 17대` 구분은 사실이라 그대로 둡니다.
- **진행률 키**: 새 그룹 핀도 `DONE` 키는 카드와 같은 `h1`·`h6`·`h7`을 쓰므로, 카드에서 누른 발견 체크가 핀에도 그대로 유지됩니다.
- **되돌리기**: `.chip.cb` 버튼·`#soloPanel`·`renderSolo`/`syncFilterChips`/`state.solo` 관련 줄과 `.pin.g-bulletproof` CSS를 지우고 `p1`·`p10`·`p11`의 `grp:"bulletproof"`를 빼면 이전 상태로 복귀.

## 2026-12-09 공략 가이드 목록 — 기본 접힌 아코디언 (같은 날 두 축 정리로 허브에서는 제거)

- **이유**: 허브 상단의 ‘웹 공략 가이드 9편’ 목록이 항상 펼쳐져 있어 모바일에서 지도까지 스크롤이 길었습니다.
- **방식**: 제목 줄(`h2 > button#gsToggle` + 우측 `전체 보기 →`)만 남기고 목록은 `.gs-body` 안에 접어 둡니다. `grid-template-rows: 0fr → 1fr` 전환(.3초)으로 펼치고, `aria-expanded`·`aria-controls`·`inert`로 접근성 상태를 맞췄습니다. 접힌 높이는 14px 패딩 포함 약 62px.
- **유지**: 다크+바이스시티 네온 토큰(`--pink`/`--cyan`/`--card`)과 데스크톱 2열 그리드는 그대로이고, 상·하단 내비게이션의 `웹 공략 가이드` 링크(`/gta6/guides/`)도 변경 없습니다. `/gta6/#guides`로 들어오면 펼친 채로 열립니다. `<noscript>`에서는 목록을 펼쳐서 보여 줍니다.
- **되돌리기**: `gta6/index.html`의 `.guides-strip` CSS 블록과 `gsToggle` JS 20줄을 지우고 목록을 `section` 바로 아래로 옮기면 이전 모습으로 복귀.

## 2026-12-08 지도 교체 — 인게임 지도 합성

- **원본**: 사용자가 직접 촬영한 인게임 지도 영상 두 편
  - 전체 지도(넓게 보기): `attachments/2026-12-08/27286-….mp4` (1280×720, 100초, 5:55 PM)
  - 유튜브 `https://youtu.be/fAY2FuX-jKo` (4:55, 1080p60 업로드본) — 봇 확인 차단으로 파일 내려받기 불가, 720p 화면 캡처로도 원본보다 해상도가 높지 않아 베이스로는 쓰지 않음
- **제작 과정** (`downloads/gta6-map-video/` 스크립트)
  1. 4fps 프레임 399장 추출 → SIFT 특징점으로 프레임 간 이동(순수 평행이동, 스케일 1.000±0.002) 추정 → 전역 최소자승으로 0.4px 이내 정합
  2. 2배 캔버스에 다중 노출 합성(`build2x.py`) — UI(상단 바·좌측 아이콘 열·머니·우측 범례) 마스크, 구름/미탐험 영역 제외
  3. 구름에 가린 7% 구역은 Open GTA 6 Map 벡터(육지·도시·도로)와 주변색 inpaint를 섞어 보정(`compose2.py`)
  4. 바다·먼바다는 거리 기반 합성색으로 정리해 타일 경계·UI 잔상을 제거(`finalize6.py`)
  5. 3000×4182로 리사이즈 + 언샤프. 최종 894KB
- **좌표 정합**: 게임 격자 → 이미지 선형 변환(`s = 3.7863 px/unit`, 원점 211.31/215.19). 육지 마스크 IoU **0.80**, 도로망을 겹쳐 바이스 시티·포트 겔혼·켈리 카운티에서 도로선 일치 확인
- **한계(솔직히)**: 720p 원본이라 최대 확대에서 부드럽습니다. 해상도는 주 전체 기준 약 1,450px(1배) → 2배 다중노출로 3,000px. 게임 POI 아이콘·한글 지명이 지도에 함께 찍혀 있습니다. (2026-12-09부터 이 파일은 롤백용이며, 라이브 배경은 `map-leonida-clean.jpg`)
- YDERZ 9핀은 기존 포스터 백분율을 3차 다항식 역변환으로 게임 좌표로 되돌린 뒤 새 지도 좌표로 옮겼습니다(`downloads/gta6-map-video/yderz_game_coords.json`).

## 2026-12-08 방탄차 핀 2개 추가

- **버번 윈저**: 스톡야드 사운드4사운드 스튜디오 — 지도 `x 73.45 / y 43.80`(%). Open GTA 6 Map의 `standout-vehicle-040 Buckingham Bourbon Windsor`(게임 좌표 499.4/451.7)와 같은 지도 데이터의 `Sound4Sound Studio`(499.8/452) 두 항목이 0.1% 안에서 일치하고, 인게임 지도 캡처(`attachments/2026-12-08/27298-…jpg` 미니맵, 빌딩 동쪽 고속도로 인터체인지)와도 맞습니다.
- **쓰나미 조루쏘**: 피콕 베이 남쪽 피콕 이스테이트 저택 차고 — 지도 `x 68.70 / y 68.20`(%). `standout-vehicle-068 Granforma Tsunami Zorrusso`(479.3/595.6) 기준이며, `Peacock Estate Stunt Jump`(66.69/67.88)에서 동쪽으로 약 16게임 단위.
- 두 핀 모두 `?pin=bourbon-windsor` / `?pin=zorusso` 딥링크와 `POSTS`의 `h6`·`h7`(히든 차량 카드)로 연결했고, 상세 카드의 링크 문구는 blog.naver.com이 아닌 URL이면 **웹 공략 보기**로 나옵니다. 가이드 쪽 CTA도 `/gta6/?pin=…`로 바꿔 왕복이 됩니다.

## 2026-12-08 랜디 위시리스트 웹 가이드 + 핀 4개

- 가이드: `/gta6/guides/randy-wishlist/` — 16대 무손상 지급액 표, 상태 보너스 수리 동선, ¡달레 맘바! 4단계 해금, 트랙스·딜리버리 데이. 이미지는 `gta6/guides/assets/randy-wishlist-1~8.webp`(직접 플레이 5 + 자체 카드 3).
- 원고 출처: `downloads/gta6-randy-wishlist/post.txt`(16대 목록) + `drive/03-16cars.png`(지급액 카드). 블로그 11-26 글(17대)과 위치 표기가 갈리는 차량은 새 글 기준을 따랐습니다.
- 핀 좌표 근거(모두 `map-leonida-ingame.jpg` 3000×4182 기준 %):
  - **랜디 전시장**(`randy-wishlist`) `x 57.00 / y 49.70`: Open GTA 6 Map의 `Fence Randy`(429.7/485.3 → 56.97/49.49)와 `Under the Bridge: Leonida Auto World`(430.2/488.9 → 57.09/50.11)가 0.2% 안에서 일치. 이 일대가 **Balsero**(한국어 표기 ‘발세로’)로, 블로그의 “발세로 리오나이다 오토 월드”와 같은 곳입니다. 인게임 강도 화면(`randy-wishlist-4.webp`)의 마커도 이 구역입니다.
  - **맘바 GT**(`randy-mamba`) `x 80.40 / y 41.95`: `Declasse Mamba GT (Randy's request)`(528.3/441.3)와 `Leaf Links Golf Club`(81.87/41.73) 사이 — 리프 링크스 저택가.
  - **베이사이드 딜러십**(`randy-bayside`) `x 72.37 / y 46.33`: `Status Auto Imports`(494.8/466.6). 윈저 드롭·주빌리·이탈리 RSX·덥스타가 모여 나오는 전시장.
  - **사우스사이드 전시장**(`randy-southside`) `x 64.30 / y 63.50`: `Pfister Growler`(460.4/566.7)·`Bravado Banshee`(461.0/568.3) 요청 스폰 지점(육각 전시장).
- 핀 단위로 상세 카드를 덮어쓸 수 있게 `PINS` 항목에 `title`·`loc`·`warn`·`url`·`kind`를 선택 필드로 추가했습니다(없으면 `POSTS` 값 사용). 랜디 핀은 모두 `h8` 카드를 공유하고 상세 링크는 웹 가이드로 갑니다.
- 가이드 목록(`/gta6/guides/`)·허브 상단 ‘웹 공략 가이드 9편’·`sitemap.xml`에 함께 등록했습니다.

## 2026-12-08 랜디 위시리스트 17대 개별 핀

- **17대(보드 16대 + 맘바 GT)를 각각 개별 핀으로** 지도에 올렸습니다. 기존에는 묶음 핀 2개(`randy-bayside`·`randy-southside`)였는데, 차마다 위치·지급액이 달라 개별 핀으로 나눴습니다. `?pin=randy-bayside`는 4번 윈저 드롭, `?pin=randy-southside`는 15번 밴시로 넘어갑니다(`PIN_ALIAS`).
- 핀 본체에는 **번호 배지(1~17)** 가 들어가고, 상세 카드에 **위치 · 무손상 지급액 · 추적기 · 가이드 링크(가이드 표 `#cars`)** 가 뜨니다. 확인 체크는 차마다 따로 저장됩니다(`gta6.v1.r1` … `r17`).
- 지도 위 **`🏁 랜디 17대`** 칩으로 17대만 켜고 끌 수 있습니다(기본 켜짐). 딥링크로 열면 4배까지 바로 줌인해 전시장에 모인 핀도 구분됩니다.
- 가이드 표(`/gta6/guides/randy-wishlist/`) 16행 각각에 **`지도 보기`** 링크(`/gta6/?pin=randy-…`)를 달았고, 표 아래에 맘바 GT(`randy-mamba`) 지도 링크를 넣었습니다.
- 좌표 근거 — 게임 격자(`gta6-map-source/locations.json`)를 `downloads/gta6-map-video/xform.py`의 `game_to_pct()`로 변환했습니다. 같은 전시장에 모인 베이사이드 4대는 서로 눌리지 않게 ±0.3~0.45%만큼 미세 오프셋을 줬습니다.

| # | 차량 | 딥링크 slug | 게임 x / y | 지도 % x / y | 데이터 원본 |
| --- | --- | --- | --- | --- | --- |
|  1 | 그랑포르마 조루쏘 | `randy-zorrusso` | 575.30 / 508.40 | 91.39 / 53.41 | vehicle-request-013 Granforma Zorrusso (Randy's request) |
|  2 | 페가시 비텔로 | `randy-vitello` | 532.50 / 394.10 | 81.28 / 34.03 | vehicle-request-006 Pegassi Vitello (Randy's request) |
|  3 | 페가시 인퍼너스 | `randy-infernus` | 485.66 / 487.19 | 70.20 / 49.81 | parking-garage-007 Vice-Dale Police Parking (크로스타운 경찰 압류 주차장) |
|  4 | 버킹엄 윈저 드롭 | `randy-windsor-drop` | 494.81 / 466.62 | 72.79 / 46.03 | car-dealership-001 Status Auto Imports + 북동 코너 오프셋 |
|  5 | 페가시 토로스 | `randy-toros` | 512.10 / 544.60 | 76.45 / 59.55 | garage-013 Pegassi Residences Garage |
|  6 | 페가시 템페스타 | `randy-tempesta` | 573.60 / 478.60 | 90.99 / 48.36 | bar-059 Eden Grove (에덴 그로브 마리나 호텔) |
|  7 | 애스콧 파라곤 | `randy-paragon` | 572.90 / 496.70 | 90.53 / 51.83 | bar-053 The Banana Hole (오션 비치 쇼어드라이브) |
|  8 | 오셀럿 저귤라 | `randy-jugular` | 468.28 / 416.72 | 66.09 / 37.87 | vehicle-spawn-082 Ocelot Jugular (벨빌) |
|  9 | 버킹엄 주빌리 | `randy-jubilee` | 494.34 / 466.25 | 72.30 / 46.28 | vehicle-spawn-165 Buckingham Jubilee (딜러십 내부) |
| 10 | 그로티 이탈리 RSX | `randy-itali-rsx` | 494.81 / 466.62 | 72.67 / 46.78 | car-dealership-001 Status Auto Imports + 남쪽 코너 오프셋 |
| 11 | 피스터 그라울러 | `randy-growler` | 461.22 / 570.40 | 64.42 / 63.92 | car-dealership-002 Übermacht Showroom (북쪽 육각) |
| 12 | 브라바도 건틀렛 헬파이어 | `randy-gauntlet` | 291.40 / 509.20 | 24.27 / 53.55 | hidden-package-102 (카프리 호텔 정원)·random-event-716 (호텔 투숙객) |
| 13 | 피치아 퓨리아 | `randy-furia` | 527.60 / 471.00 | 80.12 / 47.07 | vehicle-spawn-084 (베스푸치 저택 진입로) |
| 14 | 베네팩터 덥스타 | `randy-dubsta` | 494.81 / 466.62 | 72.02 / 46.51 | car-dealership-001 Status Auto Imports + 입구 왼쪽 오프셋 |
| 15 | 브라바도 밴시 | `randy-banshee` | 460.75 / 568.22 | 64.31 / 63.55 | car-dealership-004 Sunrise Premium Autos (가운데 육각) |
| 16 | 갈리밴터 볼러 ST-D | `randy-baller-std` | 548.00 / 467.40 | 84.94 / 46.46 | under-the-bridge-113 Casanova Island Bridge 서쪽 섬 진입로 |
| 17 | 디클라스 맘바 GT | `randy-mamba` | 528.28 / 441.25 | 80.28 / 42.03 | vehicle-request-023 Declasse Mamba GT (Randy's request) |

- 해외 공략과 위치가 갈리는 차: **토로스**(테퀘스타 페가시 레지던스 / PowerPyx는 사우스사이드 육각 전시장), **파라곤**(오션 비치 더 바나나 홀 / PowerPyx는 베이사이드 딜러십). 가이드 표 문구를 기준으로 찍고, 핀 주의사항에 다른 스폰을 적어 두었습니다.

## 배포 상태 (2026-12-08)

| 항목 | 값 |
| --- | --- |
| 저장소 | `YDERZ0923/yderz-site` (Public) — 루트는 YDERZ 허브 랜딩, 이 공략 지도는 **`/gta6/`** |
| 배포 | GitHub Pages · Branch `main` / `/` (root) |
| 도메인 | `yderz.com` (루트) — 레포 루트의 `CNAME` 파일이 커스텀 도메인을 고정 |
| 공략 지도 주소 | `https://yderz.com/gta6/` (파일은 레포의 **`gta6/`** 폴더) · 공략 가이드는 `https://yderz.com/gta6/guides/` |
| DNS | Squarespace Domains에 GitHub Pages 사전 설정(A `185.199.108~111.153`, AAAA `2606:50c0:8000~8003::153`, `www` CNAME `yderz0923.github.io`) |
| 이메일 | 같은 도메인의 Google Workspace `MX`·`SPF`·`DKIM` 은 그대로 유지 |

### 내용 수정 → 배포

```bash
# 이 폴더(gta6-guide-web)가 원본입니다. 사이트 레포의 gta6/ 폴더로 복사해 커밋·푸시하면 1~2분 뒤 반영됩니다.
cp index.html README.md map-ambrosia.jpg map-leonida-ingame.jpg <yderz-site 체크아웃>/gta6/
cd <yderz-site 체크아웃> && git add -A && git commit -m "지도·공략 갱신" && git push
```

`CNAME` 파일은 지우지 마세요. 지워지면 커스텀 도메인 연결이 풀립니다.

### 처음부터 다시 붙일 때 (참고)

1. 빈 퍼블릭 저장소를 만들고 루트에 `CNAME`(`yderz.com`)·랜딩 `index.html`, 이 폴더 내용을 `gta6/`에 넣어 `main`에 푸시
2. 저장소 → Settings → Pages → Source `Deploy from a branch`, Branch `main` / `/ (root)` → Save
3. Custom domain 에 `yderz.com` 입력 → Save
4. Squarespace Domains → DNS → 사전 설정 `GitHub Pages` 추가 (GitHub 사용자 이름 = `yderz0923`), 기존 `Squarespace 기본값` 파킹 레코드는 삭제
5. DNS 확인이 통과하면 Pages 설정에서 `Enforce HTTPS` 체크

> `canonical`·`og:url` 은 실제 배포 주소(`https://yderz.com/gta6/`)로 설정되어 있습니다. 경로가 바뀌면 함께 바꿔 주세요.

## SEO

- `<title>`: GTA 6 공략 지도 — 방탄차·랜디 17대·수집품 8,555핀 인터랙티브 지도
- `description`: 스토리 13편·히든 차량·지도 핀·진행률 문구 포함
- `og:title` / `og:description` / `og:url` / `twitter:card` / JSON-LD(`CollectionPage`) 포함
- 배포 후 네이버 서치어드바이저·구글 서치콘솔에 사이트맵(`/sitemap.xml`)을 제출하면 좋습니다. 필요하면 `sitemap.xml`·`robots.txt`를 이 폴더에 추가하세요.

## 애드센스

- `index.html` 상단 `<head>`에 애드센스 로더 스크립트를 넣고, 본문의 `광고 자리 A`·`광고 자리 C` 주석을 풀어 `data-ad-client` / `data-ad-slot`을 채웁니다.
- 지도 바로 위·아래에는 넣지 않습니다(핀 오클릭 → 무효 클릭 위험).
- 애드포스트와 애드센스를 같이 쓸 때는 같은 화면에 두 광고망을 겹쳐 넣지 않습니다.

## 데이터 갱신

### 블로그 공략

- 공략 목록: `index.html` 안 `var POSTS = [...]` 배열. 항목 하나가 카드/리스트 하나입니다.
  - `id`: 체크 저장 키(`gta6.v1.<id>`), `tab`: `story` | `vehicle` | `tip`, `check`: 진행률 포함 여부
  - `url`: 블로그 원문 주소(`https://blog.naver.com/yderz/<logNo>`)

### 지도 핀

- YDERZ 핀: `var PINS = [...]` 배열. 좌표는 `map-leonida-ingame.jpg`(3000×4182) 기준 **백분율**입니다.
  ```js
  {id:"p1", slug:"bulletproof-car", post:"h1", cat:"vehicle", x:56.72, y:35.79, label:"방탄차"}
  ```
  `cat`은 `vehicle` | `story` | `tip`. `x`·`y`는 지도 이미지의 왼쪽·위에서부터의 %(핀 끝(tip) 기준).
- Open GTA 6 Map 핀: `index.html` 안 `var GTA6MAP = {...}` 한 줄이 전부입니다. 손으로 고치지 말고 `gta6-map-source/build_data.py`로 다시 만드세요.
  ```bash
  # gta6-map-source 폴더에서 (python3, numpy, opencv-python 필요)
  bash fetch.sh             # categories/districts/locations/roads/land/surface/labels 내려받기
  python3 prep.py           # 마스크 + 초기 아핀(해안선) + 2차 다항식 → cache/
  python3 align.py          # 도로망 블록 매칭 4회 → cache/cu3.npy·cv3.npy (최종 3차 다항식)
  python3 build_data.py     # out/map-data.js 생성
  python3 preview.py        # (선택) verify/gta6-map/preview-*.jpg 검수 이미지
  # index.html의 "var GTA6MAP={...};" 한 줄을 out/map-data.js 내용으로 바꾸면 끝
  ```
  지도 배경을 바꾸면 `prep.py`부터 다시 돌려야 합니다(그 전 좌표·정합은 이 지도 기준).
  `GTA6MAP.pins` 각 행: `[카테고리번호, x%, y%, 이름, 종류?, 지역?, 설명?]` — 없으면 뒤 항목 생략.
  카테고리 한국어 이름·기본 표시 여부는 `build_data.py`의 `KO`·`DEFAULT_ON`에서 바꿉니다.
- 지도 배경을 다른 이미지로 바꾸면 YDERZ 핀 `x,y`와 `align.py` 정합을 다시 해야 합니다.

### 딥링크·진행률

- **딥링크**: `index.html?pin=bulletproof-car` 처럼 YDERZ 핀 `slug`(또는 `p1` 같은 `id`)를 붙이면 지도 탭이 열리고 해당 핀으로 부드럽게 이동한 뒤 상세 카드가 열립니다.
  - 사용 가능한 슬러그: `bulletproof-car`(방탄차) · `bourbon-windsor`(버번 윈저) · `zorusso`(쓰나미 조루쏘) · `sentinel-85`(85' 센티넬) · `humvee`(군용 험비) · `drain-plunger`(뚫어뻥) · `randy-wishlist`(랜디 전시장) · `randy-mamba`(맘바 GT) · `randy-bayside` · `randy-southside` · `ch1-key-lento` · `ch2-port-gellhorn` · `ch3-vice-city` · `hidden-mission` · `money-glitch`
- **핀 상세 이동**: 카드 하단 `◀ 이전 / 다음 ▶`으로 현재 보이는 YDERZ 핀 순서대로 이동합니다(지도 확대율 유지).
- 진행률은 방문자 브라우저의 `localStorage`에만 저장됩니다(서버 없음). 초기화는 상단 `초기화` 버튼(두 번 누르기).

## 검수 메모

- 지도 배경은 **Rockstar Games 공식 레오니다 지도**(2026-11-19 공개 포스터판)의 지도 영역을 그대로 사용했습니다(지도 © Rockstar Games).
- YDERZ 핀은 지명 기준 근사 위치이며, 정확한 좌표·동선은 각 글의 지도 이미지를 봐야 합니다.
- Open GTA 6 Map 핀은 도로망 기준으로 보정했지만 근사 위치입니다. 수면에 떨어지는 핀 10%는 수중 발견물·낚시·운석처럼 원래 물/해안인 항목이 대부분입니다.
- 확인한 공략 26편(항목 27개, 뚫어뻥 카드가 4편과 같은 주소)만 링크했습니다. 추정 URL은 넣지 않았습니다.

## 2026-12-09 외부 공략 사이트 스크린샷 일괄 제거 (애드센스 심사 대비)

- **이유**: GTA BOOM 이용약관이 비상업용 전용이고, PowerPyx·GTA Base 등 외부 공략 사이트 캡처를 그대로 쓴 페이지는 애드센스 심사에서 위험합니다. 사용자와 협의해 웹 공략집에서는 외부 사이트 스크린샷을 전부 뺐습니다.
- **제거 범위**: `<figure class="shotfig">` 안의 외부 캡처 `<img>` 57개 블록 + 혼합 figure의 외부 컷 3장, 이미지 파일 99개(`git rm`). ep18~ep21 계열은 파일 안에 `출처: GTA BOOM` 워터마크가 찍혀 있었고, ep1~ep17 계열도 블로그 원고 기준 `이미지: PowerPyx`·`GTA BOOM` 표기가 확인된 컷입니다.
- **남긴 이미지**: 사용자가 직접 플레이한 영상·스크린샷에서 뽑은 컷(`bulletproof-car`, `bourbon-windsor`, `zorusso`, `sentinel-85`, `humvee`, `money-glitch`, `hidden-mission`, `randy-wishlist`), 자체 제작 인포그래픽 카드(`coffee-break`, `impounded-vehicle`, `girls-trip`, `daily-driver`, `moses`, `slam-dunk-2`, `hit-*-2`, `prologue-1`), 페이지 안 인라인 SVG 약도, 80배 지도·자체 OG 카드.
- **OG 교체**: 외부 캡처를 `og:image`로 쓰던 51개 페이지는 챕터4와 같은 자체 카드(`{slug}-og.jpg`, 1200×630, 배경 `map-leonida-low.jpg`)로 바꿨습니다. 생성 스크립트는 `work/gta6-clean/gen_og.py`(워크스페이스).
- **원칙(앞으로)**: 외부 공략 사이트 스크린샷은 웹 본문·OG에 넣지 않습니다. 새 미션 페이지를 만들 때는 인라인 SVG 약도 + 자체 OG 카드만 쓰고, 사진이 필요하면 사용자가 직접 찍은 컷을 받아 넣습니다.
