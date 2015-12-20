message格式定义
--------------

### 网页到服务器

```
{
    content: '',
    target: '',     // 好友聊天：target 为好友ID
                    // 群聊：target 为群组ID
                    // 聊天室聊天：target 为聊天室ID
}
```

### 服务器到网页

```
{
    content: '',
    sender: '',     // 消息发送者
    ctime: '',      // 消息创建时间
}
```
