## 🗃️ 데이터베이스 확인 및 조작 (CMD)

### 1. MySQL 클라이언트로 접속하기
다음 명령어를 통해 MySQL DB 접속 가능
```bash
mysql -h callrapport.cxu4scag8p2u.ap-northeast-2.rds.amazonaws.com -P 3306 -u admin -p
```

비밀번호는 `application.properties` 파일에서 확인 가능  
```bash
Enter password: *********
```

---

### 2. 데이터베이스 선택
MySQL에 접속한 후, callrapport 데이터베이스 선택
```sql
USE callrapport;
```

--- 

### 3. 테이블 확인
현재 데이터베이스에 존재하는 테이블 확인
```sql
SHOW TABLES;
```
```sql
+---------------------------+
| Tables_in_callrapport     |
+---------------------------+
| additional_info           | // 병원 부가 정보 항목 정의
| careers                   | // 의사의 경력 항목 정의
| doctor_careers            | // 의사의 경력 정보 매핑
| doctor_education_licenses | // 의사의 학력 및 자격 면허 정보 매핑
| doctor_specialties        | // 의사의 진료과 정보 매핑
| doctors                   | // 의사 기본 정보
| education_licenses        | // 학력 및 자격 면허 항목 정의
| hospital_additional_info  | // 병원과 부가 정보 연결
| hospital_doctors          | // 병원과 의사 간 매핑
| hospital_images           | // 병원과 이미지 정보 매핑
| hospital_specialties      | // 병원의 진료과 정보 매핑
| hospitals                 | // 병원 기본 정보
| images                    | // 공통 이미지 URL 및 alt 텍스트
| specialties               | // 진료과(전문의 분야) 항목 정의
| user_favorite_hospitals   | // 사용자의 병원 즐겨찾기 정보
| user_favortie_hospitals   | // 오타로 생성된 테이블 (확인 및 삭제 예정)
| users                     | // 사용자 계정 정보
+---------------------------+
```

--- 

### 4. 테이블 삭제

모든 테이블을 삭제하려면 외래 키 제약 조건을 비활성화한 후 DROP 명령어를 실행한다.

```sql
SET FOREIGN_KEY_CHECKS = 0;

DROP TABLE IF EXISTS additional_info;
DROP TABLE IF EXISTS careers;
DROP TABLE IF EXISTS doctor_careers;
DROP TABLE IF EXISTS doctor_education_licenses;
DROP TABLE IF EXISTS doctor_specialties;
DROP TABLE IF EXISTS doctors;
DROP TABLE IF EXISTS education_licenses;
DROP TABLE IF EXISTS hospital_additional_info;
DROP TABLE IF EXISTS hospital_doctors;
DROP TABLE IF EXISTS hospital_images;
DROP TABLE IF EXISTS hospital_specialties;
DROP TABLE IF EXISTS hospitals;
DROP TABLE IF EXISTS images;
DROP TABLE IF EXISTS specialties;
DROP TABLE IF EXISTS user_favorite_hospitals;
DROP TABLE IF EXISTS user_favortie_hospitals; -- 오타로 생성된 테이블 (확인 및 삭제 예정)
DROP TABLE IF EXISTS users;

SET FOREIGN_KEY_CHECKS = 1;
```
