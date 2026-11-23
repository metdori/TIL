# KANT DAY 21

## Data Frame
- matplotmib = 데이터 분석 결과를 차트나 그래프로 화면에 띄울 때 쓰는 기본 시각화 도구
- seaborn = 히트맵, 분포도 등 matplotlib 기반의 세련된 통계 그래프 시각화 도구
```bash
uv add numpy pandas matplotlib seaborn ipykernel
```
```python
import pandas as pd
import numpy as np
import seaborn as sns

print("pandas:", pd.__version__, "numpy:", np.__version__, "seaborn:", sns.__version__)
```
---
Ctrl + Shift + P -> Developer: Reload Window (현재 Vscode 새로고침)
---

- seaborn 라이브러리에 내장된 연습용 'titanic' Dataset 을 데이터프레임 형태로 로드 후 'df' 로 지정
```python
df = sns.load_dataset('titanic')
df.head(5)
```

- df 데이터프레임의 행과 열 개수 표시
```python
df.shape
```

- 데이터프레임 상세 정보 (int64 = 64비트정수, float64 = 64비트실수 (NaN도 실수), category = 범주형데이터 (First, Second ...), bool = 불리언 (참, 거짓))
```python
df.info()
```

- 표에 있는 숫자형 열들의 핵심 요약 통계량 (count = 비어있지 않은 개수, mean = 평균, std = 표준편차, 25% = 25% 위치의 값)
```python
df.describe()
```

- 각 열의 널(NaN) 개수 합계량
```python
df.isnull().sum()
```

- .loc = location 원하는 행과 열만 선택하는 인덱서 [원하는 행, 원하는 열] / head() = 자동으로 5개 행만 출력
```python
empty_age = df["age"].isnull()
print("나이 빈칸:", empty_age.sum(), "명")
df.loc[empty_age, ["sex", "age", "class"] ].head()
```

- round(~,2) = 소숫점 해당자리까지 반올림, mean = 평균, median = 중앙값
```python
print("평균", round(df["age"].mean(), 2))
print("중앙값", round(df["age"].median(), 2))
```

- fillna = 빈칸(NaN)만 새로운 값으로 채우는 메소드, df["열"] = df["열"].fillna(새로운값)
```python
mean_age = df["age"].mean()
df.loc[:, "age"] = df["age"].fillna(mean_age) # : = 모든 행
```
- 빈칸을 채워서 비어있는 age 값이 없게 됨, empty_age 출력하면 비어있었던 행들의 age 값이 mean_age 로 바뀐 걸 확인 가능
```python
# df["age"].isnull().sum() # 비어있는 값이 없게 됨
df.loc[empty_age, ["sex", "age", "class"] ].head()
```

- embark = 승선하다, value_counts = 특정 열에 어떤 값들이 몇 번씩 들어갔는지 카운트, dropna=False = NaN 값들도 카운트
```python
df["embark_town"].value_counts(dropna=False)
```

- mode = 최빈값, [0] = 공동1등일 경우 0번째 알파벳순서값으로 지정
```python
mode_town = df["embark_town"].mode()[0]
print("최빈값:", mode_town)
```

- 오른쪽 = embark_town 의 비어있는 값을 mode_town 으로 채운 데이터프레임을 왼쪽 = embark_town 모든 행에 덮어씌운다
```python
df.loc[:, "embark_town"] = df["embark_town"].fillna(mode_town)
df["embark_town"].value_counts(dropna=False)
```

- embarked_town 문자열의 첫글자를 embarked 열의 모든 값에 덮어씌운다 / embarked, embarked_town 모두 빈칸 없어짐
```python
df.loc[:, "embarked"] = df["embark_town"].str[0]
df[["embarked", "embark_town"]].isnull().sum()
```

- df 데이터프레임 표를 조회, 맨 위 5줄과 맨 아래 5줄만 잘라서 보여줌
```python
df
```

- category 데이터 타입
```python
print(df["deck"].dtype) # 'deck' 열의 데이터 타입 = category
df["deck"].cat.categories # .cat.categories = category 목록 출력, cat = categorical

df["deck"].cat.add_categories("Unknown") # category 목록에 "Unknown" 추가 
df["deck"].cat.remove_categories("Unknown") # category 목록에 "Unknown" 제거
df["deck"] = df["deck"].fillna("Unknown") # category 데이터 타입은 목록에 없는 값 지정 불가능
df["deck"] = df["deck"].cat.add_categories("Unknown").fillna("Unknown") # 목록에 추가하고 지정해서 덮어씌우기

print(df["deck"].cat.categories.to_list()) # category 목록을 리스트 형식으로 출력
print(df["deck"].value_counts()) # category 목록의 각 값들의 개수 출력
```

- 데이터프레임의 NaN 개수 총합
```python
df.isnull().sum()
```

- fare = 요금, 튀는 값(이상수치) 확인
```python
print(df["fare"].quantile([0.25, 0.5, 0.75])) # quantile = 분위수, 작은 값부터 나열해서 해당 % 위치의 값 출력 (아래랑 결과 동일)
df["fare"].describe()[["25%", "50%", "75%"]] # describe() 명령어 중에서 해당 % 값 출력 (위에랑 결과 동일)

# IQR 계산 (Q3 - Q1) # IQR = Interquartile Range 사분위수 범위, 데이터의 가운데 50%가 몰려 있는 구간의 폭
# 이상수치 (Q3 + 1.5 * IQR)

q1 = df["fare"].quantile(0.25)
q3 = df["fare"].quantile(0.75)
iqr = q3 - q1
upper = q3 + 1.5*iqr # upper = 상한선, 이상치 기준선 (이 값 이상은 이상수치로 정의)

# Q1, Q3, IQR, UPPER 출력
print(f"Q1={q1:.2f}, Q3={q3:.2f}, IQR={iqr:.2f}, UPPER={upper:.2f}") # :.2f = f-string 명령어 ( .2 = 소숫점 2자리까지만, f = float 실수 형태로 출력)
print("이상 승선요금:", (df["fare"] > upper).sum(), "명")
```

- 512 이상의 요금을 낸 행 조회
```python
df[ df["fare"] > 512 ]
```

- len(df) = 데이터프레임 전체 행 개수, .copy() = 독립된 복사본 생성
```python
before = len(df) # 기존 df 행 개수를 before 로 지정
df = df [ df["fare"] < 512 ].copy() # 512 미만 요금의 행 개수 복사본을 df 로 다시 지정
print(before, "=>", len(df)) # 기존 df 행 개수 => 복사본 df 행 개수 
```

- duplicate = 복제하다, duplicated() = 중복여부 T/F 형식으로 출력, sum() = T 개수만 지정, (keep=Falae) = duplicated()는 원래 중복되는 값 중 두번째만 False 출력
```python
print("중복 행:", df.duplicated().sum(), "개")
df[df.duplicated(keep=False)].sort_values(["fare", "age"]).head(5) # keep=False 으로 중복되는 값들 모두 지정, sort_values = 해당 열 순서로 나열
```

- 한글 폰트 설정, 그래프 출력
```python
import platform # 컴퓨터 운영체제 확인하는 파이썬 도구
import matplotlib.pyplot as plt # matplotlib 라이브러리 내에 그래프 그리는 pyplot 를 plt 로 지정

os_name = platform.system() = 컴퓨터 OS 를 확인해서 os_name 으로 지정

if os_name == "Windows":
    plt.rcParams["font.family"] = "Malgun Gothic" # 만약 윈도우, 그래프의 기본 글꼴을 '맑은 고딕(Malgun Gothic)' 으로 지정
elif os_name == "Darwin":
    plt.rcParams["font.family"] = "AppleGothic" 만약 애플, 그래프의 기본 글꼴을 '애플고딕(AppleGothic)' 으로 지정

# 나이 분포 차트
fig, ax = plt.subplots(figsize=(6,4)) # fig = figure 도형, ax = axes 축, fig 도형크기를 가로 6인치, 세로 4인치로 지정 / ax 미지정하면 자동으로 1행1열
ax.hist(df["age"], bins=20, color="blue", edgecolor="black") # 히스토그램(Histogram) 출력, bins = 구간 개수
ax.set_title("나이분포") # 타이틀명 지정
ax.set_xlabel("나이(세)") # x 가로축명 지정
```





