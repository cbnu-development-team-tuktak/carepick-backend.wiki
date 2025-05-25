## 🗃️ DB 확인 및 조작 (CMD)

### ▶️ DB 접속

```bash
mysql -h carepick.cxu4scag8p2u.ap-northeast-2.rds.amazonaws.com -P 3306 -u admin -p
```

- `-h` : RDS 호스트 주소  
- `-P` : 포트 번호 (3306)  
- `-u` : 사용자 이름 (`admin`)  
- `-p` : 비밀번호는 프롬프트에서 입력

🔒 비밀번호는 `application.properties`에 명시되어 있으므로 참고
```plaintext
Enter password: ********
```

```sql
Welcome to the MySQL monitor.  Commands end with ; or \g.
mysql>
```

---

### 🗄️ DB 목록 확인 및 특정 DB 선택
- 전체 데이터베이스 목록 확인

    ```sql
    show databases;
    ```

    - 프로젝트에서 사용하는 데이터베이스는 `carepick`으로 고정되어 있음  
    - 아래 항목은 MySQL이 기본 제공하는 내부 시스템용 데이터베이스로, 삭제 또는 수정 금지

        | 데이터베이스 이름     | 역할 설명                                               |
        |----------------------|--------------------------------------------------------|
        | `information_schema` | 테이블, 컬럼, 인덱스 등 데이터베이스 구조 정보 저장     |
        | `mysql`              | 사용자 계정, 권한, 타임존 등 MySQL 자체 설정 저장       |
        | `performance_schema` | 쿼리 실행 성능, 내부 이벤트 측정 정보 저장              |
        | `sys`                | `performance_schema` 기반의 통계 뷰(View) 제공          |

- 특정 데이터베이스 선택

    ```sql
    use carepick;
    ```

    - 프로젝트에서 사용하는 주 데이터베이스 선택

---

### 🗂️ 테이블 목록 확인 및 특정 테이블 조회

- 현재 선택된 데이터베이스(`carepick`)의 테이블 목록 확인

    ```sql
    show tables;
    ```

    - `carepick`에 존재하는 테이블 예시:

        ```
        +---------------------------+
        | Tables_in_carepick       |
        +---------------------------+
        | doctors                  |
        | hospitals                |
        | specialties              |
        | users                    |
        | disease                  |
        | doctor_specialties       |
        | hospital_operating_hours |
        +---------------------------+
        ```

- 특정 테이블 구조 확인

    ```sql
    describe doctors;
    ```

    - `doctors` 테이블의 컬럼, 데이터 타입, NULL 허용 여부, 기본키 등을 확인

        ```
        +-------------------------------+--------------+------+-----+---------+-------+
        | Field                         | Type         | Null | Key | Default | Extra |
        +-------------------------------+--------------+------+-----+---------+-------+
        | id                            | varchar(255) | NO   | PRI | NULL    |       |
        | name                          | varchar(255) | NO   |     | NULL    |       |
        | profile_image                 | varchar(255) | YES  |     | NULL    |       |
        | total_education_license_score | double       | NO   |     | NULL    |       |
        +-------------------------------+--------------+------+-----+---------+-------+
        ```

- 특정 테이블 전체 조회

    ```sql
    select * from doctors;
    ```

    - 조건 없이 `doctors` 테이블의 모든 레코드를 조회

- 특정 테이블 일부 행만 조회

    ```sql
    select * from doctors limit 10;
    ```

    - `doctors` 테이블에서 상위 10개 행만 조회

---

### 🗑️ 테이블 삭제 후 재생성

- 외래 키 제약 조건 비활성화

    ```sql
    set foreign_key_checks = 0;
    ```

    - 외래 키 제약을 일시적으로 해제하여 테이블 간 참조 관계와 상관없이 삭제 가능

- 테이블 전체 삭제

    ```sql
    drop table doctors;
    ```

    - 예시: `doctors` 테이블 삭제  
    - 다른 테이블도 동일 방식으로 순차 삭제

- 외래 키 제약 조건 재활성화

    ```sql
    set foreign_key_checks = 1;
    ```

    - 외래 키 제약을 다시 활성화하여 데이터 정합성 보장

- 테이블 재생성

    Spring Boot에서 다음 설정이 적용되어 있음

    ```properties
    spring.jpa.hibernate.ddl-auto=update
    ```

    - 서버 실행 시 Hibernate가 변경된 엔티티 정보를 기준으로 테이블 자동 생성 또는 수정  
    - 따라서 삭제된 테이블은 애플리케이션 재실행 시 자동으로 재생성됨

