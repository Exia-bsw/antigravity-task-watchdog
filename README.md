# Antigravity Task Watchdog（全局后台长任务看门狗倒计时规则）

[English](./README_EN.md) | **简体中文**

为 **Google Antigravity** Agent 提供一条开箱即用的全局行为规则：利用内置的 **`schedule`（一次性定时器）+ `TimerCondition`（提前取消条件）** 机制，为所有转入后台的耗时任务自动挂载“看门狗倒计时”，彻底解决长任务**无声卡死却无人察觉**的问题。

---

## 为什么需要它？

当 Agent 启动一个耗时较长的后台任务（如视频渲染、项目构建、依赖安装、批量脚本、长耗时测试、异步子代理等）后：

- **没有看门狗时**：如果任务在后台静默阻塞或悄悄报错停滞，Agent 会一直处于被动等待状态，直到用户手动追问“没动静了吗？”，白白浪费数十分钟。
- **如果盲目用 `sleep` 轮询**：不仅会阻塞对话流、浪费 Token 和上下文，还非常笨重。
- **使用 `schedule` + `TimerCondition` 看门狗**：
  1. **零多余唤醒**：将 `TimerCondition` 绑定为后台任务的 `taskId`（或子代理 `conversationId`）。只要任务在预期时间内正常完成，系统会**自动取消**定时器，零额外开销。
  2. **超时精准唤醒**：一旦超过检查窗口任务仍未结束，定时器自动触发唤醒 Agent 检查 `manage_task` 状态与日志。
  3. **自动续期或止损恢复**：若仍在正常推进，则再挂下一段倒计时继续护航；若已卡死或报错（例如并发过高导致资源争抢），立即 `kill` 清理并调整参数重试。

---

## 工作流程

```mermaid
flowchart TD
    A["启动耗时任务并转入后台<br/>获得 taskId / conversationId"] --> B["立即调用 schedule<br/>DurationSeconds = 30~300s<br/>TimerCondition = taskId"]
    B --> C{"任务在倒计时内完成?"}
    C -- "是 (正常完成)" --> D["系统自动取消定时器<br/>零开销继续下一步"]
    C -- "否 (倒计时归零)" --> E["定时唤醒 Agent<br/>检查状态与实时日志"]
    E --> F{"任务是否仍在正常推进?"}
    F -- "是" --> G["按剩余耗时再挂下一段<br/>同 TimerCondition 倒计时"]
    G --> C
    F -- "否 (已卡死 / 报错)" --> H["kill 卡死任务 & 清理残留<br/>降并发/拆分后重试并同步用户"]
```

---

## 快速安装

本仓库同时支持作为 **Antigravity Plugin** 安装，或直接作为 **Global Rule（全局规则）** 引入。

### 方式一：作为全局 Plugin 安装（推荐，支持 `git pull` 更新）

将本仓库直接克隆到 Antigravity 全局插件目录：

- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/Exia-bsw/antigravity-task-watchdog.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-task-watchdog"
  ```
- **macOS / Linux**:
  ```bash
  git clone https://github.com/Exia-bsw/antigravity-task-watchdog.git ~/.gemini/config/plugins/antigravity-task-watchdog
  ```

### 方式二：仅复制为全局规则文件

如果你已有自己的规则文件，直接将 [rules/AGENTS.md](./rules/AGENTS.md) 的内容追加到你的全局规则文件即可：

- **Windows**: `C:\Users\<用户名>\.gemini\config\rules\AGENTS.md`
- **macOS / Linux**: `~/.gemini/config/rules/AGENTS.md`

### 方式三：仅对单个项目生效

将 `rules/AGENTS.md` 复制或合并到项目根目录的 `AGENTS.md` / `GEMINI.md`（或 `.agents/rules/`）中即可。

---

## 适用范围与豁免

- **适用**：所有非 daemon 常驻服务、未在同步等待时间内结束而转入后台的任务（渲染、编译构建、依赖安装、数据迁移、批量脚本、长耗时测试、异步子代理/工作流等）。
- **豁免**：几秒内可同步返回的短命令，以及 `IsDaemon: true` 的常驻守护进程（如 dev server、文件监听等）。

---

## 仓库结构

```text
antigravity-task-watchdog/
├── plugin.json        # Antigravity Plugin 清单
├── rules/
│   └── AGENTS.md      # 核心看门狗倒计时规则正文
├── README.md          # 中文文档
├── README_EN.md       # English Documentation
└── LICENSE            # MIT License
```

## 致谢

特别感谢我的好兄弟 [宝强](https://github.com/vip55zxc) —— 是他让我意识到这个防卡死倒计时思路具有很好的分享价值，促成了这个开源项目的诞生。

## License

[MIT](./LICENSE)
