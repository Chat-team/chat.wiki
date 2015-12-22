message格式定义
--------------

### 网页到服务器

```
{
    content: '',
    target: '',     // 好友聊天：target 为好友ID
                    // 群聊：target 为群组ID
                    // 聊天室聊天：target 为聊天室ID
    status : "enter"       // enter the chatroom. 
            or "exit",     // exit the chatroom.
            or "send",     // send message.
                           // 可选，聊天室聊天时，用于区分是进入，离开还是发送消息


}
```

### 服务器到网页

```
{
    content: '',
    sender: '',     // 消息发送者
    ctime: '',      // 消息创建时间
    [group]: '',    // 可选，群组聊天时，用于标记消息来源于哪个群组
    [room]: '',     // 可选，聊天室聊天时，用于标记消息来源于哪个聊天室
}
```
