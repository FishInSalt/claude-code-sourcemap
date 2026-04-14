# 多 Agent 系统

## 任务系统

### 概览

- **文件**: `src/Task.ts` (3KB) -- 类型定义
- **实现**: `src/tasks/` (11 个文件, 6 个子目录)
- **工具**: 5 个 Task 工具 (Create/Get/List/Update/Stop)

### 任务类型

| 类型 | 说明 |
|------|------|
| `local_bash` | 本地 Shell 任务 |
| `local_agent` | 本地 Agent 任务 |
| `remote_agent` | 远程 Agent 任务 |
| `in_process_teammate` | 进程内队友 Agent |
| `local_workflow` | 本地工作流 |
| `monitor_mcp` | MCP 监控任务 |
| `dream` | Dream 任务 |

### 任务状态

```
pending → running → completed / failed / killed
```

### 任务执行流程

```
TaskCreateTool 创建任务
  → Task 实例化 (ID = 前缀 + 8 随机字节)
  → AppState.tasks 更新
  → 任务执行 (Shell/Agent/Remote)
  → 状态回报
  → UI 展示任务状态
```

### 任务实现

| 目录 | 说明 |
|------|------|
| `LocalShellTask` | 本地 Shell 命令执行 |
| `LocalAgentTask` | 本地子 Agent (独立上下文) |
| `RemoteAgentTask` | 远程 Agent (通过 Bridge) |
| `InProcessTeammateTask` | 进程内协作 Agent |
| `DreamTask` | Dream 模式任务 |
| `monitor_mcp` | MCP 服务器监控 |

## 协调器模式 (Coordinator Mode)

### 概览

- **文件**: `src/coordinator/coordinatorMode.ts` (19KB)
- **Feature Flag**: `COORDINATOR_MODE` (编译时控制)

### 功能

- 多 Agent 编排：分配任务给不同 Agent
- Scratchpad：Agent 间共享的临时工作区
- Agent 分配：智能将子任务分配给合适的 Agent
- 协调逻辑：管理 Agent 间的依赖和同步

## Bridge 系统

### 概览

- **文件数**: 33 个
- **位置**: `src/bridge/`

### 架构

```
本地 REPL ↔ Bridge API ↔ 远程 Daemon (CCR) ↔ claude.ai 查看器
```

### 核心模块

| 文件 | 说明 |
|------|------|
| `bridgeApi.ts` | 远程 API 通信 |
| `codeSessionApi.ts` | 会话管理 |
| `bridgeMessaging.ts` | UDS (Unix Domain Socket) 消息 |
| `initReplBridge.ts` | REPL 初始化 |
| `createSession.ts` | 会话创建协议 |

### 支持的 IDE

- VS Code
- JetBrains IDEs
- Desktop App (Mac/Windows)

## 远程/服务器

### 远程会话 (src/remote/)

- 远程会话管理器
- WebSocket 通信
- 权限 Bridge

### 直连会话 (src/server/)

- 直连会话创建
- 会话管理器

## 团队协作工具

| 工具 | 说明 |
|------|------|
| **TeamCreateTool** | 创建 Agent 团队 |
| **TeamDeleteTool** | 删除团队 |
| **SendMessageTool** | Agent 间消息传递 |
| **AskUserQuestionTool** | 向用户提问确认 |

## 助手模式 (Kairos)

- **位置**: `src/assistant/`
- **Feature Flag**: `KAIROS`
- 会话历史管理
- 助手 SDK 支持
- 需通过 GrowthBook gate + 信任验证
