# Claude Code Context Engineering 深度分析

> 基于 `@anthropic-ai/claude-code@2.1.88` 源码

## 目录

- [1. 概述：Context Engineering 的定义](#1-概述context-engineering-的定义)
- [2. 上下文窗口的分层模型](#2-上下文窗口的分层模型)
- [3. 静态/动态边界与缓存域划分](#3-静态动态边界与缓存域划分)
- [4. Attachment 系统：短暂上下文的注入管道](#4-attachment-系统短暂上下文的注入管道)
- [5. 渐进披露：延迟工具与技能预算](#5-渐进披露延迟工具与技能预算)
- [6. Delta 机制：增量广播](#6-delta-机制增量广播)
- [7. 上下文压缩：Compact 流水线](#7-上下文压缩compact-流水线)
- [8. Microcompact / FRC：工具结果清理](#8-microcompact--frc工具结果清理)
- [9. 上下文持久化：Memory 三层体系](#9-上下文持久化memory-三层体系)
- [10. 多 Agent 上下文隔离与 Fork 缓存共享](#10-多-agent-上下文隔离与-fork-缓存共享)
- [11. 轮次门控提醒](#11-轮次门控提醒)
- [12. 缓存保护策略](#12-缓存保护策略)
- [13. 成本与 Token 观测](#13-成本与-token-观测)
- [14. 核心文件索引](#14-核心文件索引)
- [15. 设计原则与工程洞察](#15-设计原则与工程洞察)

---

## 1. 概述：Context Engineering 的定义

Context Engineering (上下文工程) 与 Prompt Engineering (提示词工程) 的区别在于作用对象：

| 维度 | Prompt Engineering | Context Engineering |
|------|-------------------|---------------------|
| 关注点 | 指令的"写法" | 工作内存的"管理" |
| 输入边界 | System Prompt / Tool Description | 整个 API 请求（system + tools + messages + cache_control） |
| 优化目标 | 模型行为遵从度 | Token 预算、缓存命中率、上下文衰减、任务连续性 |
| 生命周期视角 | 单次请求 | 跨会话（init → compact → /clear → extract） |

`@anthropic-ai/claude-code@2.1.88` 把上下文窗口当作**多租户受限资源**进行调度：

- **预算分配**：工具描述、技能列表、文件附件、动态指令按百分比预算竞争
- **缓存感知**：静态段 `cacheScope: 'global'`、可变段 `cacheScope: null`，边界精确标记
- **增量同步**：Agent/MCP/Tool 列表变化用 delta attachment，而非重建 schema
- **压缩降级**：上下文窗口逼近满时，按优先级裁剪，必要时 fork subagent 生成摘要
- **持久回溯**：会话级 MEMORY.md / SessionMemory、跨会话 `~/.claude/memory/`
- **工作隔离**：sub-agent 用 `createSubagentContext` fork 而不共享消息流

本篇为"视角覆盖"而非 prompt 语料的重复——prompt 细节见 [prompt-system.md](./prompt-system.md)。

---

## 2. 上下文窗口的分层模型

Claude Code 的每次 API 请求在逻辑上分为 **5 层上下文**，每层有独立的生成、缓存、失效规则：

```
┌──────────────────────────────────────────────────────────────────┐
│ L5. Ephemeral Reminders (每轮重算)                                 │
│     <system-reminder> 包装的 ~50 种附件（见 §4）                   │
│     · date_change · token_usage · plan_mode · todo_reminder        │
│     · skill_listing · agent_listing_delta · mcp_instructions_delta │
├──────────────────────────────────────────────────────────────────┤
│ L4. Conversation Messages (累积，可压缩)                           │
│     user / assistant / tool_use / tool_result 的线性序列             │
│     · compact 服务生成摘要替换                                      │
│     · microcompact 清除老旧工具结果                                 │
├──────────────────────────────────────────────────────────────────┤
│ L3. Tool Schemas (会话稳定，按工具缓存)                             │
│     toolToAPISchema() per-tool, session-stable 字段缓存             │
│     · defer_loading 控制延迟披露                                    │
│     · cache_control 标记每个 block                                  │
├──────────────────────────────────────────────────────────────────┤
│ L2. Dynamic System Prompt (会话级，memoized)                        │
│     SYSTEM_PROMPT_DYNAMIC_BOUNDARY 之后的段落                       │
│     · memory · env_info · language · output_style                  │
│     · mcp_instructions (DANGEROUS_uncached)                        │
├──────────────────────────────────────────────────────────────────┤
│ L1. Static System Prompt (全局可缓存)                               │
│     cacheScope: 'global'                                           │
│     · intro · system · tasks · actions · tools · tone · efficiency │
└──────────────────────────────────────────────────────────────────┘
```

**层间流向**：
- L1/L2 由 `getSystemPrompt()` 生成 → `splitSysPromptPrefix()` 按 `DYNAMIC_BOUNDARY` 切分 (`src/utils/api.ts:321`)
- L3 由 `toolToAPISchema()` 在 `src/utils/api.ts:119` 按工具装配，会话级字段缓存
- L4 由查询循环累积，随会话增长
- L5 由 `getAttachmentMessages()` 每轮重算 (`src/utils/attachments.ts:2937`)，以 `<system-reminder>` 包装注入

**每层的决策维度**：
| 层 | 谁决定进入 | 谁决定淘汰 | 缓存粒度 |
|---|-----------|-----------|---------|
| L1 | 构建时 feature flag + USER_TYPE | /clear | Org + Global |
| L2 | `systemPromptSection()` 注册表 | /clear / /compact 清空 memoized | Org |
| L3 | `isToolEnabled()` + 权限 + defer_loading | 会话结束 | Per-tool |
| L4 | 用户/Agent/工具结果 | compact / microcompact | 前缀匹配 |
| L5 | 每轮 `getAttachments()` | 非持久化 | 不缓存 |

---

## 3. 静态/动态边界与缓存域划分

### 3.1 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`

`src/constants/prompts.ts` 导出一个特殊字符串常量，作为系统提示词数组中的"分隔符标记"。`getSystemPrompt()` 返回 `string[]`，其中某一元素恰好等于该常量，`splitSysPromptPrefix()` 以此为界切分。

### 3.2 `splitSysPromptPrefix()` — 三种行为模式

`src/utils/api.ts:321` 根据参数返回三种不同布局（见 `src/utils/api.ts:304-320` 注释）：

**模式 1：无 caching / 无 global scope**
```
[attribution_header (null) | system_prefix (org) | rest (org)]
```

**模式 2：开启 global cache（firstParty API）**
```
[attribution_header (null)]
[system_prefix (null)]                   ← 故意不缓存,给前缀让位
[static content before boundary (global)] ← 跨用户/跨 org 共享
[dynamic content after boundary (null)]   ← 每次都重算
```

**模式 3：开启 caching 但禁用 global scope（Foundry/其他）**
```
[attribution_header (null) | system_prefix (org) | rest (org)]
```

关键代码（`src/utils/api.ts:362-397`）：
```typescript
const boundaryIndex = systemPrompt.findIndex(
  s => s === SYSTEM_PROMPT_DYNAMIC_BOUNDARY,
)
// ...
const staticJoined = staticBlocks.join('\n\n')
const dynamicJoined = dynamicBlocks.join('\n\n')
if (staticJoined) {
  result.push({ text: staticJoined, cacheScope: 'global' })
}
if (dynamicJoined) {
  result.push({ text: dynamicJoined, cacheScope: null })
}
```

### 3.3 `buildSystemPromptBlocks()` — `cache_control` 标记注入

`src/services/api/claude.ts:3213` 把每个 `{text, cacheScope}` 转换为带 `cache_control` 的 `TextBlockParam`：

```typescript
return {
  type: 'text',
  text: block.text,
  ...(enablePromptCaching && block.cacheScope !== null && {
    cache_control: getCacheControl({
      scope: block.cacheScope,
      querySource,
    }),
  }),
}
```

`getCacheControl()` 返回 `{type: 'ephemeral', ttl?: '1h', scope?: 'global'|'org'}`。其中 `ttl: '1h'` 的判定由 `should1hCacheTTL()` 做，且**每会话一次性决定**（latched），避免中途切换破坏 ~20K token 的缓存。

### 3.4 Section Memoization

`src/constants/systemPromptSections.ts`:
```typescript
systemPromptSection(name, compute)                       // 正常缓存
DANGEROUS_uncachedSystemPromptSection(name, compute, reason) // 强制不缓存
```

计算结果存入 `getSystemPromptSectionCache(): Map<string, string|null>`，`/clear` 和 `/compact` 会 `clearSystemPromptSections()`。使用 `DANGEROUS_uncached` 的段必须提供 `reason` 参数（如 `mcp_instructions`、`current_time`）作为代码级审阅文档。

---

## 4. Attachment 系统：短暂上下文的注入管道

### 4.1 为什么需要 Attachment

Prompt 和 Tool schema 是"规则"，Attachment 是"事实"——文件变化、IDE 选区、token 余额、plan 状态、todo 提醒、agent/MCP/tool 差异。Attachment 的关键性质：

- **每轮重算**：async generator `getAttachmentMessages()` 在 `src/query.ts` 循环每次迭代时都被调用
- **不持久化到会话历史**：它们是"注入后即忘"的 system-reminder 消息，可能和同一轮用户消息被合并，但语义上属于"环境快照"
- **条件产生**：大多数附件只在 delta 非空 / gate 触发 / 特性开启时才生成

### 4.2 入口与总指挥

`src/utils/attachments.ts:2937`:
```typescript
export async function* getAttachmentMessages(
  input: string | null,
  toolUseContext: ToolUseContext,
  ideSelection: IDESelection | null,
  queuedCommands: QueuedCommand[],
  messages?: Message[],
  querySource?: QuerySource,
  options?: { skipSkillDiscovery?: boolean },
): AsyncGenerator<AttachmentMessage, void>
```

调用者：`src/query.ts:1580`（工具循环每轮）。

### 4.3 三阶段装配

`getAttachments()` 在 `src/utils/attachments.ts:743` 按顺序装配：

| 阶段 | 条件 | 产出类型 |
|------|------|---------|
| **User Input** | `input !== null`（用户刚输入） | `@file / @agent / @mcp:// mentions`、`turn-zero skill discovery` |
| **Thread-Safe** | 主线程 + subagent 都用 | `queued_command`、`date_change`、`deferred_tools_delta`、`agent_listing_delta`、`mcp_instructions_delta`、`nested_memory`、`dynamic_skill`、`skill_listing`、`plan_mode`、`auto_mode`、`todo_reminder`、`task_reminder`、`teammate_mailbox`、`critical_system_reminder`、`compaction_reminder` |
| **Main-Thread-Only** | 主线程独有 | `selected_lines_in_ide`、`opened_file_in_ide`、`output_style`、`diagnostics`、`token_usage`、`output_token_usage`、`budget_usd`、`verify_plan_reminder` |

### 4.4 附件类型完整分类 (50+)

**文件类**
- `file`：@file 展开的完整内容（包装为 FileReadTool 结果）
- `already_read_file`：@file 未变更 → 缓存命中标记（不再发送内容）
- `pdf_reference`：大 PDF 的引用桩（超过阈值不内联）
- `compact_file_reference`：compact 恢复阶段的文件引用
- `edited_text_file` / `edited_image_file`：外部编辑导致的 diff
- `directory`：目录列表
- `new_file`：新创建的文件通知

**IDE 类**
- `selected_lines_in_ide`：`lineStart/lineEnd/filename/content`（`src/utils/attachments.ts:1614-1644`）
- `opened_file_in_ide`：仅文件名的轻量信号

**记忆与提醒**
- `todo_reminder` / `task_reminder`：10 轮未写 TodoWrite 触发
- `nested_memory`：被提及文件祖先目录的 CLAUDE.md
- `relevant_memories`：预取的 `~/.claude/memory/*.md`（附带 `header` 预先计算，防止 `memoryAge()` 每轮变化破坏缓存）
- `current_session_memory`：SessionMemory 摘要

**技能类**
- `skill_listing`：格式化技能列表（1% 预算）
- `skill_discovery`：基于 AKI 相关性预取
- `invoked_skills`：被调用技能的完整 SKILL.md
- `dynamic_skill`：UI-only 展示

**模式类**
- `plan_mode` / `plan_mode_reentry` / `plan_mode_exit`（5 轮门控，每 5 次重发切换为 sparse）
- `auto_mode` / `auto_mode_exit`
- `plan_file_reference`：历史 plan 文件

**Agent / 团队类**
- `agent_mention`：@agentType 识别
- `agent_listing_delta`：Agent 池变化增量
- `teammate_mailbox`：团队消息
- `team_context`：团队初始化信息

**MCP / 工具类**
- `mcp_resource`：@mcp://uri 展开
- `mcp_instructions_delta`：MCP 服务器指令增量
- `deferred_tools_delta`：ToolSearch 延迟池增量
- `command_permissions`：权限更新

**诊断 / 状态类**
- `diagnostics`：LSP/IDE 诊断
- `token_usage` / `output_token_usage` / `budget_usd`
- `task_status`：agent 任务状态更新
- `date_change` / `ultrathink_effort` / `verify_plan_reminder` / `max_turns_reached`
- `critical_system_reminder` / `compaction_reminder` / `context_efficiency`

**Hook 类（9 种）**
`hook_blocking_error` / `hook_non_blocking_error` / `hook_success` / `hook_error_during_execution` / `hook_cancelled` / `hook_additional_context` / `hook_stopped_continuation` / `hook_system_message` / `hook_permission_decision`

### 4.5 XML 包装与消息合并

`src/utils/messages.ts:3097`:
```typescript
export function wrapInSystemReminder(content: string): string {
  return `<system-reminder>\n${content}\n</system-reminder>`
}
```

转换器 `normalizeAttachmentForAPI()` (`src/utils/messages.ts:3453`) 把每个 `Attachment` → `UserMessage[]`，再通过 `wrapMessagesInSystemReminder()` 包装。

归一化阶段（`src/utils/messages.ts:2269`）会**合并相邻 user 消息**，避免 API 请求出现连续 user role：
```typescript
const lastMessage = last(result)
if (lastMessage?.type === 'user') {
  result[result.length - 1] = attachmentMessage.reduce(
    (p, c) => mergeUserMessagesAndToolResults(p, c),
    lastMessage,
  )
}
```

### 4.6 FileStateCache — 避免重复发送

`src/utils/fileStateCache.ts`:
```typescript
export class FileStateCache {
  private cache: LRUCache<string, FileState>  // max 100 entries, 25MB
}

type FileState = {
  content: string
  timestamp: number     // 文件 mtime
  offset?: number
  limit?: number
  isPartialView?: boolean
}
```

`generateFileAttachment()` 检查 cache（`src/utils/attachments.ts:3077-3119`）：
- 如果文件 mtime 未变 → 返回 `already_read_file`，**不再发送全量内容**
- 如果 mtime 变了 → 重新读取并更新 cache

这个机制把"@mention 同一个文件三次"的成本从 3×N tokens 降到 1×N + 2×stub。

---

## 5. 渐进披露：延迟工具与技能预算

### 5.1 Deferred Tools (ToolSearch)

延迟披露的核心思想：**MCP 工具和低频工具不默认载入 schema**，模型通过 ToolSearch 工具按需加载。

`src/tools/ToolSearchTool/ToolSearchTool.ts:304`，`src/tools/ToolSearchTool/prompt.ts`:

| 工具类别 | 是否 defer |
|---------|-----------|
| MCP 工具 | **始终** defer（工作流特化，未必用到） |
| `ToolSearch` 本身 | 从不 defer（bootstrap） |
| `Agent` 工具 | 开启 `FORK_SUBAGENT` → 不 defer |
| `Brief`/`SendUserFile` | 在 KAIROS 模式下不 defer |
| 其他内置工具 | 按 `shouldDefer` 字段 |

两种查询形式：
1. `select:ToolA,ToolB` → 直接按名加载
2. 关键词 → 按打分选前 5 个（MCP 精确名 12 分 > 部分名 6 分 > searchHint 4 分 > description 2 分）

延迟池通过 `deferred_tools_delta` 附件广播，而非每轮重发整个 `<available-deferred-tools>` 列表（需 `tengu_glacier_2xr` gate 或 USER_TYPE='ant'）。

Token 节约：一个典型的 MCP 工具 schema 500-2000 tokens，延迟后仅剩名字。数百个 MCP 工具可以共存而不膨胀初始上下文。

### 5.2 Skill Listing — 1% 预算硬约束

`src/tools/SkillTool/prompt.ts`:
```typescript
const SKILL_BUDGET_CONTEXT_PERCENT = 0.01  // 上下文窗口的 1%
const MAX_LISTING_DESC_CHARS = 250          // 单条描述硬上限
const DEFAULT_CHAR_BUDGET = 8000             // 兜底（约 2000 token）
```

`formatCommandsWithinBudget()` 三级降级策略：
1. 试图全量描述 → 若超预算
2. 保留 `source='bundled'` 技能全描述，截断其他：`maxDescLen = floor(availableForDescs / restCommands.length)`
3. 如仍超预算 → 非 bundled 仅保留名字

触发的降级会通过分析事件 `tengu_skill_descriptions_truncated` 报告。

### 5.3 Tool Schema 构建与会话缓存

`src/utils/api.ts:119` 的 `toolToAPISchema()`:
```typescript
// 稳定字段（name, description, input_schema）按 (tool, model, context) memoize
// 每请求字段（defer_loading, cache_control）覆盖
```

缓存键包含 `inputJSONSchema`——动态 schema（比如 Agent tool 基于订阅类型生成不同的 agent 枚举）会正确失效。

环境变量 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 会剥离 `defer_loading` / `strict` / `eager_input_streaming`（保证网关兼容），`src/utils/api.ts:243-260`。

---

## 6. Delta 机制：增量广播

三个"池"类对象（Agent 列表、MCP 指令、延迟工具列表）可能在会话中途变化（MCP 异步连接、`/reload-plugins`、权限切换）。如果它们内嵌在静态 system prompt 或 tool schema，任何变化都会**整块破坏 cache_control** 命中。

解决方案：**delta attachment + 历史重建**。

### 6.1 通用模式

每个 delta 类附件都包含 `addedNames/addedLines/removedNames`。装配算法：
1. 扫描 `messages[]` 中历史同类 delta，重建 `announced` 集合
2. 计算当前实际集合 vs `announced` 的 added/removed
3. 空差异 → 不产生附件；非空 → 发送增量

### 6.2 `agent_listing_delta`

`src/utils/attachments.ts:1490-1556`:
```typescript
const announced = new Set<string>()
for (const msg of messages ?? []) {
  if (msg.type !== 'attachment') continue
  if (msg.attachment.type !== 'agent_listing_delta') continue
  for (const t of msg.attachment.addedTypes) announced.add(t)
  for (const t of msg.attachment.removedTypes) announced.delete(t)
}
const added = filtered.filter(a => !announced.has(a.agentType))
const removed: string[] = [...]
```

Gate: `shouldInjectAgentListInMessages()` — `CLAUDE_CODE_AGENT_LIST_IN_MESSAGES=true` 或 `tengu_agent_list_attach`。

**动机（代码注释）**：agent 列表曾占据 **~10.2% 的 `cache_creation_input_tokens`**。移到附件后，tool 描述变成静态的"Available agent types are listed in system-reminder messages."。

### 6.3 `mcp_instructions_delta`

`src/utils/mcpInstructionsDelta.ts` (130 行)。MCP 服务器 `InitializeResult.instructions` 在握手时敲定，一旦连接就不变。delta 仅在新增连接/断开时推送一次。

启用条件 `isMcpInstructionsDeltaEnabled()`: 环境变量或 USER_TYPE='ant' 或 `tengu_basalt_3kr` gate。

回退：未启用 delta 时使用 `DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)`——每轮重算并破坏缓存前缀。

### 6.4 `deferred_tools_delta`

`src/utils/attachments.ts:1455-1475`。仅在开启 ToolSearch + 模型支持 tool reference + `isToolSearchToolAvailable(tools)` 时激活。让 compact 边界元数据可以携带"已发现工具集"跨越压缩。

---

## 7. 上下文压缩：Compact 流水线

### 7.1 触发：自动 vs 手动 vs 反应式

`src/services/compact/autoCompact.ts`:

| 阈值 | 计算 | 行为 |
|------|------|------|
| Warning | `context - 20000 tokens` | UI 警告 |
| Error | `context - 20000 tokens` | UI 错误通知 |
| Auto-compact | `context - 13000 tokens` | 主动压缩（`AUTOCOMPACT_BUFFER_TOKENS = 13000`） |
| Blocking | `context - 3000 tokens` | 强制要求 `/compact` |

触发路径：
- `/compact` 斜杠命令 → `compactMessages()`
- `shouldAutoCompact()` 返回 true → 自动调用
- API 返回 413 (prompt-too-long) → `reactiveCompact.ts`

循环递归保护：`querySource === 'session_memory' || querySource === 'compact'` 时不触发（防止递归）。熔断：连续 3 次失败后停止重试。

### 7.2 完整压缩流程 (`src/services/compact/compact.ts:387-763`)

```
1. Pre-compact
   ├─ tokenCountWithEstimation() 预估大小
   ├─ 执行 pre-compact hooks
   ├─ stripImagesFromUserMessages()  // 避免 PTL
   └─ 剥离 skill_discovery 等重新注入型附件

2. Summary generation
   ├─ 优先走 forked agent（共享父级缓存前缀）
   ├─ PTL 错误 → truncateHeadForPTLRetry() 裁掉最早 group 重试（最多 3 次）
   └─ Fork 失败 → 回退到 queryModelWithStreaming()（maxOutputTokens 5000）

3. Post-compact cleanup
   ├─ 清空 readFileState、nested memory paths
   ├─ 保留 sentSkillNames（省 ~4K tokens）
   ├─ 通过 createPostCompactFileAttachments() 恢复最近读过的文件引用
   └─ 重新广播 agent/MCP/deferred tools delta

4. Boundary marker
   ├─ 存储 preCompactTokenCount、preCompactDiscoveredTools
   └─ 供后续 delta 装配使用

5. Summary formatting
   ├─ formatCompactSummary() 剥离 <analysis> 草稿
   └─ getCompactUserSummaryMessage() 生成恢复消息
```

### 7.3 PARTIAL_COMPACT：方向化压缩

`src/services/compact/compact.ts:772-1106`:

**方向 `'from'`（压缩近期，保留早期）**
- 摘要放在保留段之后 → 前缀缓存仍命中
- Prompt: "summarize RECENT portion only"

**方向 `'up_to'`（压缩早期，保留近期）**
- 摘要放在最前 → 缓存被破坏，但接受
- 用于：用户明确要求保留最近对话 or 最近对话不可有损

这不是简单的 "首尾压缩"——`messagesToKeep` 要过滤 progress messages、剥离已存在的 compact boundary 避免重复压缩。

### 7.4 Forked Agent 生成摘要

关键优化：使用 `runForkedAgent()` 让摘要生成 Agent 与主会话共享相同 system prompt 前缀 → **prompt cache 前缀命中**，摘要调用本身几乎零 input token 成本。

风险规避：**不设置 `maxOutputTokens`**（会改变 cache key 匹配条件）。

### 7.5 恢复消息

`src/services/compact/prompt.ts:337-374` `getCompactUserSummaryMessage()`:

```
This session is being continued from a previous conversation...

Summary:
[9 段结构化摘要]

[可选] Transcript path: /path/to/transcript.jsonl
[可选] Recent messages are preserved verbatim below.
[autocompact 模式] Continue without questions, resume directly.
[proactive] Continue work loop, don't greet user.
```

---

## 8. Microcompact / FRC：工具结果清理

`src/services/compact/microCompact.ts` 提供两种轻量清理机制。

### 8.1 Cache-Edits Microcompact (`CACHED_MICROCOMPACT`)

思路：**不修改消息，改用 API 的 `cache_edits` 原语让服务端按 tool_use_id 删除**。

**算法**：
1. 遍历消息收集 compactable 工具的 tool_use 记录（`COMPACTABLE_TOOLS = {FILE_READ, FILE_WRITE, FILE_EDIT, BASH, GREP, GLOB, WEB_SEARCH, WEB_FETCH}`）
2. 按轮次分组，调用 `getToolResultsToDelete(state)` 决策（按 `triggerThreshold` + `keepRecent` 从 GrowthBook config 读取）
3. 生成 `cache_edits` block 挂在 `pendingCacheEdits` 模块状态
4. 下次 API 调用时 `consumePendingCacheEdits()` 注入到请求序列化层
5. 服务端返回后提交 boundary（此时已知 `cache_deleted_input_tokens`）

**关键性质**：
- 消息数组本身不改 → 本地 UI 展示完整
- 缓存前缀不破坏（服务端按 tool_use_id 精准删除，其他 block 保持位置）
- 只对支持 cache editing 的模型启用（`isModelSupportedForCacheEditing()`）

### 8.2 Time-Based Microcompact

`src/services/compact/microCompact.ts:412+`:

- 当与上一次 assistant 消息的时间间隔超过阈值（配置化的分钟数）→ 认为缓存已冷
- 冷缓存下前缀无保留价值 → 直接在本地消息数组中用 `"[Old tool result content cleared]"`（`TIME_BASED_MC_CLEARED_MESSAGE`）替换旧工具结果内容
- 仅对主线程 (`isMainThreadSource()`) 启用

### 8.3 `apiMicrocompact.ts`

API 端的微压缩协议实现，处理 `cache_edits` 块的格式化与 `cache_deleted_input_tokens` 的回读。

---

## 9. 上下文持久化：Memory 三层体系

Claude Code 有**三层记忆**，生命周期由短到长：

### 9.1 Session Memory（会话内，压缩期保留）

`src/services/SessionMemory/sessionMemory.ts`:

**触发**：
1. Token 达到阈值（默认 ~15K，`tengu_session_memory` gate）
2. 自上次提取以来 token 增长超过阈值
3. 工具调用数超过阈值

**10 段模板**（见 [prompt-system.md §5.3](./prompt-system.md#53-会话记忆-session-memory)）：每段 token 限额 2000，总量 12K。

**执行**：`runForkedAgent()` 后台异步——不阻塞主会话。完成后以 `current_session_memory` 附件在后续轮次携带。

### 9.2 MEMORY.md（跨会话，项目级/全局级）

`src/memdir/memdir.ts`:

- 主文件：`~/.claude/memory/MEMORY.md` 或 `~/.claude/projects/<path>/memory/MEMORY.md`
- **硬上限**：200 行 **或** 25,000 字节（以先触发者为准）
- 截断策略：先按行截断，再找 < 25KB 最后换行截断，末尾追加警告说明哪个限制触发

加载路径 `loadMemoryPrompt()`——作为 L2 dynamic system prompt 的一个段落。

### 9.3 ~/.claude/memory/*.md（单文件记忆）

四种类型（`src/memdir/memoryTypes.ts`）：`user` / `feedback` / `project` / `reference`。每个记忆一个独立 `.md` 文件，MEMORY.md 是索引。

**注入机制**：
- `nested_memory` 附件：被 @mention 文件的祖先目录中的 CLAUDE.md 被纳入
- `relevant_memories` 附件：按相关性预取（`src/memdir/findRelevantMemories.ts`），会话累计上限 60KB（`RELEVANT_MEMORIES_CONFIG.MAX_SESSION_BYTES`）
- 单文件上限：200 行 / 4096 字节

**缓存保护**：记忆附件的 `header` 字段（"saved 3 days ago"）**在附件创建时就算好并存储**，防止 `memoryAge(mtimeMs)` 每轮随 `Date.now()` 变化导致字节差异破坏缓存前缀。

### 9.4 Extract Memories（跨会话提取）

`src/services/extractMemories/extractMemories.ts`:

- **时机**：会话结束（模型产生最终回复 + 无工具调用）通过 `registerPostSamplingHook()` 触发
- **执行**：`runForkedAgent()` 后台"完美 fork"——即使主会话已结束也能继续
- **去重**：若主 agent 已直接写过 memory 文件 → 跳过
- **双目录**：`TEAMMEM` feature 下并行扫描 private + team 目录

见 [prompt-system.md §5.2](./prompt-system.md#52-记忆提取-extract-memories) 了解 prompt 细节。

---

## 10. 多 Agent 上下文隔离与 Fork 缓存共享

### 10.1 Subagent 上下文创建

`src/tools/AgentTool/runAgent.ts:700` 调用 `createSubagentContext()`（来自 `src/utils/forkedAgent.ts`）：

```typescript
agentToolUseContext = createSubagentContext(toolUseContext, {
  options: agentOptions,
  agentId,
  messages: initialMessages,
  readFileState: agentReadFileState,          // 独立 FileStateCache
  abortController: agentAbortController,
  getAppState: agentGetAppState,
  shareSetAppState: !isAsync,                  // 同步 agent 共享父级 setter
  shareSetResponseLength: true,
  contentReplacementState,
})
```

**隔离维度**：
- `readFileState`：新建或从父级 clone（fork 模式）
- `abortController`：async agent 独立，sync agent 共享父级
- `toolPermissionContext`：独立副本
- 消息流：完全独立序列

**共享维度**（sync agent）：
- `setAppState`：让 sub-agent 的 hooks、bash task 状态等可见到父 session
- `setResponseLength`：响应长度追踪

### 10.2 Fork 模式：缓存前缀共享

Fork 模式 (`FORK_SUBAGENT` feature) 的核心优化：**byte-identical API prefix**。

`src/utils/forkedAgent.ts:57-68` 定义 `CacheSafeParams`：
```typescript
export type CacheSafeParams = {
  systemPrompt: SystemPrompt       // 必须与父级字节相同
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext   // 包含 model, tools, thinking config
  forkContextMessages: Message[]   // 用于前缀共享
}
```

Fork 启动时：
1. 调用 `filterIncompleteToolCalls()` 剥离父级未完成的 tool_use（否则 API 报错）
2. 不重新构建 system prompt，直接复用 `onCacheSafeParams` 捕获的结果
3. maxOutputTokens 不设置（否则破坏 cache key 匹配）

**应用场景**：
- Compact 摘要生成：主会话太长，让 fork agent 写摘要
- Extract memories：会话结束后 fork 提取记忆
- Agent tool 的 fork 模式：子代理作为"分支视角"继续工作

### 10.3 Coordinator 模式

`src/coordinator/coordinatorMode.ts`。完全替换 system prompt——Coordinator 只负责编排 worker agent，通过 `<task-notification>` XML 接收结果。Worker 与 Coordinator 之间的唯一通信通道是 `queued_command` 附件 + `Agent` / `SendMessage` / `TaskStop` 工具。

这是一个**显式的上下文分区**：worker 的内部探索/失败不进入 Coordinator 上下文，只有结构化结果回传。

---

## 11. 轮次门控提醒

`src/utils/attachments.ts:254-293` 定义提醒门控常量：

| 附件 | 门控 | 行为 |
|------|------|------|
| `todo_reminder` | 连续 10 轮没调用 TodoWrite | 显示现有 todo 列表 |
| `task_reminder` | 连续 10 轮没用 TaskCreate | 显示当前 task 列表 |
| `plan_mode` | 每 5 轮 | 每 5 次 full reminder 后切 sparse |
| `auto_mode` | 每 5 轮 | 同上 |
| `verify_plan_reminder` | 每 10 轮 | 提醒验证 plan |
| `token_usage` | 每 10 轮 | 显示 token 余额 |
| `max_turns_reached` | 达到上限时 | 通知达到最大轮次 |

**设计动机**：这些是"环境的自然变化"，而非基于模型输出的决策。通过门控避免：
- 每轮重发 todo → 浪费 token
- 完全不提醒 → 模型忘记状态

---

## 12. 缓存保护策略

汇总所有为保护 prompt cache 命中率做的工程努力：

### 12.1 时间来源归一化

| 源 | 精度 | 影响 |
|---|------|------|
| `getSessionStartDate()` | 会话级（启动固定） | 系统 prompt 中的日期 |
| `getLocalMonthYear()` | 月级 | WebSearch prompt 中的年月 |
| `Date.now()` | 毫秒级 | **禁止直接进入 cached 段** |

记忆附件的 `header` 字段——关键防御点：见 §9.3。

### 12.2 路径归一化

沙箱临时路径 `/private/tmp/claude-1001/` → `$TMPDIR`（用户级差异消除）。命令行沙箱参数的路径做同等处理。

### 12.3 TTL Latching

`should1hCacheTTL(querySource)` 的返回值在会话启动时**一次决定**。即使中途上下文过大（进入 "需要 1h TTL" 区间），也不改当前会话的 TTL——防止缓存 key 变化导致 ~20K tokens 重写。

### 12.4 Section Memoization

`systemPromptSection()` 的结果按名缓存。`/clear` / `/compact` 触发 `clearSystemPromptSections()`。

### 12.5 `DANGEROUS_uncached` 审阅

强制不缓存的段落必须显式提供 `reason` 字符串。这是一种代码级门禁——阻止工程师无意中把易变内容放进本应缓存的区域。

### 12.6 前缀分块

`splitSysPromptPrefix()` 把系统 prompt 拆为多段独立 `TextBlockParam`，每段独立带 `cache_control`。这允许 global 段命中跨租户缓存，而 dynamic 段不污染。

### 12.7 延迟工具与 Delta 附件

见 §5、§6。

### 12.8 Cache-Break Detection

`src/services/api/promptCacheBreakDetection.ts`：对 system blocks 做带 `cache_control` / 不带 `cache_control` 的双哈希，检测意外的 scope 或 TTL 翻转。

### 12.9 Fork 模式 Byte-Identical 前缀

见 §10.2。

### 12.10 FileStateCache

见 §4.6。

---

## 13. 成本与 Token 观测

### 13.1 三类 token 计数

`src/utils/tokens.ts`:

| 函数 | 用途 |
|------|------|
| `getTokenUsage(message)` | 从单条 assistant 消息读取 usage 对象 |
| `tokenCountFromLastAPIResponse(messages)` | 最近一次 API 响应的总量 |
| `tokenCountWithEstimation(messages)` | 本地估算（~4 chars/token，1.33× 保守缩放） |

API 返回的 usage 字段：
- `input_tokens` / `output_tokens`
- `cache_creation_input_tokens`（新写入的缓存）
- `cache_read_input_tokens`（缓存命中部分）
- `cache_deleted_input_tokens`（cache_edits 删除的 token）

### 13.2 Cost Tracker

`src/cost-tracker.ts:250`:
```typescript
function addToTotalModelUsage(cost, usage, model): ModelUsage {
  modelUsage.inputTokens += usage.input_tokens
  modelUsage.outputTokens += usage.output_tokens
  modelUsage.cacheReadInputTokens += usage.cache_read_input_tokens ?? 0
  modelUsage.cacheCreationInputTokens += usage.cache_creation_input_tokens ?? 0
}
```

导出：`getTotalCostUSD()`、`getTotalCacheReadInputTokens()` 等。

### 13.3 Cost Hook

`src/costHook.ts` 在每次请求后将 usage 推送至分析事件（`tengu_api_*`），让生产环境可观测缓存命中率、每类 operation 的 token 分布。

### 13.4 Context Efficiency 附件

`context_efficiency` 附件（开启 `HISTORY_SNIP` 时）向模型注入历史裁剪的收益指标——让模型知道"你的历史很大，尽量简洁"。

---

## 14. 核心文件索引

### 14.1 Context 装配核心

| 文件 | 角色 |
|------|------|
| `src/query.ts` | 主查询循环，每轮调用 `getAttachmentMessages()` |
| `src/QueryEngine.ts` | 查询引擎入口 |
| `src/utils/api.ts` | `splitSysPromptPrefix()` / `toolToAPISchema()` |
| `src/services/api/claude.ts` | `buildSystemPromptBlocks()` / `getCacheControl()` |
| `src/constants/prompts.ts` | `getSystemPrompt()` / `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` |
| `src/constants/systemPromptSections.ts` | memoization 基础设施 |
| `src/utils/systemPrompt.ts` | `buildEffectiveSystemPrompt()` 优先级链 |
| `src/utils/messages/systemInit.ts` | SDK init 消息 |

### 14.2 Attachment 系统

| 文件 | 角色 |
|------|------|
| `src/utils/attachments.ts` | 核心 (3997 行) — 附件装配 |
| `src/utils/messages.ts` | `normalizeAttachmentForAPI()` + `wrapInSystemReminder()` |
| `src/utils/fileStateCache.ts` | LRU 缓存，复用已读文件 |
| `src/utils/mcpInstructionsDelta.ts` | MCP 指令增量 |

### 14.3 压缩与清理

| 文件 | 角色 |
|------|------|
| `src/services/compact/compact.ts` | `compactMessages()` 主流程 (1705 行) |
| `src/services/compact/autoCompact.ts` | 自动触发 (351 行) |
| `src/services/compact/microCompact.ts` | FRC / cache-edits (530 行) |
| `src/services/compact/apiMicrocompact.ts` | cache_edits API 协议 |
| `src/services/compact/postCompactCleanup.ts` | 压缩后清理 |
| `src/services/compact/grouping.ts` | 消息分组 |
| `src/services/compact/prompt.ts` | 压缩 prompt 模板 |
| `src/services/compact/timeBasedMCConfig.ts` | 时间阈值配置 |
| `src/services/compact/sessionMemoryCompact.ts` | SessionMemory-aware 压缩 |
| `src/services/compact/compactWarningHook.ts` | 警告阈值检测 |

### 14.4 记忆系统

| 文件 | 角色 |
|------|------|
| `src/memdir/memdir.ts` | MEMORY.md 加载 |
| `src/memdir/memoryTypes.ts` | 4 种记忆类型定义 |
| `src/memdir/memoryAge.ts` | `memoryAge()` 计算（缓存关键点） |
| `src/memdir/memoryScan.ts` | 扫描记忆文件 |
| `src/memdir/findRelevantMemories.ts` | 相关性预取 |
| `src/memdir/paths.ts` / `teamMemPaths.ts` | 目录定位 |
| `src/services/extractMemories/extractMemories.ts` | 后台提取 |
| `src/services/SessionMemory/sessionMemory.ts` | 会话记忆 |

### 14.5 多 Agent 上下文

| 文件 | 角色 |
|------|------|
| `src/tools/AgentTool/runAgent.ts` | Subagent 执行 |
| `src/utils/forkedAgent.ts` | `createSubagentContext()` / `CacheSafeParams` |
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式 |
| `src/tasks/` | Task 系统（7 种类型） |

### 14.6 延迟工具

| 文件 | 角色 |
|------|------|
| `src/tools/ToolSearchTool/ToolSearchTool.ts` | 工具搜索实现 |
| `src/tools/ToolSearchTool/prompt.ts` | Prompt 与 defer 策略 |
| `src/tools/ToolSearchTool/constants.ts` | 评分常数 |

### 14.7 成本观测

| 文件 | 角色 |
|------|------|
| `src/cost-tracker.ts` | 成本累加 |
| `src/costHook.ts` | 使用量 Hook |
| `src/utils/tokens.ts` | Token 计数/估算 |
| `src/services/api/promptCacheBreakDetection.ts` | 缓存破坏检测 |

---

## 15. 设计原则与工程洞察

### 15.1 原则：上下文即预算

每个 context 来源都有明确的 token 预算：
- 系统 prompt：~15000 tokens（~2% 窗口）
- 技能列表：1% 窗口（硬约束）
- 单次文件读取：默认 2000 行 / 最大配置
- 单条记忆：200 行 / 4096 字节
- 会话记忆总量：12K tokens
- 相关记忆会话累积：60KB
- Auto-compact buffer：13K tokens

**所有超限都有"优雅降级"路径**，而不是硬失败。

### 15.2 原则：缓存第一

几乎所有决策都先问"这会破坏缓存吗"：
- 静态/动态边界 → 精确切分
- 时间粒度 → 会话级 > 月级 > 秒级
- 列表变化 → delta 附件而非 schema 重建
- Fork → byte-identical prefix
- TTL latching → 会话级一次决定
- 路径 → 规范化消除用户间差异
- Memory header → 提前计算存储

### 15.3 原则：增量广播优于重建

Agent/MCP/Tool 列表变化用 delta + 历史重建，避免"一个 MCP 服务器连接 → 重建整个 tool schema 缓存"。

### 15.4 原则：Fork 而非 Spawn

子 agent 默认共享父级 system prompt（fork 模式），而不是从零构建。这让 compact/extract memories/sub-agent task 的 input token 成本接近零。

### 15.5 原则：显式分区而非隐式污染

- Plan mode：plan 文件独立于对话
- Coordinator/Worker：XML 协议通信
- Session memory：10 段模板结构化
- Subagent：独立 readFileState、独立 abortController

避免不同职责的上下文互相污染。

### 15.6 原则：短暂优于永久

- Attachment 是每轮重算的，不进入 conversation history
- System reminder 是无身份的"环境快照"
- 用户看到的 UI 消息 ≠ 发给模型的消息（`isMeta` 标记）
- FRC 只删旧工具结果，保留决策链

### 15.7 原则：降级路径必须优雅

- Compact PTL → 裁头重试 3 次
- Forked agent 失败 → 回退流式
- Skill 预算超限 → 先截断非 bundled，再全名化
- MCP delta 不可用 → 回退 DANGEROUS_uncached
- Cache editing 不支持 → 回退 time-based 本地替换

### 15.8 工程洞察：代码级审阅门禁

`DANGEROUS_uncachedSystemPromptSection(name, compute, reason)` 的第三个参数强制解释**为什么这个段不能缓存**。这不只是注释——它是代码级的工程审阅机制，在 PR review 中提醒"破坏缓存的理由是什么"。

### 15.9 工程洞察：Prompt 与 Attachment 的二元对偶

Claude Code 把"规则"（行为约束）和"事实"（环境状态）严格分离：
- Prompt 表达规则 → 静态、可缓存、跨会话稳定
- Attachment 表达事实 → 动态、每轮重算、反映当下

这个对偶让两者可以独立演化：改规则不需要重算事实，改事实不需要破坏规则的缓存。

### 15.10 工程洞察：观测驱动优化

- `tengu_api_*` 分析事件追踪 token/缓存
- `tengu_skill_descriptions_truncated` 事件追踪技能降级
- 注释中明确记录优化效果（如 "agent list 占 10.2% cache_creation tokens"）
- Cache-break detection 主动检测意外的 cache bust

**可观测性是所有优化的前提**。没有 cost tracker 与分析事件，就无法判断 delta 附件是否真的省 token、TTL latching 是否真的有效。

---

## 附：与其他文档的关系

| 本文档关注 | 参阅 |
|-----------|------|
| 系统 prompt 具体内容 | [prompt-system.md](./prompt-system.md) |
| Skill 定义与注册 | [skill-system.md](./skill-system.md) |
| 端到端执行流程 | [execution-flow.md](./execution-flow.md) |
| 模块总览 | [overview/](../overview/) |
