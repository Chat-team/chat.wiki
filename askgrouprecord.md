### request

+ api: `/askgrouprecord`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "groupid" : "1",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"       // construct success.    
            or "failed",     // groupname or admin is null.
    "grouprecord" : [{"userid" : "1", "ctime" : "xxxx-xx-xx", "content" : "lalala"}, {}]
}
```
