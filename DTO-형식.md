## 📩 DTO 설명

프론트엔드와의 통신을 위한 응답 데이터 구조 정의

---

### 📄 DiseaseDetailsResponse

- 질병 ID, 이름, 단일 분류, 신체계통 이름 목록, 진료과 이름 목록으로 구성된 DTO  
- 연관 엔티티: Disease

| 필드명       | 타입           | 설명                                |
|--------------|----------------|-------------------------------------|
| `id`         | Long           | 질병 ID                             |
| `name`       | String         | 질병 이름                            |
| `category`   | String         | 첫 번째 질병 분류 이름               |
| `bodySystems`| List<String>   | 신체계통 이름 목록                   |
| `specialties`| List<String>   | 진료과 이름 목록                     |

---

### 📄 DoctorDetailsResponse

- 의사 상세 정보와 병원 정보까지 포함된 응답 DTO  
- 연관 엔티티: Doctor, HospitalDoctor

| 필드명                        | 타입                    | 설명                                         |
|-------------------------------|-------------------------|----------------------------------------------|
| `id`                          | String                  | 의사 ID                                      |
| `name`                        | String                  | 의사 이름                                     |
| `profileImage`                | String?                 | 프로필 이미지 URL (nullable)                 |
| `educationLicenses`           | List<Pair<String, Double>> | 자격면허 이름과 점수의 쌍 목록           |
| `totalEducationLicenseScore`  | Double                  | 학력·자격면허 점수 총합                      |
| `specialties`                 | List<String>            | 진료과 이름 목록                              |
| `careers`                     | List<String>            | 경력 이름 목록                                |
| `hospitalId`                  | String?                 | 소속 병원 ID (nullable)                      |
| `hospitalName`                | String?                 | 소속 병원 이름 (nullable)                    |
| `hospitalLocation`            | Map<String, Double>?    | 병원 좌표 (latitude, longitude, nullable)    |

---

### 📄 EducationLicenseDetailsResponse

- 학력·자격면허 항목을 점수 기반으로 상세 표현한 DTO  
- 연관 엔티티: 없음 (점수 계산용 내부 DTO)

| 필드명           | 타입     | 설명                                          |
|------------------|----------|-----------------------------------------------|
| `universityRank` | Int      | 대학 순위                                     |
| `programDescription` | String | 학력/자격면허 내용                           |
| `type`           | String   | 유형 (예: 교육, 면허 등)                      |
| `matchedKeyword` | String   | 매칭된 키워드                                 |
| `status`         | String   | 상태 (예: 수료, 졸업 등)                      |
| `baseScore`      | Int      | 기준 점수                                     |
| `statusModifier` | Double   | 상태에 따른 점수 가중치                       |
| `score`          | Double   | 가중치 적용 전 점수                           |
| `weightedScore`  | Double   | 대학 순위를 고려한 최종 점수                 |

---

### 📄 HospitalDetailsResponse

- 병원 기본 정보, 진료 시간, 진료과, 소속 의사, 이미지, 부가정보, 위치까지 포함하는 종합 응답 DTO  
- 연관 엔티티: Hospital

| 필드명         | 타입                      | 설명                                                  |
|----------------|---------------------------|-------------------------------------------------------|
| `id`           | String                    | 병원 ID                                               |
| `name`         | String                    | 병원 이름                                              |
| `phoneNumber`  | String?                   | 병원 전화번호 (nullable)                               |
| `homepage`     | String?                   | 병원 홈페이지 URL (nullable)                           |
| `address`      | String                    | 병원 주소 (null일 경우 빈 문자열)                      |
| `operatingHours`| List<OperatingHourResponse>? | 운영 시간 목록 (nullable)                          |
| `url`          | String                    | 병원 정보 페이지 URL (null일 경우 빈 문자열)           |
| `specialties`  | List<String>?             | 진료과 이름 목록 (nullable)                           |
| `doctors`      | List<String>?             | 소속 의사 ID 목록 (nullable)                          |
| `images`       | List<ImageResponse>?      | 병원 이미지 목록 (nullable)                           |
| `additionalInfo`| HospitalAdditionalInfo?  | 병원 부가 정보 (nullable)                             |
| `location`     | LatLng?                   | 병원 좌표 (nullable)                                  |

---

### 📄 UniversityRankDetailsResponse

- 대학 순위 정보를 담은 응답 DTO  
- 연관 엔티티: UniversityRank  
- 엔티티 기반이 아닌 임시 DTO로, 특정 컨트롤러에서 점수 계산용으로 사용

| 필드명    | 타입   | 설명                       |
|-----------|--------|----------------------------|
| `rank`    | Int    | 대학 순위 (엔티티의 ID)     |
| `krName`  | String | 대학명 (한글)              |
| `enName`  | String | 대학명 (영문)              |
| `region`  | String | 대학이 속한 지역 이름       |

