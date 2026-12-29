# KANT DAY 43


## DB 설계도 (ERD) 와 1:N 관계

### 개념
- DB (Database) : 데이터를 모아서 저장해 두는 곳
- ERD (Entity Relationship Diagram) : 어떤 테이블이 있고, 테이블끼리 어떻게 연결되는지 그린 DB 설계도
- entity(엔티티) : "실체" → 저장할 대상 하나, DB 에서는 테이블 하나 (회원, 상품, 주문)
- relationship(관계) : 테이블과 테이블이 연결되는 방식 → 1:1, 1:N, N:M 세 가지
- 관계를 먼저 정하는 이유 : 어느 테이블에 연결 번호(FK)를 넣을지가 관계에 따라 정해짐

### 1:N (일대다) 관계
- 뜻 : 한쪽 1줄에 다른 쪽 여러 줄이 연결되는 관계 (N = number, 여러 개)
- 회원 1 : 주문 N → 회원 한 명이 주문을 여러 번 할 수 있지만, 주문 한 건의 주인은 회원 한 명
- 주문 1 : 주문 메뉴 N → 주문 한 건에 메뉴가 여러 개 들어갈 수 있음
- 확인하는 방법 : 양쪽에서 한 번씩 물어보기 → "회원 한 명은 주문이 여러 개?" (네), "주문 한 건은 회원이 여러 명?" (아니요) → 1:N

```
users (회원)                 orders (주문)
id │ name                    id  │ user_id │ total_amount
1  │ 김칸트     ──────┬────  101 │ 1       │ 11,200
2  │ 이칸트           └────  102 │ 1       │  6,200
                             103 │ 2       │  9,200

→ 김칸트(1번) 한 줄에 주문 101, 102 두 줄이 연결됨 = 1:N
```

### 연결 번호는 N 쪽에 넣기
- 규칙 : 1:N 에서 FK 는 항상 N 쪽(여러 줄이 생기는 쪽) 테이블에 만듦 → orders 에 user_id
- 이유 : 1 쪽에 넣으면 한 칸에 주문 번호를 여러 개 적어야 함 → 한 칸에는 값 하나만 넣어야 찾기, 수정, 합계가 쉬움

```
잘못된 예 : users 에 주문 번호를 넣기
id │ name   │ order_ids
1  │ 김칸트 │ 101, 102, 105 ...   ← 주문할 때마다 이 칸을 계속 고쳐야 함

맞는 예 : orders 에 회원 번호를 넣기
→ 주문이 늘어나면 orders 에 줄만 하나 추가하면 됨
```

### 1:1 과 N:M
- 1:1 (일대일) : 한 줄에 한 줄만 연결 → 회원 1명 : 회원 상세정보 1개
- N:M (다대다) : 양쪽 모두 여러 줄이 연결 → 주문 한 건에 상품이 여러 개, 상품 하나도 여러 주문에 들어감
- N:M 은 바로 연결할 수 없음 : 중간에 연결 테이블을 하나 만들어서 1:N 두 개로 나눔

```
orders (주문)  1 ── N  order_items (주문 메뉴)  N ── 1  menus (상품)

order_items 한 줄 = "101번 주문에 4번 상품이 1개"
→ 우리 프로젝트의 order_items 가 연결 테이블 역할
```


## 키 (PK / FK / UK)

### PK (Primary Key, 기본 키)
- 뜻 : 테이블에서 줄 하나를 정확히 찾기 위한 대표 번호 → 사람으로 치면 주민등록번호
- 규칙 : 겹칠 수 없음(UNIQUE) + 비워 둘 수 없음(NOT NULL) + 테이블에 하나만
- 필요한 이유 : 이름이나 가격은 겹칠 수 있음 → "김칸트" 가 두 명이면 이름만으로는 누구인지 알 수 없음
- 보통 id 를 쓰는 이유 : 이름, 전화번호는 바뀔 수 있지만 자동으로 매긴 번호는 바뀔 일이 없음

```sql
CREATE TABLE public.orders (
  -- 줄이 생길 때마다 번호를 1씩 올려서 자동으로 넣기 + 기본 키로 지정
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  total_amount integer NOT NULL
);
```
```
bigint                         = 아주 큰 정수까지 저장하는 숫자 타입
GENERATED ALWAYS AS IDENTITY   = DB 가 번호를 알아서 매김 → INSERT 할 때 id 를 안 적음
PRIMARY KEY                    = 이 칸을 기본 키로 지정
```

### FK (Foreign Key, 외래 키)
- 뜻 : 다른 테이블의 PK 를 가리키는 칸 → foreign = "바깥의", 바깥 테이블의 번호라는 뜻
- 하는 일 : 가리키는 번호가 진짜 있는지 DB 가 확인 → 없는 회원 번호로는 주문을 저장할 수 없음
- 칸 이름은 달라도 됨 : order_items.order_id 와 orders.id 처럼 이름이 달라도 REFERENCES 로 연결됨
- 값이 같다고 저절로 연결되는 게 아님 : 회원 번호 1 과 상품 번호 1 은 숫자만 같고 상관없는 값 → 무엇을 가리키는지 REFERENCES 로 정해 줘야 함

```sql
CREATE TABLE public.order_items (
  id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  -- orders 테이블의 id 를 가리킴
  order_id bigint NOT NULL REFERENCES public.orders (id) ON DELETE CASCADE,
  -- menus 테이블의 id 를 가리킴
  menu_id  bigint NOT NULL REFERENCES public.menus (id),
  quantity integer NOT NULL
);
```
```
REFERENCES 테이블 (칸)  = 이 칸이 어느 테이블의 어느 칸을 가리키는지

가리키던 줄이 지워질 때 어떻게 할지 (ON DELETE)
안 적음 (NO ACTION)     = 연결된 줄이 있으면 지우지 못하게 막음 → 기본값
ON DELETE CASCADE       = 같이 지움 (주문을 지우면 주문 메뉴도 지워짐)
ON DELETE SET NULL      = 연결 번호만 비움 (회원을 지워도 주문은 남음)
```

### FK 와 JOIN 의 차이
- FK : 저장할 때 잘못된 번호가 들어오는 것을 막는 규칙
- JOIN : 조회할 때 두 테이블을 이어 붙여서 보는 방법 → 어떤 칸끼리 이을지는 ON 에 직접 적음
- FK 가 없어도 JOIN 은 됨 : 대신 없는 번호가 섞여 있어도 DB 가 막아 주지 않음

```sql
-- 101번 주문에 들어간 메뉴 보기
SELECT o.id, i.menu_name, i.quantity
  FROM public.orders o
  JOIN public.order_items i ON i.order_id = o.id   -- 주문 번호가 같은 줄끼리 잇기
 WHERE o.id = 101;
```

### UK (Unique Key, 고유 키)
- 뜻 : 같은 값이 두 번 들어오지 못하게 하는 칸 → ERD 에는 UK 로, SQL 에는 UNIQUE 로 씀
- 쓰는 곳 : 로그인 아이디, 이메일처럼 PK 는 아니지만 겹치면 안 되는 값
- 여러 칸을 묶을 수도 있음 : UNIQUE (user_id, menu_id) → 같은 회원이 같은 상품을 두 번 찜하지 못함

```sql
CREATE TABLE public.users (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,   -- PK : 줄을 구분하는 번호
  user_id text NOT NULL UNIQUE,                              -- UK : 로그인 아이디, 중복 금지
  name    text NOT NULL                                      -- 이름은 겹쳐도 됨
);
```

### PK 와 UK 의 차이
- 공통점 : 둘 다 같은 값이 두 번 들어올 수 없음
- 개수 : PK 는 테이블에 하나만, UK 는 여러 개 가능
- 빈 값(NULL) : PK 는 불가능, UK 는 가능 (비워 두면 안 되면 NOT NULL 을 같이 적음)
- 역할 : PK 는 줄을 찾는 대표 번호, UK 는 중복을 막는 규칙

### 규칙을 어기면 나오는 오류
```
23505 unique_violation        = PK 나 UK 에 이미 있는 값을 또 넣음
23503 foreign_key_violation   = FK 가 가리키는 번호가 없음, 또는 연결된 줄이 있는데 지우려고 함
23502 not_null_violation      = 비워 두면 안 되는 칸을 비움
```


## 트랜잭션 (Transaction)

### 개념
- 뜻 : 여러 SQL 을 한 묶음으로 처리하는 것 → 전부 성공하거나, 전부 없던 일로 하거나 둘 중 하나
- SQL (Structured Query Language) : DB 에 저장, 조회, 수정을 시키는 언어
- 비유 : 계좌 이체 → 내 통장에서 빠지는 것과 상대 통장에 들어가는 것은 둘 다 되거나 둘 다 안 돼야 함
- BEGIN(시작) → SQL 여러 개 → COMMIT(확정) 또는 ROLLBACK(취소)

### 우리 프로젝트에서 쓴 곳 (주문 저장)
- 주문 1건을 저장하려면 orders 에 1줄, order_items 에 메뉴마다 1줄을 넣어야 함
- 트랜잭션이 없으면 : orders 만 저장되고 order_items 에서 오류가 났을 때, 메뉴가 없는 빈 주문이 남음

```ts
const client = await pool.connect();          // 연결 하나를 빌림
try {
  await client.query("BEGIN");                // 1. 묶음 시작

  // 2. 주문 1줄 저장 → 새로 생긴 주문 번호 받기
  const { rows } = await client.query(
    "INSERT INTO orders (user_id, total_amount) VALUES ($1, $2) RETURNING id",
    [userId, totalAmount],
  );
  const orderId = rows[0].id;

  // 3. 메뉴마다 1줄씩 저장 (위에서 받은 주문 번호로 연결 = FK)
  for (const item of items) {
    await client.query(
      "INSERT INTO order_items (order_id, menu_id, quantity) VALUES ($1, $2, $3)",
      [orderId, item.menuId, item.quantity],
    );
  }

  await client.query("COMMIT");               // 4. 전부 성공 → 확정
} catch (error) {
  await client.query("ROLLBACK");             // 하나라도 실패 → 2번에서 저장한 주문도 취소
  throw error;
} finally {
  client.release();                           // 빌린 연결 돌려주기
}
```
```
예) 주문에 메뉴 2개, 두 번째 메뉴 저장에서 오류가 난 경우

BEGIN
orders 1줄 저장            성공
order_items 첫 번째 저장   성공
order_items 두 번째 저장   실패 → ROLLBACK
→ orders 0줄, order_items 0줄 (주문하기 전과 똑같은 상태)
```

### pool.query 가 아니라 client 를 쓰는 이유
- 트랜잭션은 연결 하나 안에서만 묶임 : BEGIN 을 보낸 연결과 INSERT 를 보낸 연결이 같아야 함
- pool.query : 부를 때마다 빈 연결을 아무거나 빌림 → BEGIN 은 1번 연결, INSERT 는 2번 연결로 갈 수 있어서 묶이지 않음
- pool.connect : 연결 하나를 직접 빌려서 끝날 때까지 같은 연결을 사용

### ACID (트랜잭션이 지켜 주는 4가지)
- Atomicity (원자성) : 전부 되거나 전부 안 됨 → 더 쪼갤 수 없는 한 덩어리
- Consistency (일관성) : 끝난 뒤에도 PK, FK, CHECK 같은 규칙이 모두 지켜져 있음
- Isolation (격리성) : 여러 명이 동시에 주문해도 서로의 작업 중간 상태가 섞이지 않음
- Durability (지속성) : COMMIT 한 내용은 서버가 꺼져도 남아 있음

### 알아둘 점
- ROLLBACK 해도 자동 번호는 되돌아가지 않음 : 101번 주문이 취소되면 다음 주문은 102번 → 번호가 중간에 비는 건 오류가 아님


## UX (User Experience, 사용자 경험)

### 개념
- 뜻 : 사용자가 서비스를 쓰면서 느끼는 경험 전체 → 찾기 쉬운지, 헷갈리지 않는지, 기다릴 때 답답하지 않은지
- UI (User Interface) : 사용자가 보고 누르는 화면 자체 → 버튼, 색, 글자, 배치
- UI 와 UX 의 차이 : UI 는 "무엇이 보이는지", UX 는 "쓰기에 어떤지"
- 예시 : 결제 버튼이 예쁘면 UI 가 좋은 것, 주소를 다시 안 써도 결제되면 UX 가 좋은 것

### 우리 프로젝트에서 UX 를 위해 만든 것
- "기본 정보와 동일" 체크 : 마이페이지에 저장한 이름, 연락처, 주소가 자동으로 입력됨 → 같은 내용을 두 번 안 써도 됨
- 필터와 검색 : 메뉴가 많아도 원하는 버거를 빨리 찾음
- 패티 배지 : 글을 읽지 않아도 어떤 고기가 들어갔는지 그림으로 알 수 있음
- 로딩 화면 : DB 를 기다리는 동안 회색 상자를 보여줌 → 멈춘 게 아니라 불러오는 중이라는 걸 알 수 있음
- 빈 화면 안내 : 주문이 없으면 빈 차트 대신 안내 문구를 보여줌 → 오류로 오해하지 않음

### 만들 때 확인할 것
- 지금 상태가 보이는지 : 저장 중, 성공, 실패를 화면에 알려주기
- 실수를 막는지 : 삭제처럼 되돌리기 어려운 동작은 한 번 더 물어보기
- 오류 문구가 도움이 되는지 : "오류 발생" 대신 "연락처를 010-1234-5678 형식으로 입력해 주세요" 처럼 무엇을 고칠지 적기
- 단계가 많지 않은지 : 누르는 횟수와 입력할 칸을 줄이기


## PostgreSQL 포트 (5432 와 6543)

### 개념
- PostgreSQL : 우리가 쓰는 DB 프로그램 → Supabase 도 안에서는 PostgreSQL 을 사용
- port(포트) : 한 서버 안에서 어느 프로그램으로 갈지 정하는 번호 → 서버 주소가 건물이라면 포트는 호수
- 5432 : PostgreSQL 이 처음부터 쓰는 기본 포트 번호
- 6543 : PostgreSQL 기본이 아니라, Supabase 가 transaction mode 연결용으로 따로 열어 둔 포트

### pooler (연결 나눠 주는 프로그램)
- connection(연결) : 서버와 DB 사이에 연 통로 → 동시에 열 수 있는 개수가 정해져 있음
- pooler : DB 앞에서 연결을 모아 두고 필요한 곳에 나눠 주는 프로그램 (Supabase 는 Supavisor)
- 필요한 이유 : 접속하는 서버가 많아져도 진짜 DB 연결은 적게 유지할 수 있음

### 5432 (session mode)
- session : 접속해서 끊을 때까지의 시간
- 방식 : 접속한 순간부터 끊을 때까지 연결 하나를 혼자 차지 → SQL 을 안 보내고 쉬는 동안에도 계속 잡고 있음
- 비유 : 식당 자리를 하루 종일 맡아 두는 것 → 밥을 안 먹어도 다른 사람이 못 앉음
- 맞는 곳 : 계속 켜져 있는 서버, DB 관리 프로그램

### 6543 (transaction mode)
- 방식 : SQL 이나 트랜잭션 하나를 실행하는 동안에만 연결을 빌리고, 끝나면 바로 돌려줌
- 비유 : 밥 먹는 동안만 앉고 바로 일어나는 것 → 같은 자리를 여러 명이 돌아가며 씀
- 맞는 곳 : Vercel 처럼 서버가 여러 개로 늘었다 줄었다 하는 환경

### 우리 프로젝트에서 바꾼 이유
```
상황 : 팀원 3명이 npm run dev 를 켜면 접속 실패
오류 : (EMAXCONNSESSION) max clients reached in session mode

서버 하나가 연결을 최대 5개 사용 (lib/db.ts 의 max: 5)
5개 × 3명 = 15개 → 한도 15개가 꽉 참 → 네 번째 서버는 접속 불가
session mode 라서 쉬고 있는 연결도 돌려주지 않음
```
```
해결 : .env.local 의 DATABASE_URL 에서 포트 번호만 바꾸기

전 : postgresql://아이디:비밀번호@...pooler.supabase.com:5432/postgres
후 : postgresql://아이디:비밀번호@...pooler.supabase.com:6543/postgres

→ 바꾼 뒤 서버를 껐다 켜기
→ .env.local 은 GitHub 에 안 올라가므로 팀원 각자, Vercel 환경 변수도 따로 바꾸기
```

### 6543 을 쓸 때 주의할 점
- 연결이 매번 바뀔 수 있음 : 앞에서 한 설정(SET)이 다음 SQL 에는 남아 있지 않음
- prepared statement 를 지원하지 않음 : SQL 에 이름을 붙여 미리 준비해 두고 다시 쓰는 기능 → pg 는 이름(name)을 따로 붙이지 않으면 문제없음
- BEGIN ~ COMMIT 은 그대로 사용 가능 : 트랜잭션이 끝날 때까지는 같은 연결을 빌려줌

### 이름이 비슷해서 헷갈린 점
- transaction(트랜잭션) : SQL 여러 개를 한 묶음으로 처리하는 것
- transaction mode : 연결을 트랜잭션 하나 동안만 빌려주는 방식 → 포트를 6543 으로 바꾼다고 SQL 이 자동으로 묶이는 게 아님, 묶으려면 BEGIN 을 직접 써야 함

참고 : [Supabase 공식 문서 - Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
