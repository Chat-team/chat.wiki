### request

+ api: `/modify`
+ method: `POST`
+ format: `JSON`
+ example

```
{
    "userid" : "234"
    "passwd" : "abcde",
    "newpasswd" : "ABCDE"
    "nickname" : "newnickname",
    "email" : "newxxx@xxx.com",
}
```

### response

+ format: `JSON`
+ example

```
{
    "status" : "success"        // modify success.    
            or "failed"      // empty userid or empty password
                             // or empty nickname or wrong password
            or "error",      // no such userid
}
```
