### request

+ api: `/memberofgroup`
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
    "status" : "success",       // construct success.    
               or "failed",
    "member" : [{"userid" : "1", "username" : "zdf"}, {}]
}
```