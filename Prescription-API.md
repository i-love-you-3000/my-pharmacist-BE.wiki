# 처방전 등록
**[POST] http://localhost:{포트번호}/app/prescription/register**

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
# 처방전 조회
**[GET] http://localhost:포트번호/app/prescription/**

### Client -> Server
```
{
  "id": "id"
}
```

### Server -> Client 
```
[
  {
    "itemSeq" : "202002585",
    "registerDate" : "등록날짜",
    "itemName" : "약이름",
    "breakfast" : true/false,
    "lunch"  : true/false,
    "dinner"  : true/false,
    "baw" : "B 식전 / A 식후 / W 식중",
    "intakePeriod" : 8,
    "expPeriod" : "2023/07/05"
  },
]
```
---
# 처방전 상세 조회
**[GET] http://localhost:포트번호/app/prescription/detail**

### Client -> Server
```
{
  "id": "id",
  "itemSeq" : "202002585",
  "registerDate" : "등록날짜"
}
```

### Server -> Client 
```
{
  "itemSeq" : "202002585",
  "itemName" : "약이름",
  "registerDate" : "등록날짜",
  "breakfast" : true/false,
  "lunch"  : true/false,
  "dinner"  : true/false,
  "baw" : "B 식전 / A 식후 / W 식중",
  "intakePeriod" : 8,
  "expPeriod" : "2023/07/05"
}
```
---
# 처방전 삭제
**[DELETE] http://localhost:포트번호/app/prescription/**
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


# 처방전 업데이트
**[UPDATE] http://localhost:포트번호/app/prescription/**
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
---
### Server -> Client 
```
{
  "response": true
}
```

