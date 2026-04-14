# Claude Code CLI 完整执行流程分析

本文档详细追踪用户与 Claude Code CLI 交互完成一个任务时，从启动到任务完成的完整代码执行路径。

## 目录

- [一、总览：端到端执行流程](#一总览端到端执行流程)
- [二、阶段一：CLI 启动与初始化](#二阶段一cli-启动与初始化)
- [三、阶段二：REPL 就绪与用户输入](#三阶段二repl-就绪与用户输入)
- [四、阶段三：输入处理与路由](#四阶段三输入处理与路由)
- [五、阶段四：查询引擎与 API 调用](#五阶段四查询引擎与-api-调用)
- [六、阶段五：流式响应处理](#六阶段五流式响应处理)
- [七、阶段六：工具执行流水线](#七阶段六工具执行流水线)
- [八、阶段七：Agentic Loop（智能循环）](#八阶段七agentic-loop智能循环)
- [九、阶段八：响应渲染与 Turn 完成](#九阶段八响应渲染与-turn-完成)
- [十、关键架构模式](#十关键架构模式)

---

## 一、总览：端到端执行流程

```
用户在终端输入 `claude`
  ↓
[阶段一] CLI 启动与初始化
  cli.tsx → main.tsx → init.ts → setup.ts → launchRepl()
  ↓
[阶段二] REPL 就绪，等待用户输入
  AppStateProvider → REPL.tsx → PromptInput 组件
  ↓
用户输入消息，按下 Enter
  ↓
[阶段三] 输入处理与路由
  useTextInput → PromptInput.onSubmit → REPL.onSubmit → handlePromptSubmit
  → processUserInput (斜杠命令 / Bash / 普通消息)
  ↓
[阶段四] 查询引擎与 API 调用
  QueryEngine.submitMessage() → query() → queryModel()
  → anthropic.messages.create({ stream: true })
  ↓
[阶段五] 流式响应处理
  for await (event of stream):
    content_block_start → content_block_delta → content_block_stop
  → 文本渲染到终端
  ↓
[阶段六] 工具执行 (如果模型调用了工具)
  runTools() → findToolByName() → 权限检查 → tool.call() → 返回结果
  ↓
[阶段七] Agentic Loop
  tool_result 追加到消息 → 再次调用 API → 重复直到 end_turn
  ↓
[阶段八] Turn 完成
  费用统计 → 状态重置 → REPL 回到等待输入状态
```

---

## 二、阶段一：CLI 启动与初始化

### 2.1 入口：cli.tsx

**文件**: `src/entrypoints/cli.tsx` (39KB)

用户执行 `claude` 命令后，首先进入 cli.tsx 的 `main()` 函数。该函数采用**快速路径 (fast-path)** 策略，在加载任何重型模块前先检查简单场景：

```
cli.tsx:main()
  ├─ --version / -v → 打印版本号，立即退出 (零模块加载)
  ├─ --dump-system-prompt → 输出系统提示，退出
  ├─ --claude-in-chrome-mcp → Chrome MCP 服务器模式
  ├─ --daemon-worker=<kind> → Daemon Worker 模式
  ├─ remote/bridge/sync → Bridge 远程模式
  ├─ daemon → Supervisor 进程
  ├─ ps/logs/attach/kill → 后台会话管理
  ├─ templates → 模板作业
  ├─ --tmux --worktree → 快速 tmux 执行
  └─ (无匹配) → 导入 main.tsx，调用 cliMain()
```

如果没有匹配任何快速路径，cli.tsx 才会导入 `main.tsx` 并调用 `cliMain()`。

### 2.2 主协调器：main.tsx

**文件**: `src/main.tsx` (~4,683 行)

`main()` 函数是整个应用的主协调器，通过 Commander 库管理 CLI 参数，并在 `preAction` 钩子中完成核心初始化：

```
main.tsx:main()
  ├─ 初始化 warning handler, 进程退出处理
  ├─ 处理 deep link / URL scheme
  ├─ eagerLoadSettings() — 提前加载设置
  └─ Commander program.action():
      ├─ [preAction 钩子]:
      │   ├─ await MDM + keychain 预取
      │   ├─ await init() — 核心初始化
      │   ├─ initSinks() — 挂载分析/日志
      │   └─ runMigrations() — 数据迁移
      ├─ CLI 参数解析与验证
      ├─ 权限上下文初始化
      ├─ 命令/MCP/插件并行加载
      ├─ await setup() — 环境设置
      ├─ 模型解析
      ├─ 系统提示构建
      ├─ 创建 initialState (AppState 对象)
      └─ await launchRepl() — 启动交互界面
```

### 2.3 初始化：init.ts

**文件**: `src/entrypoints/init.ts` (13KB)

`init()` 是一个 memoized 异步函数，确保只执行一次：

| 步骤 | 操作 |
|------|------|
| 1 | `enableConfigs()` — 加载并验证配置系统 |
| 2 | 应用安全环境变量、CA 证书 |
| 3 | 注册优雅关闭处理器 |
| 4 | 初始化 1P 事件日志 (异步) |
| 5 | 填充 OAuth 账户信息 (异步) |
| 6 | JetBrains IDE 检测 (异步) |
| 7 | GitHub 仓库检测 (异步) |
| 8 | 初始化远程设置与策略限制加载 |
| 9 | 配置 mTLS + 代理 + 预连接 Anthropic API |
| 10 | 创建 scratchpad 目录 |

### 2.4 环境设置：setup.ts

**文件**: `src/setup.ts`

| 步骤 | 操作 |
|------|------|
| 1 | Node.js 版本检查 (>= 18) |
| 2 | 会话 ID 设置 |
| 3 | UDS 消息服务器启动 |
| 4 | 终端备份恢复 (iTerm2 / Terminal.app) |
| 5 | **`setCwd()`** — 设置工作目录 (关键节点) |
| 6 | Hooks 配置快照捕获 |
| 7 | 文件监听器初始化 |
| 8 | Worktree 创建 (如果 `--worktree` 标志) |
| 9 | 会话记忆、上下文折叠、版本锁定 (后台) |
| 10 | 插件/技能预取 (异步) |
| 11 | **`initSinks()`** — 挂载错误/分析 sink |
| 12 | **`tengu_started`** — 会话启动信标 |
| 13 | API Key 预取 |
| 14 | 沙箱/Docker 状态权限验证 |

### 2.5 启动 REPL：replLauncher.tsx

**文件**: `src/replLauncher.tsx`

```typescript
export async function launchRepl(root, appProps, replProps, renderAndRun) {
  const { App } = await import('./components/App.js')   // 动态导入 React UI
  const { REPL } = await import('./screens/REPL.js')    // 动态导入 REPL 屏幕
  renderAndRun(
    <App {...appProps}>
      <REPL {...replProps} />
    </App>
  )
}
```

### 2.6 状态注入：AppState.tsx

**文件**: `src/state/AppState.tsx`

`AppStateProvider` 包裹整个应用：

```
AppStateProvider
  ├─ createStore(initialState) — 创建 Zustand store
  ├─ 设置变更监听器
  ├─ MailboxProvider (组件间消息传递)
  ├─ VoiceProvider (语音上下文, feature-gated)
  └─ AppStoreContext.Provider → 子组件可通过 useAppState() 访问
```

**初始状态** (`AppStateStore.ts`) 包含 150+ 字段：messages, tools, tasks, MCP connections, permissions, theme, thinking config 等。

---

## 三、阶段二：REPL 就绪与用户输入

### 3.1 输入捕获

REPL 就绪后，用户在终端看到提示符，通过键盘输入文本。

**键盘事件处理链**:

```
终端原始输入
  → Ink 框架 useInput() 捕获按键
  → useTextInput hook (src/hooks/useTextInput.ts)
    → mapKey() 将原始按键映射为动作
    → handleEnter() (line 247) — Enter 键处理
```

**Enter 键行为**:
- `Shift+Enter` / `Meta+Enter` → 插入换行 (多行输入)
- 普通 `Enter` → 调用 `onSubmit(originalValue)`

### 3.2 PromptInput 提交

**文件**: `src/components/PromptInput/PromptInput.tsx` (line 984)

```typescript
const onSubmit = useCallback(async (inputParam: string) => {
  inputParam = inputParam.trimEnd()

  // 1. 建议匹配检查
  // 2. Swarm 模式下的直接成员消息处理
  // 3. 空输入检查
  // 4. 确定目标 Agent (leader 或 viewed agent)

  const activeAgent = getActiveAgentForInput(store.getState())
  if (activeAgent.type !== 'leader') {
    await onAgentSubmit(inputParam, activeAgent.task, helpers)
  } else {
    await onSubmitProp(inputParam, helpers)  // → 传递到 REPL.onSubmit
  }
}, [...])
```

---

## 四、阶段三：输入处理与路由

### 4.1 REPL 层提交

**文件**: `src/screens/REPL.tsx` (line 3142)

REPL 的 `onSubmit` 是输入处理的核心调度器：

```
REPL.onSubmit(input, helpers)
  ├─ 滚动到底部
  ├─ 恢复 proactive 模式 (如果暂停)
  ├─ 检查是否为 immediate local-jsx 命令 (可在 Claude 处理期间执行)
  ├─ 添加到输入历史
  ├─ 处理 stash (暂存/恢复提示)
  ├─ 判断: 立即执行 vs 排队等待
  │   ├─ 当前不在加载中 → 立即执行
  │   └─ 当前正在加载 → 排队等待当前 turn 完成
  ├─ 清空输入框
  └─ handlePromptSubmit({input, helpers, ...})
```

**关键状态判断**:
- `queryGuard.isActive` — 查询锁，防止并发处理
- `isLoading` — 派生自 `isQueryActive || isExternalLoading`
- 使用 `messagesRef.current` (不是 `messages` state) 避免闭包过期

### 4.2 核心提交处理

**文件**: `src/utils/handlePromptSubmit.ts` (line 120)

```
handlePromptSubmit()
  ├─ 空输入验证
  ├─ exit/quit/:q 退出命令检测
  ├─ expandPastedTextRefs() — 展开粘贴文本引用
  ├─ 检查 immediate local-jsx 命令 (queryGuard 激活时可执行)
  ├─ 如果 queryGuard 激活或外部加载中:
  │   └─ enqueue() — 排队等待
  └─ 否则:
      └─ executeUserInput() — 立即执行
```

### 4.3 输入执行

**文件**: `src/utils/processUserInput/processUserInput.ts`

```
executeUserInput()
  ├─ queryGuard.reserve() — 获取查询锁
  ├─ 遍历排队命令:
  │   └─ processUserInput() — 处理每个输入
  ├─ 重置历史
  ├─ setAppState() — 更新应用状态
  └─ onQuery(newMessages, abortController, shouldQuery, allowedTools, model)
```

### 4.4 输入分类与路由

**文件**: `src/utils/processUserInput/processUserInput.ts` (line 281)

`processUserInputBase()` 将输入分为三类:

```
processUserInputBase(input, mode)
  ├─ mode === 'bash'?
  │   └─ processBashCommand() — 作为 Shell 命令处理
  ├─ input.startsWith('/')?
  │   └─ processSlashCommand() — 作为斜杠命令处理
  └─ 否则:
      └─ processTextPrompt() — 作为普通消息处理
```

### 4.5 斜杠命令执行

**文件**: `src/utils/processUserInput/processSlashCommand.tsx`

```
processSlashCommand(inputString)
  ├─ parseSlashCommand() — 解析命令名和参数
  │   输入: "/commit -m 'fix bug'"
  │   输出: { commandName: 'commit', args: "-m 'fix bug'" }
  ├─ 查找匹配命令 (name / alias)
  └─ 按命令类型执行:
      ├─ type === 'local-jsx':  渲染模态 UI (如 /config, /model)
      ├─ type === 'prompt':     作为 Skill 发送给 Claude (如 /commit, /review)
      └─ type === 'local':      直接返回文本 (如 /help, /version)
```

### 4.6 普通消息处理

对于普通文本消息，`processTextPrompt()` 会:

1. 创建 `UserMessage` 对象 (包含 UUID, 时间戳, 内容)
2. 处理图像附件和 IDE 选区
3. 返回 `{ messages: [userMessage], shouldQuery: true }`

**消息创建** (`src/utils/messages.ts`):

```typescript
createUserMessage({
  content,          // 消息内容
  isMeta,           // 是否为元消息
  uuid,             // 唯一 ID
  timestamp,        // ISO 时间戳
  origin            // undefined=人类输入, 'task-notification'=系统生成
})
```

---

## 五、阶段四：查询引擎与 API 调用

### 5.1 触发查询

当 `executeUserInput()` 完成输入处理后，调用 `onQuery()`:

```typescript
onQuery(newMessages, abortController, shouldQuery, allowedTools, mainLoopModel)
```

如果 `shouldQuery === true`，系统开始调用 Claude API。

### 5.2 QueryEngine.submitMessage()

**文件**: `src/QueryEngine.ts` (line 209)

这是查询引擎的主入口，采用 AsyncGenerator 模式:

```
QueryEngine.submitMessage(prompt, options)
  ├─ fetchSystemPromptParts() — 构建系统提示
  ├─ processUserInput() — 处理用户消息
  ├─ 追加消息到 this.mutableMessages
  ├─ recordTranscript() — 持久化用户消息到会话记录
  ├─ yield* query({...}) — 进入核心查询循环 ★
  ├─ 查找最终结果消息
  ├─ flushTranscript() — 刷新待写入记录
  └─ yield { type: 'result', subtype, duration_ms, num_turns, usage }
```

### 5.3 系统上下文组装

**文件**: `src/context.ts`

在 API 调用前，系统需要组装上下文:

| 函数 | 内容 |
|------|------|
| `getSystemContext()` | Git 状态 (分支、最近提交、修改文件) |
| `getUserContext()` | CLAUDE.md 文件 (项目指令)、当前日期 |

这些通过 `appendSystemContext()` 注入到系统提示中。

### 5.4 API 请求构建

**文件**: `src/services/api/claude.ts` (line 1017)

`queryModel()` 构建最终的 API 请求:

```
queryModel()
  ├─ [工具编译] toolToAPISchema()
  │   将内部 Tool 定义转换为 API tool schema
  │   处理 deferred tools (延迟加载的工具定义)
  │   基于权限过滤工具
  │
  ├─ [消息标准化] normalizeMessagesForAPI()
  │   准备消息数组: 确保 tool_use/tool_result 配对
  │   剥离多余媒体项 (>100 限制)
  │
  ├─ [系统提示] buildSystemPromptBlocks()
  │   添加 attribution headers
  │   添加 CLI 特定前缀
  │
  ├─ [请求参数] paramsFromContext()
  │   max_tokens, temperature
  │   thinking 参数 (扩展思考)
  │   beta headers (prompt caching, tool search, fast mode)
  │   structured output 配置
  │
  └─ [发送请求]
      getAnthropicClient() → withRetry() 包装
      anthropic.beta.messages.create({
        ...params,
        stream: true
      })
      → 返回 Stream<BetaRawMessageStreamEvent>
```

---

## 六、阶段五：流式响应处理

### 6.1 流事件处理

**文件**: `src/services/api/claude.ts` (line 1940)

```
for await (const part of stream) {
  switch (part.type) {
    case 'message_start':
      // 初始化部分消息, 捕获初始 usage
      
    case 'content_block_start':
      // 开始累积新的内容块 (text / tool_use / thinking)
      
    case 'content_block_delta':
      // 逐字符累积: text_delta / input_json_delta / thinking_delta
      
    case 'content_block_stop':
      // 内容块完成, 创建 AssistantMessage 并 yield ★
      
    case 'message_delta':
      // 更新 usage 和 stop_reason (直接修改已 yield 的消息对象)
      
    case 'message_stop':
      // 流结束
  }
}
```

**关键设计**: 消息在 `content_block_stop` 时立即 yield，但 `usage` 和 `stop_reason` 在后续的 `message_delta` 中通过直接属性修改更新到同一对象，确保 transcript 写入队列持有准确引用。

### 6.2 内容块类型

| 类型 | 说明 | Delta 类型 |
|------|------|-----------|
| `text` | 文本输出 | `text_delta` |
| `tool_use` | 工具调用 (JSON 输入) | `input_json_delta` |
| `thinking` | 扩展思考 | `thinking_delta` |
| `redacted_thinking` | 已编辑思考 | - |
| `server_tool_use` | 服务器端工具 | - |

### 6.3 终端渲染

**文件**: `src/components/Markdown.tsx`

流式文本通过 `StreamingMarkdown` 组件渲染:

```
API 流事件
  → content_block_delta (text_delta)
  → REPL onQueryEvent(message) → setMessages([...old, message])
  → React 重渲染
  → Message.tsx → AssistantTextMessage → Markdown 组件
  → marked.lexer() 进行 Markdown 分词 (LRU 缓存 500 条)
  → formatToken() 转换为 ANSI 字符串
  → 终端输出
```

**快速路径**: 如果文本不含 Markdown 语法，跳过解析直接输出。

---

## 七、阶段六：工具执行流水线

当模型返回 `tool_use` 内容块时，触发工具执行。

### 7.1 工具编排

**文件**: `src/services/tools/toolOrchestration.ts`

```
runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)
  ├─ partitionToolCalls() — 按并发安全性分批
  │   ├─ 只读工具 (Read, Glob, Grep) → 可并发执行
  │   └─ 写入工具 (Edit, Bash) → 串行执行
  └─ 对每一批:
      └─ runToolUse() — 执行单个工具
```

**并发控制**: 由 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 环境变量控制 (默认 10)。

### 7.2 单工具执行

**文件**: `src/services/tools/toolExecution.ts` (line 337)

`runToolUse()` 是单个工具的完整执行管线:

```
runToolUse(toolUseBlock, toolUseContext, canUseTool, assistantMessage)
  │
  ├─ [1. 工具查找]
  │   findToolByName(tools, toolName)
  │   找不到 → yield error tool_result
  │
  ├─ [2. 中止检查]
  │   abortController.signal.aborted?
  │   是 → yield cancellation message
  │
  └─ [3. 权限检查与执行]
      checkPermissionsAndCallTool()
```

### 7.3 权限检查与执行 (核心路径)

**文件**: `src/services/tools/toolExecution.ts` (line 599)

```
checkPermissionsAndCallTool()
  │
  ├─ [A. 输入验证] (Zod Schema)
  │   tool.inputSchema.safeParse(input)
  │   失败 → InputValidationError
  │
  ├─ [B. 工具特定验证]
  │   tool.validateInput(parsedInput, toolUseContext)
  │   失败 → ValidationResult { result: false, message }
  │
  ├─ [C. Pre-Tool Hooks]
  │   runPreToolUseHooks()
  │   可修改输入、提供权限决策、阻止执行
  │
  ├─ [D. 权限决策]
  │   resolveHookPermissionDecision()
  │     ├─ Hook 已批准 → 检查规则是否有 deny/ask
  │     ├─ Hook 已拒绝 → 返回拒绝
  │     └─ 其他 → canUseTool() 核心权限检查
  │
  │   canUseTool() 流程:
  │     ├─ 检查 PermissionMode (default/auto/bypass)
  │     ├─ auto 模式: 运行安全分类器
  │     ├─ default 模式: 弹出交互式权限提示
  │     ├─ bypass 模式: 直接允许
  │     └─ 返回 PermissionDecision { behavior: allow|deny }
  │
  ├─ [E. 权限拒绝处理]
  │   如果 behavior !== 'allow':
  │     记录拒绝事件
  │     运行 PermissionDenied hooks
  │     yield tool_result { is_error: true }
  │     return
  │
  ├─ [F. 实际执行] ★
  │   tool.call(parsedInput, toolUseContext, canUseTool, assistantMessage, onProgress)
  │     → 返回 ToolResult { data, newMessages?, contextModifier? }
  │
  ├─ [G. Post-Tool Hooks]
  │   runPostToolUseHooks()
  │   可修改输出、发出消息
  │
  └─ [H. 结果映射]
      tool.mapToolResultToToolResultBlockParam(result.data, toolUseID)
      → ToolResultBlockParam { type: 'tool_result', tool_use_id, content }
      超大结果 → 保存到磁盘，返回文件路径
      → createUserMessage({ content: [toolResultBlock] })
```

### 7.4 具体工具执行示例

#### BashTool

**文件**: `src/tools/BashTool/BashTool.tsx` (line 624)

```
BashTool.call(input, toolUseContext)
  ├─ 特殊情况: _simulatedSedEdit → applySedEdit()
  ├─ runShellCommand({input, abortController, ...})
  │   → Generator: 每一块输出 yield 进度
  ├─ 发送进度: { type: 'bash_progress', output, elapsedTimeSeconds }
  ├─ interpretCommandResult(command, exitCode, stdout)
  └─ 返回 { stdout, stderr, interrupted, returnCodeInterpretation }
```

#### FileReadTool

读取文件内容，带 Token 计数。

#### AgentTool

**文件**: `src/tools/AgentTool/AgentTool.tsx` (line 239)

通过 `runAgent()` 生成子 Agent，拥有独立上下文和消息历史。

### 7.5 工具接口定义

**文件**: `src/Tool.ts`

每个工具实现以下接口:

```typescript
interface Tool<Input, Output, Progress> {
  // 核心
  name: string
  call(args, context, canUseTool, parentMessage, onProgress): Promise<ToolResult<Output>>

  // 验证
  inputSchema: ZodSchema<Input>        // Zod 输入验证
  validateInput?(input, context): Promise<ValidationResult>
  checkPermissions(input, context): Promise<PermissionResult>

  // 能力标志
  isConcurrencySafe(input): boolean    // 是否可并发
  isReadOnly(input): boolean           // 是否只读
  isDestructive?(input): boolean       // 是否破坏性

  // 结果处理
  mapToolResultToToolResultBlockParam(content, toolUseID): ToolResultBlockParam
  maxResultSizeChars: number           // 最大结果大小

  // UI 渲染
  renderToolUseMessage(input, options): ReactNode
  renderToolResultMessage?(content, progress, options): ReactNode
}
```

---

## 八、阶段七：Agentic Loop（智能循环）

### 8.1 循环机制

**文件**: `src/query.ts` (line 307)

这是 Claude Code 实现"自主完成任务"的核心机制 -- 一个 `while(true)` 循环，在工具调用和 API 响应之间反复迭代，直到任务完成:

```
queryLoop():
  while (true) {
    ├─ [1. 压缩检查]
    │   applyCompaction() — 如果上下文接近窗口限制，自动压缩
    │
    ├─ [2. API 调用]
    │   queryModel(messages, systemPrompt, tools, ...)
    │   → 流式接收 assistant 响应
    │
    ├─ [3. 检查 stop_reason]
    │   ├─ 'tool_use' → 需要执行工具
    │   ├─ 'end_turn' → 模型完成，准备退出
    │   ├─ 'max_tokens' → 输出超限，尝试恢复
    │   └─ error → 错误处理
    │
    ├─ [4. 工具执行] (如果 stop_reason === 'tool_use')
    │   runTools(toolUseBlocks) 或 StreamingToolExecutor
    │   收集所有 tool_result 消息
    │
    ├─ [5. 附件收集]
    │   getAttachmentMessages()
    │   文件变更附件、记忆附件、技能发现
    │
    ├─ [6. 消息追加]
    │   messages += [assistant 响应 + tool_results + attachments]
    │
    └─ [7. 继续判断]
        有 tool_use? → 继续循环 (回到步骤 1)
        end_turn / max_turns? → 退出循环
  }
```

### 8.2 循环终止条件

```typescript
type Terminal = {
  reason:
    | 'completed'              // 正常完成 (end_turn)
    | 'aborted_streaming'      // 流式传输被中止
    | 'aborted_tools'          // 工具执行被中止
    | 'stop_hook_prevented'    // Stop Hook 阻止继续
    | 'prompt_too_long'        // 提示过长
    | 'image_error'            // 图像错误
    | 'model_error'            // 模型错误
    | 'hook_stopped'           // Hook 停止
    | 'max_turns'              // 达到最大轮次
}
```

### 8.3 一个典型任务的循环示例

用户请求: "在 src/utils.ts 中添加一个 formatDate 函数"

```
Turn 1: 用户消息 → API
  ← 模型返回: [text: "让我先看看文件", tool_use: FileReadTool("src/utils.ts")]
  stop_reason: tool_use
  → 执行 FileReadTool → 返回文件内容
  → tool_result 追加到消息

Turn 2: [消息 + tool_result] → API
  ← 模型返回: [text: "我来添加函数", tool_use: FileEditTool(old_string, new_string)]
  stop_reason: tool_use
  → 执行 FileEditTool → 返回编辑结果
  → tool_result 追加到消息

Turn 3: [消息 + tool_result] → API
  ← 模型返回: [text: "函数已添加。让我验证一下", tool_use: BashTool("npx tsc --noEmit")]
  stop_reason: tool_use
  → 执行 BashTool → 返回编译结果
  → tool_result 追加到消息

Turn 4: [消息 + tool_result] → API
  ← 模型返回: [text: "已成功添加 formatDate 函数，TypeScript 编译通过。"]
  stop_reason: end_turn ★
  → 退出循环
```

### 8.4 错误恢复

| 错误类型 | 恢复策略 |
|---------|---------|
| `max_output_tokens` | 降低 max_tokens 重试 (最多 3 次) |
| `prompt_too_long` | 触发 auto-compact 压缩历史，然后重试 |
| API 超时 / 529 过载 | `withRetry()` 自动重试 (最多 3 次) |
| 流式空闲超时 | 回退到非流式请求 |

### 8.5 自动压缩 (Auto-Compact)

**文件**: `src/services/compact/autoCompact.ts`

```
shouldAutoCompact() 检查:
  ├─ autocompact 是否启用?
  ├─ querySource 是否有效? (防递归)
  ├─ reactive_compact 模式是否激活? (抑制主动压缩)
  ├─ context_collapse 是否启用? (使用自己的系统)
  └─ Token 数 >= 阈值?
      阈值 = (contextWindow - reserved_for_summary) - 13000

执行压缩:
  ├─ 生成对话历史摘要
  ├─ 替换消息为 CompactBoundaryMessage + 摘要
  ├─ 保留有效上下文用于继续对话
  └─ 熔断器: 连续 3 次失败后停止
```

---

## 九、阶段八：响应渲染与 Turn 完成

### 9.1 消息渲染组件层级

```
Message.tsx (路由组件, 按消息类型分发)
  ├─ AssistantTextMessage — 文本消息 (Markdown 渲染)
  ├─ AssistantToolUseMessage — 工具调用展示
  ├─ UserToolSuccessMessage — 工具成功结果
  ├─ UserToolErrorMessage — 工具错误结果
  ├─ UserToolRejectMessage — 权限拒绝
  └─ UserToolCanceledMessage — 用户取消
```

消息列表使用 `VirtualMessageList` 虚拟化滚动，避免长会话 (2800+ 消息) 导致性能问题。

### 9.2 Turn 完成流程

**文件**: `src/screens/REPL.tsx` (line 2793)

```
for await (const event of query({...})) {
  onQueryEvent(event)       // 处理每个流事件/消息
}

// 查询循环结束后:
queryCheckpoint('query_end')

// API 指标收集:
├─ TTFT (首 Token 时间)
├─ OTPS (输出 Token/秒)
├─ Hook 耗时, 工具耗时, Turn 耗时

// 费用追踪更新:
addToTotalSessionCost(calculateUSDCost(model, usage))

// 状态重置:
resetLoadingState()

// Turn 完成回调:
await onTurnComplete?.(messagesRef.current)

// Bridge 通知 (IDE/桌面应用):
sendBridgeResultRef.current()
  → 停止动画, 展示 post-turn UI

// REPL 回到空闲状态, 等待下一次输入 ★
```

### 9.3 费用追踪更新

- **流式过程中**: 每个 `message_delta` 事件都更新 usage 和费用 (每次响应约 10-20 次)
- **Turn 完成后**: 最终费用写入消息对象，累积到会话级费用
- **状态栏显示**: StatusLine 组件在每个 Turn 后更新

---

## 十、关键架构模式

### 10.1 AsyncGenerator 管道

整个查询流程使用 AsyncGenerator 链式传递:

```
QueryEngine.submitMessage()  [AsyncGenerator]
  → query()                  [AsyncGenerator]
    → queryModel()           [AsyncGenerator]
      → API Stream           [AsyncIterator]
```

每一层通过 `yield` 向上传递事件，通过 `yield*` 委托给下层。

### 10.2 Ref + State 双轨模式

```typescript
const [messages, rawSetMessages] = useState<Message[]>(initial)
const messagesRef = useRef(messages)

const setMessages = useCallback((action) => {
  const next = typeof action === 'function' ? action(messagesRef.current) : action
  messagesRef.current = next   // Ref 立即更新 (同步读取)
  rawSetMessages(next)         // State 触发渲染 (异步)
}, [])
```

`messagesRef.current` 作为真实数据源，React state 作为渲染投影，避免闭包过期问题。

### 10.3 Query Guard (查询锁)

```
queryGuard.reserve()   → 获取锁, 阻止其他输入立即执行
queryGuard.isActive    → 检查锁状态
                       → 新输入在锁定期间进入队列
queryGuard.release()   → 释放锁, 处理队列中的下一个输入
```

### 10.4 权限系统三层架构

```
Layer 1: Pre-Tool Hooks (settings.json 配置的 Shell 命令)
  → 可修改输入、提供权限决策、阻止执行

Layer 2: Rules Engine (allow/deny/ask 规则)
  → 来自全局设置、项目设置、远程 MDM

Layer 3: Interactive Prompt (用户确认)
  → default 模式下弹出终端确认对话框
```

### 10.5 Stash 机制

当用户正在输入时触发了需要 UI 的命令 (如 `/config`):

```
1. stashPrompt(currentInput, cursorOffset)  — 暂存当前输入
2. 执行命令 (打开模态 UI)
3. 命令完成
4. restorePrompt(stashedInput)              — 恢复输入
```

### 10.6 消息直接修改模式

```
content_block_stop → yield AssistantMessage (引用 A)
message_delta      → 直接修改 A.usage 和 A.stop_reason
```

不创建新对象，确保 transcript 写入队列、React state、ref 全部指向同一对象，数据一致性得到保证。
