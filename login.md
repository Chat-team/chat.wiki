### request

+ api: `/login`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "userid" : "123",
    "passwd" : "abcde",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"       // login success.    
            or "failed"     // wrong password.
            or "error",     // no such userid.
}
```

