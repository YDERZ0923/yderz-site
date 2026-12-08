# GTA 6 공략 허브 — 배포 안내

YDERZ(와이더즈) GTA 6 공략 모음 정적 페이지입니다. `index.html` 한 장 + 지도 이미지 2장이면 그대로 배포됩니다.

## 폴더 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(HTML·CSS·JS 한 파일). 외부 CDN 없음. 수집품·활동 핀 데이터도 이 안에 내장 |
| `map-leonida.jpg` | 지도 배경 — Rockstar 공식 레오니다 지도(포스터판 5775×7900)에서 지도 영역만 잘라 2400×3353으로 축소 |
| `map-ambrosia.jpg` | 방탄차 핀 상세에 쓰는 인게임 지도 캡처(엠브로시아 일대) |
| `README.md` | 이 문서 |

## 2026-12-08 통합 — Open GTA 6 Map

- **데이터**: [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) (CC BY 4.0)의 `locations.json` **8,555개 핀**을 한국어 카테고리 44종으로 분류해 지도에 얹었습니다.
  - 그룹: 수집품 · 활동 · 범죄 · 장소 · 기타 (카테고리 44종, 예: 히든 패키지 285 · 수집 카드 603 · 코카인 플라밍고 124 · 스턴트 점프 130 · 다리 밑 통과 202 · 랜덤 이벤트 845)
  - 원본 설명(영문)은 100자까지만 줄여 핀 상세에 넣었습니다.
- **좌표 보정**: 원본은 게임 지도 격자(x 176~631, y 218~774, 좌상단 원점)를 씁니다. 이걸 `map-leonida.jpg` 픽셀에 맞추려고
  1) 해안선 마스크로 1·2차 정합 → 2) 도로망(`roads.json`) 블록 상관 매칭 4회 반복으로 **3차 다항식 변환**을 구웠습니다.
  포스터의 지명 글자 위치는 실제 중심과 최대 100px 어긋나서 글자가 아니라 도로·해안 형상 기준으로 맞췄고, Vice City·Key Lento·Port Gellhorn·Hamlet·북부 5개 지역을 확대해 도로선이 포스터 도로 위에 얹히는 것을 눈으로 확인했습니다.
- **표시 방식**: 수천 핀을 DOM으로 만들면 느려서, 수집·활동 핀은 **캔버스 레이어**(`#pinCanvas`)에 그리고 탭하면 가장 가까운 핀을 찾아 상세를 엽니다. YDERZ 검증 핀 9개는 기존처럼 DOM 핀(라벨·발견 체크)으로 남겨 두었고, 그 주변 15px은 데이터 점을 비워 서로 가리지 않습니다.
- **기본 화면**: 처음에는 **YDERZ 공략 9핀만 켜져 있습니다.** 지도 위 `수집품 · 활동 · 장소 지도` 패널의 빠른 토글(**히든 패키지 · 스턴트 점프 · 다리 밑 통과 · 코카인 플라밍고 · 보물**)을 누르면 그 레이어만 켜지고, `카테고리 44종 전체 선택`을 펼치면 그룹·카테고리 칩과 `전체 켜기/끄기`가 나옵니다.
- **검색**: 상단 검색창은 블로그 공략과 동시에 전체 핀을 한글/영문으로 찾습니다. 결과는 지도 위 `~ 지도 핀 N개` 목록에 뜨고, 누르면 해당 핀으로 이동해 상세가 열립니다(꺼 둔 카테고리도 자동으로 켜짐).
- **출처 표기(CC BY 4.0)**: 지도 패널 상단·지도 범례·푸터에 `Map data: Open GTA 6 Map (CC BY 4.0) · 한국어 번역·좌표 보정`과 원 저장소 링크를 넣었습니다. 라이선스상 이 표기는 지우지 마세요.

## 배포 방법

### 1) GitHub Pages

```bash
# 저장소 루트에 이 폴더를 그대로 올립니다
git add gta6-guide-web && git commit -m "GTA 6 공략 허브 + Open GTA 6 Map 통합" && git push
```

저장소 → Settings → Pages → Source `Deploy from a branch`, Branch `main` / `/root` → 저장.
주소는 `https://<계정>.github.io/<저장소>/gta6-guide-web/` 형태가 됩니다.

### 2) Cloudflare Pages / Vercel

- 빌드 명령 없음(Build command 비움), 출력 디렉터리 `gta6-guide-web` 로 지정해 연결하면 끝입니다.
- 두 서비스 모두 커스텀 도메인에 `yderz.com` 하위 경로(`gta6`) 또는 서브도메인(`gta6.yderz.com`)을 붙일 수 있습니다.

### 3) yderz.com 에 붙일 때

- `https://yderz.com/gta6/` 로 서비스하려면 위 호스팅에 `gta6` 경로를 연결하거나, 기존 서버에 폴더만 복사합니다.
- 배포 후 `index.html`의 아래 세 곳을 실제 주소로 바꿔 주세요.
  - `<link rel="canonical" href="https://yderz.com/gta6/">`
  - `<meta property="og:url" content="https://yderz.com/gta6/">`
  - og:image 주석(1200×630 커버 이미지를 같은 폴더에 `og-cover.png`로 넣고 주석 해제)

## SEO

- `<title>`: GTA 6 공략 허브 (시안)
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

- YDERZ 핀: `var PINS = [...]` 배열. 좌표는 `map-leonida.jpg`(2400×3353) 기준 **백분율**입니다.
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
  - 사용 가능한 슬러그: `bulletproof-car`(방탄차) · `sentinel-85`(85' 센티넬) · `humvee`(군용 험비) · `drain-plunger`(뚫어뻥) · `ch1-key-lento` · `ch2-port-gellhorn` · `ch3-vice-city` · `hidden-mission` · `money-glitch`
- **핀 상세 이동**: 카드 하단 `◀ 이전 / 다음 ▶`으로 현재 보이는 YDERZ 핀 순서대로 이동합니다(지도 확대율 유지).
- 진행률은 방문자 브라우저의 `localStorage`에만 저장됩니다(서버 없음). 초기화는 상단 `초기화` 버튼(두 번 누르기).

## 검수 메모

- 지도 배경은 **Rockstar Games 공식 레오니다 지도**(2026-11-19 공개 포스터판)의 지도 영역을 그대로 사용했습니다(지도 © Rockstar Games).
- YDERZ 핀은 지명 기준 근사 위치이며, 정확한 좌표·동선은 각 글의 지도 이미지를 봐야 합니다.
- Open GTA 6 Map 핀은 도로망 기준으로 보정했지만 근사 위치입니다. 수면에 떨어지는 핀 10%는 수중 발견물·낚시·운석처럼 원래 물/해안인 항목이 대부분입니다.
- 확인한 공략 26편(항목 27개, 뚫어뻥 카드가 4편과 같은 주소)만 링크했습니다. 추정 URL은 넣지 않았습니다.
