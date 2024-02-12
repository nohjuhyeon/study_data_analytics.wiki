## Pandas
* 데이터 처리와 분석을 위한 라이브러리로 행과 열로 이루어진 데이터 객체를 만들어 다룰 수 있음.
* 대용량의 데이터들을 처리하는데 매우 편리함
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|pd.read_csv('data_name')|csv로 되어있는 파일을 불러올 때 사용하는 함수|
</details>

## Series
* 1차원 데이터 배열로, 인덱스와 값으로 구성
* ex) [4,5,-3,8]
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|pd.Series(list)|series의 내용 출력||
|series_name.index|index  출력||
|series_name.values|values 출력||
|series_name.dtype|series 값들의 data type 출력||
</details>

## DataFrame 
* 2차원 데이터 배열로, 행과 열로 구성된 테이블 형태의 데이터 구조
* ex) : {'이름': ['홍길동', '김철수', '이영희'], '나이': [25, 30, 28], '성별': ['남', '남', '여'], '직업': ['학생', '회사원', '디자이너']}
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|pd.DataFrame(data)|dataframe 내용 출력||
|pd.DataFrame(data = data_name, columns = columns_name)|dataframe의 column을 원하는 값으로 지정||
|dataframe_name.index|index 출력||
|dataframe_name.columns|columns 출력||
|list(dataframe_name.columns)|columns를 리스트 형식으로 변경||
|dataframe_name.values |모든 values 출력||
|dataframe_name.head(int)|상위 int 만큼 출력| = dataframe_name[:2]|
|dataframe_name.tail(int)|하위 int 만큼 출력| = dataframe_name[-2:]|
|dataframe_name.info()|dataframe_name 의 정보 출력||
|dataframe_name.describe()|dataframe_name의 통계치 출력|
|dataframe_name[‘columns_name’].unique()|특정 column의 value 종류 출력|
|dataframe_name.sort_values(by=’columns_name’,ascending=True)|columns_name을 기준으로 오름차순|ascending=False일 때는 내림차순|
|dataframe_name.sort_values(by=[’columns_name1’,’columns_name2’],ascending=[True,False])|먼저 columns_name1을 기준으로 오름차순 정렬하고, 같은 값의 경우, columns_name2을 기준으로 내림차순 정렬|
|dataframe_name.value_counts()|value의 개수들을 내림차순으로 출력||
|dataframe_name.iloc[int]|정수를 이용하여 해당하는 index의  value 값을 출력||
|dataframe_name.loc[str]|문자를 이용하여 해당하는 index의  value 값을 출력||
|dataframe_name.loc[str1:str2]|str1에 해당하는 index의 str2에 해당하는 column 값 출력||
</details>

## datetime
* 날짜와 시간을 다루기 위한 파이썬의 내장 모듈
* 날짜, 시간, 날짜 및 시간을 조작하고 계산할 수 있음.
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|datetime(series_name.format=”%Y.%m.%d”)|yyyy.mm.dd 형식으로 구성되어 있는 series_name을 yyyy-mm-dd 형식의 시계형 데이터로 전환||
|dataframe_name.describe(include=[‘datetime’], datetime_is_numeric=True)|datetime 형식으로 되어있는 데이터를 수치형으로 볼 때||
|dataframe_name.describe(include=[‘datetime’], datetime_is_numeric=False)|datetime 형식으로 되어있는 데이터를 수치형으로 볼 때||
|datetime_name.dt.year|datetime의 년도 추출||
|datetime_name.dt.month|datetime의 월 추출||
|datetime_name.dt.day|datetime의 일 추출||
|datetime_name.dt.quarter|datetime의 분기 추출||
|datetime_name.dt.isocalendar().week|datatime의 주차 추출||
</details>

## datatype
* 데이터의 형태에 따라 분석 방식이 달라지기 때문에 분석하기 전에 데이터의 형태를 먼저 파악해야 함.
* 수치형 데이터 : 관측된 값이 수치로 측정되는 자료
  * 연속형 데이터 : 키, 몸무게와 같이 값이 연속적인 자료
  * 이산형 데이터 : 자동차 사고 건수와 같이 값이 셀 수 있는 자료
  * 연속형 데이터는 무한히 세분화될 수 있는 데이터(ex : 키, 몸무게)이고, 이산형 데이터는 정수 값이나 카테고리로 분류되는 데이터(ex : 학생 수, 자동차 사건 건수)를 의미
* 범주형 데이터 : 관측 결과가 몇 개의 범주 또는 항목의 형태로 나타나는 자료
  * 범주형 데이터여도 표현 방식을 숫자로 할 수 있는데, 이 숫자가 실질적인 값의 크기를 가지고 있는 것이 아니기 때문에 범주형 데이터로 구분해야함. 
  * 순서형 데이터 : 선호도와 같이 범주간에 순서의 의미가 있는 자료
  * 명목형 데이터 : 혈액형과 같이 범주간에 순서의 의미가 없는 자료

### 수치형 데이터의 분석 요소
* count : null을 제외한 series의 개수
* mean : 데이터들의 평균값
* std : 데이터들의 표준편차
* 50% : 중간값
* min : 최소값
* max : 최대값 

### 범주형 데이터의 분석 요소
* count : null을 제외한 series의 개수  
* unique : 중복된 값을 제외한 고유한 값의 개수
* top : 고유한 값 중 가장 많은 값
* freq : 가장 많은 값의 빈도 수 

## 피벗 테이블
* 데이터프레임에서 데이터를 다양한 방식으로 재구성하는 기능을 제공하는 도구
* 원하는 형태로 데이터를 행과 열에 따라 그룹화하고 집계할수 있음.
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|pd.pivot_table(data=data_name,index=['column_name'], values=['column_name'],columns = ['column_name],aggfunc='aggregation_function')|pivot table 작성||
|data|pivot table을 생성할 데이터프레임을 지정||
|values|집계할 값의 열을 지정||
|index|pivot table의 행 인덱스로 사용할 열을 지정||
|columns|pivot table의 열 인덱스로 사용할 열을 지정||
|aggfunc|집계 함수를 지정. 기본값은 평균(mean)이며, 다른 함수(합계: sum, 개수: count)을 사용할 수 있음.||
|.reset_index(inplace=True)|index 값을 초기화||
|.set_index(‘column_name’,inplace=True)|index 값 지정||
</details>

## 데이터 필터링
* 데이터 프레임에서 특정 조건을 만족하는 행 또는 열을 선택하는 작업
* 데이터를 분석하고 원하는 데이터를 추출하거나 조작하는데 사용
* 사용 목적
  * 특정 조건을 만족하는 데이터 추출
  * 특정 조건을 만족하는 데이터 집계
  * 이상치 제거
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|df_temp.loc[df_temp[‘나이']>=30]|boolean indexing 방식 필터링||
|df_temp.query(“나이 >= 30”)|query 필터링||
|df_temp.sort_values(by='column_name',ascending=True)|column_name 기준으로 오름차순|ascending=False일 경우 내림차순|
|series_name.apply(function_name)|특정 데이터에 함수를 적용할 때 사용||
|column_name.str.startswith('')|특정 문자로 시작하는 값을 찾을 때 사용||
|column_name.str.contains('')|특정 문자가 포함된 값을 찾을 때 사용||
|column_name.str.endswith('')|특정 문자로 끝나는 값을 찾을 때 사용||
</details>

## 데이터 전처리
* 데이터를 분석하기 전에 데이터를 정제하고 준비하는 과정
* 데이터의 품질을 향상시키고 분석의 정확성과 유효성을 확보하기 위해 필요함.
* 결측치 : 누락된 데이터
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|.isnull()|결측치 확인||
|.isnull().sum()|결측치의 합계 확인||
|.dropna(inplace=True)|결측치 제거||
|.dropna(subset=[‘column_name’'])|특정 column의 결측치만 제거||
|.fillna(‘values’,inplace=True)|결측치를 특정 값으로 변환||
</details>

* 이상치 : 다른 데이터와 동떨어진 값으로, 데이터 분석에 부정적인 영향을 미칠 수 있음

<details open>
<summary>boxplot으로 확인하기</summary>

|code|설명|비고|
|--|--|--|
|sns.boxplot(data=’data_frame_name’)|boxplot에서 벗어난 위치에 있는 점들로 이상치 확인||
</details>

<details open>
<summary>사분위수 범위로 확인하기</summary>

|이름|설명|비고|
|--|--|--|
|Q1|df_temp[‘column_name’].describe().loc[‘25%’]|np.percentile(df_temp[‘column_name’],25)|
|Q2|df_temp[‘column_name’].describe().loc[‘50%’]|np.percentile(df_temp[‘column_name’],50)|
|Q3|df_temp[‘column_name’].describe().loc[‘75%’]|np.percentile(df_temp[‘column_name’],75)|
|Q4|df_temp[‘column_name’].describe().loc[‘100%’]|np.percentile(df_temp[‘column_name’],100)|
|IQR|Q3 - Q1||
|이상치 기준|이상치 < Q1- 1.5*IQR or 이상치 > Q3 + 1.5*IQR||
</details>

* 중복값: 값이 똑같은 데이터로, 정확한 결과를 얻기 위해 제거해야 할 수도 있음 
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|.drop_duplicates()|중복값 제거||
|.drop_duplicates(subset=’column_name’)|특정 column의 중복값 제거||
</details>

## 수치형 데이터 범주형 데이터로 변환하기 
* 수치형 데이터를 구간으로 나눠서 데이터의 분포를 분석하기 위해 범주형 데이터로 변환하기도 함.
* 이상치를 처리하는데에도 활용할 수 있음.

<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|
|pd.cut(x=’series_name’,bins = range, labels = index_names)|||
|range|[0,9,19,29,39,49]|len(range) = 6|
|index_names|[1-10,11-20,31-40,41-50]|len(index_names) = 5|
</details>

## 데이터 병합하기
* 데이터프레임이나 테이블을 기준으로 공통된 열을 사용하여 데이터를 결합하는 작업
* 여러 개의 데이터를 정리하고 필요한 정보만 포함한 데이터 프레임을 생성할 수 있음 
* 기존 데이터에 새로운 열을 추가할 수 있음
<details>
<summary>codes</summary>

|code|설명|비고|
|--|--|--|

|pd.concat(objs=[data_name1,data_name2,data_name3])|데이터 병합||
</details>