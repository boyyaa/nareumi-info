# 나름이 정보 탭 데이터 (nareumi-info)

나름이닷컴 **정보 탭**(https://nareumi.com/info/)에 보이는 내용을 담은 저장소예요.
이 저장소의 `info.json` 한 파일만 고치면 사이트가 **약 10~15분 안에** 저절로 바뀌어요. 사이트를 다시 올릴 필요는 없어요.

## 1. 기본 정보

| 항목 | 값 |
|---|---|
| 저장소 | `https://github.com/boyyaa/nareumi-info` (공개 저장소) |
| 데이터 파일 | `info.json` (저장소 맨 위) |
| 형식 검사 기준 | `info.schema.json` |
| 사이트가 읽는 주소 | `https://raw.githubusercontent.com/boyyaa/nareumi-info/main/info.json` |
| 반영 시간 | GitHub 캐시 약 5분 + 사이트 캐시 10분 |
| 공개 여부 | 지금은 비밀 운영 중(검색엔진 차단 `noindex`). 공개는 운영자가 결정 |

## 2. 주소 규칙 (고유 URL)

- 목록: `/info/` → `/info/japan/` → `/info/japan/osaka/` → `/info/japan/osaka/souvenirs/`
- 상세: `/info/{country}/{city}/{category}/{id}/`
  - 예: `https://nareumi.com/info/japan/osaka/whisky/yamazaki-nv-700/`
- `country`, `city`, `category`, `id`는 **영어 소문자·숫자·하이픈(-)만** 써요.
- **`id`는 한 번 공개하면 바꾸지 않아요.** 인스타 DM 등으로 보낸 링크가 깨져요.
- 인스타 댓글 DM에는 상세 주소를 그대로 보내면 돼요. 페이지의 '링크 복사' 버튼과 같은 주소예요.

## 3. 항목 하나의 모양

```json
{
  "id": "yamazaki-nv-700",
  "country": "japan", "city": "osaka", "category": "whisky",
  "name": "サントリー シングルモルト 山崎",
  "name_ko": "산토리 싱글몰트 야마자키 (논에이지)",
  "description": "한두 문장 설명",
  "image": "",
  "quantity": "700ml · 43%",
  "price": {"amount": 7500, "currency": "JPY", "tax": "excl"},
  "price_type": "list",
  "store": {"name": "", "address": ""},
  "map_url": "",
  "official_url": "https://...",
  "affiliate_url": "",
  "source": {"title": "출처 이름", "url": "https://..."},
  "checked_at": "2026-12-23",
  "status": "published"
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| id | ✔ | 주소 끝부분. 영어 소문자·숫자·하이픈 |
| country / city / category | ✔ | 영어 코드. 한국어 이름은 `labels`에 등록 |
| name | ✔ | 현지 상품명 |
| name_ko | | 한국어 상품명 (화면 제목) |
| description | ✔ | 설명 |
| image | | 사용 허락을 받은 이미지의 https 주소만. 남의 상품 사진을 그냥 가져오지 않기 |
| quantity | | 용량·수량 |
| price.amount | ✔ | 숫자만(쉼표 없이). 모르면 `null` |
| price.currency | ✔ | `JPY`, `KRW`, `USD` |
| price.tax | | `incl`(세금 포함), `excl`(세금 별도), `""`(모름) |
| price_type | ✔ | `list` 정가 / `online` 온라인 / `store` 현지 매장 / `duty_free` 공항 면세 |
| store.name / store.address | | 매장명·주소. 확인된 것만 |
| map_url | | 비우면 매장명+주소로 구글 지도 검색 링크가 자동으로 생김 |
| official_url | | 공식 판매처·제품 페이지 |
| affiliate_url | | 제휴 링크. **같은 제품일 때만.** `whisky`는 넣어도 화면에 안 나옴 |
| source.title / source.url | ✔ | 가격·정보를 확인한 출처 |
| checked_at | ✔ | 확인한 날짜 `YYYY-MM-DD` |
| status | ✔ | `published` 공개 / `draft` 작성 중 / `hidden` 숨김 |

## 4. 지켜야 할 것

1. **확인한 정보만** 넣고, 모르는 칸은 비워 둬요. 가격을 추측하지 않아요.
2. 가격을 바꾸면 `checked_at`과 `source`도 같이 바꿔요.
3. 위스키·술 항목에는 구매·제휴 링크를 넣지 않아요(화면에서도 자동으로 숨겨요).
4. 제휴 링크는 실제 상품과 정확히 같을 때만 넣어요. 화면에 '제휴 링크' 안내가 자동으로 붙어요.
5. 새 나라·도시·카테고리를 만들면 `labels`에 한국어 이름을 같이 넣어요.
6. 비밀번호·API 키 같은 값은 이 저장소에 절대 넣지 않아요(공개 저장소예요).

## 5. 고치는 방법 (GitHub 웹)

1. https://github.com/boyyaa/nareumi-info/blob/main/info.json 을 열어요.
2. 연필(✏️ Edit) 버튼을 눌러 고쳐요.
3. **Commit changes**를 눌러요. 메시지 예: `오사카 기념품 가격 갱신 2027-01-05`
4. 15분쯤 뒤 https://nareumi.com/info/ 에서 확인해요.

## 6. 문제가 생겼을 때

- **JSON 형식이 깨지면**(쉼표 빠짐 등) 사이트는 자동으로 **사이트에 함께 올려 둔 예전 데이터**를 보여 줘요. 화면이 하얗게 되진 않아요.
- 필수 값이 틀린 항목(id 규칙 위반, status가 published가 아님)은 그 항목만 화면에서 빠져요.
- 되돌리기: 저장소의 **History**에서 마지막으로 정상이던 버전을 열고, 그 내용을 복사해 `info.json`에 붙여 넣고 커밋해요.
  - History: https://github.com/boyyaa/nareumi-info/commits/main/info.json
- 형식 검사: https://jsonlint.com 에 `info.json` 내용을 붙여 넣으면 어디가 틀렸는지 알려 줘요.

## 7. 사이트 쪽 구조 (참고)

- 정보 화면은 나름이닷컴 서버 코드(`_worker.js`)가 이 JSON을 읽어 바로 만들어요. 그래서 검색엔진도 내용을 읽을 수 있어요.
- 결제·회원가입·장바구니·지도 API는 쓰지 않아요. 지도는 구글 지도 링크로만 연결해요.
- 사이트 코드 변경과 배포는 운영자와 Claude가 해요. Dot은 이 저장소의 `info.json`만 고쳐요.


## 2026-12-23 추가 규칙 (의미 있는 정보)
- 가격은 정가(제조사·공식몰)만 적는다. 현지 매장 가격은 적지 않는다. 대신 `search_kw`(한국어 검색어)를 넣으면 화면에 '블로그 최신글·카페 최신글' 버튼이 자동으로 생긴다(네이버 최신순).
- `reviews`: 직접 읽어 보고 고른 최신 후기 링크. 최근 3개월 글만, 최대 3개. 120일이 지나면 화면에서 자동으로 숨겨진다. 광고·협찬 글은 넣지 않는다.
- `where_to_buy`: 살 수 있는 곳. 가격 없이 장소 이름·지역·종류만. 확인된 곳만 적는다.
- `tips`: 검색 첫 화면에 안 나오는 실용 정보(보관 기간, 들고 가기, 예약 방법 등).
- 위스키는 `volume_ml`을 넣어야 면세 계산기에 나온다. `fx`(환율)와 `customs`(면세 기준)는 바뀌면 출처와 확인일을 같이 고친다.
- 카드마다 tips·where_to_buy·search_kw 중 하나 이상은 있어야 한다.
