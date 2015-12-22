### request

+ api: `/askchatrecord`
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
    "chatrecord" : [{"userid" : "1", "ctime" : "xxxx-xx-xx", "content" : "lalala"}, {}]
}
```