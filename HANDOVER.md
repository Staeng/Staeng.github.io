# 여행 사이트 인계서 — 2026 HOKKAIDO 방식 그대로 만들기

새 세션에서 **다른 여행지 사이트를 같은 기능·같은 메뉴로** 만들기 위한 문서입니다.
기준 구현은 이 저장소의 [`2026hokkaido.html`](2026hokkaido.html) (약 2,100줄) + [`sw-hokkaido.js`](sw-hokkaido.js) 입니다.
이 문서의 구조 설명은 전부 그 두 파일의 실제 코드에서 옮긴 것입니다.

> **새 세션 시작 문구 (복사해서 사용)**
>
> ```
> Staeng/Staeng.github.io 저장소의 HANDOVER.md 를 먼저 끝까지 읽고,
> 2026hokkaido.html 과 똑같은 기능·메뉴로 새 여행 사이트를 만들어줘.
>
> 여행지:      (예: 후쿠오카 · 유후인)
> 기간:        YYYY-MM-DD ~ YYYY-MM-DD
> 인원:        어른 2 + 지우(만 O세 아들)
> 항공:        편명 · 출발/도착 시각
> 숙소:        이름 · 박수 · 결제 여부
> 이동:        대중교통 / 렌터카 / 택시
> 확정된 예약: (있는 것만)
> 꼭 하고 싶은 것 / 사고 싶은 것:
> ```

---

## 1. 작업 규칙 — 코드보다 먼저

이 사이트가 잘 굴러간 이유는 기능보다 아래 규칙 때문입니다. 새 세션도 그대로 지킵니다.

### 1-1. 사실

- **확인하지 않은 수치·시각·요금·규정을 말하지 않습니다.** 검색으로 확인하거나, 못 찾으면 "확인하지 못했다"고 말합니다.
- 답할 때 세 가지를 구분합니다: **확인함**(출처) / **추정**(근거 명시) / **모름**(확인 방법 안내).
- 다른 지역·다른 지점·다른 업체의 수치를 가져다 쓰지 않습니다.
- "모름"이라고 하기 전에 **충분히 검색**합니다 (공식 사이트, 블로그, 지도 리뷰, 일본어·현지어 검색까지).
  한두 번 찾아보고 "모름"이라고 하면 안 됩니다.
- 폐업·이전·요금 변경이 잦습니다. 추천하기 전에 **지금도 영업하는지, 그 지점이 맞는지** 확인합니다.
  (실제 실수: 2021년에 문 닫은 시설 추천, 유료 전환된 박물관을 무료로 표기, 콘센트 규격 오기)

### 1-2. 일관성

- **한 번 정한 기준·순위·권고를 뒤집지 않습니다.** 뒤집어야 하면 뒤집는다는 사실과 이유를 먼저 말합니다.
- 사용자가 **보험으로 걸어 둔 예약·대안**은 일정이 확정됐다고 해도 지우지 않습니다.
- 사용자가 "지우지 마"라고 한 항목은 판매처를 못 찾아도 지우지 않고, 다른 판매처를 더 찾습니다.

### 1-3. 사이트에 군더더기를 넣지 않기

일정 카드에는 **그날 실제로 하는 행동**만 씁니다. 다음은 넣지 않습니다.

- 누구나 아는 여행 상식, 업체의 일반 약관 문구
- 안 가는 곳·못 하는 것에 대한 설명
- "확인 필요", 전화번호 같은 확인 안내
- 이미 결정이 끝난 사안의 근거 (결정만 남김)
- 예약 방법·비교 근거 → 일정이 아니라 **팝업**에

### 1-4. 운영

- **사용자에게는 한국말로 답변**
- **사이트에 추가하기 전에 먼저 설명하고 승인받기.** 단, **지출 반영은 예외 — 되묻지 말고 즉시 반영하고 배포**
- **매번 자동배포** — 수정하면 바로 커밋하고 `main`에 푸시
- 사용자가 말하는 금액은 **항상 세금 포함 결제액**
- 현지에 있는 동안에는 **현지 시간·현지 날짜** 기준으로 말하기 (`TZ=Asia/Tokyo date` 로 확인)
- 틀렸을 때는 짧게 사실만 정정
- **지우(홍지우)는 아들** — 딸이 아님. 나이는 여행 시점 기준으로 사용자에게 확인

### 1-5. 민감정보 (저장소가 Public)

여권번호, 비자·입국 신청번호, 카드번호, 집주소, API 키는 **절대 올리지 않습니다.**
예약번호는 **앞 3~4자리만** 남기고 가립니다 (예: `FKG0…`, `***F7M`).

---

## 2. 파일 구성

```
Staeng.github.io/
├── 2026hokkaido.html      ← HTML + CSS + JS 전부 한 파일
├── sw-hokkaido.js         ← 오프라인 캐시 (50줄)
├── img/hk-shop/*.jpg      ← 쇼핑리스트 상품 사진
├── README.md              ← 여행 목록 링크
└── HANDOVER.md            ← 이 문서
```

배포는 GitHub Pages입니다. `main`에 푸시하면 `https://staeng.github.io/<파일명>.html` 로 열립니다.

### 설계 원칙

| 원칙 | 내용 |
|---|---|
| 한 파일 | 빌드 도구 없음. 푸시가 곧 배포 |
| 외부 라이브러리 0개 | 지도도 OpenStreetMap 타일을 직접 그림 |
| API 키 0개 | Public 저장소라 넣을 수 없음 |
| 모바일 우선 | 폰으로 보는 물건. 검증도 폰 화면 폭으로 |
| 오프라인 동작 | 한 번 온라인으로 열어 두면 통신이 끊겨도 열림 |

외부 통신은 세 군데입니다: Google Fonts(Fraunces·Manrope), `api.open-meteo.com`(날씨), `tile.openstreetmap.org`(지도 타일).
끊기면 화면 위에 `#offlineBar` 안내가 뜨고 일정·예약·비용은 그대로 보입니다.

### 새 여행에서 반드시 바꿀 이름

같은 도메인에 여러 여행이 같이 살기 때문에 **이름이 겹치면 서로 덮어씁니다.**

| 항목 | 홋카이도 값 | 새 여행 예 |
|---|---|---|
| HTML 파일 | `2026hokkaido.html` | `2027fukuoka.html` |
| 서비스워커 파일 | `sw-hokkaido.js` | `sw-fukuoka.js` |
| 캐시 이름 | `hk2026-v151` | `fk2027-v1` |
| 서비스워커 안의 HTML 경로 (2곳) | `./2026hokkaido.html` | `./2027fukuoka.html` |
| HTML 안의 등록 경로 | `register('sw-hokkaido.js')` | `register('sw-fukuoka.js')` |
| localStorage 키 | `pack2026hk` · `shop2026hk` · `shopdel2026hk` | `pack2027fk` · … |
| 이미지 폴더 | `img/hk-shop/` | `img/fk-shop/` |
| 날씨 API 시간대 | `timezone=Asia%2FTokyo` (2곳) | 여행지 시간대 |
| 구간 색·클래스 | `seg-sapporo` · `seg-otaru` | 도시별로 새로 |
| `README.md` | 여행 목록에 한 줄 추가 | |

> **알려진 한계** — 이 저장소의 서비스워커들은 모두 같은 범위(사이트 루트)에 등록되고,
> 활성화될 때 **자기 캐시 이름이 아닌 캐시를 전부 지웁니다.**
> 그래서 A 여행 페이지를 연 뒤에는 B 여행 페이지의 오프라인 캐시가 지워집니다.
> 여행 한 번에 사이트 하나만 쓰면 문제가 없습니다. 새 사이트를 만들 때 이것을 고칠지는 사용자에게 먼저 묻습니다.

---

## 3. 화면 구성

위에서 아래로: **오프라인 바 → 히어로 → 탭바 → 탭 패널 → 팝업들**

### 3-0. 공통 기능과 선택 기능

**공통 — 어느 여행지든 그대로 만듭니다**

| 구분 | 기능 |
|---|---|
| 탭 5개 | 일정 · 동선 · 식사 · 비용 · 예약 |
| 일정 탭 | 오늘의 일정 카드, 일자 카드, 실시간 날씨 + 날씨 상세 팝업 |
| 팝업 | 짐 체크리스트, 쇼핑리스트(상품 사진·삭제·원복), 식사 페이지 |
| 기타 | 오프라인 캐시, 오프라인 안내 바, 구글맵 링크, 미니 지도·전체화면 지도 |

**선택 — 그 여행에 필요할 때만 넣습니다. 기본으로는 넣지 않습니다**

| 기능 | 홋카이도에서 넣은 이유 | 새 여행에서 |
|---|---|---|
| `면세` 탭 | 일본 면세 구매·환급 기록 | 면세 환급을 받는 여행일 때만 |
| `돈키호테 쿠폰` 팝업 | 일본 매장 할인쿠폰 | 넣지 않음 |
| `JR 지정석` 팝업 | 공항 열차 지정석 사는 법 | 넣지 않음. 대신 그 여행에 필요한 팁이 생기면 같은 뼈대로 새 팝업 |
| 쇼핑 `shopBoth` 라벨 | 두 가게에서 다 파는 품목 표시 | 비워 둠 |

새 사이트는 **공통 기능만으로 시작**하고, 선택 기능은 사용자가 필요하다고 할 때 추가합니다.

### 3-1. 히어로

`.hero` 안에 `hero-eyebrow`(기간) · `hero-title`(연도 + 여행지) · `hero-meta`(도시 / 박수 / 인원, 각각 인라인 SVG 아이콘).

### 3-2. 탭바 — 기본 5개 (홋카이도는 면세 포함 6개)

```html
<div class="tabbar">
  <button class="tab active" data-tab="itinerary">일정</button>
  <button class="tab" data-tab="route">동선</button>
  <button class="tab" data-tab="meals">식사</button>
  <button class="tab" data-tab="budget">비용</button>
  <button class="tab" data-tab="booking">예약</button>
  <button class="tab" data-tab="taxfree">면세</button>
</div>
```

패널은 `<section class="tab-panel" id="tab-<이름>">`. 탭 라벨은 **두 글자**로 맞춥니다 (폰 한 줄에 들어가야 함).
새 여행은 `면세` 버튼과 `#tab-taxfree` 패널을 **빼고 5개로 시작**합니다.

### 3-3. 일정 탭 (`#tab-itinerary`)

순서:

1. `<div id="todayCard">` — 오늘 날짜와 `data-date`가 같은 일자 카드를 복제해 맨 위에 "오늘의 일정"으로 띄움 (`initTodayCard`)
2. 팝업 버튼들 (`.pack-btn`) — 공통은 **짐 체크리스트 / 쇼핑리스트** 2개.
   홋카이도에 있는 돈키호테 쿠폰 / JR 지정석은 그 여행 전용이라 새 여행에서는 버튼·모달·함수를 함께 지웁니다.
3. 도시 구간 라벨 `.segment-label.seg-<도시>` + `.timeline`
4. 일자 카드 반복

**일자 카드 한 장**

```html
<div class="day seg-sapporo" data-date="2026-12-05">
  <span class="day-dot"></span>
  <div class="card">
    <div class="card-head">
      <div class="card-head-left">
        <span class="day-num">Day 01</span>
        <span class="day-date">12.5 (토)</span>
      </div>
      <span class="transport-badge"><svg…/> 항공 7C1501</span>
    </div>

    <!-- 날씨: 좌표가 있어야 실시간 예보가 붙음. 누르면 시간별 상세 팝업 -->
    <div class="weather" data-lat="43.0618" data-lon="141.3545" data-weather="snow">
      <span class="weather-icon">❄️</span><span class="temp">2° / -3°</span>
      <span class="outfit">옷차림 한 줄</span>
    </div>

    <!-- 숙소: 이름은 구글맵 링크 -->
    <div class="stay"><svg…/>
      <a class="stay-name" href="https://www.google.com/maps/search/?api=1&query=…" target="_blank" rel="noopener">숙소명</a> 체크인
    </div>

    <ul class="schedule">
      <li class="flight"><span class="li-time">07:15</span><span class="li-text">ICN(T1) 출발 <span class="tag">7C1501</span></span></li>
      <li class="transit"><span class="li-time"></span><span class="li-text">공항 → 시내: [JR] 약 37분</span></li>
      <li><span class="li-time">11:30</span><span class="li-text">숙소 도착, 짐 보관</span></li>
      <li class="cont"><span class="li-time"></span><span class="li-text">앞 항목에 이어지는 하위 행동</span></li>
      <li class="note"><span class="li-time"></span><span class="li-text">메모성 한 줄</span></li>
    </ul>

    <button class="meal-btn" onclick="openMeal('day1','12.5 (토) · 삿포로')">식사 보기</button>
    <button class="meal-btn" onclick="openShop('Day 1')">이 날 쇼핑</button>
  </div>
</div>
```

`<li>` 종류: 기본 / `flight`(항공) / `transit`(이동) / `cont`(앞 항목의 하위) / `note`(메모) — 조합 가능(`note cont`).
`<span class="tag">`는 편명·"예약 완료" 같은 작은 배지입니다.
시각이 확정되지 않은 행동은 `li-time`을 **비워 둡니다** (지어내지 않음).

**날씨 동작** (`initLiveWeather`)

- HTML에 적어 둔 값은 **평년 기준 기본값**입니다 (`data-weather` 속성이 붙어 있는 동안).
- 여행일이 **오늘부터 5일 이내**가 되면 Open-Meteo에서 그날 예보를 받아 아이콘·최고/최저를 덮어쓰고 "(실시간)" 표시를 붙입니다.
- 강수확률 50% 이상이면 옷차림 칸에 경고 한 줄을 덧붙입니다.
- 날씨 칸을 누르면 `openWx` → `#wxModal`에 시간별 기온·강수확률.
- 서버에서 날씨를 갱신하는 예약 작업은 **필요 없습니다** — 페이지가 열릴 때 브라우저가 직접 받습니다.
  (홋카이도 때 예약 작업으로 따로 돌렸다가 Open-Meteo 일일 한도 오류만 반복됐습니다.)

### 3-4. 동선 탭 (`#tab-route`)

일자별 카드에 **경유지 목록 + 미니 지도 + 구글맵 길찾기 버튼**. 지도를 누르면 전체화면(드래그·확대)으로 열립니다.

```js
// 좌표 사전 — 미니 지도에 찍을 지점만
const GEO = {
  'New Chitose Airport, Japan' : [42.7753, 141.6925],
  'Sapporo Station, Japan'     : [43.0686, 141.3507],
  …
};

const dayRouteData = [
  { day:'Day 01', date:'12.5(토)', seg:'seg-sapporo',
    stops:[
      {label:'신치토세공항', place:'New Chitose Airport, Japan', exact:false},
      {label:'수프카레 트레져 (점심)', place:'北海道札幌市中央区南2条西1丁目8番地2 アスカビル1F', exact:true},
      …
    ],
    connectors:[ {icon:'transit', text:'JR · 약 37분'}, {icon:'transit', text:'도보'}, … ],
    map: mapFrame(['New Chitose Airport, Japan','Sapporo Station, Japan','Keikyu EX Hotel Sapporo, Japan'])
  },
  …
];
```

- `label` = 화면에 보이는 이름, `place` = 구글맵 검색어.
  `exact:true`는 **지번 주소**(검색 없이 그 지점에 핀), `exact:false`는 장소명.
- **불변식: `connectors.length === stops.length − 1`.** 경유지를 넣고 빼면 반드시 같이 고칩니다.
- `mapFrame([...])`에 넣는 이름은 **전부 `GEO`에 있어야** 합니다.
- 일정 탭의 순서를 바꾸면 **동선 탭도 같이** 바꿉니다 (가장 자주 빠뜨리는 부분).

### 3-5. 식사 탭 (`#tab-meals`) + 식사 슬라이드 페이지

```js
const mealData = {
  day1: {
    b: "-",                                             // 문자열 = 그냥 한 줄
    l: { name:"식당명", place:"주소 또는 검색어", desc:"한 줄 설명" },   // 객체 = 후보 1곳
    d: [ {name:…, place:…, desc:…}, {…} ]              // 배열 = 후보 여러 곳
  },
  …
};
const MEAL_DAYS = [
  { k:'day1', n:'Day 01', t:'12.5 (토) · 삿포로', seg:'seg-sapporo' }, …
];
```

- `b / l / d` = 아침 / 점심 / 저녁. 값은 **문자열 · 객체 · 배열** 셋 다 됩니다.
- 후보에 `url`이 있으면 그 주소로, 없으면 `place`로 구글맵 검색 링크가 걸립니다.
- 일자 카드의 `openMeal('day1', '12.5 (토) · 삿포로')` 버튼이 `#mealPage`(옆에서 밀려 나오는 전체 페이지)를 엽니다.
  `openMeal` 안의 `labelMap`(day1→'Day 01')도 일수에 맞춰 고칩니다.
- `desc`에는 **확인한 것만** 씁니다 (평점은 출처와 함께, 못 찾았으면 쓰지 않음).

### 3-6. 비용 탭 (`#tab-budget`)

```html
<div class="budget-summary">
  <div class="total-label">Total Budget</div>
  <div class="total-amount">₩ 4,612,416</div>
  <div class="split">
    <div><div class="k">지출완료</div><div class="v paid">₩ 4,612,416</div></div>
    <div><div class="k">지출예정</div><div class="v planned">₩ 0</div></div>
  </div>
</div>

<div class="budget-day">
  <div class="budget-day-head"><span class="b-day">Day 01</span><span class="b-date">12.5(토) · 인천 → 삿포로</span></div>
  <div class="cost-row">
    <div class="cost-label">항목명<small>부가 설명 · <b>¥5,570 실지출</b></small></div>
    <div class="cost-amount paid">₩49,016</div>
  </div>
  <div class="cost-row">
    <div class="cost-label">아직 안 쓴 항목<small>예산 근거</small></div>
    <div class="cost-amount planned">₩30,000</div>
  </div>
</div>
```

- `paid`(파랑) = 지출 완료, `planned`(빨강) = 지출 예정.
- 금액은 **원화**로 쓰고, 현지 통화 원금은 `<small>` 안에 `<b>¥0,000 실지출</b>`로 남깁니다.
- **합계 3개는 자동 계산이 아닙니다.** 행을 고칠 때마다 스크립트로 다시 더해서 세 숫자를 직접 고칩니다 (§5 참고).
- 정렬이 깨지지 않게 하는 CSS (한 번 고친 것이니 그대로 유지):
  `.cost-row{display:flex}` · `.cost-label{flex:1 1 auto; min-width:0}` · `.cost-amount{flex:0 0 auto; text-align:right; white-space:nowrap}`

**지출 반영 절차** (사용자가 금액을 알려 주면 되묻지 않고 바로)

1. 해당 일자의 행을 찾아 `planned` → `paid`, 금액을 실지출로 교체. 예산에 없던 지출이면 행 추가
2. `<small>`에 현지 통화 원금 표시
3. 합계 3개 재계산
4. 서비스워커 `CACHE` 버전 +1
5. 커밋 → `main` 푸시
6. 답변에 갱신된 합계 3개를 적고, 예상과 차이가 크면 그 사실도 적음

**규칙으로 굳은 것들**

- 사용자가 "안 썼다"고 한 예정 항목은 `paid`로 바꾸지 말고 **삭제**합니다.
- **환급은 마이너스 행을 만들지 않고**, 관련된 지출 행의 금액에서 빼고 `<small>`에 "면세 환급 ¥2,829 차감"처럼 적습니다.
- 환급이 어느 결제 건의 것인지 **추측으로 붙이지 않습니다.** 금액이 딱 맞지 않으면 사용자에게 거래 상세 화면을 요청합니다.
  (실제 실수: 택시 앱 환급을 면세 환급으로 잘못 붙임)
- 환율은 **사용자가 실제로 충전·결제한 환율**을 씁니다. 홋카이도는 미리 충전한 ¥100,000은 ¥100 = ₩880,
  그 뒤 자동충전분은 ¥100 = ₩820 을 썼습니다. 새 여행의 환율은 사용자에게 받습니다.
- 카드 앱 이용내역은 **한국 시간**으로 묶여 나옵니다. 시차가 있는 여행지면 어느 날짜 지출인지 확인합니다.
- 카드 내역의 가맹점명만으로 가게를 단정하지 않습니다. 확실하지 않으면 "○○로 추정"이라고 적습니다.

### 3-7. 예약 탭 (`#tab-booking`)

`.booking-group`(항공 / 숙소 / 입장권 등) 안에 `.booking-card` 반복.

```html
<div class="booking-card">
  <div class="booking-card-head">
    <div>
      <div class="booking-title">인천 → 신치토세</div>   <!-- 숙소는 <a class="booking-title" href="구글맵"> -->
      <div class="booking-sub">Jeju Air 7C1501</div>
    </div>
    <div class="booking-code">***F7M</div>               <!-- 예약번호는 일부만 -->
  </div>
  <div class="booking-rows">
    <div class="booking-row"><span class="k">출발</span><span class="v">12.5(토) 07:15 · ICN T1</span></div>
    …
  </div>
  <div class="booking-pax">탑승자 · 좌석</div>
</div>
```

결제가 끝난 예약은 `결제 완료 · ₩000,000` 행을 넣어 비용 탭과 숫자를 맞춥니다.

### 3-8. 면세 탭 (`#tab-taxfree`) — 선택 기능

면세 환급을 받는 여행에서만 넣습니다. 예약 탭과 같은 `.booking-card` 구조를 그대로 씁니다.

- 맨 위 요약 카드: `합계 (세금 포함 결제액)` (`id="taxfreeTotal"`, "¥66,575 · 3건") + `환급 받은 금액`
- `<!-- TAXFREE-ROWS -->` 주석 아래에 구매 건마다 카드 한 장: 가게명 / 금액(`.booking-code` 자리) / 날짜 / 면세 처리 방식 / 품목 / 환급 상태
- 환급이 들어오면 ① 이 카드의 환급 행 ② 맨 위 요약 ③ **비용 탭의 해당 지출 행** 세 곳을 같이 고칩니다.

### 3-9. 팝업

전부 같은 뼈대(`.tip-modal` > `.tip-sheet` > `.tip-head` / `.tip-body` / `.tip-foot`)입니다. 배경을 누르면 닫힙니다.

```html
<div class="tip-modal" id="jrModal" onclick="if(event.target===this) closeJr()">
  <div class="tip-sheet">
    <div class="tip-head"><h3>제목</h3><div class="tip-close" onclick="closeJr()"><svg…/></div></div>
    <div class="tip-body">…</div>
    <div class="tip-foot"><button onclick="closeJr()">닫기</button></div>
  </div>
</div>
```
```js
function openJr(){ document.getElementById('jrModal').classList.add('open'); document.body.style.overflow = 'hidden'; }
function closeJr(){ document.getElementById('jrModal').classList.remove('open'); document.body.style.overflow = ''; }
```

| 팝업 | id | 내용 |
|---|---|---|
| 날씨 상세 | `wxModal` | 시간별 기온·강수확률 |
| 짐 체크리스트 | `packModal` | 체크 상태가 기기에 저장됨 |
| 쇼핑리스트 | `shopModal` | 아래 참고 |
| 상품 사진 | `shopPhoto` | 쇼핑 항목 이름을 누르면 |
| 팁 팝업 (선택 · 홋카이도 전용) | `couponModal` · `jrModal` | 할인쿠폰, 지정석 사는 법 |
| 식사 | `mealPage` | 옆에서 밀려 나오는 전체 페이지 |

**새 팁 팝업**은 "예약 방법·사용법·비교"처럼 일정 카드에 쓰면 군더더기가 되는 내용을 담는 자리입니다.
모달 블록 + open/close 함수 한 쌍 + `.pack-btn` 버튼 하나를 추가하면 됩니다.

**짐 체크리스트**

```js
const packData = [
  { h:'🗓 출발 전에 할 일', items:[ '이심 설치·개통', … ] },
  { h:'👕 방한 옷', note:'섹션 아래 한 줄 안내', items:[ '<b>롱패딩</b>', … ] },
];
```
체크한 항목은 `localStorage[PACK_KEY]`에 **태그를 뗀 항목 문자열**로 저장됩니다.
콘센트 규격·전압, 날씨에 따른 옷은 **여행지 것으로 확인해서** 씁니다.

**쇼핑리스트**

```js
const shopData = [
  { store:'🛍 가게 표시명 (층·영업시간)', map:'구글맵 검색어', day:'Day 2',     // day: 'Day 1'…'Day N' 또는 '상시'
    groups:[
      { cat:'분류', items:[
        '<b>브랜드</b> 상품명<span class="jp">現地語の商品名 · ¥1,100</span>'
      ]}
    ]},
];
const shopImg = { "<태그를 뗀 항목 문자열>": "img/hk-shop/92.jpg", … };
```

- `openShop()` = 전체, `openShop('Day 2')` = 그날 가는 가게만.
- 가게 이름을 누르면 구글맵, **상품 이름을 누르면 사진 팝업** (사진이 없으면 이미지 검색 링크만).
- 항목마다 **체크**(샀음)와 **삭제**가 됩니다. 삭제한 것은 "삭제한 항목 N" 버튼으로 모아 보고 **원복**할 수 있습니다.
  상태는 `SHOP_KEY` / `SHOP_DEL_KEY`에 **기기별로** 저장됩니다 — 서버에서 체크 상태를 바꿀 수는 없습니다.
- `shopImg`의 키는 항목에서 HTML 태그를 뗀 문자열과 **한 글자도 다르면 안 됩니다.** 항목 문구를 고치면 키도 같이 고칩니다.
- `<span class="jp">`에는 **현지어 상품명**을 씁니다 (매장에서 직원에게 보여 주는 용도) + 확인한 가격.
- 두 가게에서 다 파는 품목에 라벨을 붙이는 장치(`shopBoth`)가 있습니다. 홋카이도 전용이라 새 여행에서는 비우고 필요할 때 채웁니다.
- 쇼핑 항목을 넣을 때는 **그 가게에서 실제로 파는지** 확인합니다. 사용자가 헛걸음하지 않는 것이 기준입니다.
  동선 밖 가게를 따로 찾아가게 하지 말고 **그날 지나가는 가게**로 배치합니다.

---

## 4. 스타일

- 색은 전부 `:root` 변수입니다. 새 여행은 **도시(구간)마다 색 한 쌍**을 정해 바꿉니다.

  ```css
  --bg:#F3F5F6; --surface:#FFFFFF; --ink:#1E2A2E; --ink-soft:#62727A; --ink-faint:#9AA7AC; --line:#E2E7E9;
  --sapporo:#3E6C8C; --sapporo-soft:#E4EDF3;     /* 구간 1 */
  --otaru:#2F5C4A;   --otaru-soft:#E4EEE9;       /* 구간 2 */
  --accent:#B3893F;  --accent-soft:#F1E6D2;
  --warn:#AD4C3C;    --warn-soft:#F5E5E1;
  ```
  구간 클래스 `seg-<도시>`는 일자 카드, 구간 라벨, 동선·식사 카드에 공통으로 붙습니다.
  도시 이름을 바꾸면 CSS와 JS(`segLabels`, `MEAL_DAYS`, `dayRouteData`)의 `seg-…`를 **전부** 바꿉니다.
- 글꼴: 제목·숫자는 `Fraunces`, 본문은 `Manrope`.
- 아이콘은 전부 **인라인 SVG** (이모지는 날씨·쇼핑 가게명 정도에만).

---

## 5. 수정할 때마다 하는 일

### 5-1. 캐시 버전 올리기 — 빠뜨리면 폰에 옛 화면이 남습니다

```bash
python3 - <<'EOF'
import re
p='sw-hokkaido.js'; s=open(p).read()
s=re.sub(r"(var CACHE = '[a-z0-9]+-v)(\d+)'", lambda m:f"{m.group(1)}{int(m.group(2))+1}'", s)
open(p,'w').write(s)
EOF
```

### 5-2. 비용 합계 다시 계산

```bash
python3 - <<'EOF'
import re
s=open('2026hokkaido.html').read()
n=lambda k: sum(int(x.replace(',','')) for x in re.findall(r'cost-amount '+k+r'">₩([0-9,]+)', s))
paid, planned = n('paid'), n('planned')
print(f'총액 {paid+planned:,} / 지출완료 {paid:,} / 지출예정 {planned:,}')
EOF
```
나온 숫자로 `total-amount`, `v paid`, `v planned` 세 곳을 고칩니다.

### 5-3. 커밋 전 검사

1. **스크립트 문법** — `<script>` 내용을 임시 파일로 뽑아 `node --check`
2. **태그 짝** — `<div`와 `</div>`, `<li`와 `</li>` 개수가 같은지
3. **동선 불변식** — 일자마다 `connectors` = `stops` − 1
4. **폰 화면 확인** — Playwright로 폭 390px에서 열어, 바꾼 탭·팝업이 열리고 가로로 넘치지 않는지
5. 민감정보가 들어가지 않았는지

### 5-4. 배포

```bash
git add -A && git commit -m "한 줄 요약" && git pull -q origin main && git push -q origin main
```
같은 저장소를 다른 세션(다른 여행)도 쓰고 있으므로 **푸시 전에 반드시 pull** 합니다.
그리고 **자기 여행 파일만** 건드립니다.

---

## 6. 새 여행 사이트 만드는 순서

1. `2026hokkaido.html` → 새 이름으로 복사, `sw-hokkaido.js` → 새 이름으로 복사
2. §2의 "반드시 바꿀 이름" 표를 전부 적용 (캐시 이름, localStorage 키 3개, 등록 경로, 시간대, 이미지 폴더)
3. 히어로, `:root` 색, `seg-…` 클래스를 새 도시로 교체
4. 홋카이도 내용을 비우기 — 일자 카드, `mealData`·`MEAL_DAYS`, `GEO`·`dayRouteData`, `packData`, `shopData`·`shopImg`·`shopBoth`,
   비용 행, 예약 카드
   그리고 **선택 기능을 통째로 지우기** — `면세` 탭 버튼과 `#tab-taxfree` 패널, `couponModal`·`jrModal`과 그 버튼·open/close 함수
5. 사용자에게 받은 **확정 사실**(항공·숙소·기간·인원)부터 채우기: 예약 탭 → 일자 카드 뼈대 → 비용 탭의 결제 완료 항목
6. 날씨 기본값(평년값, 출처 확인)과 좌표를 일자 카드에 넣기
7. 여기까지 배포해서 사용자에게 보여 주고, 그 뒤로는 대화하면서 채웁니다:
   일정 → 동선(같이) → 식사 후보 → 쇼핑리스트 → 예산 → 짐 리스트
8. `README.md` 여행 목록에 한 줄 추가

**내용을 채울 때의 흐름** (홋카이도에서 실제로 굴러간 방식)

| 시기 | 하는 일 |
|---|---|
| 출발 전 | 일정 뼈대 → 식당 후보·예약 → 쇼핑리스트(판매처 확인·사진) → 예산(항목별 가격 확인) → 짐 리스트 → 예약 남은 것 점검 → 최종 점검 |
| 여행 중 | 사용자가 현장에서 묻는 것에 바로 답 (길·메뉴판 사진·상품 비교), 일정이 바뀌면 일정·동선 탭 즉시 수정, 면세 구매 건 기록 |
| 여행 후 | 카드 내역 캡처로 실지출 전부 반영 → 지출예정 ₩0 만들기 → 환급 들어오는 대로 차감 |

---

## 7. 작업 환경 메모

- 클라우드 세션은 **허용된 호스트만** 접속됩니다. 공식 사이트가 직접 안 열리면 웹 검색 도구로 조사합니다.
  새 여행에 필요한 호스트(현지 지도·검색 등)는 환경 설정에 추가를 요청할 수 있습니다.
- 컨테이너가 초기화되면 클론이 사라집니다:
  `git clone https://github.com/Staeng/Staeng.github.io.git`
- 사용자가 보낸 캡처에서 상품 사진을 잘라 `img/<여행>-shop/`에 넣어 쓸 수 있습니다.
- 사용자가 **다른 여행 세션에 할 말을 잘못 보내는** 일이 있습니다. 다른 여행 파일은 읽기만 하고 고치지 않습니다.
