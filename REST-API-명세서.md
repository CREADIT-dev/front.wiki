# API 명세서(20200222)
## User
### 로그인(수정중)  

>[POST] /api/auth/login  

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     email         |       asdf@naver.com      |
|     password       |    abcd         | 


**Return**  
``` 
{
  "user": {
    "uid": "-L6-eWcIq6lo3YYBTpxs",
    "email": "abcvjna@naver.com",
    "password": "alkdsnf123",
    "nickname": "Creadit"
  },
  "responseCode": 0, /* 0 : success, 1 : login failed(Invalid ID), 2: login failed(Invalid PW) */
  "sessionId": "abaskdjlfn123aewnrfasdfkln"
}
```

### 회원가입(수정중)

>[POST] /api/auth/register

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     email         |       asdf@naver.com      |
|     pasword       |    sdafsdf1234        | 
|     nickname |    cvbadfg         | 


**Return**  
``` 
{
  "responseCode" : 1, /* 0: success, 1: Existing id, 2: Existing Nickname*/
}
```

***
