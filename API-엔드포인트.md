## 📡 API 엔드포인트

### 🔍 크롤링 API

#### 🩻 질병 크롤링 API

| HTTP Method | 엔드포인트                         | 설명                                           |
|-------------|------------------------------------|------------------------------------------------|
| `GET`       | `/api/crawl/disease/links`        | 질병 링크(이름 + URL + 신체계통) 크롤링        |
| `GET`       | `/api/crawl/disease/save-all`     | 전체 질병 상세 정보 크롤링 후 DB 저장          |

**질병 링크 크롤링 테스트**
```bash
http://localhost:8080/api/crawl/disease/links
```

**질병 상세 저장 실행**
```bash
http://localhost:8080/api/crawl/disease/save-all
````

---

#### 🏥 병원 크롤링 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/crawl/hospital/hospital-links` | 병원 목록(이름+URL) 크롤링 |
| `GET` | `/api/crawl/hospital/save-all` | 모든 병원 및 등록된 의사 정보 저장 |

**병원 및 의사 정보를 저장**
```bash
http://localhost:8080/api/crawl/hospital/save-all
```
---

### 📊 엔티티 관련 API

#### 🏷️ 진료과 API

| HTTP Method | 엔드포인트         | 설명                      |
|-------------|--------------------|---------------------------|
| `GET`       | `/api/specialties` | 전체 진료과 목록 조회     |

**전체 진료과 조회**
```bash
http://localhost:8080/api/specialties
```

---

#### 🏥 병원 정보 API

| HTTP Method | 엔드포인트                                                                                      | 설명                                                                 |
|-------------|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `GET`       | `/api/hospitals/count`                                                                          | 병원 데이터 개수 조회                                                |
| `GET`       | `/api/hospitals/search?keyword={병원명}&page=0&size=10`                                         | 병원명으로 검색 (페이징 지원)                                       |
| `GET`       | `/api/hospitals/search/address?keyword={주소}&page=0&size=10`                                   | 주소 기반 병원 검색 (페이징 지원)                                   |
| `GET`       | `/api/hospitals?page=0&size=10`                                                                 | 전체 병원 목록 조회 (페이징 지원)                                   |
| `GET`       | `/api/hospitals/{id}`                                                                           | 특정 병원 ID로 병원 정보 조회                                       |
| `GET`       | `/api/hospitals/distance?lat={위도}&lng={경도}&page=0&size=10`                                  | 위치 기반으로 거리 순 병원 검색                                     |
| `GET`       | `/api/hospitals/filter?lat={위도}&lng={경도}&distance={거리(m)}&specialties=피부과&sortBy=name&page=0&size=10` | 진료과 필터 + 거리 제한 + 정렬 기준으로 병원 검색 (복합 조건 검색) |

**병원 개수 조회**
```
http://localhost:8080/api/hospitals/count
```

**병원명으로 검색**
```
http://localhost:8080/api/hospitals/search?keyword=베이드의원&page=0&size=10
```

**주소로 병원 검색**
```
http://localhost:8080/api/hospitals/search/address?keyword=강남&page=0&size=10
```

**전체 병원 목록 조회**
```
http://localhost:8080/api/hospitals?page=0&size=10
```

**병원 ID로 단일 병원 조회**
```
http://localhost:8080/api/hospitals/H0000238449
```

**위치 기반 병원 정렬 (거리순)**
```
http://localhost:8080/api/hospitals/distance?lat=37.4979&lng=127.0276&page=0&size=10
```

**거리 + 진료과 필터 + 정렬 기준 검색**
```
http://localhost:8080/api/hospitals/filter?lat=37.4979&lng=127.0276&distance=5000&specialties=피부과&sortBy=distance&page=0&size=10
```

--- 

#### 👨‍⚕️ 의사 정보 API

| HTTP Method | 엔드포인트                                     | 설명                                       |
|-------------|------------------------------------------------|--------------------------------------------|
| `GET`       | `/api/doctors/count`                           | 전체 의사 데이터 개수 조회                  |
| `GET`       | `/api/doctors/search?keyword=이름&page=0&size=10` | 의사 이름으로 검색 (페이징 지원)           |
| `GET`       | `/api/doctors?page=0&size=10`                  | 전체 의사 목록 조회 (페이징 지원)           |
| `GET`       | `/api/doctors/{id}`                            | 특정 의사 정보 조회                         |

**의사 개수 조회**
```bash
http://localhost:8080/api/doctors/count
```

**특정 의사 이름으로 검색**
```bash
http://localhost:8080/api/doctors/search?keyword=남호석&page=0&size=10
```

**전체 의사 목록 조회**
```bash
http://localhost:8080/api/doctors?page=0&size=10
```

**특정 의사 ID로 조회**
```bash
http://localhost:8080/api/doctors/U0000206325
```

--- 

#### 🧾 불용어(stopword) API

| HTTP Method | 엔드포인트              | 설명                              |
|-------------|-------------------------|-----------------------------------|
| `GET`       | `/api/stopwords`        | 전체 불용어 목록 조회             |
| `GET`       | `/api/stopwords/initialize` | 불용어 데이터 초기화 및 저장       |

**전체 불용어 조회**
```bash
http://localhost:8080/api/stopwords
```

**불용어 초기화**
```bash
http://localhost:8080/api/stopwords/initialize
```

--- 

#### 🤒 증상 API

| HTTP Method | 엔드포인트                                                          | 설명                                           |
|-------------|---------------------------------------------------------------------|------------------------------------------------|
| `GET`       | `/api/symptoms/count`                                               | 전체 증상 개수 조회                            |
| `GET`       | `/api/symptoms`                                                     | 전체 증상 목록 조회 (페이징 지원)              |
| `GET`       | `/api/symptoms/{id}`                                                | 단일 증상 조회                                 |
| `GET`       | `/api/symptoms/filter?start=가&end=나&page=0&size=10`               | 특정 초성 범위로 증상 목록 조회 (페이징 지원)  |
| `GET`       | `/api/symptoms/filter/count?start=가&end=나`                        | 특정 초성 범위로 증상 개수 조회                |
| `DELETE`    | `/api/symptoms/{id}`                                                | 증상 삭제                                      |

**전체 증상 개수 조회**
```bash
http://localhost:8080/api/symptoms/count
```

**전체 증상 목록 조회**
```bash
http://localhost:8080/api/symptoms?page=0&size=10
```

**단일 증상 조회**
```bash
http://localhost:8080/api/symptoms/1008
```

**초성 범위로 증상 목록 조회**
```bash
http://localhost:8080/api/symptoms/filter?start=가&end=나&page=0&size=10
```

**초성 범위로 증상 개수 조회**
```bash
http://localhost:8080/api/symptoms/filter/count?start=가&end=나
```

**증상 삭제**
```bash
http://localhost:8080/api/symptoms/1008
```


---

#### 🧬 가공 질병 API

| HTTP Method | 엔드포인트                          | 설명                                |
|-------------|-------------------------------------|-------------------------------------|
| `GET`       | `/api/diseases/processed/count`     | 전체 가공된 질병 데이터 개수 조회   |
| `GET`       | `/api/diseases/processed`           | 가공된 질병 목록 조회 (페이징 지원) |
| `GET`       | `/api/diseases/processed/{id}`      | 특정 가공 질병 데이터 조회          |

**가공 질병 개수 조회**
```bash
http://localhost:8080/api/diseases/processed/count
```

**가공 질병 목록 조회**
```bash
http://localhost:8080/api/diseases/processed?page=0&size=10
```

**특정 질병 조회 (ID: 1)**
```bash
http://localhost:8080/api/diseases/processed/1
```

---

### 🗂️ 행정구역 API

| HTTP Method | 엔드포인트                                               | 설명                                                     |
|-------------|----------------------------------------------------------|----------------------------------------------------------|
| `GET`       | `/api/administrative-regions`                            | 전체 행정구역 목록 조회 (페이징 지원)                   |
| `GET`       | `/api/administrative-regions/sido?sido=경기도&page=0&size=10` | 시도명으로 검색 (페이징 지원)                        |
| `GET`       | `/api/administrative-regions/sgg?sgg=김해시&page=0&size=10`   | 시군구명으로 검색 (페이징 지원)                      |
| `GET`       | `/api/administrative-regions/umd?umd=고덕동&page=0&size=10`   | 읍면동명으로 검색 (페이징 지원)                      |
| `GET`       | `/api/administrative-regions/ri?ri=서리&page=0&size=10`       | 리명으로 검색 (페이징 지원)                          |

**전체 조회**
```
http://localhost:8080/api/administrative-regions?page=0&size=10
```

**시도명으로 검색**
```
http://localhost:8080/api/administrative-regions/sido?sido=경기도&page=0&size=10
```

**시군구명으로 검색**
```
http://localhost:8080/api/administrative-regions/sgg?sgg=김해시&page=0&size=10
```

**읍면동명으로 검색**
```
http://localhost:8080/api/administrative-regions/umd?umd=고덕동&page=0&size=10
```

**리명으로 검색**
```
http://localhost:8080/api/administrative-regions/ri?ri=서리&page=0&size=10
```

---

### 🗺️ 지도 관련 API
#### 📍 좌표 변환 API

| HTTP Method | 엔드포인트         | 설명                                 |
|-------------|--------------------|--------------------------------------|
| `GET`       | `/api/geolocation` | 주소를 통해 위도/경도 좌표 반환      |

**주소 → 좌표 변환 요청**
```bash
http://localhost:8080/api/geolocation?address=서울 강남구
```

---

### 🩺 자가진단 관련 API
#### 🩺 자가진단 API

| HTTP Method | 엔드포인트                         | 설명                            |
|-------------|------------------------------------|---------------------------------|
| `POST`      | `/api/self-diagnosis/keywords`     | 증상 키워드 기반 자가진단 수행 |

**자가진단 요청 (POST)**
```bash
POST http://localhost:8080/api/self-diagnosis/keywords
Content-Type: application/json

[
  "기침",
  "두통",
  "열"
]
```

---

### 🔨 테스트 관련 API
#### 🧪 테스트 API

| HTTP Method | 엔드포인트                                               | 설명                                               |
|-------------|----------------------------------------------------------|----------------------------------------------------|
| `GET`       | `/api/test/place/images?hospitalName={병원명}`          | 병원명을 기반으로 네이버 이미지 크롤링 테스트     |
| `GET`       | `/api/test/symptoms`                                     | 증상 텍스트로부터 주요 증상 키워드 추출 테스트     |
| `GET`       | `/api/test/specialties`                                  | 질병명 + 증상 키워드를 기반으로 진료과 추출 테스트 |

**병원 이미지 테스트**
```bash
http://localhost:8080/api/test/place/images?hospitalName=베이드의원
```

**증상 키워드 추출 테스트**
```bash
http://localhost:8080/api/test/symptoms
```

**진료과 추출 테스트**
```bash
http://localhost:8080/api/test/specialties
```

