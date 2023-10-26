
如果你想使用Tomorin Bot框架构建大型项目，我们建议你了解Tomorin Bot框架的核心内容。


Tomorin Bot的核心内容在 `core` 文件夹下。

- **Anochan.py**    
  **1.单独启动时：**   
  ```实现与Bot前端的websocket接收```
  接收到消息时，将消息数据转交 `Tomorin.py` 中的 `main()` 函数处理。
  **2.当Sakiko.py启动时：**   
  ```实现与Bot前端的websocket接收```
  ```实现与Sakiko.py的http发送```
  接收到消息时，将消息数据 HTTP POST 到本地 Sakiko.py 处理。
- **Sakiko.py**
  ```实现与webhook接收```
  使用webhook实现**Anochan.py**一样的调度功能。提供一个Flask实现的 debug 模式，可以实现**整个模版的热重载**。
  *可以独立接受webhook，也可以与**Anochan.py**混合使用。
- **Tomorin.py**
  在 `main()` 函数中，Tomorin Bot会解析前端发送的数据，通过**Rana**构建Session对象以供后续处理。   
  同时，也会调用**Soyorin**中的BanManager进行消息审核。   
  插件、组件加载也在这里进行。   
- **Rana.py**   
  主要负责前端以Satori协议传回数据的解析，并抽象了基础的消息对象Session和Bot。   
  同时提供了快速构建消息元素的 `h` 相关函数。   
- **Soyorin.py**   
  进行消息审核、插件管理、日志显示，并实现了一套黑白名单API。   
- **Rikki.py**   
  以Satori协议向前端发送POST请求，实现各种API上报，如消息发送等。   

```mermaid
graph TB
    subgraph ./core
        anonchan.py -- event --> rana.py -- session --> tomorin.py
        tomorin.py -- session --> soyorin.py
        tomorin.py
        soyorin.py -- pass_session --> tomorin.py
        rikki.py
        exit((exit))
    end

    subgraph ./plugins
        index1(plugins_name/index.py > component_2) -- handle --> end_plugin1((end))
        index2(plugins_name/index.py > component_1) -- handle --> send -- handle --> end_plugin2((end))
    end

    tomorin.py -- pass_session --> ./plugins
    soyorin.py -- not_pass_session --> exit
    send -- will_send_session --> rikki.py
    rikki.py -- message_id --> send
    rikki.py -- requests --> http_post[[http_post]]

    subgraph app
    http_post
     websockets[[websockets]] -- event --> anonchan.py 
    end
```