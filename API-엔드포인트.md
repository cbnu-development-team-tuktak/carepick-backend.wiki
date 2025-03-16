## 📡 API 엔드포인트

### 🔍 크롤링 API

#### 🩻 질병 크롤링 API
(추후 작성 예정)

#### 🏥 병원 크롤링 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/crawl/hospital/hospital-links` | 병원 목록(이름+URL) 크롤링 |
| `GET` | `/api/crawl/hospital/save-all` | 모든 병원 및 등록된 의사 정보 저장 |

---

### 📊 데이터 조회 API

#### 🏥 병원 정보 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/hospitals/search?keyword={병원명}&page={페이지}&size={개수}` | 병원명으로 병원 검색 (페이징 지원) |
| `GET` | `/api/hospitals/search/address?keyword={주소}&page={페이지}&size={개수}` | 주소 기반 병원 검색 (페이징 지원) |
| `GET` | `/api/hospitals?page={페이지}&size={개수}` | 모든 병원 목록 조회 (페이징 지원) |

#### 👨‍⚕️ 의사 정보 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/doctors/search?keyword={의사명}&page={페이지}&size={개수}` | 의사 이름으로 검색 (페이징 지원) |
| `GET` | `/api/doctors?page={페이지}&size={개수}` | 모든 의사 목록 조회 (페이징 지원) |

--- 

### 🔨 테스트 API
#### 🗺️ 카카오맵 API
| HTTP Method | 엔드포인트 | 설명 |
|------------|-----------|------|
| `GET` | `/api/test/coordinate?address={주소}` | 주소를 기반으로 좌표 변환 (위도/경도) |