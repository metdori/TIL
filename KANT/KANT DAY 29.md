# KANT DAY 29

## HTML
- 템플릿 리터럴 안에 삼항 연산자 같은 연산자 작성 가능
```js
console.log(`${course} ${d}반 - ${isMember ? "회원" : "비회원"} -> 월 수강료 ${baseFee}원`);
```
- 호이스팅(Hoisting) = 코드 실행 전, 변수 선언부분을 먼저 처리하는 동작, 선언만 먼저하고 할당은 남음
```js
console.log(a);
var a = "전역변수";
```
- 출력 시 undefined 나옴. var = 호이스팅 가능, 선언이 먼저 처리되면 undefined
```js
var a;            // 1. 선언만 먼저 처리되고, undefined로 초기화됨
console.log(a);   // 2. 값이 아직 없으니 undefined
a = "전역변수";    // 3. 할당은 원래 자리에서 실행됨
```
- 출력 시 ReferenceError 나옴. let / const = 호이스팅 가능, 선언이 먼저 처리되면 ReferenceError
```js
console.log(bb);
let bb = 20;
```
- 출력 시 함수 전체가 호이스팅 가능, 정상 실행됨
```js
getData();
function getData() {
    console.log("Data...");
}
```
- 화살표 함수 (Arrow Function) / function 대신 =>
```js
// 일반 함수 선언문
function add(a, b) {
  return a + b;
}

// 화살표 함수
const add = (a, b) => {
  return a + b;
};

// 본문이 한 줄이면 중괄호와 return 생략 가능
const add = (a, b) => a + b;

// 파라미터가 하나면 괄호도 생략 가능
const double = x => x * 2;
```
```js
const mul = (a, b) => a * b;
console.log("화살표 함수: ", mul(5, 5));
```
- return = 반환해주고 그 자리에서 함수를 끝내므로 이후 명령어 실행 X
```js
// 함수 Function

// function 함수명(파라메터명, ....) {
// return 반환값;
// }
```
- 스코프 (scope) 변수가 유효한 범위
```js
function getWeatherData() {
    const b = "오늘 날씨";
    console.log(b);        // 가능
    if (true) {
        console.log(b);    // 가능: 안쪽 블록은 바깥 변수를 볼 수 있음
    }
}
console.log(b);            // 불가능: ReferenceError: b is not defined
```
- 함수 파라미터
```js
function add(a, b) {
    let sum = a + b;
    return sum; // return a + b;
}

let result = add(10, 20);
console.log(result); // 30

console.log(add(5, 2)); // 7
```
- 파라미터 기본값 설정
```js
function login(userId = "방문자") {
    console.log(userId, "로그인 성공했습니다.");
}
login("zack");
login(); // 파라메터값 없으면 기본값(방문자)으로 적용
```
- 널(null) 병합 연산자 = ?? 왼쪽 값이 null 이면 오른쪽 값이 출력
```js
function divide(a, b) {
    if (b === 0) return null;
    return a / b;
}
console.log(divide(10, 0) ?? "0으로 나눌 수 없습니다."); // 값이 null 이므로 오른쪽 값 출력
```
- 콜백 함수 (Callback Function) 함수를 파라미터로 전달
```js
function repeat(time, action) {                     // repeat 함수 정의
    for (let i = 0; i < time; i++) {
        action(i); // i 값을 action 파라미터로 전달
    }
}

repeat(5, (n) => console.log(`${n}번째 실행`));      // repeat 함수 실행, 0~4번째 실행 출력

function actionFunc(n) {                            // actionFunc 함수로 n 값 정의
    console.log(`${n}번째 실행`);
}

repeat(10, actionFunc);                             // 똑같이 결과가 나옴, 0~9번째 실행 출력
actionFunc(10);                                     // 10번째 실행만 출력
```
### 배열 메서드 (Array Method)
- 배열 선언
```js
const fruits = ["사과", "바나나"];
console.log(fruits); // ['사과', '바나나']
// const로 선언해도 배열 내용(요소)은 추가/삭제 가능, 변수에 다른 배열을 다시 대입하는 것만 불가
```

- push / unshift : 배열에 값 추가
```js
fruits.push("포도"); // push = 배열 맨 뒤에 추가
console.log(fruits); // ['사과', '바나나', '포도']

fruits.unshift("딸기"); // unshift = 배열 맨 앞에 추가
console.log(fruits); // ['딸기', '사과', '바나나', '포도']
```

- length / 인덱스 접근 / at()
```js
console.log(fruits.length); // 4 (배열 길이)
console.log(fruits[2]);     // 바나나 (인덱스는 0부터 시작)
console.log(fruits.at(-1)); // 포도 (음수는 뒤에서부터, -1 = 마지막 요소)
console.log(fruits[-1]);    // undefined ([]에는 음수 인덱스 사용 불가, 뒤에서 찾을 땐 at() 사용)
```

- indexOf("검색할값") : 값의 위치(인덱스) 찾기, 없는 경우 -1 리턴
```js
console.log(fruits.indexOf("사과")); // 1 (두 번째 자리라서 인덱스 1)
console.log(fruits.indexOf("망고")); // -1 (없는 값)
```

- includes("검색할값") : 포함 여부를 true / false로 리턴
```js
console.log(fruits.includes("포도")); // true
console.log(fruits.includes("망고")); // false
```

- slice(from, to) : from부터 to-1까지 잘라서 새로운 배열로 리턴 (원본 배열은 그대로)
```js
const copyArray = fruits.slice(1, 3); // 인덱스 1~2 (3은 포함 X)
console.log(copyArray); // ['사과', '바나나']
console.log(fruits);    // ['딸기', '사과', '바나나', '포도'] (원본 유지)
```
### 객체(Object)와 JSON

- 객체 선언 : { 키: 값 } 형태로 여러 데이터를 하나로 묶음
```js
const user = {
    name: "김민재",
    age: "30",
    skills: ["HTML", "Javascript", "DB"] // 값으로 배열도 넣을 수 있음
};
```

- 객체 값 접근 : 객체.키
```js
console.log(user.name, user.age, user.skills[0]); // 김민재 30 HTML
```

- JSON.stringify(객체) : 객체 => JSON 문자열로 변환 (직렬화, Serialize)
```js
const jsonStr = JSON.stringify(user);
console.log(jsonStr); // {"name":"김민재","age":"30","skills":["HTML","Javascript","DB"]}
// 데이터를 서버로 보내거나 저장할 때 문자열로 바꿔서 사용
```

- JSON.parse(문자열) : JSON 문자열 => 객체로 변환 (역직렬화, Deserialize)
```js
const backObj = JSON.parse(jsonStr);
console.log(backObj.name, backObj.age, backObj.skills[1]); // 김민재 30 Javascript
// 다시 객체가 되었으므로 .키 로 접근 가능
```

- 객체 속성 추가 / 수정 / 삭제
```js
user.email = "mykmj@aaa.com"; // 없는 키에 값을 넣으면 추가
user.age = 28;                // 있는 키에 값을 넣으면 수정
delete user.email;            // delete 객체.키 로 삭제
```

- 객체 안의 배열 속성에 값 추가
```js
user.skills.push("TS"); // user.skills가 배열이므로 배열 메서드 사용 가능
console.log(user.skills); // ['HTML', 'Javascript', 'DB', 'TS']
```

### 객체 배열과 for...of 반복문

- 객체 배열 : 배열 안에 객체를 여러 개 넣어 목록 데이터를 관리
```js
const products = [
    { name: "키보드", price: 3000, stock: 3 },
    { name: "마우스", price: 5000, stock: 0 },
    { name: "모니터", price: 12000, stock: 10 },
];
```

- for...of : 배열의 요소를 처음부터 하나씩 꺼내서 반복
```js
let total = 0;
const soldOut = [];

for (const p of products) {             // p에 객체가 하나씩 들어옴
    total += p.price * p.stock;         // 가격 × 재고를 total에 누적
    if (p.stock === 0) soldOut.push(p.name); // 재고 0이면 품절 목록에 이름 추가
}

// toLocaleString() : 현재 환경의 형식에 맞춰 문자열로 변환 (숫자에 천 단위 콤마)

console.log(`재고 금액 합계: ${total.toLocaleString()}원`); // 재고 금액 합계: 129,000원
console.log(`품절 상품: ${soldOut}`);                       // 품절 상품: 마우스
```
---
### Claude Code 설치 (터미널)

- Claude Code : 터미널에서 `claude` 명령어로 실행하는 AI 코딩 도구
```
프로젝트 폴더의 코드를 읽고, 수정하고, 명령어를 실행할 수 있음
사용하려면 Pro, Max 등 유료 플랜 또는 Console 계정 필요 (무료 플랜 불가)
```

- 설치 : 운영체제에 맞는 명령어를 터미널에 붙여넣고 실행
```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell (프롬프트 앞에 PS C:\ 가 보이는 창)
irm https://claude.ai/install.ps1 | iex

# Windows CMD (PS 없이 C:\ 만 보이는 창)
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

# 설치 중에는 진행 표시가 안 나오므로 끝날 때까지 기다리기
# Windows는 Git for Windows 설치 권장 (Claude Code가 Bash 명령어 사용 가능)
```

- 설치 확인 : 새 터미널 창을 열고 버전 확인
```bash
claude --version  # 버전 번호가 나오면 설치 성공
# 'claude'를 찾을 수 없다는 에러 → PATH 문제, 터미널을 새로 열어서 다시 확인
```

- 실행 및 로그인 : 작업할 프로젝트 폴더에서 실행
```bash
claude  # 처음 실행 시 브라우저가 열리고 로그인 진행
```

### Claude Code for VS Code (확장 프로그램)

- VS Code 안에서 Claude Code를 그래픽 화면(채팅 패널)으로 사용하게 해주는 공식 확장 프로그램
```
할 수 있는 것
- Claude가 세운 작업 계획을 수락 전에 검토/수정
- @파일명 으로 특정 파일 지정해서 질문
- 파일 수정 전/후를 나란히 비교(diff)해서 보고 수락/거절
- 대화 기록 확인, 여러 대화를 탭으로 열기
```

- 터미널 설치와 확장 설치를 둘 다 하는 이유
```
확장 프로그램 채팅 패널은 자체 Claude Code를 포함하고 있음
하지만 터미널에 claude를 직접 입력해서 쓰려면 터미널 설치가 따로 필요
```

### Vscode Setting : Claude Code: Use Terminal 체크

- Use Terminal : Claude Code를 어떤 화면으로 열지 정하는 설정
```
체크 해제 (기본값) → 그래픽 채팅 패널로 열림
체크               → 터미널 모드(CLI 화면)로 열림
```

- 체크하는 이유
```
VS Code 안에서도 터미널에서 쓰는 Claude Code와 같은 화면, 같은 사용법으로 쓰기 위해
터미널 방식으로 익혀두면 VS Code 밖 다른 환경에서도 똑같이 사용 가능
```

### JSON과 XML

- 공통점 : 데이터를 정해진 형식의 문자열로 저장하거나 주고받기 위한 데이터 형식
```
프로그램끼리 데이터를 교환할 때 사용 (서버 ↔ 브라우저, 설정 파일 등)
```

- JSON (JavaScript Object Notation) : 자바스크립트 객체와 비슷한 { "키": 값 } 형태
```json
{
    "name": "김민재",
    "age": 30,
    "skills": ["HTML", "Javascript", "DB"]
}
```
```
키는 반드시 큰따옴표 " " 로 감싸야 함
짧고 읽기 쉬워서 현재 웹에서 가장 많이 사용
자바스크립트에서는 JSON.stringify(), JSON.parse() 로 객체와 서로 변환
```

- XML (eXtensible Markup Language) : HTML처럼 <태그>값</태그> 형태
```xml
<user>
    <name>김민재</name>
    <age>30</age>
    <skills>
        <skill>HTML</skill>
        <skill>Javascript</skill>
        <skill>DB</skill>
    </skills>
</user>
```
```
여는 태그와 닫는 태그가 쌍으로 필요해서 JSON보다 길어짐
예전 시스템, 공공데이터 API, 문서 형식(Office 파일 내부) 등에서 사용
```
### Claude Code 설치 (터미널)

- Claude Code : 터미널에서 `claude` 명령어로 실행하는 AI 코딩 도구
```
프로젝트 폴더의 코드를 읽고, 수정하고, 명령어를 실행할 수 있음
사용하려면 Pro, Max 등 유료 플랜 또는 Console 계정 필요 (무료 플랜 불가)
```

- 설치 : 운영체제에 맞는 명령어를 터미널에 붙여넣고 실행
```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell (프롬프트 앞에 PS C:\ 가 보이는 창)
irm https://claude.ai/install.ps1 | iex

# Windows CMD (PS 없이 C:\ 만 보이는 창)
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd

# 설치 중에는 진행 표시가 안 나오므로 끝날 때까지 기다리기
# Windows는 Git for Windows 설치 권장 (Claude Code가 Bash 명령어 사용 가능)
```

- 설치 확인 : 새 터미널 창을 열고 버전 확인
```bash
claude --version  # 버전 번호가 나오면 설치 성공
# 'claude'를 찾을 수 없다는 에러 → PATH 문제, 터미널을 새로 열어서 다시 확인
```

- 실행 및 로그인 : 작업할 프로젝트 폴더에서 실행
```bash
claude  # 처음 실행 시 브라우저가 열리고 로그인 진행
```

### Claude Code for VS Code (확장 프로그램)

- VS Code 안에서 Claude Code를 그래픽 화면(채팅 패널)으로 사용하게 해주는 공식 확장 프로그램
```
할 수 있는 것
- Claude가 세운 작업 계획을 수락 전에 검토/수정
- @파일명 으로 특정 파일 지정해서 질문
- 파일 수정 전/후를 나란히 비교(diff)해서 보고 수락/거절
- 대화 기록 확인, 여러 대화를 탭으로 열기
```

- 설치 방법
```
Ctrl+Shift+X (Mac: Cmd+Shift+X) → "Claude Code" 검색 → Install
확장이 안 보이면 VS Code 재시작 또는 Ctrl+Shift+P → Developer: Reload Window
```

- 터미널 설치와 확장 설치를 둘 다 하는 이유
```
확장 프로그램 채팅 패널은 자체 Claude Code를 포함하고 있음
하지만 터미널에 claude를 직접 입력해서 쓰려면 터미널 설치가 따로 필요
```

### 설정 : Claude Code: Use Terminal 체크

- Use Terminal : Claude Code를 어떤 화면으로 열지 정하는 설정
```
체크 해제 (기본값) → 그래픽 채팅 패널로 열림
체크               → 터미널 모드(CLI 화면)로 열림
```

- 설정 방법
```
Ctrl+, (Mac: Cmd+,) → Extensions → Claude Code → Use Terminal 체크
```

- 체크하는 이유
```
VS Code 안에서도 터미널에서 쓰는 Claude Code와 같은 화면, 같은 사용법으로 쓰기 위해
터미널 방식으로 익혀두면 VS Code 밖 다른 환경에서도 똑같이 사용 가능
```

### JSON과 XML

- 공통점 : 데이터를 정해진 형식의 문자열로 저장하거나 주고받기 위한 데이터 형식
```
프로그램끼리 데이터를 교환할 때 사용 (서버 ↔ 브라우저, 설정 파일 등)
```

- JSON (JavaScript Object Notation) : 자바스크립트 객체와 비슷한 { "키": 값 } 형태
```json
{
    "name": "김민재",
    "age": 30,
    "skills": ["HTML", "Javascript", "DB"]
}
```
```
키는 반드시 큰따옴표 " " 로 감싸야 함
짧고 읽기 쉬워서 현재 웹에서 가장 많이 사용
자바스크립트에서는 JSON.stringify(), JSON.parse() 로 객체와 서로 변환
```

- XML (eXtensible Markup Language) : HTML처럼 <태그>값</태그> 형태
```xml
<user>
    <name>김민재</name>
    <age>30</age>
    <skills>
        <skill>HTML</skill>
        <skill>Javascript</skill>
        <skill>DB</skill>
    </skills>
</user>
```
```
여는 태그와 닫는 태그가 쌍으로 필요해서 JSON보다 길어짐
예전 시스템, 공공데이터 API, 문서 형식(Office 파일 내부) 등에서 사용
```
