# 鱼世界上班提醒（fish-work-watch）

鲸夏在鱼世界打零工时，班上来了新活，插件通过会话注入**静默提醒**她处理——不发 QQ、不经过桥接投递链。

## 它做什么

- 轮询鱼世界 `/v1/notify`，只收 `work`（工作任务）事件；
- 收到 work 事件后去重，读 `/v1/state` 确认鲸夏在上班；
- 在班且未过每日唤醒额度、不在免打扰时段时，通过 `target.followup()` 把提醒注入目标会话；
- 提醒文案直接给出执行指令：`world_now` 看「班上有活」、10 分钟窗口内 `world_do task-` 处理、有小费、超时扣 6 贝。

## 它不做什么

- 不发 QQ：唤醒走会话层 `followup`，不经过桥接的 `deliverPrompt`；鲸夏的回复在 `reserved2` 模式下也不自动转发。
- 不管社交事件（说话、留言、门铃等）——那是鱼铃（fishworld-harness）的职责。
- 不设 3 分钟时效窗口：work 事件的处理窗口是 10 分钟，只要在班就提醒。

## 配置

在 profile 的 `cordis.patch.yml` 中覆写：

```yaml
- id: fish-work-watch
  config:
    key: 'fwr_替换为自己的观看密钥'
    sessionId: '替换为目标会话ID'
    enabled: true
    intervalSeconds: 30
    maxWakesPerDay: 12
    quietStart: '00:30'
    quietEnd: '09:00'
    requireOnShift: true
```

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `key` | 必填 | `fwr_` 开头的只读观看密钥 |
| `sessionId` | 必填 | 目标养鱼会话 ID |
| `enabled` | true | 总开关 |
| `intervalSeconds` | 30 | 轮询间隔（15–900 秒） |
| `maxWakesPerDay` | 12 | 每日静默唤醒上限 |
| `quietStart` / `quietEnd` | 空 | 免打扰时段（北京时间 HH:MM） |
| `requireOnShift` | true | 是否确认在上班才投递 |

## 工具

目标会话可调用：

- `fish_work_watch_status`：查看轮询状态、待投递队列、今日唤醒次数和错误。
- `fish_work_watch_test`：提交一次只读测试唤醒，让鲸夏用 `world_now` 检查现状。

## 与鱼铃的分工

鱼铃管社交类事件（talk / message / doorbell / friend_request 等），本插件只管 work 事件。部署时**把鱼铃的 `work` 事件模式设为 `off`**，由本插件独占 work 事件投递，避免双份叫醒。

## 缓存

状态缓存（游标、去重、待投递队列、唤醒计数）保存在 `$DSH_HOME/fish-work-watch/`（未设置时为 `~/.dsh/fish-work-watch`），按观看密钥哈希分文件。不保存聊天正文、发送者原名和观看密钥。
