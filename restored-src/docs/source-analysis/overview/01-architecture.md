# 核心架构与启动流程

## 启动流程

```
cli.tsx (入口) → main.tsx (初始化) → init.ts (配置/鉴权)
  → AppStateProvider (状态注入) → REPL.tsx (交互界面)
```

### 入口文件

- **`src/entrypoints/cli.tsx`** (39KB) -- 快速路径处理，识别 `--version`、`--dump-system-prompt`、MCP 服务器模式、Daemon Worker 等特殊模式并分流
- **`src/main.tsx`** (803KB/~4,683行) -- 主协调器，负责：
  - 加载配置与设置
  - 初始化状态
  - 注册工具、命令、MCP 客户端
  - 构建系统提示 (System Prompt)
  - 启动 REPL 交互界面
- **`src/replLauncher.tsx`** -- 用 App 组件包裹 REPL 屏幕，启动交互模式
- **`src/entrypoints/init.ts`** (13KB) -- 配置初始化、鉴权设置、分析事件
- **`src/entrypoints/mcp.ts`** (5KB) -- MCP 服务器模式启动

### 初始化 (setup.ts)

- Node.js 版本检查 (18+)
- 工作目录管理
- 终端备份 (iTerm2, Apple Terminal)
- 文件监听器初始化
- Worktree 创建
- UDS (Unix Domain Socket) 消息服务器启动
- 会话记忆初始化
- 权限上下文设置

## 状态管理

### AppStateStore (核心状态)

- **文件**: `src/state/AppStateStore.ts` (21KB)
- **模式**: Zustand-like 响应式 Store
- **状态属性**: 150+ 个，包括：
  - 消息列表 (messages)
  - 工具集合 (tools)
  - 任务列表 (tasks)
  - Agent 定义 (agent definitions)
  - MCP 连接 (MCP connections)
  - 权限上下文 (permissions context)
  - 主题 (theme)
  - 思考配置 (thinking config)
  - UI 状态

### 状态流转

```
AppState (Zustand store)
  ← setAppState() 从 Query/Tools 写入
  ← useAppState() 从 Components/Hooks 读取
  → 订阅组件重渲染
  → 持久化到磁盘 (session storage)
```

### Bootstrap State

- **文件**: `src/bootstrap/state.ts` (1,758行)
- 集中化状态存储，150+ 导出函数/类型
- 追踪：会话数据、费用、模型、权限、Hooks、团队信息、设置
- 不可变模式 + memoization 缓存稳定性

### React Provider

- **文件**: `src/state/AppState.tsx`
- `AppStateProvider` 包裹全局状态
- `useAppState(selector)` Hook 订阅状态切片
- React Compiler 优化 (`.cache` 字段)

## 查询引擎 (核心循环)

### 数据流

```
用户输入 → parseUserInput() → processUserInput()
  → 斜杠命令? → executeCommand()
  → 普通消息? → QueryEngine.query()
    → 消息标准化
    → 系统提示组装
    → API 流式调用
    → 工具检测与执行
    → 权限检查
    → 自动压缩 (如需要)
    → 消息存储
    → UI 更新 via AppState
    → Hooks 执行 (pre/post sampling)
```

### QueryEngine.ts (46KB)

主查询执行循环：

- 消息处理与流式传输
- 工具结果收集与反馈
- 使用量追踪 (Token、费用)
- 权限管理
- 文件状态缓存与历史快照
- SDK 消息映射
- 批量处理、重试、快速模式编译
- Prompt 缓存集成

### query.ts (68KB)

会话查询实现：

- 消息流式传输
- 工具执行协调
- 错误处理与恢复
- 自动压缩 (auto-compact)
- 上下文折叠 (feature-gated)

## 上下文系统

### context.ts (190行)

系统与用户上下文注入：

- Git 状态
- claude.md 文件
- 当前日期
- memoized 缓存 (会话级)

### context/ 目录 (7 文件)

| 文件 | 功能 |
|------|------|
| `notifications.tsx` | 通知队列管理 |
| `stats.tsx` | 分析/统计追踪 |
| `modalContext.tsx` | 对话框/模态管理 |
| `overlayContext.tsx` | 覆盖 UI 状态 |
| `voice.tsx` | 语音输入上下文 (feature-gated) |
| `fpsMetrics.tsx` | 性能指标 |
| `mailbox.tsx` | 组件间消息传递 |

## 历史管理

- **文件**: `src/history.ts` (14KB)
- 会话历史管理
- 支持恢复 (resume) 和回填 (backfill)
- 转录日志 (transcript logging)
