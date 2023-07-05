# 회원가입

**[POST] : http://localhost:{포트번호}/app/users/register**

### Client -> Server
```
{
  "id": "아이디",
  "pw": "password",
  "userName" : "이름",
  "birth" : "생년월일(8자리)",
  "sex" : "M or F",
  "breakfast" : "null or 00:00(24시간)",
  "lunch" : "null or 00:00(24시간)",
  "dinner" : "null or 00:00(24시간)"
}
```

### Client -> Server
```
{
  "response" : "success or error(아이디 중복 등)"
}
```
---
# 로그인
**[GET] http://localhost:포트번호/app/users/login**

### Client -> Server
```
{
  "id": "아이디",
  "pw": "password"
}
```

### Server -> Client
```
{
  "response" : true
}
```
---
# 로그아웃
**[GET] http://localhost:포트번호/app/users/login**

### Server-> Client
```
{
  "response" : true
}
```
# 사용자 정보
**[GET] http://localhost:포트번호/app/users/info**

### Client -> Server
```
{
  "id": "아이디"
}
```

### Server -> Client
```
{
  "userName" : "이름",
  "birth" : "생년월일(8자리)",
  "sex" : "M or F",
  "breakfast" : "null or 00:00(24시간)",
  "lunch" : "null or 00:00(24시간)",
  "dinner" : "null or 00:00(24시간)"
}
```
# 사용자 정보 수정
### Client -> Server
```
{
  "id": "아이디",
  "pw": "password",
  "userName" : "이름",
  "birth" : "생년월일(8자리)",
  "sex" : "M or F",
  "breakfast" : "null or 00:00(24시간)",
  "lunch" : "null or 00:00(24시간)",
  "dinner" : "null or 00:00(24시간)"
}
```

### Client -> Server
```
{
  "response" : "success"
}
```
