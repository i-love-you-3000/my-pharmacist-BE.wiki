# Method API
**[POST] http://localhost:{포트번호}/app/method/register**

### Client -> Server
```
{
  "id":"ID",
  "itemSeq" : "itemSeq",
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
 