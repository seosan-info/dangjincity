# 당진 시내권 생활정보 (dangjincity)

충남 당진시 시내권(당진1·2·3동·수청동·읍내동·채운동·우두동·대덕동·원당동·시곡동) 생활정보 사이트.
서산 시내권(`seosancity`) 화면을 기반으로 만든 골격이며, 라이브 주소는 https://seosan-info.github.io/dangjincity/ 이다.

- 기준 좌표: 당진시청 `36.8936, 126.6291`
- 방문 통계: Firebase RTDB `/site_stats/dangjincity.json`
- 원본 파일: `index.html` 한 장 (CSS·JS·데이터 포함)

## 지금 들어 있는 자료

| 탭 | 데이터 키 | 상태 |
|---|---|---|
| 🚗 아이 나들이 | `DATA.kids` | 84곳(기존 67 + 나무 17) · 당진시청 출발 자동차 소요시간 재계산(TMAP, 2026-12-02) |
| 🎉 축제·공연 | `DATA.events` | 33건 · `drive_min` 재계산 |
| 🏥 병의원·약국 | `DATA.places` (`cat`=`clinic`/`pharm`) | 빈 배열 (준비 중 표시) |
| 🛒 마트·편의 | `DATA.places` (`cat`=`mart`) | 빈 배열 |
| 💪 운동·체육 | `DATA.places` (`cat`=`fit`) | 117곳 (나무 1차 병합, 2026-12-02) |
| 🛝 놀이터·키즈 | `DATA.parks` (`cat`=`park`, `g`=`park_play`) | 31곳 (나무 1차 병합, 2026-12-02) |
| 🎁 내주변할인 | `DATA.deals.brands` | 41개 브랜드 · 매장 162곳 · 공식 이벤트 88건 (도담, 2026-12-02) |
| 🚌 버스노선표 | `DATA.bus` | 빈 배열 (`city_to`·`city_back`·`medical`·`inter`·`seoul`) |

## 자료 병합 방법

`index.html` 안의 `const DATA = { … }` 한 덩어리만 고치면 된다.

- 공원·놀이터는 `DATA.parks` 배열에 넣는다(`cat`=`park`, `g`=`park_play`). `park_` 블록은 `PARKS`에서 읽어 `parkCard`로 그린다.
- 장소는 `DATA.places` 배열에 `n, g, sub, addr, jibun, tel, hours, desc, tags, specs, badges, naver, kakao, lat, lng, cat` 형태로 넣는다. `g`는 블록 키(`clinic`, `pharm`, `mart_big`, `mart_small`, `mart_cvs`, `mart_life`, `fit_public`, `fit_gym`, `fit_yoga`, `fit_golf`, `fit_martial`, `park_play`, `park_kids`)다.
- 아이 나들이는 `min`(분), `km`, `band`(`1h` ≤60분 / `2h` 60~120분), `g`=`band`, `drive_from`=`당진시청`을 유지한다.
- 버스는 `ROUTE_NOS`(노선도 지원 번호) · `TERM_ROUTES` · `TERM_INFO` · `BUS` 를 함께 채운다. 지금은 비어 있어 버스 탭이 "준비 중" 안내를 보여 준다.
- 수정 후 `python3 tmpwork/jscheck.py dangjincity/index.html` 문법 검사를 통과해야 한다.

## 배포

```bash
git pull --rebase
git add -A && git commit -m "..." && git push origin main
```

GitHub Pages(`main` 브랜치 root)에서 바로 반영된다. 푸시 후 라이브 HTTP 200과 모바일 360~390px 렌더링을 확인한다.
