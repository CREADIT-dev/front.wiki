# API 명세서(20200223)
## Auth
### Prefix : auth/
#### 로그인(수정중)  
>[POST] /login

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     "username"         |       "a@b.com"      |
|     "password"         |    "sdfikn123"         | 


**Return**  
``` 
{
  "loginRes": 200 /* status code로 주시면 됩니다. */
  "token": (auth token)
}
```

#### 회원가입(수정중)

>[POST] /sign-up

**Parameter**
|        key        |       value        |  
|:---: | :---: |
|     "email"         |       "a@b.com"  |
|     "display_name"       |    "display"        | 
|     "password" |    "password"         | 


**Return**  
``` 
{
  "joinRes" : 200 /* status code로 주시면 됩니다. */
}
```

***
