# KANT DAY 22

- 선 그래프
```python
import matplotlib.pyplot as plt

# 한글 폰트 설정
plt.rcParams["font.family"] = "Malgun Gothic"   # Windows OS
# plt.rcParams["font.family"] = "AppleGothic"     # 맥 OS

fig, ax = plt.subplots(figsize=(6, 3)) # fig = figure 도형, ax = axes 축
# X축 데이터 (월)
months = ["1월", "2월", "3월", "4월", "5월", "6월"]
# Y축 데이터 (매출액, 만원)
sales = [120, 135, 120, 160, 170, 192]

ax.plot(months, sales, marker="o", label="매출") # plot = 꺾은 선 그래프 메서드, maker = o 모양, 그래프명 = 매출
ax.set_title("My Mall 월 매출") # 그래프 제목
ax.set_xlabel("월")
ax.set_ylabel("매출(만원)")
ax.legend() # 범례 표시 (위에서 그래프명 안 적으면 출력 X)
plt.show()
```
---
- 상자 수염 차트 (네모상자=상위 25%~75% 범위, 상자 가로선=중앙값(50%), 위아래 수염=정상 범위, 바깥 점=이상치)
- sns 는 plt 랑 별도의 라이브러리이므로 data, ax 지정해줘야 함, hue = 데이터별 다른 색, Set2 = sns 내장 색상조합
```python
import numpy as np
import pandas as pd
import seaborn as sns # 통계 그래프 라이브러리
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(6, 3))

sns.boxplot(x="class", y="fare", data=df, ax=ax, hue="class", palette="Set2", legend=False)
```
---
- scatter = 산점도 그래프, s (size) = 점 크기, alpha = 투명도 (0.0~1.0)
```python
ax.scatter(df["age"], df["fare"], s=12, alpha=0.6)
ax.set_title("산점도")
ax.set(xlabel="나이", ylabel="요금")
```
---
- csv 파일을 pandas 로 DataFrame 형식으로 지정
```python
import pandas as pd

house = pd.read_csv("./datasets/usa_housing.csv") # pandas 데이터프레임으로 지정
print(house.shape) # (행 개수, 열 개수) 출력
house # 표 출력
```
- 데이터프레임 조건 지정
```python
small = house[(house["YearBuilt"] > 2015) & (house["CrimeRate"] < 40)]
small.shape # 행 개수, 열 개수 출력 (주피터노트북은 자동으로 print 로 인식)
```
---
- 산점도 2개 겹쳐서 생성, s 값 미지정 시 기본값 = 36, 1e6 = 1 x 10^6 형식으로 matplotlib이 자동으로 지수 표기법으로 변환
```python
import matplotlib.pyplot as plt

plt.figure(figsize=(6,3))
plt.scatter(house["SquareFeet"], house["Price"], alpha=0.4, label="전체 300채")
plt.scatter(small["SquareFeet"], small["Price"], color="red", s=50, label="2015이후 건축")
plt.xlabel("면적")
plt.ylabel("가격")
plt.legend()
plt.show()
```
---
- corr = 상관계수(Correlation Coefficient), 두 변수가 함께 변하는 직선적 관계를 -1에서 +1 사이의 숫자로 나타낸 지표 (pandas 의 메서드)
- 0 으로부터 멀어질수록 관계성이 높아짐 +1 = 우상향, -1 = 우하향
```python
print("전체 300채의 상관계수:", round(house["SquareFeet"].corr(house["Price"]), 2))
print("10채의 상관계수:", round(small["SquareFeet"].corr(small["Price"]), 2))
```
---
- 시드(seed) : 난수발생시 참고하는 데이터, 동일한 seed 값을 적용하는 항상 동일한 난수가 발생
```python
rng = np.random.default_rng(40) # rng = 난수 생성기(Random Number Generator), 시드값=정수

n = 200
area = rng.uniform(20, 85, n) # uniform = 균등분포, 20이상 85미만에서 균등하게 난수 n개 생성
# y = wx + b
# w : 기울기 450
# b : 절편(편향) 5000
price = (area * 450 + 5000 + rng.normal(0,2500,n)).round(-1) # normal = 정규분포, 평균이 0이고 표준편차가 2500인 난수 n개 생성, round(-1) = 일의 자리에서 반올림 ex. 12.3->10.0

# 특이 매물 5건 생성 (이상치)
special = rng.choice(n, 5, replace=False) # n개인 0~199 사이의 숫자 중 5개 뽑기, replace=False 중복 금지
price[special] += rng.uniform(15000, 25000, 5).round(-1) # special 숫자에 15000이상 25000미만에서 균등하게 난수 5개 뽑아서 더하고 price 값으로 지정 (A+=B == A=A+B)

office = pd.DataFrame({"area":area, "price":price})
office.describe().round(1) # describe() 자동적으로 소수점 6자리까지만 표시
```
---
- 파일 저장, index=False = 표 왼쪽에 자동으로 붙는 행 번호 제외, 상관계수는 기울기가 아니라 x,y 순서 바꿔도 값 동일
```python
office.to_csv("./datasets/office.csv", index=False)
```
---
- 산점도 차트 생성 (앞에서 1차 직선 공식 기반으로 데이터 생성해서 상관계수가 높음)
```python
plt.figure(figsize=(8,5))
plt.scatter(office["area"], office["price"], alpha=0.6, label="실제 시세")

plt.title("오피스텔 시세 200건")
plt.xlabel("면적")
plt.ylabel("가격")
plt.show()

print("상관계수:", office["area"].corr(office["price"])) #x, y 순서 바꿔도 동일한 상관계수
```
---
- scikit-learn = 파이썬의 가장 대표적인 머신러닝 라이브러리 / 데이터를 학습시켜 미래의 값을 예측(회귀), 데이터를 종류별로 분류(분류), 비슷한 그룹끼리 묶음(군집화)
```bash
uv add scikit-learn
```
---
- 선형회귀모델 (LinearRegression) 흩어진 데이터 점들을 가장 잘 통과하는 최적의 직선 1개를 찾아서 미래의 값을 예측하는 모델
```python
from sklearn.linear_model import LinearRegression

X = office[["area"]] # 관습상 2차원 표는 대문자, scikit-learn은 문제지가 무조건 2차원 표여야 함
y = office["price"]

model = LinearRegression() # 모델 생성
model.fit(X, y) # X(문제지), y(정답지) 입력 / 나중에 면적만 보고 값 맞출 수 있는 모델

print(f"기울기 w = {model.coef_[0]} 정답: 450") # coef(Coefficient) = 계수, 리스트 형식으로 저장되므로 0번 인덱스값 추출
print(f"절편 b = {model.intercept_} 정답: 5000") # intercept = 절편 # 모델이 스스로 학습한 결과에는 무조건 맨 뒤에 '_' 붙음
```
---
- 모델 테스트 (결과 price = 450 * area + 5000 값이랑 실제로 비슷함)
```python
new = pd.DataFrame({"area": [33, 59]}) # 33, 59 값을 new 로 지정
model.predict(new).round(-1) # 모델에 new 값(area)을 넣어서 정답(price) 예측
```
---
- 학습한 모델로 예측
```python
y_pred = model.predict(X) # X 가격 예측한 값을 y_pred 로 지정
line = X.sort_values("area") # 2차원 X 데이터를 area 열 기준으로 오름차순 정렬해서 line 으로 지정
line_pred = model.predict(line) # X 가격을 정렬해서 예측한 값을 line_pred 로 지정

# 캔버스(Figure) 생성
plt.figure(figsize=(8,5))
# 산점도 차트
plt.scatter(office["area"], office["price"], alpha=0.6, label="실제 시세")
# 모델의 직선
plt.plot(line["area"], line_pred, color="red", label="모델의 직선")
# 타이틀과 x, y 레이블
plt.title("오피스텔 시세 200건 및 예측")
plt.xlabel("면적")
plt.ylabel("가격")
plt.legend()
plt.show()
```
---
- len(office) office 데이터프레임 개수인 200, np.ones() 개수만큼 1로 가득찬 배열 생성, dtype=bool 1들을 전부 True 로 변경, 즉 True 200개의 배열
```python
normal = np.ones(len(office), dtype=bool)
normal[special] = False # normal = 특이매물을 False 로 변경
print("특이매물", special) # special 값들 출력
print("정상매물", normal.sum()) # normal 에서 True 값 개수 출력
```
---
- 모델 예측 점수
```python
all_rows = np.ones(len(office), dtype=bool) # all_rows = 200칸 전부 True 인 불리언 배열
cases = [("전체 200건", all_rows), ("특이매물 제외 195건", normal)] # 리스트 안에 튜플 2개 형식으로 지정

for name, mask in cases: # 튜플의 각 값을 name, mask 로 지정, 튜플 2개이므로 2번 반복
    y_true = y[mask]        # 실제가격
    y_hat = y_pred[mask]    # 예측가격, hat = 예측값

    # MAE : 오차 절댓값의 평균
    mae = mean_absolute_error(y_true, y_hat) # (실제 정답, 모델 예측값)
    # RMSE
    rmse = root_mean_squared_error(y_true, y_hat)
    # R2
    r2 = r2_score(y_true, y_hat)
    print(f"{name} MAE {mae} | RMSE {rmse} | RScore {r2}")
```














