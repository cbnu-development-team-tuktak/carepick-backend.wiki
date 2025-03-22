## 📡 API 엔드포인트

### 🔍 크롤링 API

#### 🩻 질병 크롤링 API
(추후 작성 예정)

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

| HTTP Method | 엔드포인트                      | 설명                                      |
|-------------|----------------------------------|-------------------------------------------|
| `GET`       | `/api/specialties/initialize`    | 초기 진료과 리스트를 데이터베이스에 저장 |
| `GET`       | `/api/specialties`               | 모든 진료과 목록 조회                     |

**진료과 초기화 예시**
```bash
http://localhost:8080/api/specialties/initialize
```

**진료과 전체 조회 예시**
```bash
http://localhost:8080/api/specialties
```

#### 🏥 병원 정보 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/hospitals/search?keyword={병원명}&page={페이지}&size={개수}` | 병원명으로 병원 검색 (페이징 지원) |
| `GET` | `/api/hospitals/search/address?keyword={주소}&page={페이지}&size={개수}` | 주소 기반 병원 검색 (페이징 지원) |
| `GET` | `/api/hospitals?page={페이지}&size={개수}` | 모든 병원 목록 조회 (페이징 지원) |

**특정 병원 검색**
```bash
http://localhost:8080/api/hospitals/search?keyword=삼성병원&page=0&size=10
```
**특정 주소 포함 병원 검색**
```bash
http://localhost:8080/api/hospitals/search/address?keyword=서울 강남구&page=0&size=10
```
**모든 병원 목록 조회**
```bash
http://localhost:8080/api/hospitals?page=0&size=5
```

#### 👨‍⚕️ 의사 정보 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/doctors/search?keyword={의사명}&page={페이지}&size={개수}` | 의사 이름으로 검색 (페이징 지원) |
| `GET` | `/api/doctors?page={페이지}&size={개수}` | 모든 의사 목록 조회 (페이징 지원) |

**특정 의사 검색**
```bash
http://localhost:8080/api/doctors/search?keyword=김철수&page=0&size=5
```
**모든 의사 목록 조회**
```bash
http://localhost:8080/api/doctors?page=0&size=5
```

--- 

### 🔨 테스트 API

#### 🖼️ 병원 이미지 테스트 API (네이버 이미지 검색 기반)

| HTTP Method | 엔드포인트                                                | 설명                                                   |
|-------------|-----------------------------------------------------------|--------------------------------------------------------|
| `GET`       | `/api/test/place/images?hospitalName={병원명}`           | 병원명을 기반으로 네이버 이미지 검색 결과에서 이미지 URL 크롤링 |

**병원 이미지 테스트 예시**
```bash
http://localhost:8080/api/test/place/images?hospitalName=베이드의원
```
