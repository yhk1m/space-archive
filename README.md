# SpaceArchive (스페이스 아카이브)

바이브 코딩으로 수업 자료를 만들 때 쓰는 정확한 공간 데이터 아카이브입니다. AI가 경계나 강줄기를 어림으로 지어내지 않도록, 출처가 분명한 데이터를 주소 하나로 불러다 쓰게 하는 것이 목적입니다. 사회와 과학은 물론 국어, 외국어, 수학, 예술, 체육까지 지도가 필요한 어느 교과에서든 쓸 수 있습니다.

- 소개와 활용 안내: https://yhk1m.github.io/space-archive/
- 행정구역 탐색: https://yhk1m.github.io/space-archive/admin.html
- 3D 지형: https://yhk1m.github.io/space-archive/terrain.html
- 크로키: https://yhk1m.github.io/space-archive/croquis.html

![행정구역 탐색](docs/images/admin.png)

## 들어 있는 것

- **세계사 교과서 지도 76개**: 고등학교 「세계사」(미래엔) 교과서 지도를 벡터로 다시 그린 것입니다. 영역 473, 경로와 경계선 421, 지점 688개이고, 같은 나라를 지도별로 묶은 나라별 모음이 327개입니다.
- **한국사 시기별 영토**: 3D 지형과 크로키에서 바탕이나 구역으로 씁니다.
- **남북한 행정구역(1975~2026)**: 남한은 1975년부터 1995년까지 5년마다, 2000년부터는 해마다 있습니다. 단위는 국토 7대 권역, 전통 지역 구분, 시도, 시군구입니다. 북한은 현재 판(시도, 시군) 하나입니다.
- **주요 강과 고속도로**: 남북한 주요 강 23개와 남한 고속도로입니다. 지금 기준 한 판이라 연도를 바꿔도 같습니다.
- 좌표계는 EPSG:4326(경위도), 글자는 UTF-8입니다.

## 도구

### 행정구역 탐색 (`admin.html`)
연도, 단위, 범위(남한, 북한, 강, 고속도로)를 골라 경계를 봅니다.
- **재생과 모핑**: 한 해씩 넘기거나 재생하면, 합쳐지거나 나뉜 곳의 옛 경계가 새 경계로 바뀌는 모습을 보여 줍니다.
- **바뀐 곳 칠하기**: 앞 해와 경계가 달라진 곳, 소속 시도가 바뀐 시군구(예: 군위군이 경북에서 대구로)를 칠하고 목록으로 보여 줍니다. 이름만 바뀐 곳은 따로 나눕니다. 해안선만 다른 곳은 뺍니다.
- 검색, 넓이 보기, GeoJSON 내려받기, 출처 표시.

### 3D 지형 (`terrain.html`)
![3D 지형](docs/images/terrain.png)

구역을 고르고 「3D로 보기」를 누르면 해저까지 담은 3D 지형을 만듭니다.
- **구역 고르기**: 직접 그리기, 네모와 세모와 원 틀, 현대 국가, 대륙, 과거 영토, 행정구역.
- **덮기**: 교과서 지도, 행정구역 경계, 내 GeoJSON을 지형 위에 덮습니다.
- **보기**: 높이 과장(1~10배), 해수면 조절, 시점 바꾸기, 돌아가는 나침반, 더블클릭으로 회전 중심 옮기기.
- **단면도**: 지도에 선을 그으면 csat-chart.js 시험지 양식의 단면 그래프를 그립니다. PNG로 저장합니다.
- **내보내기**: 인터넷 없이 열리는 HTML 파일 하나로 내보냅니다.

### 크로키 (`croquis.html`)
지도 위에 펜, 형광펜, 화살표, 글자로 그리고 PNG나 GeoJSON으로 저장합니다. Equal Earth 도법, 지명을 가리는 학습지 모드, 바탕 레이어 고르기, 행정구역 덮기가 있습니다. 파일 하나에 모두 담겨 있어서 받아서 그대로 열어도 동작하고(바탕 지도 자료는 공개 CDN에서 받음), 고쳐서 다른 도구로 바꿔 쓰기 좋습니다.

## 바로 불러오기

```
https://cdn.jsdelivr.net/gh/yhk1m/space-archive@main/data/maps/{지도}/{파일}
```

한글 경로는 `encodeURIComponent`로 바꿔 넣습니다. 지도와 나라 목록은 `data/index.json`, 행정구역 목록과 출처는 `data/admin/index.json`에 있습니다.

## 교과서 지도 속성

| 속성 | 뜻 |
|---|---|
| `name`, `name_en` | 이름 |
| `period` | 범례가 가리키는 시기 |
| `kind` | 영역 종류: 국가, 세력권, 문명, 식민지, 종교, 기타 |
| `category` | 경로(정복과 원정로, 이동로, 교역로, 항해로, 진격로, 경계선), 지점(수도, 도시, 격전지, 항구, 유적) |
| `year` | 지점의 연도 |
| `legend` | 교과서 범례 문구 |
| `source`, `volume`, `page` | 교과서 권과 쪽 |
| `coast_snap`, `border_snap`, `geometry_source` | 해안과 국경 맞춤 여부 |

## 교과서 지도를 만든 방법

1. 지도마다 기준점 12~50개로 지리참조했습니다.
2. PDF 벡터 도형에서 영역과 경로를 뽑았습니다(일부는 색으로 나눔).
3. 웹지도 기준으로 보정했습니다. 가장 잘 맞는 투영과 박판 스플라인을 쓰고, 교과서 해안선과 Natural Earth 해안선의 대응점을 자동으로 찾았습니다.
4. 해안 쪽 테두리는 Natural Earth 10m 해안선에, 현대 국경과 나란한 구간은 국경선에 맞췄습니다. 현대 나라를 그린 지도(4권 201, 203, 204, 206, 210쪽)는 실제 국가 경계로 바꿨습니다.

옛 경계는 교과서 그림을 단순화한 만큼(수십 km) 실제와 다를 수 있습니다.

## 행정구역 자료 메모

- 경계 기준일: 1975~2015년은 연말, 2016년부터는 해마다 조금씩 다르고, 2020년부터는 7월 1일입니다. 정확한 날짜는 `data/admin/index.json`에 있습니다.
- 국토 7대 권역과 전통 지역 구분은 e-GIS의 병합(디졸브) 방식(turf union)으로 시도를 합쳐 연도마다 만들었습니다.
- 전통 지역 구분의 관동(남북 강원)은 시군 단위로 영동과 영서로 나눴습니다(분수령 기준, 태백은 영동).
- 다른 묶음이 필요하면 시군구 GeoJSON을 AI에게 주고 말로 합치거나 나누어 달라고 하면 쉽습니다.

## 실행하기

빌드 없이 정적 파일로 동작합니다. 로컬에서는 아무 정적 서버로 엽니다(예: `npx http-server -p 8080`). GitHub Pages로 배포합니다.

```bash
npm test                 # 3D 지형 계산, 크로키, 화살표, 행정구역 모듈 테스트 (Node 내장 테스트)
npm run build:croquis    # assets/sketch/*.js 로 croquis.html 다시 만들기
```

## 파일 구성

```
index.html             소개와 활용 안내, 지도 미리보기
admin.html             행정구역 탐색
terrain.html           3D 지형
croquis.html           크로키 (파일 하나로 빌드된 것)
assets/
  app.js, style.css    소개 페이지
  admin/               행정구역 탐색 코드
  terrain/             3D 지형 코드 (clip, dem, mesh, overlay, codec 등)
  sketch/              크로키 코드
  arrow.js             화살표 모양 (시나리오, 탐색기, 크로키 공통)
  seed.css, seed.js    단추, 칩, 입력칸 모양
data/
  maps/{권}권_p{쪽}_{지도 제목}/   영역, 경로, 지점 GeoJSON
  countries/{나라}/                나라별 모음
  lite/                            웹 시연용 가벼운 판, 한국사 영토, Natural Earth 국가
  admin/                           남북한 행정구역, 강, 고속도로
  index.json, 목록.csv, 국가별_목록.csv
tools/build-croquis.mjs  크로키 한 파일 만들기
tests/                   Node 테스트
```

## 자료 출처와 이용 조건

- 교과서 지도: 미래엔 고등학교 「세계사」 교과서 지도를 바탕으로 다시 그린 벡터 데이터만 담았고, 교과서 그림은 넣지 않았습니다. 교육과 비영리 목적으로 출처를 밝혀 자유롭게 쓸 수 있습니다.
- 해안선과 국경: Natural Earth(퍼블릭 도메인).
- 남한 행정구역: 본 데이터는 국가데이터처(옛 통계청) 통계지리정보서비스(SGIS, https://sgis.kostat.go.kr)에서 공공누리 제1유형으로 개방한 행정동 경계를 가공한 것이며(가공: vuski/admdongkor, https://github.com/vuski/admdongkor), CC BY 4.0으로 배포됩니다.
- 북한 행정구역: geoBoundaries(Runfola et al. 2020, https://www.geoboundaries.org), 원자료 World Food Programme, OCHA ROAP, CC BY 3.0 IGO.
- 강과 고속도로: OpenStreetMap contributors(ODbL 1.0).
- 3D 지형 고도와 수심: [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)(Terrarium, SRTM, GEBCO, ETOPO1 등).
- 한국사 시기별 영토: 史뿐史뿐 한국사 아틀라스 영토 자료.

인용: 김용현(2026). SpaceArchive: 교과서 지도 공간 데이터와 3D 지형. https://github.com/yhk1m/space-archive

## 라이선스

웹페이지 코드(`index.html`, `assets/`)는 MIT License입니다. 자세한 내용은 [LICENSE](LICENSE)에 있습니다. 데이터는 위 「자료 출처와 이용 조건」을 따릅니다.

## 만든 사람

© 2026 Yonghyun Kim  
문의: yhk1m@muse.ai
