# KANT DAY 36

### MPA vs SPA

- MPA (Multi Page Application) : 페이지를 이동할 때마다 서버에서 새 HTML 문서를 받아서 통째로 교체
- SPA (Single Page Application) : HTML 문서 하나를 유지하고, 자바스크립트로 화면 내용만 바꿈
```
MPA = 이동할 때마다 화면 전체 새로고침 → 응답속도 느림
SPA = 처음 한 번 받고 나면 필요한 부분만 교체 → 응답속도 빠름
      Vite + React 로 만든 kant-cafe, movie-pick 이 SPA
HTML = HyperText Markup Language, 웹페이지의 뼈대를 적는 언어
```

### CSR vs SSR

- CSR (Client-Side Rendering) : 화면 생성을 브라우저(클라이언트)에서 자바스크립트로 함
```
1. 서버가 거의 빈 HTML(<div id="root"></div>) + 자바스크립트를 보냄
2. 브라우저가 자바스크립트를 실행해서 화면을 만듦
장점 : 처음 받고 나면 화면 전환이 빠름
단점 : 첫 화면이 늦게 뜸, 검색엔진이 빈 HTML 만 보고 내용을 잘 못 읽음 → 검색노출 불리
```

- SSR (Server-Side Rendering) : 서버가 화면을 미리 만들어서 내용이 채워진 HTML 을 보냄
```
장점 : 첫 화면이 빨리 뜸, 검색엔진이 내용을 바로 읽음 → 검색노출 유리
Next.js 의 page 는 기본적으로 서버에서 화면을 만듦
```

```
클라이언트(client) = 서비스를 이용하는 쪽 (브라우저)
서버(server)       = 요청을 받아서 파일·데이터·화면을 만들어 보내주는 쪽
렌더링(rendering)  = 코드를 실제 눈에 보이는 화면으로 그려내는 것
SEO                = Search Engine Optimization(검색엔진 최적화), 검색 결과에 잘 노출되게 만드는 것
```

### Next.js

- Next.js : React 로 웹사이트를 만들 때 쓰는 프레임워크 (Vercel 회사가 만듦)
```
프레임워크 = 앱을 만드는 틀과 규칙을 미리 정해둔 도구 모음
React      = 화면(컴포넌트) 만드는 기능만 있는 라이브러리
Next.js    = React + 라우팅 + SSR + 서버(백엔드) 기능까지 한 세트
React 문법(컴포넌트, props, useState, useEffect)은 그대로 사용
```

- 프로젝트 생성
```bash
npx create-next-app@latest kant-blog
# npx = 패키지를 설치 없이 바로 실행
# create-next-app = Next.js 프로젝트를 만들어주는 도구, @latest = 최신 버전
# kant-blog = 만들 폴더 이름
# 질문에서 recommended defaults 선택 → TypeScript, Tailwind CSS, ESLint 자동 설정
# 폴더 생성 + npm install 까지 자동으로 해줌

cd kant-blog
npm run dev   # http://localhost:3000 (Vite 는 5173, Next.js 는 3000)
```
```
설치 중 npm warn ERESOLVE overriding peer dependency
→ 오류 아님, 패키지끼리 버전이 조금 안 맞아서 npm 이 알아서 맞춰 설치한다는 경고

dependencies    = 사이트가 돌아가는 데 필요한 패키지 → next, react, react-dom
devDependencies = 개발할 때만 필요한 패키지 → typescript, tailwindcss, eslint, @types/...
ESLint          = 코드 실수를 찾아주는 린터 (Oxlint 와 같은 역할)
Turbopack       = Next.js 의 개발 서버·빌드 도구 (Vite 와 비슷한 역할)
```

### 파일 기반 라우팅 (App Router)

- Next.js 특징 : 파일을 만들면 자동으로 라우팅 됨 (폴더 이름 = 주소)
```
app/page.tsx         → /
app/about/page.tsx   → /about
app/posts/page.tsx   → /posts
폴더만 있고 page.tsx 가 없으면 그 주소는 열리지 않음
```
```
라우팅(routing) = 주소(URL)에 따라 어떤 화면을 보여줄지 정하는 것
URL             = Uniform Resource Locator, 웹 주소
```

- Next.js 가 이름으로 인식하는 특별한 파일 (전부 export default 필수)
```
page.tsx      = 그 주소의 화면
layout.tsx    = 여러 페이지를 감싸는 공통 틀
loading.tsx   = page 를 준비하는 동안 보여줄 화면
not-found.tsx = 없는 주소로 접속하면 보여줄 화면
                (없으면 Next.js 기본 404 화면 "404 | This page could not be found." 이 나옴)
404 = 페이지를 찾을 수 없다는 HTTP 상태 코드
```

- page 함수는 Next.js 가 실행함
```
우리 : 함수를 만들어서 export default 로 내보내기만 함
Next.js : 주소 요청이 오면 그 폴더의 page.tsx 에서 export default 함수를 찾아서 실행
          → return 된 화면을 브라우저에 보냄
함수 이름(PostsPage 등)은 자유, export default 는 빼면 안 됨
```

### layout.tsx : 모든 페이지의 공통 틀

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import "./globals.css";       // 전체 스타일 불러오기
import Link from "next/link";

// metadata = 페이지 정보 → 브라우저 탭 제목, 검색 결과 설명에 사용
export const metadata: Metadata = {
  title: "Kant Blog",                    // 브라우저 탭에 보이는 제목
  description: "Next.js 블로그 실습",     // 검색 결과 등에 보이는 설명
};

// LayoutProps<"/"> = Next.js 가 자동으로 만들어주는 layout props 타입 (import 불필요)
export default function RootLayout({ children }: LayoutProps<"/">) {
  return (
    <html lang="ko">  {/* 이 웹페이지의 언어는 한국어 (ko = Korean) */}
      <body>
        {/* 모든 메뉴에서 공통적으로 표현하는 UI */}
        <nav>
          <Link href="/">홈</Link> | <Link href="/posts">글 목록</Link> |{" "}
          <Link href="/about">소개</Link>
        </nav>
        {children} {/* 지금 주소의 page.tsx 화면이 끼워지는 자리 */}
      </body>
    </html>
  );
}
```
```
layout.tsx = 액자 틀 (항상 그대로), {children} = 그림 자리, page.tsx = 주소마다 바꿔 끼우는 그림
children   = React 에서 태그 사이에 넣은 내용을 받는 특별한 props 이름
             → Next.js 가 주소에 맞는 page 를 자동으로 children 으로 넣어줌
<html>, <body> 는 RootLayout 에만 한 번 (page.tsx 에서는 다시 안 씀)
{" "} = JSX 에서 띄어쓰기 한 칸, Prettier 가 줄을 나눌 때 원래 있던 띄어쓰기를 지키려고 자동으로 넣음
```

- Link : Next.js 의 페이지 이동 컴포넌트
```tsx
import Link from "next/link";
<Link href="/posts">글 목록</Link>
// <a> 태그처럼 생겼지만, 페이지 전체를 새로 받지 않고 바뀐 부분만 교체 (SPA 처럼 빠른 이동)
```
```
layout.tsx 에서 <Link> 적으면 빨간줄 → Ctrl + . 누르고 Quick Fix 선택하면 import 자동 추가
Quick Fix = VS Code 가 오류를 고치는 방법을 제안해주는 기능
```

### globals.css : 전체 스타일

```css
/* app/globals.css (layout.tsx 에서 import "./globals.css" 로 불러옴) */

/* @import = CSS 표준 문법, 다른 스타일시트를 임포트 */
@import "tailwindcss";

/* @layer base = 태그 기본 스타일을 base 층에 넣기 */
@layer base {
  body {
    /* @apply = CSS 파일 안에서 Tailwind class 적용 */
    @apply bg-amber-50 m-4 text-[1rem];
  }
}
```
```
@ (at-rule)  = CSS 에서 특별한 명령이라는 표시 (@import, @media, @layer ...)
layer(층)    = 스타일을 층으로 나눠 우선순위를 정하는 것
               theme < base < components < utilities (오른쪽일수록 강함)
               → base 에 넣은 기본값은 className 의 Tailwind class(utilities)로 덮어쓸 수 있음
text-[1rem]  = [ ] 안에 원하는 값을 직접 넣는 Tailwind 문법, rem = 브라우저 기본 글자 크기 기준 단위
style={{ }}  = JSX 태그에 CSS 를 직접 넣는 것 (@apply 와 다름)
```

### lib/posts.ts : 데이터와 데이터 함수

```ts
// lib/posts.ts
// 게시글 형태로 객체 타입 선언
export type Post = {
  id: number;
  title: string;
  content: string;
};

// TODO: DB로 전환 (DB = Database, 데이터 저장소)
// 샘플 데이터
const posts: Post[] = [
  { id: 1, title: "React 기초 강의 - 10강", content: "React.js Typescript로 학습시작" },
  { id: 2, title: "React 초보 강의", content: "Nextjs 학습시작, 프론트엔드 + 백엔드 프레임워크" },
  { id: 3, title: "자바스크립트 초보 강의", content: "Nextjs 학습시작, 프론트엔드 + 백엔드 프레임워크" },
];

// 전체 데이터 반환 (async = 나중에 DB 에서 가져올 때도 같은 모양으로 쓰려고 비동기 함수로 만들어 둠)
export async function getPosts() {
  return posts;
}

// 특정 id 의 데이터 반환 (find = 조건에 맞는 요소 하나, 없으면 undefined)
export async function getPost(id: number) {
  return posts.find((post) => post.id === id);
}
```
```
lib 폴더 = library(기능 모음), 여러 곳에서 같이 쓰는 코드를 두는 곳
async 함수는 결과를 Promise 에 담아서 돌려줌 → 쓰는 쪽에서 await 로 꺼냄
```

### app/posts/page.tsx : 게시글 목록 (서버에서 데이터 조회)

```tsx
// app/posts/page.tsx
import { getPosts } from "@/lib/posts";
import Link from "next/link";

// 서버 컴포넌트는 async 로 만들어서 바로 await 사용 가능 (useEffect 불필요)
export default async function PostsPage() {
  // 테스트용 : 0.5초 기다리기 → loading.tsx 확인용
  await new Promise((resolve) => setTimeout(resolve, 500));

  // 데이터 조회
  const posts = await getPosts();

  return (
    <div>
      <h1>게시글 목록</h1>
      {/* 결과가 없을 때 안내문구 표시 */}
      {posts.length === 0 && <p>게시글이 없습니다.</p>}
      <ul>
        {posts.map((post) => (
          // key = React 가 목록 항목을 구분하는 고유 이름표 → map 이 return 하는 가장 바깥 태그에
          <li key={post.id}>
            {/* 템플릿 문자열로 주소 만들기 → /posts/1 */}
            <Link href={`/posts/${post.id}`}>{post.title}</Link>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

- && 와 ? (삼항 연산자)
```tsx
{posts.length === 0 && <p>게시글이 없습니다.</p>}          // 보여줄까 말까 (하나)
{posts.length === 0 ? <p>게시글이 없습니다.</p> : null}    // 이거 아니면 저거 (둘 중 하나), 결과 같음
// ? 는 : 뒤의 "아닐 때" 값 필수
// && 앞에 숫자를 그대로 넣으면 0 이 화면에 찍힘 → posts.length > 0 처럼 비교식으로 쓰기
```

- map 과 key
```
map = 배열의 요소를 하나씩 바꿔서 새 배열로 반환 (원본 그대로)
      → 데이터 배열을 JSX 목록으로 바꿀 때 사용, 데이터만 늘면 화면도 자동으로 늘어남
key = map 으로 JSX 목록을 그릴 때만 필요 (일반 값으로 바꿀 때는 불필요)
      빼면 오류는 아니지만 콘솔 경고 + 항목 추가·삭제 시 화면 갱신 문제 가능
      같은 목록 안에서 겹치지 않고 바뀌지 않는 값 → index 보다 id
```

### loading.tsx : 불러오는 중 화면

```tsx
// app/posts/loading.tsx (not-found.tsx 처럼 Next.js 가 이름으로 인식함)
export default function LoadingPage() {
  return <p>게시글 불러오는 중 ...</p>;
}
```
```
loading.tsx = 서버가 같은 폴더의 page.tsx 를 만드는 동안(await 로 데이터 기다리는 동안) 보여주는 화면
page.tsx 에 await 가 없으면 화면이 바로 만들어져서 loading.tsx 가 나올 틈이 없음
링크(<Link>)로 이동할 때 더 확실하게 보임
```

- 브라우저 네트워크 속도 조절
```
F12 → Network → No throttling 을 3G 등으로 바꾸면 브라우저가 파일을 내려받는 속도 조절 가능
throttling(스로틀링) = 속도를 일부러 늦추는 것
→ 서버가 page 를 만드는 시간은 그대로라 loading.tsx 확인용으로는 안 맞음
→ loading.tsx 확인은 page.tsx 에 setTimeout 으로 일부러 기다리는 코드를 넣어서 테스트
```

- 일부러 기다리는 코드
```tsx
await new Promise((resolve) => setTimeout(resolve, 500));
// new Promise(...)        = "나중에 끝나는 작업" 하나 만들기 (Promise = 자바스크립트 기본 기능, 이름 고정)
// resolve                 = Promise 가 넣어주는 "완료 신호 함수" 에 붙인 이름 (이름 자유)
// setTimeout(resolve, 500) = 500 밀리초(0.5초) 뒤에 resolve 실행 → 작업 끝 신호
// await                   = 그 신호가 올 때까지 기다리기
// setTimeout 은 Promise 를 안 돌려줘서 new Promise 로 직접 감쌈 (fetch 는 알아서 Promise 를 돌려줌)
```
```
나중에 끝나는 작업 = 서버 요청·타이머처럼 결과가 바로 안 나오는 작업 (비동기)
Promise           = "나중에 결과 줄게" 라는 약속 (카페 진동벨)
                    pending(대기) → fulfilled(완료) 또는 rejected(실패)
new               = 틀(클래스)로 새로 만들기 → new Promise, new Date, new Error, new FormData
```

### 동적 라우팅 : app/posts/[id]/page.tsx

- 폴더 이름을 [ ] 로 감싸면 그 자리에 어떤 값이 와도 이 파일 하나가 처리
```
app/posts/[id]/page.tsx → /posts/1, /posts/2, /posts/abc 전부 처리
대괄호 안 이름은 자유 ([postId], [slug]) → params 에서 꺼낼 때 같은 이름으로
[ ] 가 없으면 일반 폴더 → app/posts/id/ 는 /posts/id 만 열림
동적(dynamic) = 고정되지 않고 바뀌는
```

```tsx
// app/posts/[id]/page.tsx
/**
 *  /posts/2 => params = { id: "2" }
 */
import LikeButton from "@/components/LikeButton";

// { params } = Next.js 가 넘겨준 props 에서 params 꺼내기
// PageProps<"/posts/[id]"> = Next.js 가 자동으로 만들어주는 page props 타입 (import 불필요, 이름 고정)
export default async function PostPage({ params }: PageProps<"/posts/[id]">) {
  const { id } = await params; // URL 의 id 값 → "2" (문자열)
  // DB에서 세부 데이터 Fetch 로직 실행
  return (
    <div>
      <h1>게시글 번호: {id}</h1>
      <LikeButton />
    </div>
  );
}
```
```
params = Next.js 가 주소의 [ ] 자리 값을 객체로 모아서 page 에 자동으로 넘겨주는 것 (parameters 줄임)
         /posts/2 → params 안에 { id: "2" }
         [ ] 자리가 여러 개면 여러 개 → /shop/coffee/3 → { category: "coffee", itemId: "3" }
await params = Next.js 15 부터 params 는 Promise 상자로 들어옴 → await 로 열어야 값을 꺼냄
               await 를 쓰려고 함수 앞에 async
PageProps<"/posts/[id]"> ≈ { params: Promise<{ id: string }> }
               꺾쇠 안은 주소 모양 (항상 그대로), 실제 값 "2" 는 params 쪽에 들어감
id 는 문자열 → 숫자와 비교할 땐 Number(id)
               예) const post = await getPost(Number(id));
```

- /posts/1 작동 순서
```
1. /posts/1 접속 (또는 <Link href="/posts/1"> 클릭)
2. Next.js 가 app/posts/[id]/page.tsx 선택
3. "1" ↔ [id] 짝지어서 params = Promise({ id: "1" }) 생성
4. PostPage({ params }) 실행 (Next.js 가 실행)
5. await params → { id: "1" } → id = "1"
6. <h1>게시글 번호: 1</h1> 을 서버에서 만들어 브라우저로 보냄
```

### 서버 컴포넌트 vs 클라이언트 컴포넌트

- Next.js 의 컴포넌트는 기본이 서버 컴포넌트 (서버에서만 실행)
```
서버 컴포넌트 (기본, 아무것도 안 적음)
→ async/await 로 서버에서 바로 데이터 조회 가능
→ useState, useEffect, onClick, localStorage, window 사용 불가 (서버에는 클릭하는 사람·브라우저가 없음)

클라이언트 컴포넌트 ("use client")
→ 브라우저에서도 실행 → useState, onClick 등 상호작용 사용 가능
Vite 로 만든 React 앱은 전부 클라이언트 컴포넌트였음 (그래서 use client 없이 useState 사용)
```

- "use client" : 이 파일은 클라이언트 컴포넌트라고 Next.js 에게 알려주는 지시어
```tsx
// components/LikeButton.tsx
/*
 * Client Component로 정의
 */
"use client"; // 파일 맨 위 (import 보다 위, 주석은 그 위에 있어도 됨)

import { useState } from "react";

export default function LikeButton() {
  // 좋아요 상태
  const [likes, setLikes] = useState(0);

  // 클릭할 때마다 상태(likes)를 변경하고 화면 갱신
  return <button onClick={() => setLikes(likes + 1)}>👍 {likes}</button>;
}
```
```
page.tsx 는 서버 컴포넌트로 두고, 상호작용이 필요한 작은 부품(LikeButton)만 "use client" 로 만들어서 넣기
지시어(directive) = 파일 맨 위에 문자열로 적어서 도구에게 동작 방식을 알려주는 문장
```

### components 폴더 위치와 _ 폴더

```
components/   = 프로젝트 루트(app 바깥)에 두면 라우팅과 상관없음
app/_components/ = app 폴더 안에 만들려면 이름 앞에 _ 를 붙임
                   → _ 로 시작하는 폴더는 라우팅에서 제외 (Private Folder, 비공개 폴더)
```

### @/ 경로 별명 (tsconfig.json)

```jsonc
// tsconfig.json
"paths": {
  "@/*": ["./*"]
}
// @/뭐가 오든 = ./뭐가 오든
// ./ = tsconfig.json 이 있는 폴더 = 프로젝트 루트
//      (tsconfig 안의 ./ 는 tsconfig.json 위치 기준, import 문의 ./ 는 그 파일 위치 기준)
// * = 아무 글자 (왼쪽 * 내용이 오른쪽 * 자리로 그대로)
// jsonc = JSON with Comments, 주석을 쓸 수 있는 JSON
```
```tsx
import LikeButton from "../../../components/LikeButton"; // 몇 번 올라가야 하는지 세야 함
import LikeButton from "@/components/LikeButton";       // 어디서든 루트부터 → 파일 옮겨도 그대로
```

### next.config.ts : Next.js 설정

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
  experimental: {          // 실험 중인 기능 설정 (수업 설정 그대로 둠)
    agentFeedback: true,
  },
  cacheComponents: false,     // Next.js 16 캐시 기능(use cache, 부분 사전 렌더링) 끄기 → 기존 방식으로 동작
  partialPrefetching: false,  // 링크 미리 받기 때 고정 부분만 받는 기능 끄기 (cacheComponents 켜져 있어야만 켤 수 있음)
  turbopack: {
    rules: {
      "*.css": {                               // 모든 .css 파일을
        loaders: ["@tailwindcss/turbopack"],   // Tailwind 로더로 처리해서
        as: "*.css",                           // CSS 로 사용
      },
    },
  },
};

export default nextConfig;
```
```
캐시(cache)        = 한 번 만든 결과를 저장해두고 다시 꺼내 쓰는 것
프리페치(prefetch) = 링크를 누르기 전에 다음 페이지를 미리 받아두는 것
로더(loader)       = 파일을 읽어서 도구가 이해할 수 있게 변환해주는 부품
```

### .ts vs .tsx, JSX

```
JSX  = JavaScript XML, 자바스크립트 안에서 HTML 처럼 태그를 쓰는 문법 (실행 전에 일반 JS 로 변환됨)
       HTML 과 차이 : className, { } 로 JS 값 넣기, onClick 같은 camelCase, /> 로 닫기, 바깥은 하나로
.tsx = TypeScript + JSX → 태그(화면)가 있는 파일 (page.tsx, LikeButton.tsx)
.ts  = TypeScript 만 → 태그 없는 파일 (lib/posts.ts, next.config.ts)
TypeScript = JavaScript + 타입 → .tsx 는 JavaScript + 타입 + 태그
.ts 를 따로 쓰는 이유 : 역할 구분, .tsx 에서 <T> 같은 문법이 태그로 오해받음, .ts 만 인식하는 파일 존재
```

### Node.js / nvm / npm / npx 정리

```
Node.js = 내 컴퓨터에서 자바스크립트를 실행하는 프로그램
nvm     = Node Version Manager, Node.js 를 설치하고 버전을 바꿔주는 관리 도구 (Node.js 와 다른 것)
npm     = Node Package Manager, 패키지 설치·관리 → 프로젝트에 남겨두고 쓸 것
npx     = Node Package eXecute, 패키지를 설치 없이 실행 → 한 번만 쓸 도구 (create-next-app)
Node.js 를 설치하면 npm, npx 가 같이 설치됨
```
```bash
npm install 패키지      # 프로젝트의 node_modules 에 설치 + package.json 에 기록
npm install -g 패키지   # 컴퓨터 전체에 설치 (-g = global), 프로젝트 package.json 에는 기록 안 됨
npx 패키지              # 임시 캐시에만 잠깐, 설치로 안 남음
npm list -g --depth=0   # 전역 설치 목록 확인
npm root -g             # 전역 설치 폴더 위치
npm uninstall -g 패키지 # 전역 설치 삭제
```


