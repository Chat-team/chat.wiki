### request

+ api: `/queryroominfo`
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
            or "failed",     // targerid is null.
    "roomid" : "1",
    "roomname" : "rrr",
    "description" : "lalala"
}
```