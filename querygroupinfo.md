### request

+ api: `/querygroupinfo`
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
            or "failed",     
    "groupid" : "1",
    "groupname" : "ggg",
    "admin" : "1",
    "description" : "lalala"
}
```