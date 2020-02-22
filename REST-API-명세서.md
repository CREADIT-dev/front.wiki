# API 명세서(20200223)
## User
### 로그인(수정중)  

>[POST] /user/login  

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     id         |       sdafer      |
|     pw         |    sdfikn123         | 


**Return**  
``` 
{
  "loginRes": 200 /* status code로 주시면 됩니다. */
  "sessionId": "abaskdjlfn123aewnrfasdfkln"
}
```

### 회원가입(수정중)

>[POST] /api/auth/register

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     id         |       asdf123      |
|     pasword       |    sdafsdf1234        | 
|     nick |    cvbadfg         | 


**Return**  
``` 
{
  "joinRes" : 200 /* status code로 주시면 됩니다. */
}
```

***
