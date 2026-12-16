# KANT DAY 38

### CRUD

- CRUD : Create(생성), Read(조회), Update(수정), Delete(삭제)의 앞 글자, 데이터를 다루는 기본 4가지 동작



### lib/types.ts : 타입 파일 분리

```ts
// 게시글 형태로 객체 타입 선언
export type Post = {
  id: number; // 글 번호
  title: string; // 제목
  content: string; // 내용
};
```

- 분리 이유 : lib/posts.ts 는 DB 접속 코드(pool)가 있는 서버 전용 파일, PostForm 같은 클라이언트 컴포넌트도 Post 타입이 필요해서 타입만 따로 빼둠
- import type : 타입만 가져오는 import, 빌드할 때 지워져서 실행 코드에는 안 남음

```tsx
import type { Post } from "@/lib/types"; // PostForm.tsx (클라이언트 컴포넌트)
import { Post } from "@/lib/types"; // lib/posts.ts (type 없이 써도 동작함)
```

### lib/posts.ts : 샘플 배열 → DB 조회

```ts
import { connection } from "next/server";
import { pool } from "@/lib/db"; // 어제 만든 DB 연결 묶음
import { Post } from "@/lib/types";

// 전체 데이터 반환
export async function getPosts(): Promise<Post[]> {
  // 사용자 요청이 들어온 뒤에 실행하라는 표시 (DB 접속이 아님)
  await connection();
  const result = await pool.query<Post>(
    "SELECT id, title, content FROM public.posts ORDER BY id DESC",
  );
  return result.rows; // 결과 행(row)들이 담긴 배열 → Post[]
}

// 특정 id의 데이터 반환
export async function getPost(id: number): Promise<Post> {
  const result = await pool.query<Post>(
    "SELECT id, title, content FROM public.posts WHERE id = $1", // $1 = 첫 번째 값이 들어갈 자리
    [id], // $1 자리에 들어갈 값
  );
  return result.rows[0]; // 한 개만 필요하니까 첫 번째 행, 없으면 undefined
}
```

- connection() : DB 접속이 아니라 "빌드할 때 미리 만들지 말고, 요청이 들어올 때마다 실행해라"는 Next.js 표시, 그래야 DB 의 최신 글이 보임
- pool.query<Post>(SQL, 값 배열) : pool 에서 연결 하나 빌려서 SQL 실행 → 결과 반환 → 연결 반납, <Post> 는 결과 행 하나하나가 Post 모양이라고 TypeScript 에 알려줌
- result.rows : SELECT 결과 행들이 담긴 배열, 행 하나 = 객체 하나
- result.rows[0] : 첫 번째 행, 결과가 없으면 undefined
- 컬럼 이름 → 객체 키 : pg 가 행을 객체로 바꿀 때 SELECT 에 적은 컬럼(column, 열) 이름이 키 이름이 됨

```
SELECT id, title, content FROM public.posts WHERE id = 3
→ result.rows    = [ { id: 3, title: "...", content: "..." } ]
→ result.rows[0] = { id: 3, title: "...", content: "..." }

참고: 글이 없으면 rows[0] 이 undefined 라서 반환 타입은 Promise<Post | undefined> 가 더 정확함
```

### SQL 기본 문법 (오늘 쓴 것)

```sql
-- 조회 : posts 테이블에서 id, title, content 컬럼을 가져와 id 큰 순서로 정렬
SELECT id, title, content FROM public.posts ORDER BY id DESC;

-- 조건 조회 : id 가 3 인 행만
SELECT id, title, content FROM public.posts WHERE id = 3;

-- 추가 : 새 행 넣기 (id 는 GENERATED ALWAYS AS IDENTITY 라 자동으로 붙음)
INSERT INTO public.posts (title, content) VALUES ('제목', '내용');

-- 수정 : id 가 3 인 행의 title, content 바꾸기
UPDATE public.posts SET title = '새 제목', content = '새 내용' WHERE id = 3;

-- 삭제 : id 가 3 인 행 지우기
DELETE FROM public.posts WHERE id = 3;
```

- SQL : Structured Query Language, DB 에 데이터를 요청하는 언어
- query(쿼리) : DB 에 보내는 요청 한 문장
- -- : SQL 주석
- public.posts : public 스키마(테이블을 묶는 폴더 같은 것) 안의 posts 테이블
- ORDER BY 컬럼 DESC : 내림차순(큰 값 → 작은 값), ASC 는 오름차순(기본값)
- WHERE : 조건에 맞는 행만 고르기
- 주의 : UPDATE·DELETE 에 WHERE 를 빼면 테이블의 모든 행이 바뀌거나 지워짐

```
Supabase SQL Editor 에서 결과 미리 확인 가능
1. 대시보드 왼쪽 메뉴 SQL Editor → New query
2. 쿼리 입력 → Run (Ctrl + Enter)
3. 아래 Results 에 결과가 표로 나옴

- 관리자 권한(postgres 역할)으로 실행돼서 RLS(Row Level Security, 행 단위 접근 제한) 적용 안 됨
- SELECT 는 읽기만 해서 안전, INSERT·UPDATE·DELETE 는 실제 데이터가 바로 바뀜
- $1 은 SQL Editor 에서 안 됨 → 실제 값을 넣어서 확인
```

### $1 : 자리표시자 (parameterized query)

- placeholder(자리표시자) : 값이 들어갈 자리를 표시하는 기호, PostgreSQL 은 $1, $2, $3 ... 사용
- $ + 숫자 : 뒤의 값 배열에서 몇 번째 값을 넣을지 (배열은 0 부터 세지만 $ 번호는 1 부터)
- parameterized query(매개변수화 쿼리) : SQL 문장과 값을 따로 보내서 DB 가 안전하게 끼워 넣는 방식

```ts
pool.query(
  "UPDATE public.posts SET title = $1, content = $2 WHERE id = $3",
  [title, content, id], // $1 ← title, $2 ← content, $3 ← id
);
```

```
JS 템플릿 리터럴 ${ } 와 완전히 다름
`WHERE id = ${id}` → JS 가 값을 문자열에 직접 붙임 (위험)
"WHERE id = $1"    → "$1" 글자 그대로 DB 로 가고 값은 배열로 따로 감 (안전)
```

- SQL injection : 입력값에 SQL 명령을 섞어서 DB 를 조작하는 공격

```
값을 문자열에 직접 붙이면
제목 입력  : '); DROP TABLE public.posts; --
완성된 SQL : INSERT INTO public.posts (title) VALUES (''); DROP TABLE public.posts; --')
→ 글 추가 뒤에 테이블 삭제 명령까지 실행됨

$1 을 쓰면 같은 걸 입력해도 DB 는 명령이 아니라 그냥 제목 글자로 저장함

DROP TABLE = 테이블 통째로 삭제
참고: MySQL 은 $1 대신 ? 를 씀
```

### pool : Connection Pool (보충)

- connection(연결) : 내 서버와 DB 사이에 열린 통신 통로, 연결이 있어야 SQL 을 보낼 수 있음
- connection pool(커넥션 풀) : DB 연결을 미리 만들어두고 끊지 않고 돌려 쓰는 묶음
- 쓰는 이유 : 연결 한 번 할 때마다 TCP 연결 → SSL handshake → 인증을 거쳐서 느림, 만들어둔 연결을 재사용하면 빠름
- TCP : Transmission Control Protocol, 인터넷에서 데이터를 순서대로 주고받는 통신 규칙
- SSL handshake : 서로 인증서를 확인하고 암호화 방식을 정하는 첫인사 과정

```ts
export const pool = new Pool({
  connectionString, // 어느 DB 에 어떤 계정으로 접속할지 (.env.local 의 DATABASE_URL)
  ssl: { rejectUnauthorized: true, ca: readFileSync(caPath!, "utf-8") }, // 진짜 Supabase 서버인지 인증서로 확인
  max: 5, // 연결을 최대 5개까지만 만들어둠
  connectionTimeoutMillis: 10000, // 5개가 전부 사용 중이면 10초(10000ms)까지 기다리고, 못 빌리면 오류
});
```

```
pool.query() 가 하는 일
1. 놀고 있는(idle) 연결 하나 빌림
2. SQL 을 DB 로 보냄
3. 결과 받음
4. 연결을 끊지 않고 pool 에 반납
5. 결과 반환

비유 : 택시 승강장에 대기 중인 택시 5대
       손님(쿼리)이 오면 타고 갔다가 택시는 다시 돌아와 대기, 5대 다 나가 있으면 다음 손님은 기다림

Client = 연결 딱 1개, connect()·end() 로 직접 열고 닫음
Pool   = 여러 연결을 자동 관리 → 요청이 계속 들어오는 웹 서버에 적합
ms     = millisecond(밀리초), 1000ms = 1초
```

### 상세 페이지 데이터 흐름 : params → getPost → post

```tsx
export default async function PostPage({ params }: PageProps<"/posts/[id]">) {
  const { id } = await params; // URL의 id값 ("3", 문자열)

  // DB에서 세부 데이터 Fetch 로직 실행
  const post = await getPost(Number(id)); // getPost(3) 실행 → 반환값을 post 에 저장

  if (!post) notFound(); // 글이 없으면 not-found.tsx 보여주고 멈춤
  // ...
}
```

- 폴더 이름 [id] : /posts/ 뒤의 값을 id 라는 이름으로 저장하라고 Next.js 에 알려주는 부분 (인식)
- { params } + await params : Next.js 가 저장해둔 값을 꺼내 쓰는 부분 (받기), PostPage 는 우리가 아니라 Next.js 가 직접 호출하면서 props 로 params 를 넣어줌
- PageProps<"/posts/[id]"> : Next.js 가 폴더 구조를 보고 자동으로 만드는 타입, 실행에는 영향 없고 params 안에 id 가 있다고 TypeScript 에 알려주는 용도
- 이름은 폴더 이름을 따라감 : [postId] 폴더면 const { postId } = await params;
- argument(인자) : 함수를 실행할 때 넣는 값 → Number(id)
- parameter(매개변수) : 함수를 만들 때 받는 값의 이름 → getPost(id: number) 의 id
- return(반환값) : 함수가 끝나고 바깥으로 돌려주는 값 → result.rows[0]
- post 가 DB 정보인 이유 : = 는 오른쪽 전체를 먼저 실행하고 그 결과를 왼쪽에 저장, post 에는 넣은 값(Number(id))이 아니라 getPost 가 돌려준 값(DB 에서 찾은 글)이 들어감

```
/posts/3 접속
→ [id] 폴더라서 id = "3" 저장
→ await params → { id: "3" } → const { id } → id = "3"
→ Number("3") → 3
→ getPost(3) → SELECT ... WHERE id = $1 ([3])
→ result.rows[0] = { id: 3, title: "...", content: "..." }
→ post = { id: 3, title: "...", content: "..." }
→ post.id = 3, post.title = "...", post.content = "..."

주소는 글자라서 숫자로 써도 항상 문자열로 들어옴 → Number() 로 숫자 변환
.(점) = 객체 안의 속성(property) 꺼내기
```

### notFound()

```tsx
import { notFound } from "next/navigation";

if (!post) notFound(); // post 가 undefined 면 not-found.tsx 화면으로
```

- notFound() : 가장 가까운 not-found.tsx 를 보여주고 함수 실행을 그 자리에서 멈춤
- 타입 좁히기 : 이 줄 아래부터 TypeScript 는 post 가 확실히 있다고 판단해서 post.title 에 빨간 줄('post' is possibly 'undefined')이 안 생김

### action.ts : createPost → DB 저장

```ts
"use server";

import { pool } from "@/lib/db";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(
  _prev: string,
  formData: FormData,
): Promise<string> {
  // 클라이언트로부터 전송받은 데이터
  const title = String(formData.get("title")).trim();
  const content = String(formData.get("content") || "").trim();

  // 제목, 내용 확인
  if (!title || !content) {
    return "제목과 내용을 입력하세요.";
  }

  // DB INSERT 로직
  try {
    await pool.query(
      "INSERT INTO public.posts (title, content) VALUES ($1, $2)", // 새 글 추가
      [title, content],
    );
  } catch (error) {
    console.error("글 저장 실패", error); // 터미널(서버)에 오류 출력
    return "저장 실패"; // 화면(PostForm 의 state)에 보여줄 메시지
  }

  // 화면 갱신
  revalidatePath("/posts");
  // 게시글 목록 페이지로 이동
  redirect("/posts");
}
```

```
어제 : console.log(title, content) 후 "서버전송 완료" 반환
오늘 : DB 에 INSERT → 목록 캐시 갱신 → 목록 페이지로 이동

참고: formData.get() 이 null(값 없음)이면 String(null) → "null" 이라는 글자가 돼서 빈칸 검사를 통과함
      title 줄도 content 처럼 String(formData.get("title") || "") 로 쓰는 게 안전
```

### revalidatePath / redirect

- cache(캐시) : 한 번 만든 화면이나 데이터를 저장해두고 다시 쓰는 것 (빠르게 보여주려고)
- revalidatePath(주소) : 그 주소의 저장된 화면(캐시)을 버려서 다음 방문 때 DB 에서 다시 읽어 새로 만들게 함, next/cache 에서 가져옴
- revalidate : re(다시) + validate(유효하게 하다), 다시 최신 상태로 만들기
- redirect(주소) : 사용자를 다른 주소로 이동시킴, 브라우저 주소창도 바뀜, next/navigation 에서 가져옴

```ts
revalidatePath("/posts"); // 목록에 제목이 보이니까 목록 캐시 버리기
revalidatePath(`/posts/${id}`); // 상세 페이지 캐시 버리기
redirect(`/posts/${id}`); // 마지막에 이동 → 캐시가 없으니 DB 에서 새로 읽어 수정된 내용이 보임
```

```
redirect 주의점
1. 내부적으로 특수 오류(NEXT_REDIRECT)를 던져서 함수를 멈추고 이동함 → 아래 코드는 실행 안 됨
2. 그래서 try { } 안에 넣으면 catch 가 그 오류를 잡아서 이동이 안 되고 "저장 실패"가 뜸
   → try/catch 바깥, 맨 마지막에 둠
3. revalidatePath 를 먼저, redirect 를 마지막에 (반대로 하면 revalidatePath 가 실행 안 됨)
```

### action.ts : updatePost (수정)

```ts
export async function updatePost(
  _prev: string,
  formData: FormData,
): Promise<string> {
  const id = Number(formData.get("id")); // PostForm 의 hidden input 으로 넘어온 글 번호
  const title = String(formData.get("title")).trim();
  const content = String(formData.get("content")).trim();

  try {
    const result = await pool.query(
      "UPDATE public.posts SET title = $1, content = $2 WHERE id = $3",
      [title, content, id],
    );
    if (result.rowCount === 0) return "수정할 글이 없습니다."; // 바뀐 행이 0개 = 그 번호 글이 없음
  } catch (error) {
    console.log(error);
    return "글 수정 실패";
  }
  revalidatePath("/posts");
  revalidatePath(`/posts/${id}`);
  redirect(`/posts/${id}`); // 수정한 글 상세 페이지로
}
```

- result.rowCount : INSERT·UPDATE·DELETE 로 영향을 받은(바뀐) 행의 개수
- formData (소문자) : 함수가 받은 매개변수, 실제로 제출된 폼 데이터
- FormData (대문자) : 폼 데이터 객체를 만드는 설계도(class) 자체 → FormData.get() 은 없는 기능이라 "FormData.get is not a function" 오류

```
참고: createPost 처럼 || "" 와 빈칸 검사 if (!title || !content) 를 넣으면
      제목을 다 지우고 저장하는 경우도 막을 수 있음
```

### action.ts : deletePost (삭제)

```ts
export async function deletePost(
  _prev: string,
  formData: FormData,
): Promise<string> {
  const id = Number(formData.get("id")); // DeletePostForm 의 hidden input 으로 넘어온 글 번호
  try {
    const result = await pool.query("DELETE FROM public.posts WHERE id = $1", [
      id,
    ]);
    if (result.rowCount === 0) return "삭제할 글이 없습니다.";
  } catch (error) {
    console.log(error);
    return "글 삭제에 실패했습니다.";
  }
  revalidatePath("/posts");
  revalidatePath(`/posts/${id}`);
  redirect("/posts"); // 글이 사라졌으니 상세가 아니라 목록으로
}
```

### string vs String

- string (소문자) : primitive(원시 타입, 기본 타입), "안녕" 같은 평범한 글자 값
- String (대문자) : wrapper object(포장 객체) 타입, 글자를 객체로 감싼 것 (new String("안녕"))
- TypeScript 는 둘을 다른 타입으로 봄 → Promise<String> 으로 적으면 Promise<string> 을 원하는 PostForm 에서 오류

```ts
updatePost(_prev: String, formData: FormData): Promise<String> // 오류: 'String' is not assignable to type 'string'
updatePost(_prev: string, formData: FormData): Promise<string> // 정답
```

```
타입 적을 때(: 뒤, < > 안)는 항상 소문자 → string, number, boolean
값을 바꿀 때 쓰는 함수는 대문자       → String(값), Number(값)

오류 메시지 읽는 법 : 위에서 아래로 갈수록 원인에 가까움, 마지막 줄 근처가 진짜 원인
```

### PostForm : 작성·수정 겸용 폼

```tsx
"use client";

import { useActionState } from "react";
import type { Post } from "@/lib/types";

type PostFormProps = {
  action: (prev: string, formData: FormData) => Promise<string>; // 실행할 서버 함수 (createPost 또는 updatePost)
  post?: Post; // 수정할 기존 글, ? = 없어도 됨 (작성 페이지에서는 안 넘김)
};

export default function PostForm({ action, post }: PostFormProps) {
  // state: 서버 응답 메시지, formAction: 폼 제출 함수
  const [state, formAction, pending] = useActionState(action, "");

  return (
    <form action={formAction} className="post-form">
      {/* 숨겨진 태그 id, 수정일 때만 글 번호를 서버로 같이 보냄 */}
      {post && <input type="hidden" name="id" value={post.id} />}
      <label>
        제목<input name="title" required defaultValue={post?.title}></input>
      </label>
      <label>
        내용
        <textarea
          name="content"
          required
          defaultValue={post?.content}
        ></textarea>
      </label>
      {/* ... 저장 버튼, state 출력 (어제와 동일) */}
    </form>
  );
}
```

- post?: Post : 선택(optional) props, 넘기면 수정 모드 / 안 넘기면 작성 모드
- {post && <input ... />} : post 가 있을 때만 hidden input 을 그림 (작성 모드에서는 글 번호가 없으니까)
- type="hidden" : 화면에 안 보이지만 폼 제출 때 name=value 로 같이 전송되는 입력칸
- defaultValue : 입력칸에 처음 들어가 있을 값, 사용자가 고칠 수 있음 (value 로 쓰면 React 가 값을 고정해서 onChange 없이는 수정 불가)
- post?.title : 옵셔널 체이닝(optional chaining), post 가 있으면 title, 없으면 undefined → 작성 모드에서는 빈칸

```
같은 PostForm 을 두 곳에서 다른 action 으로 사용
/posts/new       → <PostForm action={createPost} />
/posts/[id]/edit → <PostForm action={updatePost} post={post} />
```

### input 은 빈 태그 (void element)

- void element(빈 요소) : 사이에 내용(자식)을 넣을 수 없는 태그 → input, img, br, hr, meta, link
- self-closing(자기 닫힘) : <태그 /> 처럼 한 번에 열고 닫는 표기
- JSX : JavaScript XML, HTML 보다 규칙이 엄격해서 모든 태그를 반드시 닫아야 함

```tsx
<input />          // 정석
<input></input>    // JSX 에서 동작은 하지만 안 씀
<input>            // JSX 오류: 태그를 안 닫음
<input>글자</input> // 오류: input 은 자식을 가질 수 없음
<LikeButton />     // 내용 없는 컴포넌트도 이렇게 줄여 씀 (<LikeButton></LikeButton> 과 같음)
```

```
textarea 는 빈 태그가 아님 → 사이에 적은 글자가 처음부터 들어가 있는 글이 됨
React 에서는 사이에 쓰지 않고 defaultValue 로 넣음
```

### 수정 페이지 : app/posts/[id]/edit/page.tsx

```tsx
import PostForm from "@/components/PostForm";
import { getPost } from "@/lib/posts";
import { notFound } from "next/navigation";
import { updatePost } from "../../action"; // edit → [id] → posts 폴더의 action.ts

export default async function EditPostPage({
  params,
}: PageProps<"/posts/[id]/edit">) {
  // URL에서 게시글 번호 조회
  const { id } = await params;
  // 수정할 기존 게시글을 서버에서 조회
  const post = await getPost(Number(id));
  // 데이터가 없을 경우 Not-Found 호출
  if (!post) notFound();

  return (
    <>
      <h1>글 수정</h1>
      {/* 기존 글을 전달하고 수정 모드 */}
      <PostForm action={updatePost} post={post} />
    </>
  );
}
```

- 동적 경로 아래 폴더 : app/posts/[id]/edit/page.tsx → /posts/3/edit, 하위 폴더 페이지에서도 [id] 값을 params 로 받을 수 있음
- ../../action : 상대 경로, .. = 한 칸 위 폴더 → edit 에서 두 칸 위인 posts 폴더의 action.ts (@/app/posts/action 으로 써도 같음)

```
수정 흐름
1. 상세 페이지 수정 링크 → /posts/3/edit
2. getPost(3) 으로 기존 글 조회 → PostForm 에 post 전달 → 입력칸에 기존 제목·내용이 채워짐
3. 고치고 저장 → hidden input 의 id 와 함께 updatePost 실행
4. UPDATE → revalidatePath → /posts/3 으로 이동 → 수정된 내용 표시
```

```tsx
// 참고: hidden input 대신 bind 로 id 를 넘기는 방법도 있음
// updatePost(id: number, _prev: string, formData: FormData) 로 만들었을 때
const updatePostWithId = updatePost.bind(null, post.id); // 첫 번째 매개변수 id 를 미리 채운 새 함수
<PostForm action={updatePostWithId} post={post} />;
// bind(null, 값) = 함수의 앞쪽 매개변수를 미리 채운 새 함수 만들기, null 은 this 자리 (여기선 안 씀)
```

### 상세 페이지 : 수정 링크 + 삭제 버튼

```tsx
import DeletePostForm from "@/components/DeletePostForm";
import LikeButton from "@/components/LikeButton";
import { getPost } from "@/lib/posts";
import Link from "next/link";
import { notFound } from "next/navigation";

export default async function PostPage({ params }: PageProps<"/posts/[id]">) {
  const { id } = await params; // URL의 id값

  // DB에서 세부 데이터 Fetch 로직 실행
  const post = await getPost(Number(id));

  if (!post) notFound();

  return (
    <div>
      <h1>게시글 번호: {post.id}</h1>
      <p>{post.title}</p>
      <p>{post.content}</p>
      <LikeButton />
      {/* 수정 페이지로 이동 */}
      <p>
        <Link href={`/posts/${post.id}/edit`}>수정</Link>
      </p>
      {/* 삭제 컴포넌트 추가 */}
      <DeletePostForm id={post.id} />
    </div>
  );
}
```

- href={`/posts/${post.id}/edit`} : { } = 여기부터 JS 코드, 백틱 템플릿 리터럴 안의 ${ } 자리에 값이 들어감 → "/posts/3/edit"
- Link vs 컴포넌트 태그 : 다른 페이지로 이동해야 하면 Link, 지금 화면에 UI 를 넣으려면 컴포넌트를 태그로 씀

```
자주 한 실수
<Link href="`/posts/#{post.id}/edit`">
→ 큰따옴표 안은 전부 그냥 글자, #{ } 는 JS 문법이 아님 (Ruby 문법) → 없는 주소라 404

<Link href={`@/components/DeletePostForm`} />
→ @/ 는 import 경로 별명(tsconfig paths)이라 브라우저 주소가 아님
→ 컴포넌트는 Link 로 연결하는 게 아니라 태그로 직접 씀

수정 = 다른 페이지(/posts/3/edit)로 이동 → Link
삭제 = 지금 페이지에 버튼을 넣음        → <DeletePostForm id={post.id} />
```

### DeletePostForm : 삭제 버튼 컴포넌트

```tsx
// 클라이언트 컴포넌트 명시
"use client";

import { useActionState } from "react";
import { deletePost } from "@/app/posts/action";

// 상세 페이지에서 삭제할 게시글 id를 props 전달
export default function DeletePostForm({ id }: { id: number }) {
  const [state, formAction, pending] = useActionState(deletePost, "");

  return (
    <form action={formAction}>
      {/* 삭제 대상 글번호 서버로 전달 */}
      <input type="hidden" name="id" value={id} />
      <button type="submit" disabled={pending}>
        {pending ? "삭제 중 ..." : "삭제"}
      </button>
      <p>{state}</p>
    </form>
  );
}
```

- 컴포넌트로 따로 만든 이유 : 상세 페이지는 Server Component(async, 서버에서 DB 조회)라서 useActionState 같은 Hook 을 못 씀, 브라우저에서 동작하는 버튼 부분만 Client Component 로 분리
- { id }: { id: number } : props 객체에서 id 를 꺼내고, id 가 숫자라는 타입을 그 자리에 바로 적은 것
- pending : useActionState 의 세 번째 값, 서버 함수 실행 중이면 true / 아니면 false (React 문서 이름은 isPending, 배열 구조 분해라 이름은 자유)
- disabled={pending} : 실행 중에는 버튼을 못 누르게 막아서 중복 제출 방지

```
삭제 버튼 클릭 시 pending 변화
처음 false → 클릭 → true (버튼 비활성화, "삭제 중 ...") → deletePost 실행 → 끝나면 false
deletePost 가 redirect 하면 목록 페이지로 이동
```

```
버튼이 안 보일 때
- 버튼 사이에 글자가 없으면 크기가 0 이라 안 보임
- Tailwind preflight(기본 스타일 초기화)가 버튼의 테두리·배경을 지워서 그냥 글자처럼 보임
  → 저장 버튼은 globals.css 의 .post-form button 규칙 덕분에 테두리가 있는 것
  → className="border border-gray-400 rounded px-2 py-1" 을 직접 붙이면 버튼 모양이 생김
```


