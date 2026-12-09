# KANT DAY 33

### 배열 메서드 : filter

- filter : 조건이 true 인 요소만 골라서 새 배열로 반환 (원본 배열은 그대로)
```ts
const ages = [5, 12, 20, 31];

const adults = ages.filter((age) => age >= 18); // true 인 조건만 필터
console.log(adults); // [20, 31]
```

- 객체 배열에서 필터
```ts
const menuList = [
  { name: "아메리카노", price: 3000 },
  { name: "카페모카", price: 4000 },
  { name: "자몽티", price: 4500 },
];

// includes("글자") = 그 글자가 들어 있으면 true (위치 상관없음)
const search = menuList.filter((m) => m.name.includes("카"));
// 아메리"카"노 → true, "카"페모"카" → true, 자몽티 → false
// → [{ name: "아메리카노", ... }, { name: "카페모카", ... }]

console.log(search.map((m) => m.name)); // ['아메리카노', '카페모카']
// 콘솔의 {…} = 객체 내용이 접혀 있다는 표시, ▶ 눌러서 펼치기 / console.table() 로 표 출력
// map 은 배열의 메서드 → console.map 은 없음 (메서드는 주인이 가진 것만 사용 가능)
```

- 필터 값이 없거나 없는 값을 필터하면
```ts
menuList.filter((m) => m.name.includes(""));     // 필터 값 없음 → 빈 글자는 모든 이름에 포함 → 전체 3개
menuList.filter((m) => m.name.includes("녹차")); // 없는 값 → 조건 맞는 게 없음 → []
```

```
filter = 고르기 (조건에 맞는 것만), map = 바꾸기 (하나씩 다른 값으로)
```

### useState 자세히

- useState : 값이 바뀌면 화면을 자동으로 다시 그려주는 변수 (React Hook)
```tsx
// const [현재값, 바꾸는함수] = useState<타입>(처음값);
const [query, setQuery] = useState("");
// useState 가 [현재값, 바꾸는 함수] 2칸 배열을 돌려줌 → [ ] 로 순서대로 이름 붙이기
// query    = 지금 값 (처음엔 "")
// setQuery = 값을 바꾸는 함수 (원래 있는 함수 아님, useState 가 만들어준 함수에 이름 붙인 것)
// ""       = 처음 한 번만 쓰는 시작값, 이후엔 React 가 바뀐 값을 기억해서 query 에 넣어줌
```

- 처음 값 종류 / 타입 표기
```tsx
useState("");                  // string, 검색어·이름 등
useState(0);                   // number
useState(true);                // boolean, 로딩 여부 등
useState<CartItem[]>([]);      // 빈 배열은 타입을 알 수 없어서 <타입> 꼭 적기
// <타입> = 저장할 값의 타입 (제네릭 generic, T = Type), ( ) 안에 들어가는 값은 처음 값 하나뿐
// 처음 값만 보고 타입을 알 수 있으면 <타입> 생략 가능
```

- 값은 반드시 set 함수로 바꾸기
```tsx
cart = [];          // ❌ const 라 다시 대입 불가
cart.length = 0;    // ❌ 값은 바뀌어도 React 가 몰라서 화면 그대로
setCart([]);        // ✅ setCart 함수 실행 + [] 를 넘김 → cart 가 [] 로 바뀌고 화면 다시 그림
cart([]);           // ❌ cart 는 배열(값)이라 함수처럼 실행 불가
```

### 검색 기능

- 검색어 상태 + 필터링
```tsx
const [query, setQuery] = useState("");

// trim() = 문자열 앞뒤 공백 제거 (가운데 공백은 유지) → " 카페" 처럼 실수로 넣은 공백 방지
const filtered = remoteMenus.filter((menu) => menu.name.includes(query.trim()));
// query 가 "" 이면 모든 이름에 포함돼서 전체 메뉴
```

- 입력칸과 상태 연결
```tsx
<input
  placeholder="메뉴 검색"                     // 비었을 때 보이는 흐린 안내 문구 (실제 값 아님)
  value={query}                              // 입력칸에 query 값 표시
  onChange={(e) => setQuery(e.target.value)} // 입력할 때마다 실행
/>
// e = 입력 이벤트 정보 (입력값 자체 아님), e.target.value = 입력된 글자
// 입력 글자 → e.target.value → setQuery(...) → query → value={query} 로 다시 표시
// value 와 onChange 는 짝 (onChange 없으면 입력이 안 됨)
// query, setQuery = 위에서 만든 변수 (이름 같아야 함), e = 그 자리에서 지은 파라미터 (이름 자유)
```

- 걸러진 결과만 그리기
```tsx
{filtered.map((menu) => (
  <MenuCard key={menu.id} menu={menu} onAdd={addMenu} />
))}
// "라떼" 입력 → setQuery → App 다시 실행 → filter 다시 실행 → 걸러진 카드만 표시
```

### 주문 폼

- 폼 제출 이벤트 타입
```tsx
import type { SubmitEvent } from "react";
// useState = React 가 제공하는 함수 → import { }
// SubmitEvent = React 가 제공하는 타입 → import type { } (타입만)
// 안 가져오면 : 함수는 실행 안 됨 / 타입은 TypeScript 빨간 줄
```

- 주문 처리 함수
```tsx
const [customer, setCustomer] = useState(""); // 주문자 이름

// e = 폼 제출 이벤트 정보, <HTMLFormElement> = form 태그에서 일어난 이벤트
function submitOrder(e: SubmitEvent<HTMLFormElement>) {
  e.preventDefault(); // 제출 기본 동작(전송 + 새로고침) 막기

  // !customer.trim() = 공백 지운 이름이 비어 있으면 true
  if (!customer.trim()) return; // return = 함수를 그 자리에서 끝냄, 아래 코드 실행 안 됨

  if (cart.length === 0) {
    alert("장바구니가 비어있습니다"); // alert = 브라우저 기본 팝업
    return;
  }

  // TODO: 백엔드 서버에 데이터 전송
  alert(`${customer}님, 주문이 완료되었습니다.`);

  setCart([]);      // 주문 후 장바구니 비우기
  setCustomer("");  // 이름 입력칸 비우기
}
```

- ! 와 참/거짓 취급
```
false 로 취급되는 값 : "", 0, null, undefined, NaN, false
나머지는 전부 true 로 취급
!"" = true, !"홍길동" = false
!customer.trim() 은 customer.trim() === "" 와 같은 뜻
```

- 폼 화면
```tsx
// onSubmit = 폼 제출 시 실행할 함수 (괄호 없이 함수 이름만, 괄호 붙이면 바로 실행됨)
<form onSubmit={submitOrder} className="flex gap-2">
  <input
    className="border rounded border-stone-500 p-2 flex-1 min-w-0"
    placeholder="이름"
    required                                       // 비어 있으면 브라우저가 제출 막음
    value={customer}
    onChange={(e) => setCustomer(e.target.value)}
  />
  {/* form 안의 button 은 type 기본값이 submit → 누르면 폼 제출 */}
  {/* disabled = 버튼 비활성화 (장바구니 비면 못 누름) */}
  <button
    disabled={cart.length === 0}
    className="rounded-lg bg-blue-400 px-3 py-2 disabled:opacity-30"
  >
    주문 확인
  </button>
</form>
// required 는 공백만 입력해도 통과 → 함수에서 trim() 으로 한 번 더 검사
// input 은 빈 요소(void element) → 안에 글자 못 넣음, <input /> 로 혼자 닫기
// button 안에 input 같은 입력 요소 넣기 불가
```

### localStorage + useEffect : 새로고침해도 장바구니 유지

- localStorage : 브라우저 안의 저장소, 새로고침·브라우저 종료 후에도 유지
```
F12 → Application → Local Storage → localhost 주소 에서 확인
useState 값 = 새로고침하면 사라짐 / localStorage 값 = 남아 있음
```
```tsx
localStorage.setItem("키", "값");  // 저장 (문자열만 가능)
localStorage.getItem("키");        // 꺼내기 (없으면 null)
localStorage.removeItem("키");     // 삭제
// 배열·객체는 JSON.stringify 로 문자열로 바꿔서 저장, JSON.parse 로 되돌려서 꺼냄
```

- 처음 값을 localStorage 에서 꺼내기
```tsx
const KANT_CART = "kant-cart"; // 키 이름을 상수로 (오타 방지)

// useState(() => 처음값) = 함수가 return 한 값을 처음 값으로 사용
const [cart, setCart] = useState<CartItem[]>(() => {
  const savedCart = localStorage.getItem(KANT_CART);
  return savedCart ? JSON.parse(savedCart) : []; // 저장된 게 있으면 배열로, 없으면 빈 배열
});
```

- useEffect : 값이 바뀐 뒤 자동으로 실행할 코드 등록 (React Hook)
```tsx
import { useState, useEffect } from "react"; // 여러 개는 쉼표로 한 번에 가져오기

// useEffect(함수, [지켜볼 값])
// 1번 칸 () => { } = 실행할 함수 통째로 (() = 파라미터 자리, { } = 실행할 코드)
// 2번 칸 [cart]    = cart 가 바뀔 때마다 실행
useEffect(() => {
  try {
    localStorage.setItem(KANT_CART, JSON.stringify(cart)); // 배열 → JSON 문자열로 저장
  } catch (error) {
    console.warn("저장 실패", error);
    // 용량 초과(QuotaExceededError), 저장 차단(SecurityError) 등일 때 실행
    // catch 로 잡으면 앱이 멈추지 않고 경고만 출력
  }
}, [cart]);
```
```
[값]   = 처음 한 번 + 그 값이 바뀔 때마다 실행
[]     = 화면이 처음 그려질 때 한 번만 실행
생략    = 화면이 다시 그려질 때마다 매번 실행 (데이터 요청에 쓰면 무한 반복 위험)
console.log = 일반 출력, console.warn = 노란 경고 (warn = warning), console.error = 빨간 오류
```

- JSON (JavaScript Object Notation) : JS 객체 모양을 본뜬 더 엄격한 데이터 형식
```ts
// JS 객체 : 키 따옴표 생략 가능
{ id: 1, name: "아메리카노" }
// JSON : 키도 반드시 큰따옴표, 작은따옴표·마지막 쉼표·함수·주석 불가
{ "id": 1, "name": "아메리카노" }
// 값 : 문자열만 따옴표, 숫자·true/false 는 따옴표 없음
// JSON 은 언어가 아니라 데이터 형식, 모든 언어가 읽을 수 있는 공용 형식
// Java ≠ JavaScript (이름만 비슷한 다른 언어)
```

### 파이썬 서버에서 메뉴 받아오기

- 간단한 웹 서버 실행
```bash
# kant-webserver 폴더에서 실행 (api/menus.json 이 있는 폴더)
uv run python -m http.server 8000
# uv = 파이썬 설치·실행 관리 도구, uv run = uv 가 관리하는 파이썬으로 실행
# -m http.server = 파이썬 기본 웹 서버 모듈 실행 (-m = module)
# 8000 = 포트 번호 → http://localhost:8000 으로 현재 폴더 파일 열림
# 종료 : Ctrl+C
```
```
포트 : 1024 이상, 사용 중이 아닌 번호면 자유 (3000, 5000, 5173, 8000, 8080 등)
http.server 는 http 만 지원 (https 는 인증서 필요)
HTTP = HyperText Transfer Protocol, HTTPS = HTTP Secure (암호화)
```

- 서버 로그 읽기
```
Serving HTTP on :: port 8000         = 8000번 포트에서 서버 실행 중
::1 - - [시간] "GET /api/menus.json HTTP/1.1" 200 -
::1   = 요청한 컴퓨터 = 내 컴퓨터 (localhost)
GET   = 가져오기 요청, /api/menus.json = 요청한 파일
200   = OK, 성공 (파일 보냄)
304   = Not Modified, 변경 없음 (브라우저에 저장된 것 사용)
같은 요청이 여러 번 = 새로고침 또는 개발 모드 StrictMode 가 useEffect 를 두 번 실행
```

- 서버 데이터 (kant-webserver/api/menus.json)
```json
[
  { "id": 1, "name": "아이스 아메리카노", "price": 5000, "category": "coffee" },
  { "id": 2, "name": "카페 모카", "price": 4000, "category": "coffee" },
  { "id": 3, "name": "아이스티", "price": 3000, "category": "tea" }
]
```
```
이제 화면 메뉴는 data.ts 가 아니라 menus.json → 메뉴 바꾸려면 menus.json 수정
```

- Vite proxy : /api 요청을 파이썬 서버로 대신 전달
```ts
// vite.config.ts
export default defineConfig({
  plugins: [react(), tailwindcss()],
  // server = npm run dev 개발 서버 설정
  server: {
    // proxy = 대리인, 요청을 대신 받아서 다른 서버로 전달
    proxy: {
      "/api": "http://127.0.0.1:8000", // /api 로 시작하는 요청 → 파이썬 서버로 (127.0.0.1 = localhost)
    },
  },
});
// 수정 후 개발 서버 재시작 필요 (q + Enter → npm run dev)
```
```
이유 : 화면(5173)과 데이터(8000)는 포트가 달라서 다른 출처(origin)로 취급
       → 브라우저가 CORS(Cross-Origin Resource Sharing) 규칙으로 막음
proxy 없이 : 브라우저 → 8000 직접 요청 → CORS 오류
proxy 사용 : 브라우저 → 5173(Vite) → 8000 대신 요청 → 정상
fetch("/api/menus.json") 처럼 주소 앞부분 생략 가능
```

- 라우팅 (routing) : 주소(URL)에 따라 보여줄 화면·데이터를 정하는 것 (route = 경로)
```
URL = Uniform Resource Locator, 웹 주소
proxy 의 "/api 는 파이썬 서버로" 도 일종의 라우팅
React 에서는 React Router 로 주소마다 다른 컴포넌트 연결 (새로고침 없이 화면 전환)
```

- 서버에서 메뉴 받아오기 + 로딩·오류 상태
```tsx
const [remoteMenus, setRemoteMenus] = useState<Menu[]>([]); // 서버 메뉴 (remote = 원격)
const [loading, setLoading] = useState(true);                // 로딩 중 여부, 처음엔 true
const [error, setError] = useState("");                      // 오류 메시지

// [] = 화면 처음 그려질 때 한 번만 실행
useEffect(() => {
  // useEffect 콜백에 async 직접 못 붙여서 안에 async 함수를 따로 만듦
  async function load() {
    try {
      // cache: "no-store" = 브라우저 저장본 쓰지 말고 항상 서버에서 새로 받기
      const res = await fetch("/api/menus.json", { cache: "no-store" });
      // res.ok = 상태 코드 200번대면 true, 아니면 에러 만들어서 catch 로 보냄
      if (!res.ok) throw new Error(`메뉴 요청 실패 (${res.status})`);
      const data: Menu[] = await res.json(); // 응답 JSON → 배열 (이것도 await)
      setRemoteMenus(data);
    } catch (e) {
      // instanceof = Error 로 만든 객체인지 확인
      setError(e instanceof Error ? e.message : "알 수 없는 오류");
    } finally {
      setLoading(false); // 성공·실패 상관없이 로딩 끝
    }
  }

  load(); // 만든 함수 실행 (이게 없으면 요청 안 함)
}, []);
```
```tsx
{loading && <p>불러오는 중 ...</p>}  {/* loading 이 true 일 때만 표시 */}
{error && <p>{error}</p>}             {/* error 에 글자가 있을 때만 표시 */}
```
```
전체 흐름
menus.json → 파이썬 서버(8000) → Vite proxy → fetch → res.json() → setRemoteMenus
→ filtered(검색) → filtered.map → MenuCard
파이썬 서버 안 켜면 → 오류 문구 표시, 메뉴 카드 0장
```

### 주의 : 자동 import

```tsx
import { userInfo } from "node:os"; // ❌ 자동완성이 멋대로 추가한 줄
// node:os = Node.js 전용 (os = Operating System) → 브라우저에서 쓰면 백지 화면
// 오류 : Module "node:os" has been externalized for browser compatibility
// document = 브라우저 전용 / node:os = Node.js 전용 → 서로 반대 환경에서 쓰면 오류
// 백지 화면이면 F12 → Console 빨간 오류부터 확인, 쓰지 않는 import 는 지우기
```

### 새로 쓴 Tailwind class

```
rounded-lg              = 모서리 둥글게 (lg = large), sm < md < lg < xl < 2xl < full
ml-2                    = 왼쪽 바깥 여백 (m = margin, l = left)
flex gap-2              = 가로로 나란히 + 요소 사이 간격 (gap = 틈)
flex-1                  = 남은 공간 채우기
min-w-0                 = 최소 너비 0 (flex 안에서 칸이 넘치지 않게)
text-center             = 글자 가운데 정렬 (input 은 입력값 + placeholder 모두)
placeholder:text-center = placeholder 만 가운데 정렬
border-stone-300        = 테두리 색
disabled:opacity-30     = 비활성화일 때 불투명도 30% (흐리게)
```




























