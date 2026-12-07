# KANT DAY 31

### Node.js 버전 관리 (nvm)

- 용어 정리
```
Node.js = 자바스크립트를 브라우저 밖에서 실행하게 해주는 프로그램
npm  = Node Package Manager, 패키지(다른 사람이 만든 코드) 설치·관리 도구, Node.js 설치 시 같이 설치됨
npx  = Node Package eXecute, 패키지를 설치 없이 바로 실행하는 도구
nvm  = Node Version Manager, Node.js 버전 여러 개를 설치해두고 바꿔가며 쓰는 도구
winget = Windows Package Manager, 윈도우에서 명령어로 프로그램 설치·삭제하는 도구
```

- 기존 Node.js 삭제 : 직접 설치한 Node.js 가 남아 있으면 nvm 으로 버전을 바꿔도 적용 안 됨 (충돌)
```bash
winget list                # 설치된 프로그램 목록 확인 (Node.js 설치 여부 확인)
winget uninstall Node.js   # 기존 Node.js 삭제
```

- nvm 설치
```bash
winget search nvm                          # nvm 패키지 검색 (설치할 패키지 ID 확인)
winget install CoreyButler.NVMforWindows   # Windows 용 nvm 설치
# nvm 만 설치하면 Node.js, npm 은 없음 → nvm install 로 Node.js 설치해야 npm 도 같이 설치됨
```

- Node.js 버전 설치 / 전환
```bash
nvm install lts   # 최신 LTS 버전 설치 (LTS = Long Term Support, 장기 지원 안정 버전)
nvm install 26    # Node.js 26 버전 설치
nvm install 24    # Node.js 24 버전 설치
nvm use 26        # Node.js 26 버전으로 전환 (npm 도 그 버전 것으로 같이 바뀜)
nvm list          # 설치된 버전 목록 조회
node -v           # 현재 사용 중인 버전 확인
```

### npm 프로젝트 시작

- npm init : 현재 폴더를 npm 프로젝트로 만들고 package.json(프로젝트 정보 파일) 생성
```bash
npm init -y   # -y = --yes, 질문(이름, 버전 등)에 모두 기본값으로 답함, 아무것도 설치하지 않음
code .        # 현재 폴더를 VS Code 로 열기 (. = 현재 폴더)
```

- package.json 의 scripts : 명령어 별명 등록
```json
"scripts": {
  "start": "node index.js"
}
```
```bash
npm start         # = npm run start, node index.js 실행
npm run 이름       # start, test 외 직접 만든 이름은 run 필요
```

- 패키지 설치 / 삭제 / 재설치
```bash
npm install dayjs     # dayjs(날짜·시간 라이브러리) 설치 → node_modules 에 다운로드, package.json 의 dependencies 에 기록
rm -rf node_modules/  # node_modules 폴더 강제 삭제 (rm = remove, -r = recursive 하위까지, -f = force 강제)
npm run start         # 실행만 함, 삭제한 패키지 자동 설치 X → dayjs 쓰는 코드면 에러
npm install           # package.json 의 dependencies 목록 보고 패키지 전부 다시 설치
# node_modules 는 용량이 크고 npm install 로 복구 가능해서 .gitignore 에 넣고 git 에 안 올림
```

- index.mjs : ES Module(import/export) 방식으로 실행되는 JS 파일 (mjs = Module JavaScript)
```javascript
import dayjs from "dayjs"; // .js 는 기본이 CommonJS(require) 라서 import 쓰면 에러
// → .mjs 로 바꾸거나 package.json 에 "type": "module" 추가
```

### Vite + React 프로젝트 생성

- 용어 정리
```
Vite  = 프랑스어로 "빠른", 프론트엔드 프로젝트를 빠르게 만들고 실행해주는 개발 도구
React = 화면을 컴포넌트(부품) 단위로 만드는 라이브러리
TypeScript = 자바스크립트에 자료형(type)을 붙인 언어, 실행 전에 오류를 미리 알려줌
lint  = 코드를 실행하지 않고 읽어서 실수를 찾아주는 코드 검사 도구
Oxlint = 린터 중 하나, ESLint 보다 빠름
```

- 프로젝트 생성
```bash
npm create vite@latest kant-cafe -- --template react-ts
# npm create vite = create-vite(Vite 프로젝트 생성 도구) 실행, @latest = 최신 버전
# kant-cafe = 프로젝트 폴더 이름
# -- = 뒤의 옵션을 npm 이 아니라 create-vite 에 전달하는 구분선
# --template react-ts = React + TypeScript(ts) 템플릿으로 생성
# 린터 선택 질문 나오면 Oxlint 선택
```

- 개발 서버 실행 / 종료
```bash
npm run dev   # 개발 서버 실행 (package.json 에 "dev": "vite" 로 등록돼 있음)
q + Enter     # 개발 서버 종료 (localhost 주소 연결 끊김)
```

### Tailwind CSS 설치

- Tailwind CSS : class 이름만 붙여서 스타일을 적용하는 CSS(Cascading Style Sheets) 프레임워크
```html
<!-- 예시 : CSS 파일 없이 class 로 바로 스타일 적용 -->
<h1 class="text-2xl font-bold text-blue-500">제목</h1>
```

- 설치
```bash
npm install tailwindcss @tailwindcss/vite   # Tailwind 본체 + Vite 에서 쓰기 위한 플러그인 설치
```

- 확장 프로그램 : Tailwind CSS IntelliSense 설치
```
IntelliSense = 자동완성 기능, Tailwind class 이름 자동완성 + 적용되는 스타일 미리보기
```

- vite.config.ts : Vite 설정 파일에 Tailwind 플러그인 추가
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite' // 추가

export default defineConfig({
  plugins: [react(), tailwindcss()], // tailwindcss() 추가
})
```

- index.css : 기존 내용 전부 지우고 Tailwind 불러오기
```css
@import "tailwindcss";
```
### React + TypeScript 프로젝트 구조

- 화면이 뜨는 흐름
```
index.html   → <div id="root"></div> 빈 상자 + main.tsx 연결
main.tsx     → root 상자를 찾아서 그 안에 <App /> 를 그림
App.tsx      → 앱 전체 화면 (여기서 <MenuCard /> 같은 부품을 사용)
MenuCard.tsx → 메뉴 카드 부품 하나
```

- index.html : 내용 없이 빈 상자(root)만 있고, 화면 내용은 전부 React 가 채워 넣음
```html
<!-- index.html -->
<body>
  <div id="root"></div> <!-- React 가 화면을 그릴 빈 상자 -->
  <script type="module" src="/src/main.tsx"></script> <!-- main.tsx 연결, type="module" = import 사용 가능 -->
</body>
```

- main.tsx : root 상자에 App 화면을 그리는 시작 파일
```tsx
// main.tsx
import './index.css'        // Tailwind 스타일 불러오기
import App from './App.tsx' // App 컴포넌트 가져오기

// document.getElementById('root') = DOM 에서 id 가 root 인 요소 찾기 (querySelector("#root") 와 같음)
// ! = TypeScript 문법, 이 요소는 절대 null 이 아니라고 보장하는 표시
// createRoot(요소).render(화면) = 그 요소 안에 화면을 그려라
createRoot(document.getElementById('root')!).render(
  <StrictMode> {/* StrictMode = 개발 중 실수를 엄격하게 찾아주는 검사 모드, 화면 영향 X */}
    <App />
  </StrictMode>,
)
```
```
DOM 직접 조작 : title.textContent = "..." 처럼 하나씩 직접 바꿈
React        : 화면이 이렇게 생겨야 한다고 적어두면 DOM 작업을 대신 해줌
```

### TypeScript 기초

- TypeScript : 변수에 들어갈 값의 종류(타입)를 미리 정해두는 JavaScript, 잘못된 값 넣으면 실행 전에 오류 표시

- 변수 / 배열 / 함수 타입 표기
```ts
// practice.ts
const name: string = "아메리카노"; // 문자열만 가능
const price: number = 3000;        // 숫자만 가능
let quantity: number = 2;
quantity = quantity + 1;           // number 라서 숫자 계산 가능
// price = "삼천원"; → number 에 문자열 넣어서 오류

const prices: number[] = [3000, 4000]; // number[] = 숫자만 들어가는 배열

// 함수(파라미터: 타입, 파라미터: 타입): 반환 타입
function total(price: number, quantity: number): number {
  return price * quantity;
}
console.log(total(price, quantity)); // 9000
```

- type : 객체 모양의 설계도를 직접 만들기
```ts
// types.ts
// 유니온(|) = 이 셋 중 하나만 가능 → "juice" 넣으면 오류
export type Category = "coffee" | "tea" | "icecream";

// 메뉴 객체는 반드시 이 모양이어야 함
export type Menu = {
  id: number;
  name: string;
  price: number;
  category: Category; // 위에서 만든 Category 타입 사용
};

// 장바구니 항목 = 메뉴 객체 + 수량
export type CartItem = {
  menu: Menu;
  quantity: number;
};
// export = 다른 파일에서 가져다 쓸 수 있게 내보내기
```

- 설계도대로 실제 데이터 만들기
```ts
// data.ts
import type { Menu } from "./types"; // types.ts 에서 Menu 타입 가져오기 (import type = 타입만 가져올 때)

// Menu[] = Menu 모양 객체들의 배열
// price 빠뜨리거나 category 에 "juice" 넣으면 바로 오류
export const menus: Menu[] = [
  { id: 1, name: "아메리카노", price: 3000, category: "coffee" },
  { id: 2, name: "카페라떼", price: 4500, category: "coffee" },
  { id: 3, name: "레몬티", price: 4000, category: "tea" },
];
```
```
types.ts = 데이터가 어떤 모양이어야 하는지 (설계도)
data.ts  = 그 모양대로 만든 실제 데이터
```

### React 컴포넌트 (Component)

- 컴포넌트 : 화면의 부품을 만드는 함수, JSX 를 return 하면 화면에 그려짐
```tsx
// MenuCard.tsx
// export default = 다른 파일(App.tsx)에서 <MenuCard /> 로 가져다 쓸 수 있게 내보내기
// 컴포넌트 이름은 대문자로 시작 (소문자면 일반 HTML 태그로 인식)
export default function MenuCard() {
  const name: string = "아메리카노";

  // JSX (JavaScript XML) = JS 안에서 HTML 처럼 쓰는 문법, .tsx 파일에서만 사용 가능
  return (
    // 바깥은 태그 하나로 감싸야 함 (article)
    // class 대신 className (class 는 JS 에서 이미 쓰는 단어)
    <article className="rounded-2xl bg-white p-5 shadow-sm">
      {/* JSX 안 주석은 이렇게 */}
      <div className="mb-4 rounded-xl bg-amber-100 p-8 text-center text-4xl">☕</div>
      <h2 className="text-xl font-bold">{name}</h2> {/* {변수} = JS 값을 화면에 출력 */}
      <p className="mt-2 text-stone-500">3,000원</p>
      <button className="mt-4 w-full rounded-xl bg-stone-900 p-3 font-semibold text-white hover:bg-stone-700">
        담기
      </button>
    </article>
  );
}
// 한 번 만들어두면 <MenuCard /> 를 여러 번 써서 카드를 여러 개 찍어낼 수 있음
```

### Tailwind CSS 설정 / class

- 설정 : vite.config.ts 에 플러그인 추가, index.css 에서 불러오기
```ts
// vite.config.ts
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite"; // Tailwind 플러그인 가져오기
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react(), tailwindcss()], // tailwindcss() 추가 → Vite 가 Tailwind 처리
});
```
```css
/* index.css */
@import "tailwindcss"; /* Tailwind 스타일 전체 불러오기 */
```

- MenuCard 에 쓴 Tailwind class
```
rounded-xl, rounded-2xl              = 모서리 둥글게 (xl < 2xl)
bg-white, bg-amber-100, bg-stone-900 = 배경색 (bg = background, 숫자 클수록 진함)
p-3, p-5, p-8                        = 안쪽 여백 (p = padding)
mt-2, mt-4, mb-4                     = 바깥 여백 (m = margin, t = top 위, b = bottom 아래)
shadow-sm                            = 작은 그림자 (sm = small)
text-center                          = 가운데 정렬
text-xl, text-4xl                    = 글자 크기
font-bold, font-semibold             = 글자 굵기
text-white, text-stone-500           = 글자색
w-full                               = 너비 꽉 채우기 (w = width)
hover:bg-stone-700                   = 마우스 올렸을 때 배경색 변경
```

### 한 줄 정리
```
TypeScript 로 데이터 모양(타입)을 정하고, React 컴포넌트로 화면 부품을 만들고,
Tailwind class 로 꾸민 다음, main.tsx 가 그걸 index.html 의 #root 에 그려준다
```


















