### request

+ api: `/constructchatroom`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "roomname" : "chat",
    "description" : "haha",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"       // construct success.    
            or "failed",     // roomname is null.
}
```
