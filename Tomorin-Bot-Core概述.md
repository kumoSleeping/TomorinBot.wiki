
如果你想使用Tomorin Bot框架构建大型项目，我们建议你了解Tomorin Bot框架的核心内容。

Tomorin Bot的核心内容在 `core` 文件夹下。

**MAIN：**
- **Anochan.py**   
  实现与Bot前端的web socket通信，包括登陆、心跳、鉴权、消息处理等。   
  接收到消息时，将消息数据转交 `Tomorin.py` 中的 `main()` 函数处理。   
- **Tomorin.py**
  在 `main()` 函数中，Tomorin Bot会解析前端发送的数据，通过**Rana**构建Session对象以供后续处理。   
  同时，也会调用**Soyorin**中的BanManager进行消息审核。   
  插件、组件加载也在这里进行。   
- **Rana.py**   
  主要负责前端以Satori协议传回数据的解析，并抽象了基础的消息对象。   
  同时提供了快速构建消息元素的 `h` 相关函数。   
- **Soyorin.py**   
  进行消息审核、插件管理、日志显示，并实现了一套黑白名单API。   
- **Rikki.py**   
  以Satori协议向前端发送POST请求，实现各种API上报，如消息发送等。   

**DEV：**
- **AnonTokyo.py**   
  实现与Bot前端的web socket通信，包括登陆、心跳、鉴权、消息处理等。
  接收到消息时，将消息数据 HTTP POST 到本地 Sakiko.py 处理。
- **Sakiko.py**
  接收到消息时，将消息数据交 `Tomorin.py` 中的 `main()` 函数处理。   
  提供一个Flask实现的 debug 模式，可以实现**整个模版的热重载**。