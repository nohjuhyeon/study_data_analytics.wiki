## Visualization
* 데이터를 그래픽으로 표현하는 방법
* 복잡한 데이터를 직고간적으로 이해하고 분석하기 위해 사용
* 데이터의 추세, 패턴, 관계 등을 시각적으로 파악할 수 있으며, 이를 통해 통찰력을 얻거나 의사 결정에 도움을 줄 수 있음 

## matplotlib
* 파이썬의 가장 대표적인 시각화 라이브러리 중 하나.
* 데이터를 그래프로 시각화하는데에 많이 사용되며, 다양한 유형의 그래프를 생성할 수 있느 강력한 도구 중 하나.
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|mpl.rc()|matplotlib의 기본 설정을 변경하는 함수||
|mpl.rc('lines',linewidth=,linestyle='')|선의 두께와 스타일 변경||
|mpl.rc('font',family='',size=)|폰트와 크기 변경||
|mpl.rc('axes',titlesize=,labelsize=)|제목과 축 레이블 크기 변경||
|mpl.rc('xtick',labelsize=)|x축 레이블 크기 변경||
|mpl.rc('ytick',labelsize=)|y축 레이블 크기 변경||
</details>


### pyplot
  * 그래프를 생성하고, 그래프의 속성을 설정하고, 레이블을 추가하고, 스타일을 지정할 수 있음
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|plt.scatter(x=x_label,y=y_label)|산점도 그래프 작성||
|plt.title("title_name")|그래프의 제목 설정||
|plt.xlabel("x_label_name")|x축의 이름 설정||
|plt.ylabel("y_label_name")|y축의 이름 설정||
|plt.show()|그래프 보여주기||
||||
</details>

## seaborn
* matplotlib을 기반으로 한 통계용 그래픽스를 제공하는 패키지
* 다양한 종류의 그래프와 플롯을 생성할 수 있음

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|sns.histplot(data=data_name, x='column_name',kde=True)|히스토그램 그래프 작성|kde=True 시 밀도 추정 곡선을 추가 가능|
|sns.boxplot(data=data_name, x='column_name')|boxplot 그래프 작성||
|sns.countplot(data=data_name, x= 'column_name')|countplot 그래프 작성|order : order에 지정된 리스트의 순서로 표시 <br>hue : 각 범주 A 내에서 범주 B에 따라 다른 막대 그래프가 표시|
|sns.barplot(data=data_name, x="category_name", y="continual_name", estimator=estimator_param, order='index_list')|막대그래프 작성|estimator에 원하는 집계 방식 선택 가능<br>order를 통해 원하는 순서로 표시 가능|
|sns.lineplot(data=data_name, x="category_name", y="continual_name", estimator=estimator_param, order='index_list')|선그래프 작성|estimator에 원하는 집계 방식 선택 가능<br>order를 통해 원하는 순서로 표시 가능|
|sns.scatterplot(data=data_name, x='continual_name1',y='continual_name2', hue='category_name1', size = 'category_name2')|산점도 그래프 작성|hue,size를 통해 범주형 데이터의 분포도 확인 가능|
|sns.lmplot(data=data_name,x='continaul_name1',y='continual_name2', hue='category_name1', scatter=False)|산점도와 회귀직선을 보여주는 그래프 작성|scatter=False를 통해 산점도 삭제 가능|
|sns.jointplot(data=data_name,x='continaul_name1',y='continual_name2', hue='category_name1')|산점도와 히스토그램을 보여주는 그래프 작성||
|sns.pairplot(data=data_name,\[['column1', 'column2', 'column3', 'column4', 'column5']])|column간의 상관관계를 보여주는 그래프 작성||
</details>


## 단일 변수 시각화
* 이상치가 있는지 확인하고, 데이터 분포를 이해하기 사용
* 그래프를 통해 범주 간의 차이를 시각적으로 확인할 수 있음

### Histoglam
* 연속적인 데이터의 분포를 시각화하는데 사용
* 데이터의 범위를 여러 개의 구간으로 나누고, 각 구간에 속하는 데이터의 개수를 막대 그래프로 나타냄
* 데이터의 분포와 이상치를 파악하는데 유용

### Box Plot
* 데이터의 분포와 이상치를 시각화하는데 사용
* 데이터의 최솟값, 최댓값, 중간값, 사분위수 등의 정보를 시각적으로 나타냄

### Count Plot
* 범주형 데이터의 분포를 시각화하는데 사용
* 각 범주의 빈도를 나타내는 막대 그래프로, 범주 간의 비교를 수행할 수 있음.

## 다변수 시각화 
* 변수간의 상관 관계를 이해하고, 여러 변수의 분포를 비교하기 위해 사용.
* 데이터의 다양한 측면을 탐색하고 이해할 수 있으며, 이를 통해 변수 간의 관계 패턴, 군집 등을 파악하고 데이터에 대한 통찰력을 얻을 수 있음. 

### Bar Plot
* X : 범주 / Y : 연속
* 범주형 변수의 빈도나 비율을 시각화하는 데 사용
* 범주 간의 빈도나 비율을 비교하거나, 순위를 시각적으로 나타낼 수 있음
* 시간에 따른 범주형 볌주의 변화 추이를 보여줄 수도 있음 
* barplot

### 산점도
* X : 연속 / Y : 연속
* 두 개의 연속형 변수 간의 관계를 시각화하는 데 사용
* 변수 간의 상관 관계를 파악하고, 이상치가 있는지 탐지할 수 있음
* scatterplot(산점도만 표시), lmplot(산점도와 회귀직선 표시), jointplot(산점도와 히스토그램 표시)

### 회귀직선
* X : 연속 / Y : 연속
* 선형 회귀 모델에서 얻어진 예측값을 나타내는 선 
* 두 변수 간의 선형 관계를 모델링하는 방법으로, 독립 변수에 대한 종속변수의 예측값을 나타내는 선 
* 회귀 직선의 기울기는 변수 간의 관계의 방향성을 나타내며, 절편은 변수 간의 관계의 시작점을 나타냄
* lmplot(산점도와 회귀직선 표시)

### 상관관계
* 변수간 관계성을 보기 위한 지표
* -1 <= x <=  1
* 수치가 대략 |0.5| 이상인 경우 관계성이 있다고 볼 수 있음 
* .corr(지표로 표시), pairplot(그래프로 표시)

### Line Plot
* 데이터의 변화를 선으로 표현한 그래프
* 시간, 순서 또는 다른 연속적인 변수에 따른 데이터의 변화를 보여줌 
* linePlot

<details>
<summary></summary>

|code|설명|비고|
|--|--|--|
||||
</details>

