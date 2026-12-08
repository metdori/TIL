# KANT DAY 32

### 배열 메서드 : map, reduce

- map : 배열의 요소를 하나씩 꺼내서 바꾼 값으로 새 배열 생성 (원본 배열은 그대로)
```ts
// practice.ts
const nums: number[] = [1, 2, 3];
const double: number[] = nums.map((n) => n * 2); // [2, 4, 6]
// n = map 이 요소를 하나씩 넣어주는 파라미터 (1 → 2 → 3)
```

- 객체 배열에서 원하는 값만 꺼내기
```ts
const drinks = [
  { name: "아메리카노", price: 3000 },
  { name: "레몬티", price: 4000 },
];

// drink = 하나씩 꺼낸 객체 (drinks 는 배열 전체, drink 는 그중 하나)
const names: string[] = drinks.map((drink) => drink.name);
// ["아메리카노", "레몬티"]

const labels: string[] = drinks.map((drink) => `${drink.name} ${drink.price}원`);
// ["아메리카노 3000원", "레몬티 4000원"]
```
```
forEach = 하나씩 꺼내서 실행만 함, 반환값 없음
map     = 하나씩 꺼내서 return 한 값들을 모아 새 배열로 반환
```

- reduce : 배열을 값 하나로 줄이기 (합계 등)
```ts
const scores = [10, 20, 30];

// reduce((누적값, 현재요소) => 다음 누적값, 시작값)
const scoreSum = scores.reduce((sum, score) => sum + score, 0);
// sum : 0 → 10 → 30 → 60
// 0 = sum 의 시작값, 생략하면 빈 배열에서 오류 / 객체 배열에서 잘못된 결과
```

### 스프레드로 객체 값 일부만 바꾸기

- 같은 키가 있으면 뒤에 쓴 값으로 덮어씀
```ts
const item = { a: 1, b: 2 };

{ ...item }        // { a: 1, b: 2 } (복사)
{ ...item, b: 3 }  // { a: 1, b: 2, b: 3 } → b 가 겹치니까 뒤의 3 으로 덮어씀 → { a: 1, b: 3 }
```

- 장바구니에서 수량만 바꿀 때 사용
```ts
const cartItem = { menu: 아메리카노, quantity: 1 };

{ ...cartItem, quantity: 2 }
// { menu: 아메리카노, quantity: 1, quantity: 2 } → { menu: 아메리카노, quantity: 2 }
// 원래 객체는 그대로 두고, 수량만 바뀐 새 객체를 만듦
```

### export default / export 가져오는 방법 차이

```tsx
// App.tsx
import { menus } from "./data";       // export const menus → 중괄호로 이름 그대로 가져오기
import MenuCard from "./MenuCard";    // export default → 중괄호 없이 가져오기 (파일당 하나)
import type { CartItem, Menu } from "./types"; // 타입만 가져오기
import { useState } from "react";     // React 가 제공하는 기능 가져오기
```
```
export const 이름    → import { 이름 } from "파일"   (여러 개 내보낼 수 있음)
export default 이름  → import 아무이름 from "파일"    (파일당 하나만)
```

### props (properties) : 컴포넌트끼리 값 주고받기

- props : 부모 컴포넌트가 자식 컴포넌트에게 넘겨주는 값, HTML 속성처럼 전달
```tsx
// App.tsx (부모)
<MenuCard menu={menu} onAdd={addMenu} />
// menu  = 메뉴 정보 객체 전달
// onAdd = 함수(addMenu) 자체를 전달 (괄호 없이 → 콜백 함수처럼 넘김)
```

- 자식 쪽에서 받을 props 의 모양(타입) 정하기
```tsx
// MenuCard.tsx (자식)
type Props = {
  menu: Menu;                  // Menu 타입 객체
  onAdd: (menu: Menu) => void; // 함수 타입 : Menu 를 받고, 반환값 없음
};
// void = 반환값이 없다는 뜻 (return 이 없는 함수)
```

- props 받기 : 구조 분해로 바로 꺼내기
```tsx
// { menu, onAdd } = props 객체에서 menu, onAdd 를 바로 꺼내 변수로 사용
export default function MenuCard({ menu, onAdd }: Props) {
  return <h2>{menu.name}</h2>;
}

// 위와 같은 코드 (구조 분해 안 쓴 버전)
export default function MenuCard(props: Props) {
  return <h2>{props.menu.name}</h2>;
}
```
```
어제 : const name = "아메리카노" 로 이름을 컴포넌트 안에 고정 → 카드가 전부 아메리카노
오늘 : menu 를 props 로 받음 → 받은 메뉴마다 다른 카드가 그려짐
```

### onClick : 클릭 이벤트

- onClick : 클릭하면 실행할 함수 등록 (addEventListener("click") 와 같은 역할)
```tsx
// MenuCard.tsx
<button onClick={() => onAdd(menu)}>담기</button>
// 클릭하면 부모에게 받은 onAdd 를 이 카드의 menu 와 함께 호출
```

- 화살표 함수로 감싸는 이유
```tsx
onClick={() => onAdd(menu)}  // ✅ 클릭했을 때 실행
onClick={onAdd(menu)}        // ❌ 화면 그리자마자 바로 실행되고, 클릭해도 동작 안 함
// 콜백 배울 때 actionFunc vs actionFunc() 차이와 같음
// 괄호 () 가 붙으면 그 자리에서 바로 실행됨
```

### JSX 안에서 쓰는 문법

- {값} : JS 값 출력
```tsx
<h2>{menu.name}</h2>                          {/* 아메리카노 */}
<p>{menu.price.toLocaleString()}원</p>        {/* 3,000원 */}
```

- 삼항 연산자 : 조건에 따라 다른 값 출력
```tsx
{menu.category === "coffee" ? "☕️" : "🍵"}
// 조건 ? 참일 때 : 거짓일 때 → coffee 면 ☕️, 아니면 🍵
```

- && : 앞 조건이 true 일 때만 뒤의 태그 출력
```tsx
{cart.length === 0 && <p>장바구니가 비어있습니다.</p>}
// 장바구니가 비었을 때만 안내문구 출력, 하나라도 담기면 안 보임
```

- map 으로 태그 / 컴포넌트 여러 개 그리기
```tsx
{menus.map((menu) => (
  <MenuCard key={menu.id} menu={menu} onAdd={addMenu} />
))}
// 메뉴 3개 → MenuCard 3개
// <MenuCard key=1 menu=아메리카노 />
// <MenuCard key=2 menu=카페라떼 />
// <MenuCard key=3 menu=레몬티 />

{cart.map((item) => (
  <p key={item.menu.id}>{item.menu.name} x {item.quantity}</p>
))}
// 장바구니 항목마다 "아메리카노 x 2" 한 줄씩

// key = 목록의 각 항목을 구분하는 고유값, map 으로 그릴 때 꼭 필요 (보통 id 사용)
```

### useState : 화면에 반영되는 값 저장

- useState : 값이 바뀌면 화면이 자동으로 다시 그려지는 변수 (React Hook)
```tsx
// const [현재값, 바꾸는함수] = useState<타입>(초기값);
const [cart, setCart] = useState<CartItem[]>([]);
// cart    = 지금 장바구니 (처음엔 빈 배열 [])
// setCart = 장바구니를 바꾸는 함수
// <CartItem[]> = cart 에 들어갈 값의 타입 (CartItem 배열)
```

- 반드시 set 함수로 "새 값"을 넣어야 화면이 바뀜
```tsx
cart.push(...)         // ❌ 기존 배열을 직접 수정 → React 가 바뀐 걸 몰라서 화면 그대로
setCart(새 배열)        // ✅ 새 배열을 넣어야 React 가 바뀐 걸 알고 다시 그림
```
```
일반 변수 let total = 0 → 값이 바뀌어도 화면 그대로
useState 의 cart        → setCart 로 바꾸면 화면 자동 업데이트
```

- prev : 바꾸기 직전 값
```tsx
setCart((prev) => {
  // prev = 지금 cart 값 (React 가 넣어줌)
  return 새 배열; // return 한 값이 새 cart 가 됨
});
```

### 장바구니 담기 (addMenu)

- 동작 : 이미 담긴 메뉴면 수량 +1, 처음 담는 메뉴면 새로 추가

- for...of 방식 (오늘 직접 작성한 버전)
```tsx
function addMenu(menu: Menu) {
  setCart((prev) => {
    const next: CartItem[] = []; // 결과를 담을 새 배열 (prev 는 건드리지 않음)
    let found = false;           // 이미 담긴 메뉴인지 표시

    for (const item of prev) {
      if (item.menu.id === menu.id) {
        // 같은 메뉴 → 수량 +1 한 새 객체로 옮김
        next.push({ menu: item.menu, quantity: item.quantity + 1 });
        found = true;
      } else {
        // 다른 메뉴 → 그대로 옮김
        next.push(item);
      }
    }

    // !found = found 가 false 면 → 끝까지 찾았는데 없음 → 새로 추가
    if (!found) {
      next.push({ menu: menu, quantity: 1 });
    }

    return next;
  });
}
```

- some + map + 스프레드 방식 (같은 동작, 짧은 버전)
```tsx
function addMenu(menu: Menu) {
  setCart((prev) => {
    // some = 조건에 맞는 요소가 하나라도 있으면 true
    const exists = prev.some((item) => item.menu.id === menu.id);

    if (exists) {
      // 같은 메뉴만 수량 +1, 나머지는 그대로 → 새 배열
      return prev.map((item) =>
        item.menu.id === menu.id ? { ...item, quantity: item.quantity + 1 } : item,
      );
    }

    // 기존 항목 펼치고 맨 뒤에 새 항목 추가
    return [...prev, { menu, quantity: 1 }];
    // { menu } = { menu: menu } 줄인 표현 (키 이름과 변수 이름이 같을 때)
  });
}
```

### 합계 금액 계산

```tsx
// for 문 방식
let total: number = 0;
for (let i: number = 0; i < cart.length; i++) {
  const item: CartItem = cart[i];
  total = total + item.menu.price * item.quantity; // 가격 × 수량 누적
}

// reduce 방식 (결과 같음)
const total = cart.reduce((sum, item) => sum + item.menu.price * item.quantity, 0);
```
```
total 은 useState 가 아닌 일반 변수지만, cart 가 바뀔 때마다 App 이 다시 실행되면서 새로 계산됨
```

### 전체 흐름

```
1. App 이 menus 를 map 으로 돌려 MenuCard 3개를 그림 (menu, onAdd 를 props 로 전달)
2. 담기 클릭 → MenuCard 가 onAdd(menu) 호출 → 실제로는 App 의 addMenu(menu) 실행
3. addMenu 가 setCart 로 새 장바구니 배열을 넣음
4. cart 가 바뀌었으니 App 이 다시 실행됨 → total 다시 계산, 장바구니 목록 다시 그림
```
```
자식(MenuCard)은 장바구니를 직접 바꾸지 않고 "이 메뉴 담아줘" 라고 부모에게 알리기만 함
장바구니(cart)를 가진 부모(App)가 직접 바꿈
```

### 새로 쓴 Tailwind class

```
min-h-screen            = 최소 높이를 화면 전체 높이로 (min-h = min-height)
px-6, py-5              = 좌우 여백, 위아래 여백 (x = 가로, y = 세로)
pt-4                    = 위쪽 안쪽 여백 (t = top)
mx-auto                 = 좌우 바깥 여백 자동 → 가운데 정렬
max-w-5xl               = 최대 너비 제한 (max-w = max-width)
grid                    = 그리드(격자) 배치 사용
gap-4, gap-6            = 그리드 칸 사이 간격
sm:grid-cols-2          = 화면 너비 640px 이상(sm = small)일 때 2칸
lg:grid-cols-3          = 화면 너비 1024px 이상(lg = large)일 때 3칸
lg:col-span-2           = lg 화면에서 2칸 차지
h-fit                   = 높이를 내용만큼만 (h = height)
tracking-widest         = 글자 간격 가장 넓게
text-sm, text-lg, text-2xl = 글자 크기 (sm < lg < 2xl)
border-t                = 위쪽 테두리 선
cursor-pointer          = 마우스 올리면 손가락 모양
```
