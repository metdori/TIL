# KANT DAY 23

- jupyter notebook shell 왼쪽 아래 숫자는 실행했던 순서

# 선형회귀 실습
## 학습 데이터 준비
```python
import pandas as pd
import matplotlib.pyplot as plt

# 선형회귀 모델 임포트
from sklearn.linear_model import LinearRegression

# 한글 폰트 설정
plt.rcParams["font.family"] = "Malgun Gothic" # 윈도우 사용자
# plt.rcParams["font.family"] = "AppleGothic" # 맥 사용자

# 데이터 (딕셔너리)
data = {
    "hours": [1, 2, 3, 4, 5],
    "scores": [47, 53, 65, 73, 87]
}

# 판다스 데이터프레임으로 전환
df = pd.DataFrame(data)
df
```
## 입력 데이터와 정답 데이터 분리
```python
# 입력 데이터 (Feature 특성) : 2차원 - 독립변수
X = df[["hours"]]   # 공부시간

# 출력 데이터 (Target 정답) : 1차원 - 종속변수
y = df["scores"]    # 시험점수
```
## 모델 생성 및 학습
```python
# 선형회귀 모델 객체 생성
model = LinearRegression()
# 모델 학습
model.fit(X, y)
```
## 결과 확인
```python
print(f"기울기: {model.coef_[0]:.2f}") # 기울기 Weight
print(f"절편: {model.intercept_:.2f}") # 절편 Bias
```
## 새로운 데이터로 예측
```python
# 6시간 학습한 학생의 성적 예측
new_data = pd.DataFrame({"hours": [6]}) # X 독립변수 숫자6 1개 추가

predicted_score = model.predict(new_data)
print(f"6시간 학습한 학생의 예상 성적: {predicted_score[0]:.2f}점")
```
## 학습 결과 시각화
```python
# 학습 데이터에 대한 예측값
y_pred = model.predict(X)
print("학습 데이터에 대한 예측값:", y_pred)

plt.figure(figsize=(8, 5))

# 실제 성적 (산점도)
plt.scatter(X["hours"], y, color="blue", label="실제 성적")

# 예측한 성적 (회귀직선)
plt.plot(X["hours"], y_pred, color="red", label="예측 성적")

# 6시간 학습한 학생의 예측 성적
plt.scatter(6, predicted_score[0], color="green", label="6시간 예측 성적")

plt.title("공부시간 대비 성적 예측")
plt.xlabel("공부 시간")
plt.ylabel("성적")
plt.legend()
plt.show()
```
## 모델 평가
```python
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# MAE : 오차 절대 평균
# 오차의 크기를 직관적으로 이해
mae = mean_absolute_error(y, y_pred)
print(f"학습데이터에 대한 평균 절대 오차(MAE): {mae:.2f}")

# MSE : 오차 제곱 평균
# 제곱하는 이유는 큰 오차에 대해서 민감하게 반응
mse = mean_squared_error(y, y_pred)
print(f"학습데이터에 대한 평균 제곱 오차(MSE): {mse:.2f}")

# R2 Score : 결정계수
# 모델이 무조건 평균으로 찍는 것보다 얼마나 정확한지 나타내는 지표
# 음수일 경우 평균으로 찍는 것보다 못함
r2 = r2_score(y, y_pred)
print(f"학습데이터에 대한 결정 계수(R^2): {r2:.2f}")
```
# 경사하강법 (Gradient Descent)

- 최소제곱법 공식으로 한 번에 값을 구하는 선형회귀법과 다르게 여러 번 반복해서 값을 구함
- 기울기(Weight)    : 10
- 절편(Bias)        : 35
- 6시간 학습        : 96점

## 손실 함수 (Loss Function)

- 모델이 예측한 값이 실제 정답과 얼마나 차이가 나는지를 수치로 표현하는 함수
- MSE 를 대표적으로 사용
---
## 학습 데이터 준비
```python
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
# 배치 경사하강법 (BGD Batch Gradient Descent) : 전체 데이터를 사용하는 하강 방법, 시간, 리소스 많이 사용
# 확률적 경사하강법 (SGD Stochastic Gradient Descent) : 확률적 1개의 데이터를 추출해서 하강 방법
from sklearn.linear_model import SGDRegressor
from sklearn.metrics import mean_squared_error

# 학습 데이터 생성
df = pd.DataFrame({
    "hours": [1, 2, 3, 4, 5],
    "scores": [47, 53, 65, 73, 87]
})

# 독립변수 (Feature)
X = df[["hours"]]
# 종속변수 (target)
y = df["scores"]
print(pd.DataFrame(df))
```
## 성형회귀 모델 = 최소제곱법으로 한 번에 계산
```python
# 성형회귀
model = LinearRegression()
# 모델학습
model.fit(X, y)
# 예측값
y_pred = model.predict(X)
# 결과값
print(f"Weight: {model.coef_[0]:.2f}")
print(f"Bias: {model.intercept_:.2f}")
print(f"MSE: {mean_squared_error(y, y_pred):.4f}")
```
## 확률적 경사하강법 모델 생성
- SGDRegressor 모델 생성
- SGD(Stochastic Gradient Descent)
```python
sgd = SGDRegressor(
    loss="squared_error",       # 손실함수를 '제곱 오차'로 설정
    learning_rate="constant",   # 학습률을 일정하게 유지
    eta0=0.01,                  # 초기 학습률 0, 증가량 0.01 크기 # 너무 크면 발산하고 작으면 느림, 0 보다 큰 실수
    max_iter=1000,              # fit() 호출시 몇 바퀴(epoch)돌지 설정
    shuffle=False,              # 학습 데이터 섞지 않음, 순서대로 학습
    random_state=42             # 난수 시드 설정
)
```
```python
# 전체 데이터를 기준으로 총 몇회 반복
epochs = 1000 # partial_fit 이므로 반복 횟수 다시 지정해줌

# 학습과정 저장 리스트
history = []

for epoch in range(epochs):
    # 전체 데이터 1회 학습 (1 epoch)
    sgd.partial_fit(X, y)

    # 1회 학습 후 예측
    y_pred = sgd.predict(X)

    # 현재 모델의 MSE 계산
    mse = mean_squared_error(y, y_pred)
    
    # 현재 학습 결과 저장(누적)
    history.append({
        "epoch": epoch + 1,
        "weight": sgd.coef_[0],
        "bias": sgd.intercept_[0],
        "mse": mse
    })

# 학습 기록 => DataFrame 으로 변환
history_df = pd.DataFrame(history)
history_df
```
## isin 으로 True, False 판결하고 [] 중에서 True인 행들만 출력
```python
history_df[ history_df["epoch"].isin([1, 5, 10, 50, 100, 300, 500, 1000]) ]
```
## 손실함수 차트
```python
plt.figure(figsize=(10, 5))

# Epoch에 따른 MSE 변화
plt.plot(
    history_df["epoch"],
    history_df["mse"],
    color="blue",
    label="학습 손실(Training Loss)"
)

plt.xlabel("Epoch")
plt.ylabel("MSE")
plt.grid(alpha=0.3) # gird =눈금선, alpha = 투명도 0.0 ~ 1.0
plt.show()
```
## 기울기와 절편 변화 시각화
```python
fig, axes = plt.subplots(1, 2, figsize=(12, 5)) # (1, 2 = 그래프를 1행 2열 형식으로 설정

# 기울기 변화
axes[0].plot(
    history_df["epoch"],
    history_df["weight"],
    color="blue"
)
axes[0].grid(alpha=0.3)
axes[0].set_ylabel("Weight")

# 절편 변화
axes[1].plot(
    history_df["epoch"],
    history_df["bias"],
    color="blue"
)
axes[1].grid(alpha=0.3)
axes[1].set_ylabel("Bias")

plt.show()
```
## 최종 모델로 시험 성적 예측
```python
# 최종 학습된 기울기, 절편
print(f"기울기(w): {sgd.coef_[0]:.2f}")
print(f"절편(b): {sgd.intercept_[0]:.2f}")

# 6시간 학습한 학생
new_data = pd.DataFrame({"hours": [6]})
# 경사하강법으로 학습한 모델로 예측
prediction = sgd.predict(new_data)
print(f"예측 성적: {prediction[0]:.2f}")
```

```python
# 다중 선형회귀 (Multiple Linear Regression) = 입력 Feature X 가 2개 이상
```
## 라이브러리 임포트 및 데이터 준비
```python
import pandas as pd
import matplotlib.pylab as plt
import seaborn as sns

from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score

# 데이터 생성
df = pd.DataFrame({
    "study_hours":    [1, 2, 3, 4, 5, 2, 3, 5, 4, 1],
    "sleep_hours":    [6, 8, 5, 7, 8, 5, 8, 6, 6, 8],
    "practice_count": [10, 15, 20, 25, 30, 12, 28, 22, 32, 8],
    "score":          [47, 58, 60, 76, 87, 49, 73, 77, 79, 52]
})

df
```
## 상관관계 확인 (차트)
```python
fig, axes = plt.subplots(1, 3, figsize=(16, 5)) # 1행 3열의 그래프 영역 생성

# 공부시간 + 성적
sns.scatterplot(
    data=df,
    x="study_hours",
    y="score",
    ax=axes[0] # 1번 그래프에 설정
)
# 수면시간 + 성적
sns.scatterplot(
    data=df,
    x="sleep_hours",
    y="score",
    ax=axes[1]
)
# 문제풀이 개수 + 성적
sns.scatterplot(
    data=df,
    x="practice_count",
    y="score",
    ax=axes[2]
)

plt.show()
```
## 상관계수 확인
```python
corr = df.corr() # corr() = df 4개 열을 가로, 세로에 배치해서 상관계수를 계산해 표로 반환

plt.figure(figsize=(7,5))

sns.heatmap(
    corr,           # 데이터값, heatmap 필수 속성
    annot=True,     # 상관계수를 칸 안에 표시 (False 하면 숫자 표시 X) annotate = 주석을 달다
    vmin=-1,        # 색상 막대의 최소값 (안 적으면 표 값에 맞춰서 자동 조절) value minimum = 값 최솟값
    vmax=1,         # 색상 막대의 최대값 (안 적으면 표 값에 맞춰서 자동 조절) value maximum = 값 최댓값
    fmt=".2f"       # 소숫점 두자리 (칸 안에 적는 숫자를 소수점 아래 2자리 실수 표시) format = 형식
)

plt.show()
```
































