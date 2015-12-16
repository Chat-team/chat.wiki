### request

+ api: `/constructchatroom`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "groupname" : "g1",
    "description" : "lala",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"       // construct success.    
            or "failed",     // groupname or admin is null.
}
```
