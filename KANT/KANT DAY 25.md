# KANT DAY 25

# KNN
## Facses.images
```python
# 이미지화
plt.figure(figsize=(3, 3))
plt.imshow(faces.images[0], cmap="grey", vmin=0, vmax=1)
plt.axis("off")
```
## 40명 사진 출력
```python
# 4 x 10 칸 배치
fig, axes = plt.subplots(4, 10, figsize=(15, 8))
for person, ax in enumerate(axes.flat): # enumerate 하나씩 번호 붙이는 함수, flat = 4x10 -> 1x40 으로 평평한 1줄로 변환
    first = faces.images[faces.target == person][0]
    ax.imshow(first, cmap="grey", vmin=0, vmax=1)
    ax.set_title(person, fontsize=10)
    ax.axis("off")

plt.show()
```
## KNN 학습 및 예측 (K-Nearest Neighbors)
```python
# KNN 학습
import numpy as np
from sklearn.datasets import fetch_olivetti_faces
from sklearn.neighbors import KNeighborsClassifier # 분류기, 데이터 보고 카테고리 맞히는 모델

# 섞이지 않은 원본 (0번 10장, ..., 39번 10장)
faces = fetch_olivetti_faces(data_home="./datasets/")

X = faces.data      # (400, 4096) 한 장의 사진 (64x64) 펼친 데이터
y = faces.target    # (400,)      정답: 몇 번째 사람인가? Index

print("X:", X.shape)
print("y:", y.shape)
```
## 검증용 (테스트용) 사진 선택
```python
new_index = 229
new_photo = X[new_index] # X 사진 400장 중 229번 사진을 new_photo 로 지정

known = np.arange(400) != new_index # != 같지 않다, 229만 False, 나머지 True

# X(known) 이 True 인 339장 사진, 정답
X_known, y_known = X[known], y[known]

# 인접한 이웃수 (정답 후보 개수)
K = 5

# KNN 객체 생성
model = KNeighborsClassifier(n_neighbors=K)
model.fit(X_known, y_known)

# 가장 가까운 이웃 K개 찾기
dist, idx = model.kneighbors([new_photo], n_neighbors=K) # model.kneighbors() = 거리, 인덱스 리턴

# 가장 가까운 인물
# [10, 20, 31, 9, 11]
print("가장 가까운 인물:", y_known[idx[0]])

# 이웃과의 거리
print("이웃과의 거리:", dist[0].round(2))

# 예측한 사람
pred = model.predict([new_photo])
print("예측한 사람:", pred[0])

# 실제 정답
print("실제 정답:", y[new_index])
```
## 시각화
```python
# 정답인 사람 229번째 사진이 몇 번째 사람인지 [0..39]

plt.figure(figsize=(1, 1))
plt.imshow(new_photo.reshape(64, 64), cmap="grey")
plt.axis("off")
plt.title(f"Person {y[new_index]}")
plt.show()
```
---
```python
j = idx[0][0] # [17, 22, 22, 22, 17]

plt.figure(figsize=(1, 1))
plt.imshow(X_known[j].reshape(64, 64), cmap="grey")
plt.title(f"Person {y_known[j]}")
plt.axis("off")
plt.show()
```
---
```python
for i in range(K):
    j = idx[0][i] # [17, 22, 22, 22, 17]

    plt.figure(figsize=(1, 1))
    plt.imshow(X_known[j].reshape(64, 64), cmap="grey")
    plt.title(f"Person {y_known[j]}")
    plt.axis("off")
    plt.show()
```
## 모델 평가
```python
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

# 전체 사진을 학습용과 테스트용으로 분리
X_train, X_test, y_train, y_test = train_test_split(
    faces.data,     # 사진데이터 : 각 사진을 한 줄로 펼친 값 (400, 4096)
    faces.target,   # 정답데이터 : 각 사진의 사람 번호 (0~39)
    test_size=0.25,  # 전체 사진 중 25%를 테스트용으로 분리
    random_state=42,
    stratify=faces.target # 각 사람의 사진 비율을 비슷하게 유지
)

K = 5
model = KNeighborsClassifier(n_neighbors=K)
model.fit(X_train, y_train)

# 모델이 처음보는 테스트 사진으로 정확도 평가
accuracy = model.score(X_test, y_test)

print(f"예측 정확도: {accuracy:.2%}")
```
# 로지스틱 회귀
```python
import pandas as pd

df = pd.DataFrame({
    "study_hours":    [1, 2, 3, 4, 5, 2, 3, 5, 4, 1],
    "sleep_hours":    [6, 8, 5, 7, 8, 5, 8, 6, 6, 8],
    "practice_count": [10, 15, 20, 25, 30, 12, 28, 22, 32, 8],
    "score":          [47, 58, 60, 76, 87, 49, 73, 77, 79, 52],
})

X = df[["study_hours", "sleep_hours", "practice_count"]]
y = df["score"] >= 60 # astype(int) -> T/F 값을 1/0 정수로 변환

print(f"학생 {len(X)} 명, X : {X.shape[1]}개") # len() = 행 개수 출력, shape[1] = shape 값 (행, 열) 중 열만 출력
print(df[["score"]].assign(passed=y))
```
## 데이터 분리 및 표준화
```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# 학습용 vs 테스트용 데이터 분할
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

# 표준화
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

print(f"학습 {len(X_train)}명, 테스트 {len(X_test)}명")
# iloc[행, 열]
print(f"첫 학습 학생의 공부시간: {X_train.iloc[0, 0]} 시간")
print(f"표준화 값: {X_train_scaled[0, 0]:.2f}")
```
## 모델 학습
```python
from sklearn.linear_model import LogisticRegression

# 표준화된 학습데이터 + 정답
model = LogisticRegression(max_iter=1000)
model.fit(X_train_scaled, y_train)

print("클래스 :", model.classes_.tolist())
print("가중치 :", model.coef_[0].round(3))
```
## 새로운 학생 데이터로 예측
```python
new = pd.DataFrame([[4, 7, 30]])
new_scaled = scaler.transform(new)

predict = model.predict(new_scaled)[0]

pass_proba = model.predict_proba(new_scaled)[0, 1]

print("예측 결과:", "합격" if predict else "불합격")
print(f"합격 확률: {pass_proba:.2%}")
```
---
```python
from sklearn.metrics import accuracy_score, confusion_matrix

# 학습에서 사용하지 않은 학생 3명으로 예측, 평가
test_pred = model.predict(X_test_scaled)

print("실제 정답: ", y_test.tolist())
print("예측 결과: ", test_pred.tolist())
print(f"정확도: {accuracy_score(y_test, test_pred):.4%}")
print(confusion_matrix(y_test, test_pred, labels=[False, True]))
```


