# Antigravity Task Watchdog

**English** | [简体中文](./README.md)

A lightweight, drop-in global rule for **Google Antigravity** agents. It uses Antigravity's built-in **`schedule` (one-shot timer) + `TimerCondition` (early-cancellation condition)** mechanism to attach a watchdog countdown to every long-running background task, preventing silent hangs from going unnoticed.

---

## Why This Exists

When an agent launches a long-running background task (such as video/image rendering, project builds, dependency installation, batch processing, long test suites, or async subagents):

- **Without a watchdog**: If the background process hangs silently or stalls on an error, the agent stays idle until the user manually intervenes.
- **Polling with `sleep`**: Blocks the conversation flow and wastes context/tokens.
- **With `schedule` + `TimerCondition`**:
  1. **Zero overhead on success**: Binding `TimerCondition` to the task's `taskId` (or subagent `conversationId`) automatically cancels the timer if the task finishes early.
  2. **Automatic wakeup on stall**: If the task is still running when the countdown expires, the timer wakes the agent to inspect `manage_task` status and logs.
  3. **Self-healing recovery**: If the task is still making progress, the agent schedules another watchdog segment; if it has hung or errored (e.g. resource contention), the agent kills the stuck task, cleans up, adjusts parameters (such as lowering concurrency), and retries.

---

## Workflow

```mermaid
flowchart TD
    A["Launch long task in background<br/>Obtain taskId / conversationId"] --> B["Call schedule immediately<br/>DurationSeconds = 30~300s<br/>TimerCondition = taskId"]
    B --> C{"Task finishes before timer?"}
    C -- "Yes" --> D["Timer auto-cancelled<br/>Zero extra wakeups"]
    C -- "No (timeout reached)" --> E["Agent woken by timer<br/>Check status & logs"]
    E --> F{"Still making progress?"}
    F -- "Yes" --> G["Schedule next countdown<br/>with same TimerCondition"]
    G --> C
    F -- "No (hung / errored)" --> H["Kill stuck task & clean up<br/>Retry with safer params & report"]
```

---

## Installation

You can install this repository either as an **Antigravity Plugin** or copy the rule directly into your **Global Rules**.

### Option 1: Install as an Antigravity Plugin (Recommended)

Clone into your global Antigravity plugins directory:

- **macOS / Linux**:
  ```bash
  git clone https://github.com/Exia-bsw/antigravity-task-watchdog.git ~/.gemini/config/plugins/antigravity-task-watchdog
  ```
- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/Exia-bsw/antigravity-task-watchdog.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-task-watchdog"
  ```

### Option 2: Copy as a Global Rule

Append the contents of [rules/AGENTS.md](./rules/AGENTS.md) to your global rules file:

- **macOS / Linux**: `~/.gemini/config/rules/AGENTS.md`
- **Windows**: `C:\Users\<username>\.gemini\config\rules\AGENTS.md`

### Option 3: Project-Scoped Only

Copy [rules/AGENTS.md](./rules/AGENTS.md) into your project's `AGENTS.md` / `GEMINI.md` (or `.agents/rules/`).

---

## Acknowledgements

Special thanks to my good brother **Baoqiang (宝强)** — he made me realize this watchdog countdown pattern is genuinely worth sharing with others.

## License

[MIT](./LICENSE)
