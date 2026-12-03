# KANT DAY 28

- Javascript : HTML 웹브라우저에서 실행하는 유일한 프로그램 언어
- Google V8 엔진 - 실행속도, 최적화 / Web Browser
- Node.js / V8 - 로컬환경 실행모듈
- Ajax
- ES2015(ES6)


# HTML
## Java Script
- `<button onclick="alert('s')">헬로</button>` = onclick 에서 'on' = '~할 때' 의미, '' 말고 ``도 가능
- `<script src="main.js" defer></script>` = 보통 <head> 안에 적음, src = source, defer = html 실행 이후 스크립트 <script> 실행
- `<script>...</script>` = JavaScript 코드를 적는 태그, // = 주석, # = 아이디값을 의미
- `const btn = document.querySelector("#btn");` = const(상수) 바꿀 수 없는 변수, document 현재 문서, querySelector = 해당 요소 찾는 메서드
  "#btn" = id="btn"인 요소, ".box" = class="box"인 요소, "p" = 첫 번째 <p>
- `btn.addEventListener("click", () => {alert("클릭");});` = addEventListener 조건문, () = 함수가 받을 입력값 자리
- `var age = 30;` = 현재는 사용하지 않는 변수 선언 variable
- `let score = 80;` = 변수 선언
- `const name = "김칸트";` = 상수 선언 constant
- `console.log(typeof 20);` = 종류 조회 연산자 number, string, boolean, 미지정 = undefined, null = object (버그), 10n = bigint (n = bigint), [] = object, {} = object
- `console.log(`강좌: ${course}, ${week}주`);` = 자바 스크립트 버전의 f-string
- `course.length` = course 라는 변수의 길이
- `course.toUpperCase()` = course 라는 변수의 대문자 버전
- `course.toLowerCase()` = course 라는 변수의 소문자 버전
- `course.includes("Basic")` = course 라는 변수의 Basic 문자열 포함 여부 -> true, false
- `console.log("3" + 4)` = "" 때문에 문자열 그대로 더함 -> 34
- `console.log("3" * 4)` = "" 있어도 문자열을 자동으로 숫자로 바꿈 -> 12
- `console.log(Number("사과") * 4)` = 없는 값을 숫자로 바꾸려고 하면 실패 -> NaN (Not a Number)
- `console.log(1 == "1")` = "" 있어도 문자열을 자동으로 숫자로 바꿈 -> true
- `console.log(1 === "1")` = 등호 === 3개 있으면 자료형까지 비교 -> false
- `console.log(0 == false)` = false = 0 취급, true = 1 취급 -> true
- `console.log(10 % 3)` = % = 나머지값 출력 -> 1, * = 곱셈, / = 나눗셈, ** = 거듭제곱
- `console.log(10 / 0)` = 무한대 출력 -> Infinity
---
```js
const score2 = 87;

let grade;

if (score2 >= 90) {
  grade = "A";
} else if (score2 >= 80) {
  grade = "B";
} else {
  grade = "C";
}
console.log(`${score2}점은 ${grade}등급`);
```
- if 조건문
```js
switch (day) {
  case "토":
  case "일":
    console.log("주말");
    break;
  default:
    console.log("평일");
}
```
- switch 조건문 = if 조건문과 비슷하지만 case 로 여러 경우와 비교 가능, else 대신 default

```js
const age2 = 18;

const label = age2 >= 20 ? "성인" : "미성년";
console.log(label);
```
- 삼항 연산자 = 조건 참이면 ? 뒤에 값, 거짓이면 : 뒤에 값을 선택
```js
const isMember = true,
  hasCoupon = false;

console.log(isMember && hasCoupon); // AND 조건 false
console.log(isMember || hasCoupon); // OR 조건 true
console.log(!isMember); // Not true = false
```
- 논리 연산자 = 여러 조건을 합치거나 참, 거짓을 뒤집는 기호. && = AND, || = OR, ! = NOT
```js
for (초기 시작값; 종료조건; 증감) {
      반복 로직
}
```
- 반복문
```js
const fruits = ["사과", "바나나", "귤"];
for (const fruit of fruits) {
  console.log(fruit);
}
```
- 배열에서 하나씩 꺼내는 for of 반복문
```js
let a = 1;
// a++; // a = a + 1;
// ++a; // a = a + 1;
console.log(a++); // 1
console.log(a); // 2

let b = 1;
console.log(++b); // 2
console.log(b); // 2
```
- a++ = 후위 증가, 나중에 증가 / ++a = 전위 증가, 먼저 증가 ( a--, --a 도 가능)















