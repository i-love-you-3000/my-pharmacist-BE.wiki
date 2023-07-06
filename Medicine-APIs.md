# 약 세부 정보 가져오기
**[GET] http://localhost:포트번호/app/medicine/**

### Client -> Server
```
{
  "itemSeq" : "itemSeq"
}
```

### Server -> Client
```
{
  "item_seq" : "itemSeq",
  "item_name" : "itemName",
  "effect" : "effect",
  "image" : "image path"
}
```