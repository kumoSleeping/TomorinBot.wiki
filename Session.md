
如前所述，Session对象是Rana构建的基础消息抽象，提供了消息的基本信息。

**属性**:  

- `id` (str): 会话ID。
- `type` (str): 会话类型。
- `platform` (str): 会话所在平台。
- `self_id` (str): 机器人自身的ID。
- `timestamp` (str): 消息时间戳。
- `user` (User): 包含用户信息的实例。
  - `id` (str): 用户ID。
  - `name` (str): 用户名。
  - `avatar` (str): 用户头像。
- `channel` (Channel): 包含频道信息的实例。
  - `type` (str): 频道类型。
  - `id` (str): ID。
  - `name` (str): 频道名。
- `guild` (Guild): 包含群组信息的实例。
  - `id` (str): 群组ID。
  - `name` (str): 群组名。
  - `avatar` (str): 群组头像。
- `member` (dict): 成员信息字典。
  - `name` (str): 成员名。
- `message` (Message): 包含消息信息的实例。
  - `id` (str): 消息ID。
  - `content` (str): 消息内容。
  - `elements` (str): 消息元素。

**函数:**

- `send()`: 快速响应消息。
- `call_api()`: 直接调用Satori标准API，通常用于跨平台开发或未抽象的功能。
