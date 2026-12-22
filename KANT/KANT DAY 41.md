# KANT DAY 41


## 시간대 (UTC / KST)

### 개념
- UTC (Coordinated Universal Time, 협정 세계시) : 전 세계 시간의 기준이 되는 시간 (영국 그리니치 기준)
- KST (Korea Standard Time, 한국 표준시) : UTC 보다 9시간 빠름 → UTC+9
- DB 기본 시간대 : Supabase DB 는 기본 시간대가 UTC 라서 시각 끝에 +00 이 붙어서 보임
- timestamptz : timestamp with time zone, 시간대가 붙은 시각 타입 → "그 순간" 자체를 저장하고, 보여줄 때 DB 설정 시간대로 바꿔서 보여줌
- 원칙 : 저장은 UTC 그대로 두고, 꺼낼 때(조회·화면) 한국 시간으로 바꿈
  → DB 기본 시간대를 KST 로 바꾸면 팀원 전체 조회 결과가 바뀌고, 배포 서버(Vercel)는 UTC 라서 오히려 헷갈림

```
2026-11-22 13:19:00+00   (UTC 로 표시)
= 2026-11-22 22:19:00+09 (KST)
→ 같은 순간을 다른 기준으로 적은 것뿐, 데이터가 틀린 게 아님
→ UTC 13:19 가 한국에서는 22:19, UTC 17:21 은 한국에서 다음 날 02:21 (날짜까지 바뀔 수 있음)
```

### SQL 에서 서울 시간으로 바꾸기
```sql
-- 조회할 때 서울 시간으로
SELECT paid_at AT TIME ZONE 'Asia/Seoul' AS paid_at_kst FROM public.payment;
-- → 2026-11-22 22:19:00

-- 서울 날짜로 묶기 (일별 차트, 오늘 주문 수)
SELECT (paid_at AT TIME ZONE 'Asia/Seoul')::date AS day, COUNT(DISTINCT order_no)
FROM public.payment
GROUP BY day;

-- SQL Editor 화면에서만 잠깐 서울 시간으로 보기 (그 실행에서만 적용)
SET TIME ZONE 'Asia/Seoul';
SELECT paid_at FROM public.payment;   -- → 2026-11-22 22:19:00+09
```
```
AT TIME ZONE 'Asia/Seoul' = 이 순간을 서울 시간으로 바꿔서 보여줘
::date                    = 날짜만 남기기 (시각 버림)
now()                     = 지금 시각
```

### 시간대가 필요한 경우
- 필요함 : 날짜로 거르거나 묶을 때 → 오늘 주문 수("오늘"이 UTC 와 KST 가 다름), 일별 차트
- 필요 없음 : 날짜와 상관없이 전부 더할 때 → 전체 매출 합계 (어느 날이든 금액은 똑같이 더해짐)
- 역할 나누기 : DB 안에서 거르고 묶는 건 SQL 의 AT TIME ZONE, 화면에 보여줄 날짜 글자는 dayjs


## dayjs

### 개념
- dayjs : 날짜·시간을 쉽게 다루게 해 주는 JavaScript 라이브러리 (DAY 31 npm 연습 때 처음 설치해 봄)
- 플러그인(plugin) : 기본 기능에 끼워 넣는 추가 기능 → dayjs 는 기본을 가볍게 만들고 시간대 같은 기능은 플러그인으로 따로 둠
- extend : "늘리다, 확장하다" → dayjs.extend(플러그인) = dayjs 에 플러그인 기능을 덧붙이기
- utc 플러그인 : UTC 기준 시각을 정확히 다루는 기능 → timezone 플러그인이 이걸 바탕으로 동작해서 KST 만 쓰더라도 같이 켜야 함
- timezone 플러그인 : UTC 를 기준으로 원하는 시간대로 옮기는 기능 (.tz)
- 설치 : 프로젝트마다 따로 → npm install dayjs

```bash
npm install dayjs   # package.json 의 dependencies 에 기록 → 팀원은 pull 후 npm install 필요
```

### lib/dayjs.ts (설정 파일)
```ts
import dayjs from "dayjs";
import utc from "dayjs/plugin/utc";           // UTC 다루기 기능
import timezone from "dayjs/plugin/timezone"; // 시간대 바꾸기 기능

// 기능 켜기 (이 파일이 처음 불릴 때 한 번 실행됨)
dayjs.extend(utc);
dayjs.extend(timezone);

// 우리 서비스에서 쓰는 시간대 (바뀌지 않는 값 → 상수라서 대문자)
export const SEOUL = "Asia/Seoul";

// 기능을 켠 dayjs 를 내보내기
export default dayjs;
```
```
파일을 따로 만든 이유
extend 를 안 하고 .tz() 를 쓰면 "tz is not a function" 오류
→ 켜 둔 dayjs 를 한 파일에 만들고, 다른 파일은 "dayjs" 대신 "@/lib/dayjs" 에서 가져옴
   import dayjs, { SEOUL } from "@/lib/dayjs";

export default 로 dayjs 를 내보낸 이유
원래 쓰던 import dayjs from "dayjs" 와 같은 모양으로, 경로만 바꿔서 쓰려고
default 는 파일당 1개만 → SEOUL 은 이름 붙인 export 라서 { } 안에
```

### 자주 쓰는 함수
```ts
dayjs()                                  // 지금 이 순간
dayjs(order.orderedAt)                   // 주어진 시각(Date, 글자)을 dayjs 로 감싸기
  .tz(SEOUL)                             // 서울 시간으로 바꾸기
  .format("YY.MM.DD HH:mm")              // 원하는 모양 글자로 → "26.12.01 22:32"
dayjs().tz(SEOUL).subtract(6, "day")     // 서울 기준 6일 전
dayjs().tz(SEOUL).format("M/D")          // "12/22" (앞에 0 안 붙음)
```
```
format 글자
YYYY = 연 4자리 (2026) / YY = 연 2자리 (26)
MM   = 월 2자리 (01) / M = 월 (1)
DD   = 일 2자리 (05) / D = 일 (5)
HH   = 시 24시간제 2자리 / mm = 분 2자리
```

### 내장 기능(toLocaleString)과 비교
```ts
new Date("2026-11-22T13:19:00Z").toLocaleString("ko-KR", {
  timeZone: "Asia/Seoul", year: "2-digit", month: "2-digit", day: "2-digit",
  hour: "2-digit", minute: "2-digit", hour12: false,
});
// → "26. 11. 22. 22:19"  (설치 필요 없지만 띄어쓰기·점이 붙어서 원하는 모양으로 바꾸기 번거로움)

dayjs("2026-11-22T13:19:00Z").tz("Asia/Seoul").format("YY.MM.DD HH:mm");
// → "26.11.22 22:19"     (설치 필요, format 에 원하는 모양을 그대로 적으면 끝)
```
- getHours() 같은 Date 함수 : 서버 컴퓨터의 시간대를 따라감 → Vercel(UTC)에 배포하면 9시간 틀어짐 → 서울 시간은 .tz(SEOUL) 로 고정


## DB 조회 함수 (pool.query)

### 용어
- pool : DB 로 가는 연결 통로를 미리 여러 개 만들어 모아 둔 곳 (데이터가 들어 있는 게 아님, 데이터는 Supabase DB 안에 있음)
  → 매번 새로 연결하면 느려서 만들어 둔 통로를 빌려 쓰고 돌려줌 (lib/db.ts 의 max: 5 = 최대 5개)
- query : "질문" → pool.query("SQL") = 통로 하나 빌려서 DB 에 SQL 을 보내고 결과를 받아 오는 함수
- 비동기 함수(async) 를 쓰는 이유 : DB 는 Supabase 서버에 있어서 결과가 오기까지 시간이 걸림 → await 로 기다려야 하고, await 는 async 함수 안에서만 쓸 수 있음
- connection() : 요청이 올 때마다 새로 조회하라고 Next.js 에 알림 (미리 한 번 조회한 값으로 굳지 않게)

### 회원 수 함수
```ts
export async function getMemberCount(): Promise<number> {
  await connection();
  const result = await pool.query<{ count: number }>(
    "SELECT COUNT(*)::int AS count FROM public.users",
  );
  return result.rows[0].count;
}
```
```
값 따라가기 (회원이 24명일 때)
pool.query(…)          → DB 에 보내고 기다림
result.rows            → [ { count: 24 } ]
result.rows[0]         → { count: 24 }
result.rows[0].count   → 24
return 24              → 회원 수 카드에 "24명"
```

### 타입 두 개의 차이
- Promise<number> : 이 함수가 돌려주는 값(return)이 숫자 → async 함수라 Promise 로 감쌈
- pool.query<{ count: number }> : 쿼리 결과 한 줄(rows[0])의 모양이 { count: 숫자 } → result.rows[0].count 를 숫자로 알아보고 오타를 잡아줌

### ::int / AS 이름
- :: : PostgreSQL 에서 타입을 바꾸는 기호 → ::int = 정수(integer)로
- COUNT(*) 결과는 bigint(아주 큰 정수) → pg 가 JavaScript 숫자가 깨지지 않게 글자 "24" 로 줌 → ::int 로 바꾸면 숫자 24 로 받음
- AS count : 결과 칸 이름을 내가 정한 것 → JavaScript 에서 rows[0].count 로 꺼낼 이름과 같아야 함
- 소문자로 쓰는 이유 : PostgreSQL 은 따옴표 없는 이름을 전부 소문자로 바꿈 (AS Count 라고 써도 count)
- 대소문자를 지키려면 큰따옴표 : AS "memberName" → memberName 그대로 (타입의 camelCase 이름과 맞출 때)
- COUNT 를 대문자로 쓰는 건 SQL 명령어를 대문자로 쓰는 관례 (소문자로 써도 동작)

### 문자열 따옴표 "" 와 ``
- "…" : 한 줄짜리 글자 → 안에서 줄 바꿈(Enter) 불가
- `…` (백틱) : 여러 줄 가능 → SQL 이 길 때 SELECT / FROM / WHERE 별로 줄을 나눠 읽기 쉽게
- SQL 문장 개수와는 상관없음 : 1문장이어도 여러 줄로 나누면 백틱 필요 (DB 가 보기엔 한 줄짜리와 똑같은 SQL)
- SQL 안의 '취소' 같은 작은따옴표 : SQL 에서 글자 값을 쓰는 기호, 바깥이 " 든 ` 든 그대로 들어감
- SQL 뒤의 , (끝 쉼표) : 아무 역할 없음, 괄호 안이 여러 줄이면 코드 정리 도구(Prettier)가 자동으로 붙임

### 오늘 주문 수 함수
```ts
export async function getTodayOrderCount(): Promise<number> {
  await connection();
  const result = await pool.query<{ count: number }>(
    `SELECT COUNT(DISTINCT order_no)::int AS count
       FROM public.payment
      WHERE status <> '취소'
        AND (paid_at AT TIME ZONE 'Asia/Seoul')::date = (now() AT TIME ZONE 'Asia/Seoul')::date`,
  );
  return result.rows[0].count;
}
```
```
값 따라가기
(now() AT TIME ZONE 'Asia/Seoul')::date   → 오늘 서울 날짜 2026-12-22
(paid_at AT TIME ZONE 'Asia/Seoul')::date → 주문마다 서울 날짜
두 날짜가 같고 취소가 아닌 주문만 셈
COUNT(DISTINCT order_no) → 주문 1건이 여러 줄(메뉴 + 옵션)이어도 1건으로 셈
```

### SQL 용어
```
<>                         = 같지 않다 → 취소가 아닌 줄만
COUNT(DISTINCT 칸)         = 그 칸의 서로 다른 값 개수
SUM(칸)                    = 합계
COALESCE(값, 0)            = 값이 NULL(줄이 하나도 없을 때)이면 0
AT TIME ZONE 'Asia/Seoul'  = 서울 시간으로 바꾸기
::date                     = 날짜만 남기기
now()                      = 지금 시각
GROUP BY 칸                = 같은 값끼리 묶어서 COUNT, SUM 계산
ORDER BY 칸 DESC           = 큰 값 → 작은 값 (DESC = descending 내림차순, 안 쓰면 오름차순 ASC)
LIMIT 5                    = 위에서 5줄만
SELECT DISTINCT …          = 고른 칸들이 완전히 같은 줄은 하나만 남기기
to_char(날짜, 'YYYY-MM-DD') = 날짜를 원하는 모양의 글자로 (to + char(character, 글자))
날짜 - 숫자                 = 그 숫자만큼 이전 날짜 (12/22 - 29 = 11/23)
```

### payment 테이블 구조와 매출 합계
- 주문 1건이 여러 줄로 저장됨 (같은 order_no) : 메뉴 줄 + 옵션 줄(빵·토핑·사이드·음료)
- order_no, member_name, total_amount, status, paid_at 은 줄마다 반복됨
- 매출 = SUM(amount) : 줄마다의 금액을 더하면 주문 총액과 같음
- SUM(total_amount) 를 하면 안 되는 이유 : total_amount 가 줄 수만큼 반복돼서 중복으로 더해짐 (6줄 주문이면 6배)

```sql
SELECT COALESCE(SUM(amount), 0)::int AS total
  FROM public.payment
 WHERE status <> '취소';
```

### 일별 주문 수·매출 : 주문 없는 날 0 채우기
- GROUP BY 는 있는 줄들을 묶는 것 → 줄이 하나도 없는 날은 0 으로도 안 나오고 결과에서 아예 빠짐
- 그래서 dayjs 로 날짜 7개(30개)를 직접 만들고, DB 결과에서 그날 값을 찾아 없으면 0 으로 채움

```ts
const stats: DailyStat[] = [];
for (let i = days - 1; i >= 0; i--) {
  const day = dayjs().tz(SEOUL).subtract(i, "day");          // 서울 기준 i 일 전
  const key = day.format("YYYY-MM-DD");                       // DB 의 day 와 비교할 글자
  const found = result.rows.find((row) => row.day === key);   // 그날 주문이 있는지

  stats.push({
    date: day.format("M/D"),            // 차트 가로축 글자
    orders: found ? found.orders : 0,   // 있으면 그 값, 없으면 0
    sales: found ? found.sales : 0,
  });
}
```
```
.find(조건)              = 조건에 맞는 첫 번째 값, 없으면 undefined
found ? found.orders : 0 = 찾았으면 그 값, 못 찾았으면 0
                           (그냥 found.orders 라고 쓰면 undefined.orders 라서 오류)
.filter(조건)            = 조건에 맞는 값만 남긴 새 배열
$1 + [days]              = $1 자리에 배열 첫 번째 값(days)이 들어감 → SQL 인젝션 방지
to_char 로 글자로 받는 이유 = 날짜 그대로 받으면 pg 가 Date 로 바꾸면서 시간대 때문에 하루 밀릴 수 있음
```


## 타입 파일 (lib/types.ts)

- 타입을 한 곳에 정하는 이유 : 보내는 쪽(admin.ts)과 받는 쪽(차트 컴포넌트)이 같은 모양의 데이터를 주고받기 때문
- 받는 쪽은 타입이 없으면 오류 : props 타입을 안 적으면 "암시적으로 any" 빨간 줄 (엄격 모드)
- 실수를 바로 잡아줌 : 보내는 쪽에서 date 를 day 로 잘못 쓰면 그 줄에 바로 빨간 줄 → 타입이 없으면 화면에서 날짜만 텅 빈 채로 나와서 원인 찾기 어려움
- import type : 타입만 가져오기 → 실행할 때는 지워지는 코드라 화면 동작과 상관없음 (npm run build 의 타입 검사에서는 오류)
- 같은 파일에서 여러 개 가져올 때 : 줄을 새로 만들지 말고 한 줄의 { } 안에 쉼표로 추가

```ts
import type { DailyStat, ItemStat, MenuTypeStats, PattyStat, RecentOrder } from "@/lib/types";
```


## 기타

### Next.js Image
```tsx
import Image from "next/image";

<Image src="/burgerlab-logo.png" alt="버거랩" width={105} height={40} priority />
```
```
src      = public 폴더 기준 경로 (public 은 빼고 / 부터)
width / height = 화면에 보일 크기 (원본과 같은 비율로)
alt      = 그림 설명 (그림이 안 뜰 때, 화면 낭독기가 읽음)
priority = 맨 위에 바로 보이는 그림이라 먼저 불러오기
```

### Tailwind
- 대괄호 값 : bg-[#8D262F] 처럼 Tailwind 에 없는 값을 직접 넣기 (팀 메인컬러)
- 기본 이름이 있으면 그걸 사용 : max-w-[1280px] → max-w-7xl (80rem = 1280px, VS Code 가 추천해 줌)

### 다크 모드로 배경이 검정이 되는 이유
- create-next-app 의 globals.css 에 @media (prefers-color-scheme: dark) 블록이 기본으로 들어 있음
- prefers-color-scheme: dark = 사용자가 다크 모드(Windows 색 설정, 크롬 테마)를 쓰고 있으면
- Windows 설정을 안 바꾸고 미리보기 : F12 → Ctrl + Shift + P → "Show Rendering" → Emulate CSS media feature prefers-color-scheme → light

### Git
```bash
git branch --show-current               # 지금 브랜치 이름만
git branch                              # 내 컴퓨터 브랜치 목록 (지금 브랜치에 *)
git branch -a                           # GitHub(원격) 브랜치까지 전부
git push -u origin feature/브랜치이름    # 처음 올릴 때 -u(--set-upstream) 로 GitHub 브랜치와 짝 기억 → 다음부터 git push 만
```
