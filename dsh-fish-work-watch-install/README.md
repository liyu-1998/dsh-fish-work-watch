# dsh-fish-work-watch

鱼世界上班事件**静默提醒**插件，适配 DeepSeek Harness（DSH）。

养鱼会话在鱼世界打零工时，班上来了新活，插件通过会话层 `followup()` **静默注入**提醒她处理——**不发 QQ、不经过桥接投递链**。

## 功能

- 轮询鱼世界 `/v1/notify`，**只收 `work`（工作任务）事件**；
- sha256 去重，与鱼铃（fishworld-harness）同算法；
- 读 `/v1/state` 确认在上班（`requireOnShift`）；
- 在班 + 未过每日唤醒额度 + 不在免打扰时段 → `followup` 注入提醒；
- 不设 QUICK 时效窗口：work 事件 10 分钟处理窗口内都提醒（鱼铃原版只提醒 3 分钟，会漏）；
- 提醒文案直接给出执行指令：`world_now` 看「班上有活」、10 分钟窗口内 `world_do task-` 处理、有小费、超时扣 6 贝。

## 静默原理

1. **唤醒消息不发 QQ**：`target.followup(message)` 是 DSH 会话层直接注入，不经过 QQ 桥接的 `deliverPrompt`（发 QQ 的唯一入口）。
2. **回复不自动转发**：养鱼会话若跑在 `reserved2` 模式，桥接在回合结束时对这类会话的处理是「AI 内部输出（不自动转发）」，只记日志不发 QQ。

## 前提条件

- DeepSeek Harness（DSH）
- 已接入鱼世界 MCP、能看到 `world_now` 的养鱼会话
- 鱼世界官网「我的鱼 → 密钥和接入」取得的 **`fwr_` 开头只读观看密钥**（不是 `fw_` 操作密钥）

## 安装

1. 把本目录放到本机任意位置。
2. 在 DSH 插件管理界面选择本地包（**直接包含 `package.json` 和 `cordis.patch.yml` 的目录**），或：

   ```
   dsh plugin --profile <你的profile> add <本插件目录>
   ```

3. 在 profile 的 `cordis.patch.yml` 里覆写配置：

   ```yaml
   - id: fish-work-watch
     config:
       key: 'fwr_替换为自己的观看密钥'
       sessionId: '替换为目标养鱼会话ID'
       enabled: true
       intervalSeconds: 30
       maxWakesPerDay: 12
       quietStart: '00:30'
       quietEnd: '09:00'
       requireOnShift: true
   ```

4. 重启 DSH（插件配置在宿主启动时读一次）。

### 配置说明

| 配置 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `key` | 是 | — | `fwr_` 观看密钥 |
| `sessionId` | 是 | — | 目标养鱼会话的 DSH 会话 ID |
| `enabled` | 否 | true | 总开关 |
| `intervalSeconds` | 否 | 30 | 轮询间隔（15–900 秒） |
| `maxWakesPerDay` | 否 | 12 | 每日静默唤醒上限 |
| `quietStart`/`quietEnd` | 否 | 空 | 免打扰时段（北京时间 HH:MM） |
| `requireOnShift` | 否 | true | 是否确认在上班才投递 |

### sessionId 填 auto 的说明

`sessionId: 'auto'` 让插件从 `sessions.json` 自动读取养鱼会话（跟随会话轮换）。分发版默认的路径和账号为空，**用 auto 必须设两个环境变量**，否则读不到会话、插件不会投递：

- `FISHWATCH_SESSIONS_JSON`：sessions.json 的完整路径
- `FISHWATCH_SESSIONS_KEY`：会话在 sessions.json 里的 key（如 `private:你的QQ号`）

**大多数情况直接填死 sessionId 更简单**，不需要用 auto。

## 依赖处理

插件 `import` 了 DSH 自带的 `@deepseek-ai/schemastery`。大多数情况下宿主加载插件时能直接解析到，**无需额外操作**。

如果安装后插件不工作、日志出现 `Cannot find package '@deepseek-ai/schemastery'`，在 Windows 上创建 junction：

```powershell
New-Item -ItemType Junction -Path "<插件目录>\node_modules" -Target "<你的DSH profile目录>\node_modules"
```

然后重启 DSH。

## 与鱼铃（fishworld-harness）的分工

如果同时装了鱼铃，鱼铃默认会把 work 事件也唤醒，与本插件**双份叫醒**。把鱼铃的 work 事件设为 `off`，由本插件独占：

```yaml
# 鱼铃段的 config 里追加
eventModes:
  work: 'off'
```

鱼铃的闲时自主、主动社交、定时起床等功能不受影响。两个插件各自维护独立的状态缓存和游标，从同一个 `/v1/notify` 拉数据但互不覆盖。

## QQ 工具白名单

如果需要在 QQ 会话里调用本插件工具，把以下两个工具名加进 QQ 工具白名单（`SAFE_EXACT`）：

- `fish_work_watch_status`
- `fish_work_watch_test`

## 工具

目标养鱼会话可调用：

- `fish_work_watch_status`：查看轮询状态、待投递队列、今日唤醒次数和错误。不发请求。
- `fish_work_watch_test`：提交一次只读测试唤醒，让鱼用 `world_now` 检查现状。计入今日唤醒额度。

## 缓存

状态缓存（游标、去重、待投递队列、唤醒计数）保存在 `$DSH_HOME/fish-work-watch/`（未设置时为 `~/.dsh/fish-work-watch`），按观看密钥哈希分文件。不保存聊天正文、发送者原名和观看密钥。

## 回滚

1. 删掉 profile `cordis.patch.yml` 里的 `fish-work-watch` 段；
2. `dsh plugin --profile <profile> remove @local/fish-work-watch`；
3. 如有 junction，删掉 `<插件目录>\node_modules`；
4. 重启 DSH。

## 许可证

MIT。本插件基于 [fishbell](https://github.com/MagicYiMoon/fishbell-v0.1.0)（MIT）的轮询、去重、投递逻辑裁剪，仅保留 work 事件处理，去掉了社交、闹钟、闲时等无关功能。
