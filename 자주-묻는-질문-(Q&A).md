### 병원 또는 의사 정보에 진료과가 저장되지 않을 경우

이 경우, `specialties` 테이블에 진료과 데이터가 미리 등록되어 있지 않아  
병원 또는 의사 정보를 저장할 때 진료과 매핑이 누락된 상황일 수 있습니다.

다음 절차에 따라 진료과 데이터를 확인하고 초기화해 주세요:

1. 데이터베이스에 진료과 정보가 존재하는지 확인합니다.
```sql
SELECT * FROM specialties;
```

2. 진료과 정보가 존재하지 않는 경우, 다음 API를 호출하여 초기 데이터를 등록합니다.
```bash
GET /api/specialties/initialize
```

**예시**
```bash
http://localhost:8080/api/specialties/initialize
```

3. 진료과 데이터 등록 후 병원 및 의사 정보를 다시 저장하면, 진료과 정보도 함께 정상적으로 저장됩니다.
