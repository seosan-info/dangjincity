# 당진 시내권 생활정보 (dangjincity)

충남 당진시 시내권(당진1·2·3동·수청동·읍내동·채운동·우두동·대덕동·원당동·시곡동) 생활정보 사이트.
서산 시내권(`seosancity`) 화면을 기반으로 만든 사이트이며, 라이브 주소는 https://seosan-info.github.io/dangjincity/ 이다.

- 기준 좌표: 당진시청 `36.8936, 126.6291`
- 방문 통계: Firebase RTDB `/site_stats/dangjincity.json`
- 원본 파일: `index.html` 한 장 (CSS·JS·데이터 포함)
- 첫 화면 기본 탭: 🏥 병의원·약국
- 기준일: 2026. 12. 03.

## 지금 들어 있는 자료

| 탭 | 데이터 키 | 상태 |
|---|---|---|
| 🏥 병의원·약국 | `DATA.places` (`g`=`clinic`/`pharm`) | 158곳 — 병의원 112 · 약국 46 (감자 조사, 2026-12-02) |
| 🛒 마트·편의 | `DATA.places` (`g`=`mart_big`/`mart_small`/`mart_cvs`/`mart_life`) | 171곳 — 대형마트·슈퍼 13 · 동네마트·식자재 47 · 편의점 103 · 생활·편의 8 (이슬 조사, 2026-12-02) |
| 💪 운동·체육 | `DATA.places` (`g`=`fit_*`) | 117곳 (나무 1차 병합, 2026-12-02) |
| 🛝 놀이터·키즈 | `DATA.parks` (`cat`=`park`) | 43곳 — 근린공원·놀이터 31 · 키즈카페 12 |
| 🚗 아이 나들이 | `DATA.kids` | 70곳 · 당진시청 출발 자동차 소요시간 기준 |
| 🎉 축제·공연 | `DATA.events` | 33건 (2026-12 ~ 2027-02) |
| 🎁 내주변할인 | `DATA.deals.brands` | 41개 브랜드 · 매장 162곳 · 공식 이벤트 88건 (도담, 2026-12-02) |
| 🚌 버스노선표 | `DATA.bus` | 시외·고속·공항 45개 노선 + 시내버스 순환 21개·방면 204개 (뚜비, 2026-12-02) |
| ⭐ 즐겨찾기 | localStorage | 사용자가 ☆ 누른 항목 |

`DATA.places`는 운동·체육까지 합쳐 446곳이다.

## 자료 병합 방법

`index.html` 안의 `const DATA = { … }` 한 덩어리만 고치면 된다.

- 장소는 `DATA.places` 배열에 `n, g, sub, addr, jibun, tel, hours, desc, tags, specs, badges, naver, kakao, lat, lng, cat, evidence` 형태로 넣는다. `g`는 블록 키(`clinic`, `pharm`, `mart_big`, `mart_small`, `mart_cvs`, `mart_life`, `fit_public`, `fit_gym`, `fit_yoga`, `fit_golf`, `fit_martial`)다.
- `cat`은 `clinic`·`pharm`·`마트`·`편의점`·`생활용품`·`fit` 등 원자료의 분류를 그대로 둔다. 카드 머리글 아이콘·색은 `g`(블록)로 정해진다.
- 세부 칩(소아청소년과·내과·가정의학과·편의점 등)은 `SUB_CHIP` 매핑으로 `sub` 값을 칩에 묶는다. 카드에는 `sub`가 그대로 표시되므로 세부 분류를 잘게 넣어도 된다. 칩 id는 `TIERS`의 첫 값(`안과·기타 전문과`처럼 라벨과 다른 id가 있음)을 쓴다.
- 공원·놀이터는 `DATA.parks` 배열에 넣는다(`cat`=`park`, `g`=`park_play`/`park_kids`).
- 아이 나들이는 `min`(분), `km`, `band`(`1h` ≤60분 / `2h` 60~120분), `g`=`band`, `drive_from`=`당진시청`을 유지한다.
- 버스는 `DATA.bus`(`TERM_INFO`·`TERM_ROUTES`·`TERM_BOOK`·`TERM_BANDS`·`TERM_KINDS`·`BUS`)를 채운다.
- 수정 후 `python3 tmpwork/jscheck.py dangjincity/index.html` 문법 검사를 통과해야 한다.

## 배포

```bash
git pull --rebase
git add -A && git commit -m "..." && git push origin main
```

GitHub Pages(`main` 브랜치 root)에서 바로 반영된다. 푸시 후 라이브 HTTP 200과 모바일 360~390px 렌더링을 확인한다.

> 2026-12-03: `$GH_TOKEN` 만료로 git 프록시 푸시가 502/403을 내는 동안에는 GitHub 웹 업로드(`/upload/main`)로 같은 파일을 올려 배포했다. 토큰이 갱신되면 로컬 저장소를 `git fetch` 후 원격에 맞춘다.
