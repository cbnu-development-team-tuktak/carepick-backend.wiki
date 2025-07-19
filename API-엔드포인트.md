## 📡 API 엔드포인트

### 🔍 크롤링 API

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
#### 🦠 질병 API

| HTTP Method | 엔드포인트                                      | 설명                                |
|-------------|--------------------------------------------------|-------------------------------------|
| `GET`       | `/api/diseases`                                  | 전체 질병 목록 조회 (페이징 지원)   |
| `GET`       | `/api/diseases/search/name`                      | 질병명으로 검색                     |
| `GET`       | `/api/diseases/search/category`                  | 분류명으로 검색                     |
| `GET`       | `/api/diseases/search/body-system`               | 신체계통명으로 검색                 |
| `GET`       | `/api/diseases/search/specialty`                 | 진료과명으로 검색                   |

**전체 질병 목록 조회**
```bash
http://localhost:8080/api/diseases?page=0&size=20
```

**질병명으로 검색**
```bash
http://localhost:8080/api/diseases/search/name?name=감기&page=0&size=20
```

**분류명으로 검색**
```bash
http://localhost:8080/api/diseases/search/category?category=호흡기계&page=0&size=20
```

**신체계통명으로 검색**
```bash
http://localhost:8080/api/diseases/search/body-system?system=소화기&page=0&size=20
```

**진료과명으로 검색**
```bash
http://localhost:8080/api/diseases/search/specialty?specialty=내과&page=0&size=20
```

---

#### 🗂️ 행정구역 API

| HTTP Method | 엔드포인트                                               | 설명                                                     |
|-------------|----------------------------------------------------------|----------------------------------------------------------|
| `GET`       | `/api/administrative-regions/crawl/sido`                | 시도 목록을 크롤링하여 CSV로 저장                        |
| `GET`       | `/api/administrative-regions/crawl/sgg`                 | 시군구 목록을 크롤링하여 CSV로 저장                      |
| `GET`       | `/api/administrative-regions/crawl/umd`                 | 읍면동 목록을 크롤링하여 CSV로 저장                      |
| `GET`       | `/api/administrative-regions/clear`                     | 모든 행정구역 데이터를 삭제                              |
| `GET`       | `/api/administrative-regions/sido/save`                 | 시도 목록을 CSV에서 읽어 DB에 저장                        |
| `GET`       | `/api/administrative-regions/sgg/save`                  | 시군구 목록을 CSV에서 읽어 DB에 저장                      |
| `GET`       | `/api/administrative-regions/umd/save`                  | 읍면동 목록을 CSV에서 읽어 DB에 저장                      |
| `GET`       | `/api/administrative-regions/sidos?page=0&size=10`      | 전국 시/도 상세 목록 조회 (페이징 지원)                   |
| `GET`       | `/api/administrative-regions/sggs?page=0&size=10`       | 전국 시/군/구 상세 목록 조회 (페이징 지원)                |
| `GET`       | `/api/administrative-regions/umds?page=0&size=10`       | 전국 읍/면/동 상세 목록 조회 (페이징 지원)                |
| `GET`       | `/api/administrative-regions/sggs/by-sido?sido=서울특별시&page=0&size=10` | 특정 시/도의 시군구 목록 조회 (페이징 지원)   |
| `GET`       | `/api/administrative-regions/umds/by-sgg?sgg=강남구&page=0&size=10`     | 특정 시군구의 읍면동 목록 조회 (페이징 지원) |


**시도 목록 크롤링**
```
GET http://localhost:8080/api/administrative-regions/crawl/sido
```

**시군구 목록 크롤링**
```
GET http://localhost:8080/api/administrative-regions/crawl/sgg
```

**읍면동 목록 크롤링**
```
GET http://localhost:8080/api/administrative-regions/crawl/umd
```

**모든 행정구역 삭제**
```
GET http://localhost:8080/api/administrative-regions/clear
```

**시도 CSV 저장**
```
GET http://localhost:8080/api/administrative-regions/sido/save
```

**시군구 CSV 저장**
```
GET http://localhost:8080/api/administrative-regions/sgg/save
```

**읍면동 CSV 저장**
```
GET http://localhost:8080/api/administrative-regions/umd/save
```

**전국 시/도 목록 조회**
```
GET http://localhost:8080/api/administrative-regions/sidos?page=0&size=10
```

**전국 시/군/구 목록 조회**
```
GET http://localhost:8080/api/administrative-regions/sggs?page=0&size=10
```

**전국 읍/면/동 목록 조회**
```
GET http://localhost:8080/api/administrative-regions/umds?page=0&size=10
```

**특정 시도의 시군구 목록**
```
GET http://localhost:8080/api/administrative-regions/sggs/by-sido?sido=서울특별시&page=0&size=10
```

**특정 시군구의 읍면동 목록**
```
GET http://localhost:8080/api/administrative-regions/umds/by-sgg?sgg=강남구&page=0&size=10
```

---

### 🩺 자가진단 API
#### 🦠 질병 예측

| HTTP Method | 엔드포인트                                | 설명                                                   |
|-------------|-------------------------------------------|--------------------------------------------------------|
| `GET`       | `/api/self-diagnosis/natural/mini`        | 자연어 기반 질병 예측 (mini 모델, 쿼리 파라미터 방식) |
| `POST`      | `/api/self-diagnosis/natural/mini`        | 자연어 기반 질병 예측 (mini 모델, JSON 본문 전달)     |
| `GET`       | `/api/self-diagnosis/natural/advanced`    | 자연어 기반 질병 예측 (advanced 모델, 쿼리 방식)       |
| `POST`      | `/api/self-diagnosis/natural/advanced`    | 자연어 기반 질병 예측 (advanced 모델, JSON 본문 전달) |

**GET 방식 (mini 모델)**  
```bash
GET http://localhost:8080/api/self-diagnosis/natural/mini?text=재채기가%20나와요&k=3
```

**POST 방식 (mini 모델)**  
```bash
POST http://localhost:8080/api/self-diagnosis/natural/mini
Content-Type: application/json

"재채기가 나와요"
```

**GET 방식 (advanced 모델)**  
```bash
GET http://localhost:8080/api/self-diagnosis/natural/advanced?text=속이%20메스껍고%20열이%20납니다
```

**POST 방식 (advanced 모델)**  
```bash
POST http://localhost:8080/api/self-diagnosis/natural/advanced
Content-Type: application/json

"속이 메스껍고 열이 납니다"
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

### 💾 백업 관리 API

#### 🗂️ DB 백업 관리 API
| HTTP Method | 엔드포인트               | 설명                               |
|-------------|--------------------------|------------------------------------|
| `GET`       | `/api/backup/files`      | 백업된 `.sql` 파일 목록 반환        |
| `GET`       | `/api/backup/database`   | 전체 데이터베이스를 `.sql`로 백업   |

**백업 파일 목록 조회**
```bash
http://localhost:8080/api/backup/files
```

**전체 DB 백업 요청**
```bash
http://localhost:8080/api/backup/database
```