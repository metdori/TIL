# KANT DAY 30


## HTML & DOM
- DOM (Document Object Model) = HTML 읽어서 만든 요소들이 연결된 트리 모양 객체 (ex. document)
- DOM 요소(element) = HTML 안의 태그들을 읽어서 객체로 만든 것 (ex. menu, title, li)
- DOM 메서드(method) = 요소를 찾거나 조작하는 기능 (ex. querySelector, append, remove, classList)
- Ctrl + Shift + Y = Vscode Debug Console 창 단축키
---
`dom.html`
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>DOM 실습</title>
    <script src="dom.js" defer></script> <!-- defer = src 실행을 미루고 html 다 읽은 후 src 실행 -->
    <style> 
      .active {    /* class 값이 active 인 요소에 해당 스타일을 적용 (# = id, . = class) */
        color: blueviolet;
        font-weight: 700;
      }
    </style>
  </head>
  <body>
    <h1 id="title">DOM 연습</h1>
    <ul class="menu">
      <li class="item">홈</li>
      <li class="item">소개</li>
      <li class="item">연락처</li>
    </ul>
    <div id="box"></div>
  </body>
</html>
```
`dom.js`
```js
const title = document.querySelector("#title"); // id : #
const items = document.querySelectorAll(".item"); // class : .

console.log(title.textContent); //title 값의 텍스트 출력
console.log(items.length); // item 리스트의 길이 출력

// forEach = items의 각 요소를 임의의 값 item이라 정한 후 => 각각 텍스트로 출력
items.forEach((item) => console.log(item.textContent));

title.textContent = "제목 변경"; // 기존 html의 title값 덮어씌워짐
items[0].classList.add("active"); // add = items 리스트의 1번째 값에 active 붙임(이미 있어도 붙임)
items[1].classList.toggle("active"); // toggle = items 리스트의 2번째 값에 active 붙임(이미 있으면 제거)

console.log(items[1].classList.contains("active")); // contain = 해당 값 존재하는지 t/f 반환

const box = document.querySelector("#box"); // id=box 값을 box로 지정
box.textContent = "<b>굵게</b>"; // textContent = html 형식 텍스트 그대로 나옴
box.innerHTML = "<b><u>굵게</u></b>"; // innerHTML = html 형식 적용된 텍스트 나옴

const menu = document.querySelector(".menu");
const li = document.createElement("li"); // 새로운 li 라는 요소 생성 <li></li>
li.className = "item"; // li 요소에 class 속성 넣기 <li class="item"></li>
li.textContent = "블로그"; // li 요소에 텍스트 넣기 <li class="item">블로그</li>
menu.append(li); // append = menu(items 리스트) 맨 뒤에 li 추가, 맨 앞엔 prepend
items[2].remove(); // items 리스트에서 3번째값 삭제
```
---
`event.html`
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>이벤트 실습</title>
    <script src="event.js" defer></script>
    <!-- defer = 원래는 html 실행하다가
    js 만나면 바로 js 파일 실행하지만 defer 있으면 html 먼저 다 읽고 js 실행-->
  </head>
  <body>
    <!-- <span> = 줄바꿈이 없는 <div> -->
    <button id="like" type="button">좋아요</button><span id="count">0</span>
    <p>
        <!-- <textarea> = 여러 줄 입력칸, <input> = 1줄 / rows = 입력칸의 높이를 3줄 높이로 -->
      <textarea id="memo" maxlength="50" , rows="3"></textarea
      ><span id="len">0/50</span>
    </p>
        <!-- <form> 입력값을 묶어서 제출하는 상자 -->
    <form id="signup">
      <!-- required = 필수값, placeholder = 흐릿한 안내 문구 -->
      <input name="nickname" required placeholder="닉네임" />
      <!-- submit = form 제출, button = 아무것도 안 함, reset = form 안의 입력값을 삭제 -->
      <button type="submit">가입</button>
    </form>
    <!-- 아래 비워있는 문단을 msg 란 id 값으로 지정 -->
    <p id="msg"></p>
  </body>
</html>
```
`event.js`
```js
// DOM Element 연결
const like = document.querySelector("#like");
const count = document.querySelector("#count");

// 좋아요 누적 변수를 likes 로 설정
let likes = 0;

// 버튼 클릭 이벤트 선언 (event = click 했다는 정보를 담은 파라미터명 설정)
like.addEventListener("click", (event) => {
  likes += 1; // likes++; 이렇게도 가능
  // 출력
  count.textContent = likes; // count 요소의 텍스트를 likes 로 지정
  console.log(event.type, event.target.id); // event 파라미터의 type, id 추출 (click, like)
});

// 텍스트 변경 이벤트 선언
const memo = document.querySelector("#memo");
const len = document.querySelector("#len");

// 입력한 이벤트에 대한 정보를 e 파라미터로 지정, len 요소값을 input된 글자수/50 으로 지정
memo.addEventListener("input", (e) => {
  len.textContent = `${e.target.value.length}/50`;
});

// 새로고침 막기
const signup = document.querySelector("#signup");
const msg = document.querySelector("#msg");

// 스코프 때문에 event 겹쳐도 됨. 원래 submit 하면 페이지 새로고침 됨
signup.addEventListener("submit", (event) => {
  event.preventDefault(); // preventDefault = 기본동작 막기 (새로고침 막기)

  // new FormData(signup) = 폼 입력값을 name 기준으로 모은 상자를 새로 만듦 [nickname, 입력값]
  // Object.fromEntries = [키, 값] 쌍을 일반 객체로 변환 → { nickname: 입력값 }
  const data = Object.fromEntries(new FormData(signup));
  msg.textContent = `${data.nickname}님 환영합니다!`;

  // 폼 태그 초기화
  signup.reset();
});
```
`try.js`
```js
// 예외처리 : 에러가 나도 프로그램이 멈추지 않게 처리
// try = 실행해볼 코드, catch = 에러 났을 때 실행, finally = 성공/실패 상관없이 마지막에 항상 실행

function parseUser(text) {
  try {
    return JSON.parse(text); // JSON(JavaScript Object Notation) 문자열 -> JS 객체로 변환
  } catch (error) {
    // error = 발생한 에러 정보를 담은 파라미터명
    console.log("읽기 실패", error.name); // error.name = 에러 종류 (SyntaxError = 문법 오류)
    return null; // 실패하면 null 반환
  } finally {
    console.log("JSON 파싱 작업 종료"); // return 이 있어도 finally 는 실행됨
  }
}

console.log(parseUser('{"name": "김칸트"}')); // 성공 → JSON 파싱 작업 종료, { name: '김칸트' }
console.log(parseUser('{ name : "홍길동"}')); // 키에 큰따옴표 없어서 실패 → 읽기 실패 SyntaxError, JSON 파싱 작업 종료, null

console.clear(); // 콘솔 화면 지우기 (위 출력 결과가 지워짐)

// Error Raise : 에러를 직접 만들어서 발생시키기
// 출금 (잔액, 출금요청금액)
function withdraw(balance, amount) {
  // 출금요청금액이 잔액보다 큰 경우
  if (amount > balance)
    throw new Error(`잔액이 부족합니다. (잔액: ${balance}원)`);
  // throw = 에러를 발생시키고 함수 실행을 즉시 멈춤
  // new Error(메시지) = 에러 객체를 새로 만듦, 메시지는 error.message 에 저장됨
}

try {
  withdraw(10000, 20000); // 20000 > 10000 이라서 에러 발생 → 바로 catch 로 이동
} catch (error) {
  console.log("실패", error.message); // 실패 잔액이 부족합니다. (잔액: 10000원)
}

console.clear();

// 스프레드 (...) : 배열이나 객체를 펼쳐서 넣기
const nums = [1, 2, 3];

const total = [...nums, 4, 5]; // nums 를 펼쳐서 1, 2, 3, 4, 5 로 새 배열 생성

console.log(total); // (5) [1, 2, 3, 4, 5] , (5) = 크롬 콘솔이 표시하는 배열의 길이

// 객체 스프레드
const settings = { theme: "dark", fontSize: 16 };
const globalSettings = { ...settings, fontFamily: "nanum gothic" }; // settings 를 펼치고 fontFamily 추가

console.log(globalSettings); // { theme: 'dark', fontSize: 16, fontFamily: 'nanum gothic' }
// 같은 키가 있으면 뒤에 쓴 값으로 덮어씀 ex) { ...settings, theme: "light" } → theme: 'light'

// ?. 옵셔널 체이닝 (Optional Chaining) : 없는 값에 접근해도 에러 대신 undefined
const user = { name: "김칸트", age: 23, level: 10 };
console.log(user.profile?.image); // profile 이 없으니까 undefined (?. 없으면 에러)
// console.log(user.getLevel()); // getLevel 함수가 없어서 에러 생김
console.log(user.getLevel?.()); // 함수가 있을 때만 실행, 없으면 undefined (에러 안 생김)

// ?? 널 병합 연산자
// A ?? B; // A 가 null 또는 undefined 면 B, 아니면 A

console.log(user.level ?? 50); // level 이 있으니까 기존 level 값 10 출력
console.log(user.nickname ?? "익명사용자"); // nickname 이 없어서 undefined 니까 익명사용자 출력
```
`async.js`
```js
// 동기 vs 비동기
// 동기 = 코드를 위에서부터 하나씩 끝날 때까지 기다리며 실행
// 비동기 = 오래 걸리는 작업은 맡겨두고, 기다리지 않고 다음 코드 먼저 실행

console.log("1. 시작");
// setTimeout(실행할 함수, 시간) = 정해진 시간 뒤에 함수 실행 (Web API = 브라우저가 제공하는 기능, API = Application Programming Interface)
setTimeout(() => console.log("3. 타이머 (1000ms)"), 1000); // ms = millisecond, 1000ms = 1초
console.log("2. 종료");
// 출력 순서 : 1. 시작 → 2. 종료 → (1초 뒤) 3. 타이머 → 타이머를 기다리지 않고 다음 줄 먼저 실행

// Promise : 비동기로 실행된 작업이 끝난 후에 그 결과를 돌려주는 역할 (promise = 약속)
// Promise 상태 3가지 : pending(대기중), fulfilled(성공), rejected(실패)
// resolve = 성공했을 때 호출하는 함수, reject = 실패했을 때 호출하는 함수

// resolve (성공)
const success = new Promise((resolve, reject) => {
  // 비동기 로직처리 (시간이 많이 소모되는 작업 ex. 서버에 1년치 데이터 요청)
  setTimeout(() => resolve("성공"), 1000); // 1초 뒤 성공 처리, "성공" 이 결과값
});

console.log("Promise 생성:", success); // pending : 아직 1초 안 지나서 대기중

// then = Promise 가 성공(resolve)하면 실행되는 콜백, result = resolve 에 넣은 값
success.then((result) => {
  console.log("성공한 후 처리: ", result); // 성공한 후 처리: 성공
  console.log("Promise의 상태: ", success); // fulfilled : 작업완료
});

// reject (실패)
const success = new Promise((resolve, reject) => {
  setTimeout(() => reject("작업실패"), 1000); // 1초 뒤 실패 처리, "작업실패" 가 에러값
});

console.log("Promise 생성:", success); // pending : 대기중

success
  .then((result) => {
    // 실패했으니까 then 은 실행 안 됨
    console.log("성공한 후 처리: ", result);
  })
  // catch = Promise 가 실패(reject)하면 실행되는 콜백, error = reject 에 넣은 값
  .catch((error) => {
    console.log("작업실패 후 처리: ", error); // 작업실패 후 처리: 작업실패
    console.log("Promise 상태: ", success); // rejected : 실패
  })
  // finally = 성공/실패 상관없이 마지막에 항상 실행 (try catch finally 와 같은 역할)
  .finally(() => console.log("비동기 처리 완료"));

// async / await : Promise 를 then 없이 동기 코드처럼 읽기 쉽게 쓰는 방법

// async 함수 = 항상 Promise 를 반환하는 함수
async function getScore() {
  return 100; // 100 을 그냥 반환하는 게 아니라 Promise 에 담아서 반환
}

const result = getScore();
console.log(result); // 100 이 아니라 Promise {100} 출력
getScore().then((score) => console.log(score)); // 값을 꺼내려면 then 사용 → 100

/*
   async function 함수명() {
   await 실행로직(); // 시간이 많이 소모되는 로직 (비동기 방식)
   }
   await = Promise 가 끝날 때까지 기다렸다가 결과값을 꺼냄, async 함수 안에서만 사용 가능
 */

async function main() {
  // fetch(주소) = 서버에 데이터 요청, Promise 를 반환
  // await = 응답이 올 때까지 이 함수의 실행을 기다린다
  const response = await fetch("https://jsonplaceholder.typicode.com/users/1");
  // HTTP(HyperText Transfer Protocol) 상태 코드 출력
  // 200 성공, 201 새로 만들기 성공, 400 요청 잘못됨, 401 로그인 필요, 403 권한 없음, 404 데이터 없음, 500 서버 오류
  console.log(response.status); // 200
  const user = await response.json(); // 응답 내용을 JSON(JavaScript Object Notation) -> JS 객체로 변환 (이것도 Promise 라서 await)
  console.log(user.name); // Leanne Graham (테스트용 가짜 데이터의 1번 사용자 이름)
}

// 비동기 호출 (main 이 기다리는 동안 다른 코드는 계속 실행됨)
main();
```

























