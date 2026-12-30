# KANT DAY 44


## FastAPI 와 HTTP

### 개념
- FastAPI : 파이썬으로 백엔드 서버(API)를 만드는 도구 → 화면이 아니라 데이터를 돌려주는 일을 주로 함
- API (Application Programming Interface) : 프로그램끼리 데이터를 주고받는 창구
- HTTP (HyperText Transfer Protocol) : 브라우저와 서버가 대화하는 규칙
- JSON (JavaScript Object Notation) : 데이터를 글자로 적는 형식 → 브라우저는 파이썬 객체를 몰라서 JSON 으로 바꿔 보내야 함

### HTTP 메서드와 CRUD
- 메서드(method) : 요청의 종류 → 같은 주소라도 메서드가 다르면 다른 요청
- CRUD : Create(만들기), Read(읽기), Update(고치기), Delete(지우기) → 데이터를 다루는 기본 4가지

```
POST         = Create : 새로 만들기 (회원가입, 주문)
GET          = Read   : 가져오기 (목록 보기, 상세 보기)
PUT / PATCH  = Update : 고치기 (PUT 은 전체, PATCH 는 일부만)
DELETE       = Delete : 지우기
```
- 주소창에 주소를 입력하면 항상 GET : "이 주소의 내용을 보여줘" 라는 뜻이라 브라우저가 GET 으로 보냄


## uv 로 프로젝트 만들기

### 순서
```bash
mkdir 05_backend                          # 폴더 만들기
cd 05_backend
uv init fastapi-project --no-package      # 프로젝트 폴더와 기본 파일 만들기
cd fastapi-project
uv sync                                   # .venv 만들고 필요한 패키지 설치
uv add "fastapi[standard]"                # FastAPI 설치
uv run fastapi dev                        # 개발용 서버 켜기 (끄기 : Ctrl + C)
```

### 명령어 뜻
- uv init : initialize(초기화) → pyproject.toml, main.py 같은 기본 파일을 만듦
- --no-package : 다른 사람이 설치해서 쓰는 패키지로 만들지 않겠다는 뜻 → 웹 서버로 배포하는 것은 가능
- pyproject.toml : 프로젝트 설정과 설치한 패키지 목록이 적힌 파일
- uv sync : synchronize(맞추다) → pyproject.toml 에 적힌 대로 설치 상태를 맞춤, .venv 가 없으면 만듦
- uv add : 패키지를 설치하고 pyproject.toml 에도 적음
- [standard] : 서버를 켜는 uvicorn, fastapi 명령어처럼 자주 쓰는 패키지까지 같이 설치
- 따옴표로 감싸는 이유 : 터미널이 대괄호 [ ] 를 특수 기호로 읽을 수 있어서

### 가상환경 켜고 끄기
- .venv (virtual environment, 가상환경) : 이 프로젝트만 쓰는 파이썬 공간 → 프로젝트마다 패키지 버전이 달라도 섞이지 않음

```bash
source .venv/Scripts/activate   # 켜기 (Git Bash 기준)
deactivate                      # 끄기 → 설치한 패키지는 그대로 남아 있음
```
- 켜져 있다는 뜻 : 이 터미널에서 python 을 입력하면 .venv 안의 파이썬을 쓴다는 설정 → 계속 돌아가는 프로그램이 아님
- uv run 을 쓰면 안 켜도 됨 : uv 가 알아서 프로젝트의 .venv 를 찾아 실행

### VIRTUAL_ENV 경고가 나온 이유
```
warning: `VIRTUAL_ENV=C:/c/Users/.../.venv` does not match the project environment path `.venv` and will be ignored
```
- 상황 : 가상환경을 켠 상태에서 uv run 을 또 사용함
- 원인 : Git Bash 는 경로를 /c/Users 로 적는데 uv 가 C:/c/Users 로 잘못 읽음 → 실제 경로 C:/Users 와 글자가 달라짐
- 결과 : 경고만 나오고 실행은 정상 (uv 가 프로젝트의 .venv 로 실행함)
- 해결 : deactivate 로 끄고 uv run 만 쓰기


## 첫 서버 만들기

### main.py
```python
# fastapi 패키지에서 FastAPI 클래스를 가져온다
from fastapi import FastAPI

app = FastAPI()

# GET 메서드
# 데코레이터 문법
# URL 경로 / -> 서버의 루트 경로
@app.get("/")
def root():
    return {"message": "Hello World"}

# http://127.0.0.1:8000/ping
@app.get("/ping")
def check_server():
    return {"status": "pong"}
```

### 데코레이터 (@)
- 문법 : 바로 아래 함수를 넘겨받아 무언가를 해 주는 문법 → 혼자 쓸 수 없고 아래에 def 가 있어야 함
- @app.get("/") 이 하는 일 : "GET 요청이고 경로가 / 이면 아래 함수를 실행해" 라고 app 에 등록
- 함수 이름은 상관없음 : root 를 hello 로 바꿔도 "/" 에 연결됨 → 경로를 정하는 것은 "/" 뿐

```
http://127.0.0.1:8000/ 에 들어가면
1. 브라우저가 / 경로로 GET 요청을 보냄
2. app 이 등록된 목록에서 GET + "/" 를 찾음 → root
3. root() 를 실행
4. 돌려준 딕셔너리를 JSON 으로 바꿔서 보냄 → {"message":"Hello World"}
```

### 주소 읽기
```
http://127.0.0.1:8000/ping
127.0.0.1  = 내 컴퓨터 (localhost 와 같은 뜻)
8000       = FastAPI 서버가 쓰는 포트 번호
/ping      = 경로
```

### API 설명 페이지
- http://127.0.0.1:8000/docs : 자동으로 만들어지는 설명 페이지 → 직접 요청을 보내 볼 수 있음
- http://127.0.0.1:8000/redoc : 같은 내용을 읽기 좋게 보여주는 페이지 → 요청은 보낼 수 없음

### curl
- 뜻 : Client URL → 터미널에서 주소로 요청을 보내는 명령어 (기본은 GET)
- 서버를 켠 터미널은 그대로 두고, 새 터미널에서 입력

```bash
curl http://localhost:8000/
curl http://localhost:8000/items/abc -i   # -i = include, 응답 번호와 정보까지 같이 보기
```


## 매개변수 (경로 / 쿼리)

### 경로 매개변수
- 뜻 : 주소의 중괄호 { } 자리에 온 값을 함수로 받는 것 → 상품마다 주소를 따로 만들지 않아도 됨
- 중괄호 안의 이름과 함수의 매개변수 이름이 같아야 함

```python
# http://127.0.0.1:8000/items/123
@app.get("/items/{item_id}")
def read_item(item_id):            # 타입을 안 적음 → "123" (글자)
    return {"item_id" : item_id}

@app.get("/items/{item_id}")
def read_item(item_id : int):      # int 를 적음 → 123 (정수)
    return {"item_id" : item_id}
```
- 주소로 온 값은 원래 전부 글자 : int 를 적으면 FastAPI 가 정수로 바꿔 줌
- 정수로 못 바꾸면 : 함수를 실행하지 않고 422 오류를 보냄
- 파이썬만 있으면 int 는 표시일 뿐 검사하지 않음 → FastAPI 가 함수를 대신 실행하면서 검사하는 것

```
curl http://localhost:8000/items/abc -i
HTTP/1.1 422 Unprocessable Content
{"detail":[{"type":"int_parsing","loc":["path","item_id"],"msg":"Input should be a valid integer, ..."}]}

loc = location, 틀린 위치 → 경로(path)의 item_id
msg = message, 틀린 이유 → 정수여야 함
```

### 쿼리 매개변수
- 뜻 : 주소의 ? 뒤에 이름=값 으로 붙이는 값 → 여러 개면 & 로 이음
- 구분하는 방법 : 함수의 매개변수 이름이 중괄호에 있으면 경로, 없으면 쿼리
- 기본값을 적으면(= 1000) 안 보내도 됨

```
http://localhost:8000/items/order/1234?price=1000&qty=5
→ item_id = 1234 (경로), price = 1000, qty = 5 (쿼리)
```

### 응답 번호 (status code)
```
200  = 성공
404  = 찾을 수 없음
405  = 그 주소에서 허용하지 않는 메서드 (GET 만 만든 주소에 POST 를 보냄)
422  = 보낸 값의 형식이 틀림
500  = 서버 코드에서 오류가 남
```


## VS Code 설정

- Pylance : VS Code 에서 파이썬 자동 완성, 설명, 오류 표시를 해 주는 확장 프로그램
- Type Check : Pylance 가 타입이 안 맞는 곳을 밑줄로 알려주는 기능 → 표시만 하고 실행을 막지는 않음
- 켜는 곳 : Ctrl + , → type checking mode 검색 → basic
- is not accessed : 가져오거나 받아 놓고 한 번도 안 쓴 이름이라는 안내 → 오류 아님


## 라우터로 파일 나누기

### 폴더 구조
```
fastapi-project/
├─ main.py            서버 만들기, 라우터 연결
├─ models/
│  └─ item.py         데이터의 모양
└─ routers/
   ├─ __init__.py     이 폴더가 패키지라는 표시
   └─ items.py        상품 관련 주소
```
- router(라우터) : 요청을 맞는 함수로 보내 주는 것 → main.py 에 주소를 전부 쓰면 길어져서 주제별로 나눔
- __init__.py : 이 폴더가 파이썬 패키지라는 표시 → 비어 있어도 되고, 요즘은 없어도 대부분 되지만 만들어 두는 게 안전함
- 클래스의 __init__ 과 다름 : __init__ 은 객체를 만들 때 실행되는 함수, __init__.py 는 폴더에 두는 파일

### 라우터 만들기
```python
router = APIRouter(prefix="/items", tags=["상품"])
```
- prefix : 앞에 붙이는 것 → 이 라우터의 모든 주소 앞에 /items 가 붙음
- tags : /docs 에서 묶어 보여줄 제목 → 라우터에 적으면 안의 모든 주소에 똑같이 붙음, 작동에는 영향 없음

### main.py 에 연결하기
```python
from fastapi import FastAPI
from routers.items import router as items_router # Alias

app = FastAPI(title = "상품 API")

# 상품에 관련된 라우터를 FastAPI 등록
app.include_router(items_router)
```
- alias : 별명 → as 뒤의 이름으로 바꿔 부름
- 별명을 쓰는 이유 : 파일마다 이름이 똑같이 router 라서, 여러 개를 가져오면 이름이 겹침
- include_router : 라우터를 app 에 연결 → 이걸 안 하면 주소로 들어가도 404


## Pydantic

### 개념
- 뜻 : 들어온 데이터가 정해 둔 모양과 맞는지 검사하는 도구 → FastAPI 를 설치하면 같이 설치됨
- 하는 일 : 데이터 구조화(클래스), 데이터 타입 유효성 검증, JSON 자동 변환
- 모양은 내가 클래스로 정하고, 검사해서 객체로 만드는 일은 BaseModel 이 함

### models/item.py
```python
"""
Pydantic
- 데이터 구조화 (클래스)
- 데이터 타입 유효성 검증
- JSON 자동 변환
"""

# Pydantic의 데이터 검증 기능을 제공하는 기본 클래스
from pydantic import BaseModel, Field
# 열거형 (Enumeration) Enum 파이썬 표준 라이브러리
from enum import Enum

# red/green/blue
class ItemColor(str, Enum):
    red = "red"
    green = "green"
    blue = "blue"

class Item(BaseModel):
    id: int
    name: str = Field(description="상품명")
    color: ItemColor | None = Field(default=None, description="상품 색상")

# 리스트 = [값1, 값2, ...]
initial_items = [
    Item(id=1, name="Item A", color=ItemColor.red),
    Item(id=2, name="Item B", color=ItemColor.green),
]

# 딕셔너리 dict[키, 값]
# {키: 값 for 변수 in 리스트} 딕셔너리 컴프리헨션
prod_items : dict[int, Item] = { item.id: item for item in initial_items}
```

### """ """ 는 주석이 아님
- 파이썬의 주석 문법은 # 하나 : """ """ 는 여러 줄 문자열
- 메모처럼 되는 이유 : 문자열을 만들기만 하고 변수에 담거나 출력하지 않아서 결과에 영향이 없음
- docstring : 파일, 클래스, 함수의 맨 첫 줄에 있는 문자열 → 파이썬이 __doc__ 에 설명으로 저장함

### 클래스 이름 뒤의 괄호
- 상속 문법 : 괄호 안에 적은 클래스의 기능을 물려받음 → 조건이 아님
- class Item(BaseModel) : 검사 기능을 물려받음
- class ItemColor(str, Enum) : 글자로 취급되는 기능(str) + 정해 둔 값만 쓰는 기능(Enum)
- 순서를 바꾸면 오류 : Enum 은 맨 마지막에 적어야 함

### Enum
- 뜻 : 정해 둔 값 중에서만 고를 수 있게 만든 목록 (열거 = 하나씩 늘어놓기)
- 표준 라이브러리 : 파이썬에 원래 들어 있어서 설치하지 않아도 됨
- 쓰는 이유 : color 를 str 로 하면 "아무말" 도 통과하지만, ItemColor 로 하면 red, green, blue 만 통과

```
print(ItemColor.red)        → ItemColor.red   (ItemColor 타입의 객체)
print(ItemColor.red.value)  → red             (안에 든 글자)
ItemColor.red == "red"      → True            (str 도 물려받아서)

Item(id=3, name="C", color="red")     → Pydantic 이 ItemColor.red 로 바꿔서 저장
Item(id=3, name="C", color="yellow")  → 오류 : Input should be 'red', 'green' or 'blue'
```

### 필수와 선택
- 기본값이 없으면 필수 : id, name → 안 넣으면 Field required 오류
- 기본값이 있으면 선택 : color → 안 넣으면 None
- Field : 칸에 설명(description)이나 기본값(default)을 붙이는 함수
- description : /docs 에 보이는 설명 → 검사에는 영향 없음

```
ItemColor | None  = ItemColor 또는 None 을 넣어도 됨 (| = 또는)
default=None      = 아예 안 넣었을 때 None 으로 채움
→ 잘못된 값을 넣으면 None 이 되는 게 아니라 오류가 남
```

### 리스트를 딕셔너리로 바꾸기
- 딕셔너리 컴프리헨션 : for 반복으로 딕셔너리를 한 줄에 만드는 문법 → 뒤의 for 부터 읽기
- Item(대문자)은 상품의 틀(클래스), item(소문자)은 리스트에서 꺼낸 상품 하나를 담는 변수
- 바꾸는 이유 : 리스트는 순서로 꺼내서 initial_items[1] 이 Item B 이지만, 딕셔너리는 prod_items[1] 이 1번 상품 Item A

```
1번째 : item = Item A → item.id = 1 → {1: Item A}
2번째 : item = Item B → item.id = 2 → {1: Item A, 2: Item B}
```
```python
# 풀어서 쓰면 같은 코드
prod_items = {}
for item in initial_items:
    prod_items[item.id] = item
```


## 상품 조회 API

### routers/items.py
```python
from fastapi import APIRouter, HTTPException
from models.item import Item, prod_items

router = APIRouter(prefix="/items", tags=["상품"])

# http://127.0.0.1:8000/items/1
@router.get("/{item_id}", summary="개별 상품 조회")
def read_item(item_id : int) -> Item:
    if item_id not in prod_items:
        raise HTTPException(status_code=404, detail="없는 아이템입니다.")

    return prod_items[item_id]
```
- summary : /docs 에서 주소 옆에 보이는 제목
- -> Item : 돌려줄 결과의 형식 → FastAPI 가 결과도 이 형식인지 확인하고 /docs 에 표시
- not in prod_items : 딕셔너리에 in 을 쓰면 값이 아니라 키(상품 번호)만 확인
- raise : 오류를 일으키고 함수를 그 자리에서 끝냄 → 아래 return 은 실행되지 않음
- HTTPException : FastAPI 가 응답으로 바꿔 주는 오류 → 서버는 멈추지 않음
- return 이 아니라 raise 를 쓰는 이유 : return 으로 보내면 실패인데도 성공(200)으로 나감

```
/items/1    → {"id":1,"name":"Item A","color":"red"}
/items/99   → 404 {"detail":"없는 아이템입니다."}
/items/abc  → 422 (정수가 아님)
```

### 퀴즈 1 : 합계 금액 계산
```python
# 상품Id, 가격, 수량을 입력받아서 합계금액을 반환 라우터(GET 메서드)
# http://localhost:8000/items/order/1234?price=1000&qty=5
@router.get("/order/{item_id}")
def sum_item(item_id : int, price : int = 1000, qty : int = 1):
    return {"sum_price" : price * qty}
```
```
/items/order/1234?price=1000&qty=5  → {"sum_price":5000}
/items/order/1234                   → {"sum_price":1000}   (안 보내서 기본값 1000 * 1)
```
- item_id 에 is not accessed 가 뜨는 이유 : 받기만 하고 계산에 안 써서


## DB 복습 : FK 칸 이름

- orders.user_id 가 users.id 와 연결되는 이유 : 이름이 아니라 REFERENCES users (id) 로 정했기 때문 → 칸 이름은 달라도 됨
- users_id 가 아니라 user_id 인 이유 : 주문 한 줄에는 회원 한 명만 들어가서 단수로 씀 → 문법이 아니라 많이 쓰는 이름 짓기 방식
- 주의 : 버거랩의 users.user_id 는 로그인 아이디, orders.user_id 는 회원 번호 → 이름은 같지만 서로 연결된 칸이 아님
