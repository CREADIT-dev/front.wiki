# API 명세서(20200223)
## Auth
### 로그인(수정중)  
### Prefix : auth/
>[POST] /login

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

>[POST] /sign-up

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     email         |       "a@b.com"  |
|     display_name       |    "display"        | 
|     password |    "password"         | 


**Return**  
``` 
{
  "joinRes" : 200 /* status code로 주시면 됩니다. */
}
```

***
