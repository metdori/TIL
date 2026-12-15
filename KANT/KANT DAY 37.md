# KANT DAY 37

### 데이터베이스(DB)가 필요한 이유

- 지금까지의 데이터 저장 방식과 한계
```
lib/posts.ts 안의 샘플 배열
→ 코드에 직접 적은 데이터라서, 새 글을 추가해도 서버를 다시 켜면 사라짐

localStorage
→ 내 브라우저 안에만 저장됨 → 다른 사람·다른 PC 에서는 안 보임

파이썬 서버 + JSON 파일
→ 파일을 읽어서 보여주기만 가능, 새 데이터를 저장하는 기능 없음
```

- 데이터베이스(DB, Database) : 데이터를 체계적으로 저장해두는 전용 저장소
```
새로고침·서버 재시작해도 데이터가 유지됨
여러 사용자가 같은 데이터를 함께 보고 저장할 수 있음
lib/posts.ts 의 // TODO: DB로 전환 주석이 바로 이 단계
```

### Supabase

- Supabase(수파베이스) : 데이터베이스를 빌려주고, 로그인·파일 저장 같은 백엔드 기능까지 바로 쓰게 해주는 서비스
```
백엔드(backend)  = 화면 뒤에서 데이터를 저장·처리·전달하는 서버 쪽
프론트엔드        = 사용자가 보는 화면 쪽 (React, Next.js 화면)
BaaS             = Backend as a Service(서비스로 제공되는 백엔드), 서버를 직접 안 만들고 빌려 쓰는 방식
PostgreSQL       = Supabase 가 사용하는 데이터베이스 프로그램 이름 (포스트그레스큐엘, 줄여서 Postgres)
```

- 가입 후 만드는 것
```
organization(조직) = 프로젝트들을 묶어두는 가장 큰 단위 (회사·팀·개인 이름)
project(프로젝트)   = 실제 데이터베이스 하나 → 이 안에 테이블을 만들어서 데이터 저장
프로젝트를 만들 때 정한 DB 비밀번호 = 내 코드가 DB 에 접속할 때 쓰는 비밀번호 → 꼭 메모
                                    (나중에 사이트에서 다시 볼 수 없고, 재설정만 가능)
지역(Region)       = DB 서버가 있는 위치 → 서울(ap-northeast-2)을 고르면 한국에서 빠름
```

### DB 접속 방식 : Session pooler

- Supabase 사이트의 Connect 버튼 → Connection Method(접속 방식) 에서 고름
```
Direct connection   = 내 앱 → DB 에 직접 연결
                      → IPv6 주소로만 접속 가능 (IPv4 를 쓰는 집·학원 인터넷에서는 연결 안 될 수 있음)

Session pooler      = 내 앱 → 중계 서버(pooler) → DB
                      → IPv4 로도 접속 가능 → 대부분의 인터넷 환경에서 연결됨 ✅ 수업에서 선택
                      → 연결 하나를 내 앱이 연결을 끊을 때까지 계속 씀 (세션 단위)
                      → 포트 5432

Transaction pooler  = 내 앱 → 중계 서버 → DB
                      → 쿼리(요청) 하나 끝날 때마다 연결을 반납하고 다른 요청이 재사용 (트랜잭션 단위)
                      → 서버가 짧게 켜졌다 꺼지는 환경(서버리스)용, 포트 6543
```
```
IP 주소   = 인터넷에서 컴퓨터를 찾는 주소 (IP = Internet Protocol)
IPv4      = 예전부터 쓰던 주소 체계 (예 : 127.0.0.1), 대부분의 인터넷이 아직 이걸 사용
IPv6      = 새 주소 체계 (예 : ::1), 아직 지원 안 하는 인터넷이 많음
pooler    = DB 연결을 여러 개 모아두고 나눠 써주는 중계 서버 (pool = 모아둔 곳)
세션      = 접속해서 끊을 때까지의 한 번의 연결 기간
트랜잭션  = 한 번에 처리되는 DB 작업 묶음
포트      = 같은 컴퓨터 안에서 프로그램을 구분하는 번호 (5432 는 PostgreSQL 기본 포트)
서버리스  = 서버를 계속 켜두지 않고 요청이 올 때만 잠깐 실행하는 방식 (Vercel 배포 등)
```

- Shared pooler 링크 = Session pooler 의 접속 주소 (connection string)
```
Shared pooler    = 여러 사용자가 함께 쓰는 무료 중계 서버 (Dedicated pooler = 나만 쓰는 유료)
connection string = DB 에 접속하는 데 필요한 정보를 한 줄로 묶은 주소
```
```
postgresql://postgres.[프로젝트ID]:[비밀번호]@aws-0-ap-northeast-2.pooler.supabase.com:5432/postgres
   ↑ 접속 방식   ↑ 사용자 이름        ↑ 비밀번호  ↑ 접속할 서버 주소 (서울 지역 pooler)    ↑ 포트 ↑ DB 이름
```

### SSL 인증서

- SSL : 내 앱과 DB 사이에 오가는 데이터를 암호화하는 보안 방식 (SSL = Secure Sockets Layer)
```
암호화 없으면 → 중간에서 누가 엿보면 비밀번호·데이터가 그대로 보임
암호화 있으면 → 중간에서 가로채도 알아볼 수 없는 글자로 보임
(정확한 요즘 이름은 TLS = Transport Layer Security 지만, 관례상 SSL 이라고 많이 부름)
```

- CA 인증서 : 접속한 서버가 "진짜 Supabase" 가 맞는지 확인하는 신분증 검사용 파일
```
CA = Certificate Authority(인증 기관), 서버의 신분을 보증해주는 기관
인증서(certificate) = "이 서버는 진짜 Supabase 다" 를 증명하는 파일 (.crt)
→ 가짜 서버가 중간에서 Supabase 인 척 끼어드는 공격을 막음
```

- 설치 순서
```
1. Supabase 사이트 → Project Settings → Database → SSL Configuration
2. Download certificate → supabase-ca.crt 파일 다운로드
3. 프로젝트 루트에 certs 폴더 만들고 그 안에 넣기 → certs/supabase-ca.crt
4. .env.local 에 경로 적기 → DATABASE_CA_PATH=./certs/supabase-ca.crt
```
```
루트(root) = 프로젝트의 가장 위 폴더 (package.json 이 있는 곳)
certs      = certificates(인증서들)의 줄임, 관례적인 폴더 이름
```

### 패키지 설치

```bash
npm install pg server-only   # 실행에 필요한 패키지 2개 설치
npm install -D @types/pg     # 개발할 때만 필요한 타입 정보 설치
```
```
pg          = Node.js 에서 PostgreSQL DB 에 연결하고 SQL 을 실행하게 해주는 패키지
server-only = 이 파일은 서버에서만 써야 한다고 표시해주는 패키지 (아래 lib/db.ts 에서 설명)
-D          = --save-dev, devDependencies(개발할 때만 필요한 패키지)로 설치
@types/pg   = pg 의 타입 정보 → TypeScript 자동완성과 타입 검사용 (실행에는 필요 없음)
```

### .env.local : 비밀 값 보관 파일

- .env.local : 비밀번호·접속 주소처럼 코드에 직접 적으면 안 되는 값을 따로 적어두는 파일
```dotenv
BLOG_NAME=My Blog

# Supabase Connection String
# 외부 공개 금지 (Github 업로드 절대 금지)
DATABASE_URL="postgresql://postgres.[프로젝트ID]:[비밀번호]@aws-0-ap-northeast-2.pooler.supabase.com:5432/postgres"

# Supabase CA 인증서 경로
DATABASE_CA_PATH=./certs/supabase-ca.crt
```
```
env      = environment(환경), 실행 환경마다 달라지는 설정 값
.local   = 내 컴퓨터 전용 → Next.js 템플릿의 .gitignore 가 .env*.local 을 자동 제외 → GitHub 에 안 올라감
형식     = 이름=값 (한 줄에 하나), # 으로 시작하면 주석
```

- 코드에서 꺼내 쓰기 : process.env.이름
```ts
process.env.DATABASE_URL   // .env.local 의 DATABASE_URL 값
process.env.BLOG_NAME      // "My Blog"
```
```
process.env = Node.js 가 환경 변수들을 담아두는 객체 (process = 지금 실행 중인 프로그램)
.env.local 을 고친 뒤에는 개발 서버를 껐다 켜야 새 값이 적용됨
```

- 주의 : 서버에서만 읽힘
```
NEXT_PUBLIC_ 으로 시작하지 않는 변수 = 서버 코드에서만 읽을 수 있음 → 브라우저로 안 보내짐 (안전)
NEXT_PUBLIC_ 으로 시작하는 변수      = 브라우저 코드에도 들어감 → 비밀번호는 절대 이렇게 이름 짓지 않기
"use client" 컴포넌트에서 process.env.DATABASE_URL 을 읽으면 undefined
```

### lib/db.ts : DB 연결 설정

```ts
// lib/db.ts
import "server-only";                   // 이 파일을 클라이언트 컴포넌트에서 import 하면 빌드 오류 → DB 비밀번호 코드가 브라우저로 새는 것 방지
import { Pool } from "pg";              // pg 패키지에서 Pool(연결 묶음) 가져오기
import { readFileSync } from "node:fs"; // Node.js 기본 기능 : 파일 읽기

const connectionString = process.env.DATABASE_URL; // DB 접속 주소
const caPath = process.env.DATABASE_CA_PATH;       // 인증서 파일 경로

// Pool 은 DB 연결을 재사용할 수 있는 객체
export const pool = new Pool({
  connectionString,                                         // 접속 주소 ({ connectionString: connectionString } 줄임)
  ssl: { rejectUnauthorized: true, ca: readFileSync(caPath!, "utf-8") },
  max: 5,                                                   // 동시에 열어둘 최대 연결 수
  connectionTimeoutMillis: 10000,                           // 연결 시도 제한 시간 10초
});

// 쉬고 있는 연결에서 오류가 나면 서버가 멈추지 않게 로그만 출력
pool.on("error", (error) => console.error("DB pool 오류", error.message));
```

- Pool 이 하는 일
```
DB 에 연결하는 건 시간이 꽤 걸리는 작업
→ 요청마다 새로 연결하고 끊으면 느림
→ Pool 이 연결 몇 개를 미리 열어두고, 요청이 오면 빌려주고 끝나면 돌려받아 재사용
new Pool({...}) = Pool 틀로 연결 묶음을 새로 하나 만들기 (설정은 객체로 전달)
export const pool = 다른 파일(route.ts, action.ts)에서 import { pool } 으로 가져다 씀
```

- ssl 설정 하나씩
```
ssl                    = 암호화 연결 설정
rejectUnauthorized: true = 인증서로 확인이 안 되는 서버면 연결 거부 (reject = 거부, unauthorized = 인증 안 된)
ca: readFileSync(...)  = 이 CA 인증서로 서버가 진짜인지 확인
readFileSync(경로, "utf-8") = 파일을 글자로 읽어오기 (Sync = 읽을 때까지 기다림, utf-8 = 글자 인코딩 방식)
caPath!                = ! 는 "이 값은 undefined 가 아니라고 보장" 하는 TypeScript 표시
                         (process.env 값은 없을 수도 있어서 타입이 string | undefined 라서)
```

- 기타 설정
```
max: 5                       = 연결을 최대 5개까지 열어둠 (무료 pooler 는 연결 수 제한이 있어서 작게)
connectionTimeoutMillis: 10000 = 10000 밀리초(10초) 안에 연결 안 되면 포기하고 오류
pool.on("error", 함수)       = Pool 에서 "error" 사건이 생기면 함수 실행 (addEventListener 와 비슷)
console.error                = 빨간 오류 형식으로 출력 (서버 코드라서 브라우저가 아니라 npm run dev 터미널에 찍힘)
```

- node: 접두어
```
node:fs = Node.js 에 원래 들어 있는 기능이라는 표시 (fs = file system, 파일 다루기)
→ 서버(Node.js)에서만 동작, 브라우저에서 import 하면 오류 (node:os 때 백지 화면이 났던 것과 같은 이유)
→ 그래서 lib/db.ts 는 import "server-only" 로 서버 전용임을 확실히 표시
```

### Route Handler : DB 연결 확인용 API

- Route Handler : 화면(page) 대신 데이터를 돌려주는 Next.js 서버 파일 (파일 이름 route.ts 로 고정)
```
app/api/db-check/route.ts → 주소 /api/db-check
page.tsx  = 화면(HTML)을 돌려줌
route.ts  = 데이터(JSON 등)를 돌려줌 → 이런 주소를 API 라고 부름
API = Application Programming Interface, 프로그램끼리 데이터를 주고받는 창구
```

```ts
// app/api/db-check/route.ts
import { connection } from "next/server";
import { pool } from "@/lib/db";

// GET = 이 주소로 "가져오기" 요청이 오면 실행 (함수 이름 고정, 브라우저 주소창 접속이 GET 요청)
export async function GET() {
  // 빌드 시점이 아닌 실제 요청에서 DB를 조회합니다.
  await connection();
  const result = await pool.query("SELECT NOW() AS now"); // DB 에 SQL 보내서 실행
  return Response.json(result.rows[0]);                   // 결과를 JSON 으로 응답
}
```
```
connection()       = "미리 만들지 말고 요청이 올 때마다 실행해라" 라고 Next.js 에게 알려줌
                     → 없으면 빌드할 때 한 번 실행한 결과(그때 시간)가 굳어버릴 수 있음
pool.query("SQL")  = Pool 에서 연결을 빌려 SQL 실행 → 끝나면 자동으로 반납
SELECT NOW()       = DB 의 현재 시간 가져오기 (테이블 없이도 되는 가장 간단한 연결 테스트)
AS now             = 결과 칸 이름을 now 로
result.rows        = 결과 행(데이터 줄) 배열 → [{ now: "2026-..." }]
result.rows[0]     = 첫 번째 행 → { now: "2026-..." }
Response.json(객체) = 객체를 JSON 글자로 바꿔서 응답
```

- 확인 방법
```
npm run dev → 브라우저에서 http://localhost:3000/api/db-check 접속
성공 : {"now":"2026-12-15T08:23:00.000Z"} 처럼 시간이 나옴 → Next.js ↔ Supabase 연결 성공
      (Z = 세계 표준시 UTC, 한국 시간보다 9시간 느리게 보이는 게 정상)
실패 : 오류 화면 → npm run dev 터미널의 빨간 오류 메시지 확인
```

- 자주 나오는 오류
```
password authentication failed   = 비밀번호 틀림 → DATABASE_URL 비밀번호 확인
ENOTFOUND / ETIMEDOUT            = 주소 틀림 또는 연결 시간 초과 → Session pooler 주소인지 확인
ENOENT ... supabase-ca.crt       = 인증서 파일을 못 찾음 → certs 폴더 위치와 DATABASE_CA_PATH 확인
self-signed certificate ...      = 인증서 확인 실패 → 다운로드한 인증서가 내 프로젝트 것인지 확인
```

### posts 테이블 만들기 (SQL)

- 스키마(schema) : 데이터베이스의 설계도
```
테이블(table) = 데이터를 담는 표
열(column)    = 표의 세로 칸, 항목 (id, title, content)
행(row)       = 표의 가로 줄, 데이터 하나 (게시글 1개)
스키마        = 어떤 테이블에 어떤 열이 있고, 열마다 어떤 종류의 값이 들어가는지 정한 구조
              → TypeScript 의 type Post 가 코드 쪽 설계도라면, 스키마는 DB 쪽 설계도
Supabase 화면의 public, auth 같은 schema = 테이블을 묶어두는 폴더 (내 테이블은 public)
```

- SQL Editor 에서 실행 (SQL = Structured Query Language, DB 를 다루는 언어)
```sql
/*
 * id는 자동 증가 기본 키, title/content는 필수 입력입니다.
 * CHECK는 공백만 있는 데이터의 저장을 방지합니다.
 */
CREATE TABLE public.posts (
  id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL CHECK (length(trim(title)) > 0),
  content text NOT NULL CHECK (length(trim(content)) > 0)
);
```
```
CREATE TABLE public.posts      = public 폴더에 posts 테이블 만들기
integer                        = 정수(소수점 없는 숫자)
GENERATED ALWAYS AS IDENTITY   = 값을 안 넣어도 DB 가 1, 2, 3 ... 자동으로 매김
PRIMARY KEY                    = 기본 키, 행을 하나하나 구분하는 고유한 값
                                 → 겹치기 불가 + 비우기 불가, 테이블당 하나 (주민번호 같은 것)
text                           = 글자
NOT NULL                       = 비워둘 수 없음
CHECK (조건)                   = 조건이 참일 때만 저장 허용
length(trim(title)) > 0        = 앞뒤 공백을 지운 글자 수가 0 보다 커야 함 → "   " 같은 공백만 있는 제목 거부
```

```sql
-- Data API의 일반 사용자 접근을 허용하지 않습니다.
ALTER TABLE public.posts ENABLE ROW LEVEL SECURITY;
REVOKE ALL ON TABLE public.posts FROM anon, authenticated;
```
```
Data API          = 브라우저 코드에서 공개용 키로 Supabase DB 를 바로 읽고 쓰는 창구
ALTER TABLE       = 테이블 설정 바꾸기
ROW LEVEL SECURITY = RLS(행 단위 보안), 누가 어떤 행을 읽고 쓸 수 있는지 정하는 규칙
                    → 켜기만 하고 규칙을 안 만들면 기본적으로 아무도 접근 못 함
REVOKE ALL ON TABLE 테이블 FROM 역할 = 그 역할에게서 테이블의 모든 권한(읽기·쓰기·수정·삭제) 회수
역할(role)        = DB 에 접속한 사람의 등급
anon              = anonymous(익명), 로그인 안 한 사용자 (공개용 키로 접속한 사람)
authenticated     = 로그인한 사용자
→ 브라우저에서는 posts 에 손도 못 대게 이중으로 잠그고, Next.js 서버 코드(pg 직접 연결)에서만 DB 사용
```

```sql
-- SQL 조회 테스트용 초기 데이터
INSERT INTO public.posts (title, content) VALUES
  ('첫 번째 글', 'Supabase에 저장한 글입니다.'),
  ('두 번째 글', '이제 Raw SQL을 실습합니다.');
```
```
INSERT INTO 테이블 (열들) VALUES (값들) = 새 데이터 넣기
id 는 안 적음 → 자동 증가라서 1, 2 가 알아서 붙음
Raw SQL = 도구가 대신 만들어주는 게 아니라 SQL 문장을 직접 써서 DB 를 다루는 것 (raw = 날것의)
```

- Supabase 키 종류와 주의점
```
공개용 키 (anon / publishable) = 브라우저에 들어가도 되도록 만든 키, 단 RLS 를 제대로 켜야 안전
비밀 키 (service_role / secret) = 모든 보안 규칙을 무시하는 관리자 키 → 절대 공개 금지
DB 비밀번호(DATABASE_URL)       = DB 에 직접 접속하는 비밀번호 → 털리면 데이터 전부 읽기·수정·삭제 가능
→ 노출됐으면 지우는 것보다 Supabase 사이트에서 재설정(교체)이 먼저
```

### Server Action + useActionState : 글 작성 폼

- 전체 구조
```
app/posts/new/page.tsx   (서버 컴포넌트)  → <PostForm action={createPost} /> 로 서버 함수를 넘겨줌
components/PostForm.tsx  (클라이언트)     → useActionState 로 폼 상태 관리, 입력 화면
app/posts/action.ts      ("use server")   → 서버에서 실행되는 저장 함수 createPost
```

- Server Action : 브라우저에서 부르면 서버에서 실행되는 함수
```ts
// app/posts/action.ts
"use server"; // 이 파일에서 export 한 함수는 전부 서버에서만 실행됨 (Server Action)

/**
 * useActionState 에 연결하는 서버 전용 함수
 * _prev : 이전 결과 메시지 (들어오긴 하지만 이 함수에서는 안 씀)
 * formData : 넘어온 폼 데이터
 */
export async function createPost(
  _prev: string,
  formData: FormData,
): Promise<string> {
  // 테스트용 2초 지연
  await new Promise<void>((resolve) => setTimeout(resolve, 2000));

  // 클라이언트로부터 전송받은 데이터
  const title = String(formData.get("title") || "").trim();
  const content = String(formData.get("content") || "").trim();

  // 제목, 내용 확인
  if (!title || !content) {
    return "제목과 내용을 입력하세요.";
  }

  console.log(title, content); // 서버 코드라서 브라우저가 아니라 npm run dev 터미널에 출력
  // DB INSERT 로직
  return "서버전송 완료";
}
```
```
"use server"     = 서버 액션 파일이라는 지시어 ("use client" 의 반대 역할)
                   → 브라우저 코드에서 이 함수를 불러도, 실제 실행은 서버에서
                   → Next.js 가 브라우저 ↔ 서버 요청을 자동으로 만들어줌 (fetch 를 직접 안 써도 됨)
_prev            = useActionState 가 항상 (이전상태, formData) 순서로 넣어줘서 첫 자리를 비울 수 없음
                   → 받기는 하고 안 쓴다는 뜻으로 _ 붙임 (_ 붙이면 "안 쓰는 변수" 경고가 안 뜸)
Promise<string>  = 문자열을 Promise 에 담아 돌려줌 (async 함수) → return 한 문자열이 새 state
Promise<void>    = 결과 값 없이 "끝났다" 는 신호만 주는 Promise (void = 값 없음)
formData.get("이름") = name="이름" 인 입력칸의 값 꺼내기 → 없으면 null
String(...)      = 문자열로 바꾸기
|| ""            = 값이 없으면(null) 빈 문자열로 → String(null) 이 "null" 글자가 되는 것 방지
.trim()          = 앞뒤 공백 제거
!title           = title 이 빈 문자열이면 true (빈 문자열은 false 로 취급)
```

- PostForm : useActionState 로 폼 상태 관리하는 클라이언트 컴포넌트
```tsx
// components/PostForm.tsx
"use client"; // Hook(useActionState)을 쓰니까 클라이언트 컴포넌트

import { useActionState } from "react";

// 부모(page)에게서 받을 props 타입 : 서버 액션 함수
type PostFormProps = {
  action: (prev: string, formData: FormData) => Promise<string>;
};

export default function PostForm({ action }: PostFormProps) {
  // state: 서버 응답 메시지, formAction: 폼 제출 함수, pending: 처리 중 여부
  const [state, formAction, pending] = useActionState(action, "");

  return (
    <form action={formAction} className="post-form">
      <label>
        제목<input name="title" required></input>
      </label>
      <label>
        내용<textarea name="content" required></textarea>
      </label>
      {/* 처리 중 중복 제출을 방지하기 위해 버튼을 비활성화 */}
      <button type="submit" disabled={pending}>
        {pending ? "저장 중 ..." : "저장"}
      </button>

      {/* 서버가 반환한 메시지 출력 */}
      <p>{state}</p>
    </form>
  );
}
```
```
useActionState(실행할함수, 처음상태) = 폼 제출 결과를 상태로 관리하는 React 19 Hook
돌려주는 3가지
  state      = 실행할 함수가 마지막으로 return 한 값 (처음엔 "")
  formAction = <form action={...}> 에 연결할 함수 (React 가 만들어줌)
  pending    = 처리 중이면 true (pending = 대기 중)
<form action={formAction}> = onSubmit 대신 action → 새로고침 막기(preventDefault), 입력값 모으기(FormData)를 React 가 대신
name="title"   = formData.get("title") 로 꺼낼 때 쓰는 이름표
required       = 비어 있으면 브라우저가 제출 막음 (공백만 입력하면 통과 → 서버에서 trim 으로 한 번 더 검사)
disabled={pending} = 저장 중엔 버튼 비활성화 → 두 번 눌러서 글이 두 개 저장되는 것 방지
<label>        = 입력칸의 이름표 태그, 감싸면 글자를 눌러도 입력칸이 선택됨
action: (prev: string, formData: FormData) => Promise<string>
               = 함수 타입 : (문자열, FormData) 를 받아서 문자열 Promise 를 돌려주는 함수
```

- 저장 버튼을 누르면 일어나는 일
```
1. 사용자가 제목·내용 입력 → 저장 클릭
2. required 검사 통과 → React 가 새로고침을 막고 입력값을 FormData 로 모음
3. formAction 실행 → createPost 가 서버 액션이라 브라우저가 서버로 요청을 보냄
4. 서버에서 createPost("", formData) 실행 (2초 대기)
   → 그동안 pending = true → 버튼이 "저장 중 ..." 으로 바뀌고 비활성화
5. createPost 가 "서버전송 완료" return → state 에 저장
6. pending = false → 버튼 원래대로, <p> 에 "서버전송 완료" 표시
7. console.log 결과는 npm run dev 터미널에 찍힘 (서버에서 실행됐으니까)
```

- 서버 함수를 클라이언트 컴포넌트에 넘기는 이유
```
PostForm 은 "use client" 라서 브라우저에서 실행됨 → DB 에 직접 접근하면 안 됨
createPost 는 "use server" 라서 서버에서 실행됨 → DB 접근 가능
→ 서버 페이지에서 <PostForm action={createPost} /> 로 넘겨주면,
  화면(입력·버튼)은 브라우저가, 저장(DB)은 서버가 맡는 구조
```

### layout.tsx 변경점

```tsx
import "@/app/globals.css"; // @/ = 프로젝트 루트 → ./globals.css 와 같은 파일

export const metadata: Metadata = {
  title: process.env.BLOG_NAME || "KANT Blog", // .env.local 의 BLOG_NAME, 없으면 "KANT Blog"
  description: "Next.js 블로그 실습",
};
```
```
process.env.BLOG_NAME || "KANT Blog" = 환경 변수 값이 없으면(undefined) 오른쪽 기본값 사용
layout.tsx 는 서버 컴포넌트라서 process.env 를 읽을 수 있음
metadata.title = 브라우저 탭에 보이는 제목
```

```tsx
<nav>
  <Link href="/">홈</Link>
  {" | "}
  <Link href="/posts">글 목록</Link>
  {" | "}
  <Link href="/about">소개</Link>
  {" | "}
  <Link href="/posts/new">글 작성</Link>
</nav>
```
```
{" | "} = 띄어쓰기 + | + 띄어쓰기 를 문자열로 직접 넣기
          → 줄바꿈해도 띄어쓰기가 사라지지 않음 (JSX 는 줄바꿈 위치의 공백을 무시해서)
```

### globals.css : @layer components 로 내 class 만들기

```css
@layer components {
  .post-form {
    @apply flex flex-col gap-3 max-w-md;
  }
  .post-form label {
    @apply flex flex-col gap-1;
  }
  .post-form input,
  .post-form textarea,
  .post-form button {
    @apply border border-gray-400 rounded px-2 py-1;
  }
  .post-form input,
  .post-form textarea {
    @apply w-full;
  }
  .post-form button {
    @apply self-start;
  }
}
```
```
@layer components = 여러 번 쓰는 부품 스타일을 넣는 층 (base 보다 강하고 utilities 보다 약함)
.post-form        = 내가 만든 class 이름 → <form className="post-form"> 으로 사용
.post-form label  = post-form 안에 있는 label 태그 전부 (띄어쓰기 = "그 안에 있는")
A, B              = 쉼표로 여러 대상에 같은 스타일 한 번에
@apply            = CSS 안에서 Tailwind class 적용
```
```
flex flex-col  = 세로로 쌓기 (col = column)
gap-3          = 요소 사이 간격
max-w-md       = 최대 너비 제한 (md = medium, 약 448px)
border         = 테두리, border-gray-400 = 테두리 색
rounded        = 모서리 살짝 둥글게
px-2 py-1      = 좌우 안쪽 여백 / 위아래 안쪽 여백
w-full         = 너비 꽉 채우기
self-start     = 세로로 쌓인 flex 안에서 혼자만 왼쪽(시작점)에 붙기 → 버튼이 가로로 꽉 차지 않게
```
```
태그마다 className 을 길게 쓰는 대신, CSS 에 class 하나로 묶어두고 className="post-form" 만 쓰면 됨
```

### next/image : 이미지 컴포넌트

```tsx
// app/about/page.tsx
import Image from "next/image";

export default function AboutPage() {
  return (
    <>
      <p>블로그 소개</p>
      <Image
        src="/images/profile.jpg"   // public/images/profile.jpg (public 은 주소에서 생략)
        alt="개발자 프로필 사진"     // 이미지 설명 (안 보일 때 대신 표시, 화면 읽기 프로그램용)
        width={200}                 // 너비 200px
        height={160}                // 높이 160px
        loading="eager"             // 바로 불러오기
      />
    </>
  );
}
```
```
<Image> = Next.js 의 이미지 컴포넌트, <img> 대신 사용
          → 화면 크기에 맞게 자동으로 줄인 이미지를 만들어 빠르게 보여줌
          → 변환한 이미지를 .next 폴더에 저장(캐시)해둠
width, height = 필수, 이미지 자리를 미리 잡아서 로딩될 때 화면이 덜컹거리지 않게 함
loading="eager" = 바로 불러오기 (eager = 열성적인)
loading="lazy"  = 스크롤해서 이미지 근처에 왔을 때 불러오기 (lazy = 게으른, 기본값)
<> </>          = Fragment, 여러 태그를 하나로 묶지만 실제 HTML 에는 안 남음
```
```
원본 이미지를 지웠는데 계속 보이면 → 캐시 때문
1. Ctrl+Shift+R (강력 새로고침)
2. 그래도 보이면 개발 서버 끄고 .next 폴더 삭제 → npm run dev (.next 는 자동으로 다시 생김)
```

### Fragment 와 error.tsx

- Fragment : 여러 태그를 하나로 묶지만 실제 HTML(DOM)에는 아무 태그도 안 남기는 React 태그
```tsx
import { Fragment } from "react";

<Fragment>        // = <> 와 같음
  <h1>제목</h1>
  <p>내용</p>
</Fragment>
// 실제 HTML : <h1>제목</h1><p>내용</p> (div 처럼 감싸는 태그가 안 생김)
```
```
DOM = Document Object Model, 브라우저가 만든 실제 화면 구조
return 의 바깥 태그는 하나여야 함 → div 로 감싸면 쓸데없는 div 가 생김 → Fragment 로 묶기
<Fragment> = import 필요, key 붙일 수 있음 (map 목록용)
<> </>     = import 불필요, key 못 붙임 → 평소엔 이게 편함
```

- error.tsx : 화면을 만들다가 오류가 났을 때 보여주는 화면 (Next.js 가 이름으로 인식)
```tsx
// app/error.tsx
"use client"; // error.tsx 는 반드시 클라이언트 컴포넌트

export default function ErrorPage() {
  return (
    <>
      <h1>오류가 발생했습니다</h1>
      <p>잠시 후 다시 시도해 주세요.</p>
    </>
  );
}
```
```tsx
// 오류 테스트 : app/posts/[id]/page.tsx 에서
if (id === "500") throw new Error("오류 테스트"); // /posts/500 접속 → error.tsx 화면
// id 는 문자열이라 "500" 으로 비교, throw = 오류를 던져서 실행을 멈춤
```





