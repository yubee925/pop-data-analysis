# 수도권 시군구 인구 변화 시각화

서울·경기·인천의 행정경계 데이터와 연도별 주민등록 인구 데이터를 결합해, **2008~2023년 시군구별 총인구 변화**를 인터랙티브 지도로 시각화한 실습입니다.

2025년 1학기 **스마트시티의 이론과 실제** 수업 실습

## 실습 내용

### 1. 행정경계 데이터 가공
- 전국 행정동 경계(GeoJSON)에서 서울특별시·경기도·인천광역시만 추출
- 시도명과 시군구명을 합친 `name` 컬럼 생성
- 행정동 단위 폴리곤을 `dissolve`로 **시군구 단위로 공간 병합**
- Plotly `choropleth_mapbox`로 수도권 시군구 경계 지도 작성
- `simplify(tolerance=0.01)`로 경계를 단순화해 지도 렌더링을 가볍게 처리

### 2. 인구 데이터 매핑
- 서울·인천·경기 인구 CSV(EUC-KR)를 불러와 하나로 통합
- 2008~2023년 `총인구수` 컬럼을 `melt`로 연도별 long 형식으로 변환
- `행정구역` 문자열에서 시군구 코드를 추출해 경계 데이터와 병합

### 3. 시군구 단위 연도별 인구 변화 시각화
- `animation_frame="year"`를 사용한 **연도별 애니메이션 Choropleth 지도** 작성
- 결과를 `population_map.html`로 저장

### Quiz
- 경계를 단순화할 때 시군구 사이에 틈이 생기는 문제의 원인과 해결 방법 찾기 (TopoJSON 기반 단순화 등)
- Mapbox로 원하는 베이스맵을 직접 디자인해 적용해 보기

## 사용 기술

Python · pandas · GeoPandas · Plotly (choropleth_mapbox)

## 폴더 구조

```
pop_data_analysis_student.ipynb   실습 노트북
data/
├── pops/
│   ├── pop_seoul.csv             서울 시군구별 인구 (2008~2023)
│   ├── pop_gyunggi.csv           경기 시군구별 인구
│   └── pop_incheon.csv           인천 시군구별 인구
└── HangJeongDong_ver20230101.geojson   (용량 문제로 저장소에서 제외)
```

## 데이터

- **행정동 경계**: `HangJeongDong_ver20230101.geojson` — 파일 크기(34MB) 때문에 저장소에 포함하지 않았습니다. [vuski/admdongkor](https://github.com/vuski/admdongkor)에서 같은 버전을 받아 `data/` 폴더에 넣으면 됩니다.
- **인구**: 시군구별 연도별 총인구수·세대수·남녀 인구수 (주민등록 인구통계 형식)

## 실행 방법

```bash
pip install pandas geopandas plotly gdown
jupyter notebook pop_data_analysis_student.ipynb
```
