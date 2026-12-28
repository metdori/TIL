# KANT DAY 42


## DB 제약 조건 (Constraint)

### 개념
- constraint : "제약, 제한" → 테이블에 잘못된 값이 들어오지 못하게 DB 가 직접 막는 규칙
- 쓰는 이유 : 화면(코드)에서 검사를 빠뜨리거나 SQL Editor 로 직접 넣더라도 DB 가 마지막에 한 번 더 막아 줌
- PK (Primary Key, 기본 키) : 줄마다 하나뿐인 번호 → 겹칠 수 없고 비워 둘 수 없음
- FK (Foreign Key, 외래 키) : 다른 테이블의 PK 를 가리키는 칸 → 없는 번호는 넣을 수 없음
- NOT NULL : 비워 둘 수 없음
- CHECK : 조건에 맞는 값만 허용 (예 : 정해진 4가지 상태만, 가격은 0 이상)
- UNIQUE : 같은 값이 두 번 들어올 수 없음 (예 : 아이디 중복 금지) → NULL 은 여러 개 있어도 됨

### 테이블에 칸(column) 추가하기
```sql
-- 상품 설명 칸 추가
ALTER TABLE public.menus ADD COLUMN IF NOT EXISTS description text;

-- 등록한 시각 칸 추가 : 기존 상품은 비워 두고(NULL), 앞으로 등록하는 상품만 자동으로 시각 저장
ALTER TABLE public.menus ADD COLUMN IF NOT EXISTS created_at timestamptz;
ALTER TABLE public.menus ALTER COLUMN created_at SET DEFAULT now();
```
```
ALTER TABLE 테이블    = 이미 있는 테이블의 구조를 바꾸기 (데이터는 그대로)
ADD COLUMN 이름 타입  = 칸 추가
IF NOT EXISTS         = 이미 있으면 건너뛰기 → 두 번 실행해도 오류가 안 남
SET DEFAULT now()     = 값을 안 넣으면 지금 시각을 자동으로 넣기

두 줄로 나눈 이유
ADD COLUMN created_at timestamptz DEFAULT now() 처럼 한 번에 쓰면
기존 상품에도 전부 "지금" 이 들어가서, 예전 상품이 오늘 등록한 것처럼 보임
```

### CHECK 규칙에 값 추가하기
- 수정 명령은 따로 없음 : CHECK 는 내용을 바로 고칠 수 없어서 지우고(DROP) 다시 만듦(ADD)
- 규칙에 없는 값을 저장하면 : violates check constraint 오류 (오류 코드 23514)

```sql
-- 상품 상태에 'deleted' 추가
ALTER TABLE public.menus DROP CONSTRAINT menus_status_check;
ALTER TABLE public.menus ADD CONSTRAINT menus_status_check
  CHECK (status IN ('on_sale', 'sold_out', 'hidden', 'deleted'));
```
```
DROP CONSTRAINT 규칙이름            = 규칙 지우기
ADD CONSTRAINT 규칙이름 CHECK (조건) = 규칙 만들기
status IN ('a', 'b')                = status 가 이 중 하나인지
→ 이미 저장된 값 중에 새 규칙에 안 맞는 게 있으면 ADD 가 실패함
```

### UNIQUE 때문에 다시 등록이 안 됐던 문제
- 상황 : 삭제한 "테스트버거" 를 같은 이름으로 다시 등록하니 저장이 안 됨
- 원인 : 삭제해도 줄은 DB 에 남아 있어서(status 만 deleted), name 의 UNIQUE 규칙이 "이미 있는 이름" 으로 봄
- 오류 : duplicate key value violates unique constraint (오류 코드 23505)
- 해결 : name 의 UNIQUE 규칙을 지움 → 판매 중인 상품끼리 이름이 겹치는지는 코드에서 검사

```sql
-- 테이블에 걸린 규칙 전부 보기 (규칙 이름을 모를 때)
SELECT conname, pg_get_constraintdef(oid)
  FROM pg_constraint
 WHERE conrelid = 'public.menus'::regclass;

-- 규칙 지우기 (위에서 찾은 이름을 넣기)
ALTER TABLE public.menus DROP CONSTRAINT 규칙이름;

-- 다른 방법 : 삭제한 상품만 빼고 중복 금지 (부분 유니크 인덱스)
CREATE UNIQUE INDEX menus_name_active ON public.menus (name)
 WHERE status <> 'deleted';
```
```
pg_constraint                = PostgreSQL 이 규칙 목록을 저장해 두는 내부 테이블
conname                      = constraint name, 규칙 이름
pg_get_constraintdef(oid)    = 규칙 내용을 글자로 보여주기
'public.menus'::regclass     = 테이블 이름을 내부 번호로 바꾸기
```


## 삭제 방식 (Hard Delete / Soft Delete)

### 개념
- Hard Delete (진짜 삭제) : DELETE 로 줄 자체를 없앰 → 되돌릴 수 없음
- Soft Delete (표시만 삭제) : 줄은 두고 "삭제됨" 표시만 함 → 화면에서만 안 보임
- 상품은 Soft Delete 를 고른 이유 : 지난 주문이 그 상품을 가리키고 있어서, 진짜로 지우면 주문 내역과 판매 통계가 상품을 못 찾음

```sql
-- Hard Delete
DELETE FROM public.menus WHERE id = 46;

-- Soft Delete
UPDATE public.menus SET status = 'deleted' WHERE id = 46;
```
```
Soft Delete 를 쓸 때 꼭 할 일
상품을 조회하는 모든 SQL 에 조건을 붙여야 함
→ 관리자 목록   : WHERE status <> 'deleted'
→ 쇼핑몰 목록   : WHERE status IN ('on_sale', 'sold_out')
→ 하나라도 빠지면 그 화면에는 삭제한 상품이 그대로 보임
```

### 상태 값 4가지
- on_sale : 판매중
- sold_out : 품절 → 보이지만 담을 수 없어야 함
- hidden : 숨김 → 쇼핑몰에서만 안 보이고 관리자 목록에는 있음 (다시 켤 수 있음)
- deleted : 삭제 → 관리자 목록에서도 안 보임
- 주의 : 화면 글자(판매중)와 DB 값(on_sale)이 다름 → DB 에 실제로 어떤 값이 있는지 먼저 확인하고 코드에 써야 함


## 주문 테이블 나누기 (payment → orders / order_items)

### 바꾼 이유
- 예전 payment : 주문 1건을 메뉴 한 줄, 옵션 한 줄씩 저장 → 주문 금액, 주소, 상태가 줄마다 반복됨
- 문제점 : 주문 상태를 바꾸려면 여러 줄을 전부 고쳐야 하고, 매출을 더할 때 중복으로 더하지 않게 조심해야 함
- 지금 : 주문 정보는 orders 에 한 줄, 주문한 메뉴는 order_items 에 메뉴마다 한 줄

```
예) 한우불고기버거에 치킨 패티, 감자튀김을 추가한 주문 1건

전 : payment 3줄
  주문 1 / 메뉴 / 한우불고기버거 / 주문 금액 11,200
  주문 1 / 옵션 / 치킨          / 주문 금액 11,200   ← 같은 금액이 반복
  주문 1 / 옵션 / 감자튀김      / 주문 금액 11,200   ← 같은 금액이 반복

후 : orders 1줄 + order_items 1줄
  orders      : 주문 1 / 결제완료 / 11,200
  order_items : 주문 1 / 한우불고기버거 / 옵션 [치킨 1, 감자튀김 1]
```

### 용어
- 1:N (일대다) 관계 : 한쪽 1줄에 다른 쪽 여러 줄이 연결됨 → 회원 1명 : 주문 여러 건, 주문 1건 : 메뉴 여러 개
- order_id (FK) : order_items 의 줄이 어느 주문에 속하는지 가리키는 번호
- JSON (JavaScript Object Notation) : { "name": "치킨", "count": 1 } 처럼 데이터를 글자로 적는 형식
- jsonb : JSON 을 PostgreSQL 이 다루기 쉽게 저장하는 타입 (b = binary) → 옵션 개수가 주문마다 달라서 한 칸에 배열로 저장
- order_status_history : 주문 상태가 바뀔 때마다 한 줄씩 쌓는 이력 테이블 → 언제, 누가, 무엇에서 무엇으로 바꿨는지 남김

### 매출 합계가 쉬워진 점
```sql
-- 전 : 줄마다의 금액(amount)을 더해야 했음 (total_amount 를 더하면 중복)
SELECT SUM(amount) FROM public.payment WHERE status <> '취소';

-- 후 : 주문이 한 줄이라 총액을 그대로 더하면 됨
SELECT COALESCE(SUM(total_amount), 0)::int AS total
  FROM public.orders
 WHERE status <> '취소';
```


## 트랜잭션 (Transaction)

- 뜻 : 여러 SQL 을 한 묶음으로 처리하는 것 → 전부 성공하거나, 하나라도 실패하면 전부 없던 일
- 필요한 경우 : 두 테이블을 같이 바꿀 때 → orders 의 상태는 바뀌었는데 이력 저장이 실패하면 기록이 안 맞음
- BEGIN : 묶음 시작
- COMMIT : 전부 확정
- ROLLBACK : 전부 취소

```ts
const client = await pool.connect();   // 연결 하나를 빌림 (같은 연결로 실행해야 한 묶음이 됨)
try {
  await client.query("BEGIN");
  await client.query("UPDATE public.orders SET status = $2 WHERE id = $1", [orderId, to]);
  await client.query(
    "INSERT INTO public.order_status_history (order_id, from_status, to_status) VALUES ($1, $2, $3)",
    [orderId, from, to],
  );
  await client.query("COMMIT");        // 둘 다 성공 → 확정
} catch (error) {
  await client.query("ROLLBACK");      // 하나라도 실패 → 둘 다 취소
  throw error;
} finally {
  client.release();                    // 성공하든 실패하든 빌린 연결 돌려주기
}
```
```
pool.query    = 연결을 알아서 빌리고 돌려줌 → SQL 한 문장일 때
pool.connect  = 연결을 직접 빌림 → 여러 문장을 한 묶음으로 할 때 (release 를 빼먹으면 연결이 계속 줄어듦)
finally       = 성공, 실패와 상관없이 마지막에 꼭 실행되는 부분
```


## Supabase Storage (이미지 업로드)

### 개념
- Storage : 이미지 같은 파일을 저장하는 Supabase 의 저장소 → DB 테이블에는 파일 대신 이미지 주소만 저장
- bucket(버킷) : "양동이" → Storage 안에서 파일을 모아 두는 가장 큰 폴더 (menu-images)
- Public bucket : 주소만 알면 누구나 이미지를 볼 수 있음 → 쇼핑몰 상품 사진이라 공개로 만듦
- URL (Uniform Resource Locator) : 인터넷에서 파일이나 페이지가 있는 주소
- UUID (Universally Unique Identifier) : 겹치지 않게 만든 무작위 이름 → 같은 파일 이름끼리 덮어쓰는 것을 막음

### 만드는 곳
```
Supabase 대시보드 → 왼쪽 메뉴 Storage → New bucket
→ 이름 menu-images, Public bucket 켜기 → Create
```

### 업로드 순서
```
1. 관리자가 파일 선택 → 브라우저가 서버에 "이 종류, 이 크기 파일을 올리고 싶다" 고 요청
2. 서버 : 관리자인지, 이미지 종류와 크기가 맞는지 확인 → 잠깐만 쓸 수 있는 업로드 주소를 만들어 줌
3. 브라우저 : 받은 주소로 파일을 Storage 에 바로 보냄
4. 저장 버튼 → menus.image_url 칸에 이미지 주소 저장
```
- signed URL (서명된 주소) : 서버가 허락했다는 표시가 붙은 주소 → 이 주소를 받은 사람만 그 파일 하나를 올릴 수 있음
- 이렇게 나눈 이유 : 비밀 키를 브라우저에 주지 않아도 되고, 큰 파일이 우리 서버를 거치지 않음


## 환경 변수 (.env.local)

### 개념
- 환경 변수(environment variable) : 비밀번호나 주소처럼 코드에 직접 쓰면 안 되는 값을 따로 빼 둔 것 → process.env.이름 으로 꺼냄
- .env.local : 내 컴퓨터에서만 쓰는 환경 변수 파일 → .gitignore 에 적혀 있어서 GitHub 에 안 올라감
- .env.example : 어떤 이름이 필요한지만 적은 견본 파일 → 값은 비워 두고 GitHub 에 올림

```
DATABASE_URL          = DB 접속 주소 (비밀번호가 들어 있음)
DATABASE_CA_PATH      = DB 인증서 파일 위치 (CA = Certificate Authority, 인증 기관)
SESSION_SECRET        = 로그인 쿠키에 서명할 때 쓰는 비밀 글자
SUPABASE_URL          = Supabase 프로젝트 주소
SUPABASE_SECRET_KEY   = 모든 권한이 있는 키 → 서버에서만 사용
```

### 주의할 점
- 값을 바꾼 뒤에는 서버를 껐다 켜기 : Ctrl + C → npm run dev (이미 만들어 둔 pool 은 예전 주소를 그대로 씀)
- NEXT_PUBLIC_ 을 붙이지 않기 : 이 이름으로 시작하면 값이 브라우저 코드에 그대로 들어감 → 비밀 값에는 절대 쓰면 안 됨
- 채팅이나 화면 캡처로도 보내지 않기 : 한 번 새어 나간 비밀번호는 새로 바꿔야 함


## DB 연결 수 초과 오류 (EMAXCONNSESSION)

### 오류
```
(EMAXCONNSESSION) max clients reached in session mode - max clients are limited to pool_size: 15
→ DB 에 동시에 연결할 수 있는 15개가 꽉 차서, 새 연결을 받을 수 없다는 뜻
```
- 코드가 틀린 게 아님 : 오류에 나온 함수는 하필 그때 연결하려다 걸린 것뿐
- 꽉 찬 이유 : lib/db.ts 의 max: 5 → 서버 하나가 최대 5개 → 팀원 3명이 npm run dev 를 켜면 5 × 3 = 15개

### session mode / transaction mode
- pooler : DB 앞에서 연결을 나눠 주는 프로그램 (Supabase 는 Supavisor 를 사용)
- session mode (포트 5432) : 접속하면 끊을 때까지 연결 하나를 계속 차지함
- transaction mode (포트 6543) : SQL 을 실행하는 동안에만 빌리고 바로 돌려줌 → 여러 명이 나눠 쓰기 좋음
- port(포트) : 한 서버 안에서 어느 프로그램으로 갈지 정하는 번호 (주소가 건물이라면 포트는 호수)

```
해결 : .env.local 의 DATABASE_URL 에서 포트만 바꾸고 서버 다시 켜기
...pooler.supabase.com:5432/postgres
...pooler.supabase.com:6543/postgres
→ .env.local 은 GitHub 에 안 올라가므로 팀원 각자, Vercel 환경 변수도 따로 바꿔야 함
```


## 로딩 / 데이터 없음 화면

### 로딩
- 필요한 이유 : DB 조회를 기다리는 동안 빈 화면이면 멈춘 것처럼 보임
- loading.tsx : 폴더에 만들어 두면 그 페이지를 불러오는 동안 Next.js 가 자동으로 보여주는 파일
- Suspense : 페이지 전체가 아니라 일부분만 기다리게 하는 React 컴포넌트 → fallback 에 기다리는 동안 보일 화면을 넣음
- skeleton(스켈레톤) : "뼈대" → 실제 화면과 같은 자리에 회색 상자를 먼저 보여주는 로딩 방식

```tsx
<h1>매출 대시보드</h1>                       {/* 제목은 바로 보임 */}
<Suspense fallback={<DashboardSkeleton />}>  {/* 기다리는 동안 회색 상자 */}
  <Dashboard />                              {/* DB 조회가 끝나면 진짜 내용으로 바뀜 */}
</Suspense>
```

### 데이터 없음 (empty state)
- 필요한 이유 : 주문이 0건이면 빈 차트만 나와서 오류인지 데이터가 없는 건지 알 수 없음
- 방법 : 배열이 비었거나 모든 값이 0 이면 차트 대신 안내 문구를 보여줌

```tsx
{topProducts.length === 0 ? <EmptyState /> : <TopProductChart data={topProducts} />}
```


## Git & GitHub (PR 과 충돌)

### There isn't anything to compare
- PR (Pull Request) : 내 브랜치의 변경을 main 에 합쳐 달라고 요청하는 것
- 뜻 : GitHub 가 보기에 두 브랜치의 내용이 같음 → 비교할 게 없어서 PR 을 만들 수 없음
- 원인 : commit 은 내 컴퓨터에만 저장됨 → push 를 해야 GitHub 에 올라감

```bash
git push origin feature/dashboard-orders   # 내 브랜치를 GitHub 에 올리기 → 그다음 PR 만들기
```

### 충돌(conflict) 해결
- conflict : 나와 팀원이 같은 파일의 같은 부분을 다르게 고쳐서, 어느 쪽을 남길지 Git 이 정하지 못하는 상태
- 순서 : 내 브랜치에 main 을 먼저 합쳐서 내 컴퓨터에서 해결하고 → push → PR 에서 Merge

```bash
git pull origin feature/dashboard-orders   # GitHub 에 있는 내 브랜치의 최신 내용 받기
git pull origin main                       # main 의 최신 내용을 내 브랜치에 합치기 → 여기서 충돌
# 충돌 난 파일 고치기
git add .
git commit -m "merge: main 충돌 해결"
git push origin feature/dashboard-orders
```
```
<<<<<<< HEAD
내 브랜치의 코드
=======
main 에서 온 코드
>>>>>>> main

→ 남길 코드만 두고 <<<<<<<, =======, >>>>>>> 줄은 전부 지우기
→ 둘 다 필요하면 두 코드를 합쳐서 남기기
```

### Merge / Close / Reopen
- Merge pull request : 변경을 main 에 합침 (보라색 Merged)
- Close pull request : 합치지 않고 요청만 닫음 (빨간색 Closed) → 코드는 main 에 안 들어감
- Reopen pull request : 실수로 닫은 PR 을 다시 열기 → 그다음 Merge


## Vercel (배포)

- 배포(deploy) : 내 컴퓨터에서만 되던 사이트를 누구나 접속할 수 있게 인터넷에 올리는 것
- Vercel : Next.js 를 만든 회사의 배포 서비스 → GitHub 와 연결하면 push 할 때마다 자동으로 빌드하고 배포함
- 커밋 옆 초록 체크 / 빨간 X : 배포 성공 / 실패
- 내 컴퓨터에서 build 가 되는데 배포가 실패하면 : .env.local 과 인증서 파일은 GitHub 에 없음 → Vercel 에도 환경 변수가 있는지 먼저 확인

```
Vercel 프로젝트 → Settings → Environment Variables 에서 값 등록
→ 등록한 값은 다음 배포부터 적용 → Deployments 에서 Redeploy

인증서는 파일로 올릴 수 없어서 내용(글자)을 환경 변수 DATABASE_CA 에 넣음
→ 환경 변수에서는 줄바꿈이 \n 글자로 바뀔 수 있어서 코드에서 다시 줄바꿈으로 되돌림
```

```bash
npm run build   # 배포 전에 내 컴퓨터에서 먼저 확인 (타입 오류가 있으면 여기서 걸림)
```
