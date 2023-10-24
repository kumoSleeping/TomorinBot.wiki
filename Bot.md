#### bot方法

- `bot.send()`
- `bot.call_api()`

bot方法需要传入的参数较多，一般用于跨群聊 / 平台插件。 
```python
rpl = bot.send(f'这是一条来自 {session.guild.name} 的消息', session.platform, forward_guild_id, session.self_id)
```
