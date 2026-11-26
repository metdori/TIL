# KANT DAY 24

## 여러 개의 입력데이터

### 입력 데이터(X)와 정답 데이터(Y) 분리
```python
# 복수개의 입력데이터
features = ["study_hours", "sleep_hours", "practice_count"]

# 입력데이터 (2차원)
X = df[features]
# 정답데이터 (1차원)
y= df["score"]

# 데이터 차원 확인
print(X.shape)
print(y.shape) # 1차원이므로 (10,)로 표시됨
```
### 다중 선형회귀 모델 생성, 학습
```python
# 다중 선형회귀 모델 객체 생성
model = LinearRegression()

# 입력 데이터 3개, 출력 데이터 1개 사용해서 학습
model.fit(X, y)
```
### 학습된 가중치 (weight) 와 절편(Bias) 확인
```python
print("가중치", model.coef_) # 가중치 값 3개 나옴
print("절편", model.intercept_)
```
### 가중치 시각화
```python
# 입력변수(독립변수, Feature)와 가중치(기울기, Weight) DataFrame으로 생성
coef_df = pd.DataFrame({
    "feature": features, # features 리스트를 features 라고 지정
    "weight": model.coef_ # 모델 안의 coef_ 값을 weight 으로 지정
})

plt.figure(figsize=(6, 4))

# 가로바 막대 그래프
plt.barh(
    coef_df["feature"], # barh 막대 = 먼저 적는 값이 세로축
    coef_df["weight"],
    color="blue"
)
```
### 새로운 학생의 데이터로 예측
- 공부시간 : 4시간
- 수면시간 : 7시간
- 문제풀이 : 30개
```python
# 새로운 데이터 생성
new_data = pd.DataFrame({
    "study_hours" : [4],
    "sleep_hours" : [7],
    "practice_count" : [30]
})
new_data

# 학습한 모델로 시험 성적 예측
prediction = model.predict(new_data)

# 예측 결과
print(f"예측 성적: {prediction[0]:.2f}점")
```

```python
# 모델값: 가중치 5.80222725 2.68100001 0.63219852, 절편 17.66
# 계산식: (4 * 5.80222725) + (7 * 2.68100001) + (30 * 0.63219852) + 17.66

x1 = 4
x2 = 7
x3 = 30

# 학습한 가중치(기울기)
w1, w2, w3 = model.coef_
# 학습된 절편(편향, bias)
b = model.intercept_

# 회귀공식에 대입
result = w1 * x1 + w2 * x2 + w3 * x3 + b
print(f"직접 계산: {result:.4f}")
print(f"예측 계산: {prediction[0]:.4f}")
```
### 실제 성적과 예측 성적의 오차 비교
```python
# 전체 학습 데이터에 대한 예측값
y_pred = model.predict(X)

# 원본 데이터를 보존하기 위해 복사본 생성해서 result_df 로 지정
result_df = df.copy()

# 없는 열을 명시면 자동으로 추가됨
result_df["예측값"] = y_pred
# 오차 계산하는 새로운 열로 추가
result_df["예측오차"] = y - y_pred

result_df.round(2)
```
### 모델 평가
```python
# 오차 절대 평균 (MAE)
mae = mean_absolute_error(y, y_pred)
# 오차 제곱 평균 (MSE)
mse = mean_squared_error(y, y_pred)
# R2 score 결정계수
r2 = r2_score(y, y_pred)

print(f"MAE : {mae:.4f}")
print(f"MSE : {mse:.4f}")
print(f"R2 : {r2:.4f}")
```
## 학습 데이터와 테스트 데이터 분리
```python
# X_train, X_test, y_train, y_test
from sklearn.model_selection import train_test_split # 전체 데이터를 공부용(train)과 시험용(test)으로 나눠주는 함수

X_train, X_test, y_train, y_test = train_test_split( 
    X,
    y,
    test_size=0.3, # 공부용 70%, 시험용 30% 으로 지정 (생략 시 7.5:2.5 디폴트)
    random_state=42 # 공부용, 시험용을 랜덤으로 나눔
)

print("X_train", X_train.shape)
print("X_test", X_test.shape)
print("y_train", y_train.shape)
print("y_test", y_test.shape)
```
### 모델 학습
```python
test_model = LinearRegression()
# 70% 데이터로 학습
test_model.fit(X_train, y_train)
# 학습하지 않은 데이터로 결과 예측
test_pred = test_model.predict(X_test)
# 실제 정답지 y_test 랑 예측 정답지 test_pred 비교
print(f"MAE: {mean_absolute_error(y_test, test_pred):.4f}") 
print(f"MSE: {mean_squared_error(y_test, test_pred):.4f}")
print(f"R2: {r2_score(y_test, test_pred):.4f}")
```
## 특성 스케일링(Feature Scaling)
- 서로 다른 단위 또는 크기를 가진 데이터를 비슷한 척도로 변환하는 전처리 과정
- 1시간~10시간 -> 0.0~1.0 , 1,000명~10,000명 -> 0.0~1.0
```python
X.describe().round(2) # describe() : 기초적인 통계 수치 확인, std = 표준편차
```
## StandardScaler
```python
# StandardScaler = 평균 0, 표준편차 1 되도록 변환
from sklearn.preprocessing import StandardScaler

# 표준화 객체 생성
Scaler = StandardScaler()

# fit = 데이터를 보고 변환 기준(평균, 표준편차)을 계산하고 기억
# transform = 기억한 기준으로 숫자를 Scaler 기준으로 변환
X_train_scaled = Scaler.fit_transform(X_train)

X_test_scaled = Scaler.transform(X_test) # X_train 에서 구한 기준을 똑같이 적용하므로 fit X

scaled_df = pd.DataFrame(
    X_train_scaled,
    columns=features # Scaler 이용시 열 이름이 사라지므로 다시 열 생성
)

scaled_df.round(2)
```
### SGDRegressor(확률적 경사하강법) 사용
```python
from sklearn.linear_model import SGDRegressor

sgd = SGDRegressor(
    loss="squared_error",       # MSE 손실함수
    learning_rate="constant",   # 일정하게 학습
    eta0=0.01,                  # 초기 학습률
    max_iter=3000,              # 최대 Epoch 횟수
    random_state=42             # 난수 발생 seed
)

# 표준화된 학습 데이터(70%)로 모델 학습
sgd.fit(X_train_scaled, y_train) # y_train 은 원래 맞춰야 할 값이므로 스케일링 X

# 표준화된 검증 데이터(30%)로 모델 예측
sgd_pred = sgd.predict(X_test_scaled) # 학습된 sgd 모델로 X_test 넣어서 y_test 예측

# 모델 평가 (y_test 그냥 결과값, y_test 모델 결과값)
print(f"MAE: {mean_absolute_error(y_test, sgd_pred):.4f}")
print(f"MSE: {mean_squared_error(y_test, sgd_pred):.4f}")
print(f"R2: {r2_score(y_test, sgd_pred):.4f}")
```
### partial_fit() 으로 기록 조회
```python
sgd = SGDRegressor(
    loss="squared_error",       # MSE 손실함수
    learning_rate="constant",   # 일정하게 학습
    eta0=0.01,                  # 초기 학습률
    random_state=42             # 난수 발생 seed
)


history = []

# 500 Epoch 학습
for epoch in range(500):
    # 1 Epoch 한번 학습
    sgd.partial_fit(X_train_scaled, y_train) # fit()과 다르게 w, b값 남긴 채로 이어서 학습
    pred = sgd.predict(X_train_scaled)

    history.append({
        "epoch": epoch + 1,
        "w1": sgd.coef_[0],
        "w2": sgd.coef_[1],
        "w3": sgd.coef_[2],
        "bias": sgd.intercept_[0],
        "mse": mean_squared_error(y_train, pred) # 원래 정답 y_train, 모델로 예측한 정답 pred
    })
    
history_df = pd.DataFrame(history)
history_df.tail() # tail = 끝에서 5줄 조회
```
### 차트 생성
```python
# 손실곡선 차트 (유리함수처럼 생김, 무한대에서 수렴)
plt.plot(
    history_df["epoch"],
    history_df["mse"]
)
plt.show() 

# w1 가중치 차트
 
plt.plot(
    history_df["epoch"],
    history_df["w1"]
)
plt.show()

# 3개 곡선 한 차트에 생성

fig, axe = plt.subplots(figsize=(10, 5))

axe.plot(
    history_df["epoch"],
    history_df["w1"],
    label="study"
)
axe.plot(
    history_df["epoch"],
    history_df["w2"],
    label="sleep"
)
axe.plot(
    history_df["epoch"],
    history_df["w3"],
    label="count"
)
plt.legend() # 범례상자 생성
plt.grid(alpha=0.3)
plt.show()
```
## KNN (K-Nearest Neighbors) 새 데이터와 가장 가까운 이웃을 K개 찾아서 그 정답을 보고 예측하는 모델

### 데이터 불러오기
```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_olivetti_faces

# 얼굴 데이터 다운로드 (data_home = 다운한 데이터셋을 어디에 저장할지 지정)
faces = fetch_olivetti_faces(data_home="./datasets")
```
### 데이터 Shape 조회
```python
print("사진 묶음:", faces.images.shape) # 400장 64*64픽셀 3차원
print("정답 묶음 크기:", faces.target.shape) # 400장 1차원
# np.unique() = 중복 제거, 고유한 값만 정렬
print("사람 종류:", np.unique(faces.target))
```
### 사진 출력
```python
plt.figure(figsize=(3, 3))

# imshow = 숫자배열을 이미지로 그리는 함수, cmap(color map) = 색상표, vmin(value min) = 색상 최솟값
plt.imshow(faces.images[0], cmap="grey", vmin=0, vmax=1)
plt.title(f"Person {faces.target[0]}")
plt.axis("off") # axis = 눈금
plt.show()
```
---
```python
# 20:28, 20:28 = 행의 20번~27번 줄, 열의 20번~27번 즉 8x8 픽셀만 지정
corner = faces.images[0][20:28, 20:28]

# 사진 전체에서 가장 어두운 값, 밝은 값 출력
print("가장 어두운 값:", faces.images.min())
print("가장 밝은 값:", faces.images.max())
```
---
```python
fig, ax = plt.subplots(figsize=(5, 5))
ax.imshow(corner, cmap="grey", vmin=0, vmax=1)
for r in range(8):
    for c in range(8): # 각 픽셀마다 방문
        # r번째 행, c번째 열 (r = row, c = column, v = value)
        v = corner[r, c] # 해당 칸의 밝기 숫자를 v 로 지정
        ax.text(c, r, f"{v:.1f}") # ax.text(x좌표, y좌표, 적을 숫자)
plt.show()
```
---
```python
def show_person(person): # show_person 이라는 새 함수를 정의
    pics = faces.images[faces.target == person] # target 에서 해당 person 값들을 True 로 선택해서 images 에서 해당하는 사진 pics 로 지정

    fig, axes = plt.subplots(1, 10, figsize=(15, 3)) # 가로 1줄, 세로 10줄
    for ax, img in zip(axes, pics): # ax = axes, img = pics 로 1:1 연결
        ax.imshow(img, cmap="grey", vmin=0, vmax=1)
        ax.axis("off")

    plt.show() # 계속 반복되다가 마지막에 출력

show_person(0)
show_person(7)
```
