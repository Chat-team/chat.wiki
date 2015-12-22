### request

+ api: `/makefriends`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "targetid" : "1",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"       // construct success.    
            or "failed",     // username or targerid is null.
    "message" : "no such user or already friends" // when failed
}
```