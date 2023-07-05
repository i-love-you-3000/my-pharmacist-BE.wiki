# 복용 방법 등록
**[POST] http://localhost:{포트번호}/app/method/register**

### Client -> Server
```
{
  "id": "id",
  "itemSeq" : "202002585"
  "registerDate" : "등록날짜"
  "breakfast" : true/false,
  "lunch"  : true/false,
  "dinner"  : true/false,
  "baw" : "B 식전 / A 식후 / W 식중",
  "intakePeriod" : 8,
  "expPeriod" : "2023/07/05"
}
```

### Server -> Client
```
{
  "response": true
}
```
 ---
# 복용 방법 조회
**[GET] http://localhost:포트번호/app/method/**

### Client -> Server
```
{
  "id": "id",
  "itemSeq" : "202002585"
  "registerDate" : "등록날짜"
}
```

### Server -> Client 
```
{
  "breakfast" : true/false,
  "lunch"  : true/false,
  "dinner"  : true/false,
  "baw" : "B 식전 / A 식후 / W 식중",
  "intakePeriod" : 8,
  "expPeriod" : "2023/07/05"
}
```
---
# 약 복용 방법 삭제
**[DELETE] http://localhost:포트번호/app/method/**
```
{
  "id": "id",
  "itemSeq" : "202002585"
  "registerDate" : "등록날짜"
}
```

### Server -> Client 
```
{
  "response": true
}
```
---
# 복용 방법 업데이트
**[UPDATE] http://localhost:포트번호/app/method/**
```
{
  "id": "id",
  "itemSeq" : "202002585"
  "registerDate" : "등록날짜"
  "breakfast" : true/false,
  "lunch"  : true/false,
  "dinner"  : true/false,
  "baw" : "B 식전 / A 식후 / W 식중",
  "intakePeriod" : 8,
  "expPeriod" : "2023/07/05"
}
```

### Server -> Client 
```
{
  "response": true
}
```

