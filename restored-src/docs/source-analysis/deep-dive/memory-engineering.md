# Claude Code Memory Engineering 深度分析

> 基于 `@anthropic-ai/claude-code@2.1.88` 源码

## 目录

- [1. 概述：什么是 Memory Engineering](#1-概述什么是-memory-engineering)
- [2. 记忆栈：7 个并行子系统](#2-记忆栈7-个并行子系统)
- [3. 存储布局与路径解析](#3-存储布局与路径解析)
- [4. 记忆类型学：4 大类与 scope 划分](#4-记忆类型学4-大类与-scope-划分)
- [5. MEMORY.md 加载管线](#5-memorymd-加载管线)
- [6. CLAUDE.md 层级发现与 @import 传递闭包](#6-claudemd-层级发现与-import-传递闭包)
- [7. Relevant Memories：异步相关性预取](#7-relevant-memories异步相关性预取)
- [8. 记忆注入点与 system-reminder 包装](#8-记忆注入点与-system-reminder-包装)
- [9. Memory Age 与新鲜度](#9-memory-age-与新鲜度)
- [10. Extract Memories：后台异步提取](#10-extract-memories后台异步提取)
- [11. Session Memory：会话内连续笔记](#11-session-memory会话内连续笔记)
- [12. AutoDream：跨会话整固](#12-autodream跨会话整固)
- [13. Team Memory：团队协同与同步](#13-team-memory团队协同与同步)
- [14. Agent Memory：子代理的私有记忆](#14-agent-memory子代理的私有记忆)
- [15. 记忆在 Compact 中的存活](#15-记忆在-compact-中的存活)
- [16. 缓存稳定性与 Header 预计算](#16-缓存稳定性与-header-预计算)
- [17. 安全与路径鲁棒性](#17-安全与路径鲁棒性)
- [18. 条件规则与传递闭包](#18-条件规则与传递闭包)
- [19. Feature Gates、环境变量与配置](#19-feature-gates环境变量与配置)
- [20. 用户交互：/memory、MemoryFileSelector、Remember 技能](#20-用户交互memorymemoryfileselectorremember-技能)
- [21. 观测与遥测](#21-观测与遥测)
- [22. 文件索引](#22-文件索引)
- [23. 设计原则与工程洞察](#23-设计原则与工程洞察)

---

## 1. 概述：什么是 Memory Engineering

**Memory Engineering（记忆工程）** 是 Claude Code 解决"跨会话状态持续化"问题的系统工程。它回答了如下问题：

- 模型对用户的了解如何在会话之间传递？
- 项目约定如何在所有开发者之间共享？
- 错误教训如何不会在下一次同样犯下？
- 工作进度如何跨越 `/clear`、`/compact`、会话重启而保留？

与前两个深度分析的关系：

| 维度 | Prompt Engineering | Context Engineering | **Memory Engineering** |
|------|-------------------|---------------------|------------------------|
| 作用域 | 单次请求的指令 | 单会话的工作内存 | **跨会话、跨用户、跨项目的持久化** |
| 时间视角 | 同步 | 会话级 | **永久（直到显式删除）** |
| 内容 | 规则与角色 | 事实与状态 | **经验与知识** |
| 典型操作 | 编写 | 重算/压缩 | **读/写/相关性检索/同步/整固** |
| 数据持久化 | 构建时/代码 | 运行时内存 | **文件系统 + 远端同步** |

Claude Code 把记忆当作**一等工程实体**：有层级（personal/team/agent/session）、有类型（user/feedback/project/reference）、有生命周期（extraction → consolidation → sync → drift detection）、有缓存模型（pre-computed header → stable bytes across turns）、有安全边界（path traversal、symlink escape 防护）、有观测（`tengu_memdir_*`、`tengu_memory_*`、`tengu_moth_copse` 等分析事件）。

---

## 2. 记忆栈：7 个并行子系统

Claude Code 的记忆并非单一体系，而是 **7 个功能各异的并行子系统**：

| 层 | 名称 | 位置 | 谁写 | 谁读 | 生命周期 |
|---|------|------|------|------|----------|
| **L1** | CLAUDE.md 指令族 | 项目/用户/managed 路径 | 人类 | 每次会话加载 | Git 版本化 |
| **L2** | AutoMem (memdir) | `~/.claude/projects/<slug>/memory/` | 模型 + Extract | 每会话 + 相关性检索 | 跨会话持久 |
| **L3** | TeamMem | `<automem>/team/` | 模型 + 手写 + 同步 | 同项目所有成员 | 跨用户同步 |
| **L4** | Agent Memory | `~/.claude/agent-memory/<agent>/` 或 `.claude/agent-memory/...` | Agent 子代理 | 子代理下次执行 | Scope 化（user/project/local） |
| **L5** | Session Memory | `~/.claude/projects/<slug>/.session-memory/session-notes.md` | SessionMemory fork | Compact 恢复 | 单会话 |
| **L6** | Session Transcript | `~/.claude/projects/<slug>/*.jsonl` | 运行时 | 恢复 + 审计 | 单会话 |
| **L7** | Daily Logs (KAIROS) | `<automem>/logs/YYYY/MM/YYYY-MM-DD.md` | KAIROS 助手 | /dream 整固 | 追加写 → 夜间蒸馏 |

**关键对比**：
- CLAUDE.md 是"**规则**"——工程师手写，checked in
- AutoMem/TeamMem 是"**经验**"——模型观察并提炼
- Session Memory/Transcript 是"**流水**"——完整交互记录
- Agent Memory 是"**代理私产**"——各自独立

每个子系统都有独立的：
- 路径命名空间
- 读写权限规则
- 注入点
- 失效/同步策略
- 观测事件

---

## 3. 存储布局与路径解析

### 3.1 基准目录

`src/memdir/paths.ts:85`:
```typescript
getMemoryBaseDir() → process.env.CLAUDE_CODE_REMOTE_MEMORY_DIR ?? ~/.claude
```

### 3.2 AutoMem 路径 (`getAutoMemPath()`)

`src/memdir/paths.ts:223`，按优先级：

1. `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 环境变量（Cowork SDK 完整路径覆盖）
2. `autoMemoryDirectory` 设置（来自 policySettings / flagSettings / localSettings / userSettings——**显式排除 projectSettings** 以防 team repo 指定别处）
3. 默认：`<memoryBase>/projects/<sanitized-git-root>/memory/`

**路径 sanitize 规则**：git root（`/Users/z/Z/project`）通过 `sanitizePath()` 编码为 `_Users_z_Z_project`。这保证了不同项目的记忆在文件系统上天然隔离。

### 3.3 派生路径

| 函数 | 返回 | 用途 |
|------|------|------|
| `getAutoMemEntrypoint()` | `<autoMemPath>/MEMORY.md` | 索引 |
| `getAutoMemDailyLogPath(date)` | `<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md` | KAIROS 日志 |
| `getTeamMemPath()` | `<autoMemPath>/team/` | 团队记忆根 |
| `getTeamMemEntrypoint()` | `<autoMemPath>/team/MEMORY.md` | 团队索引 |
| agent memory | `~/.claude/agent-memory/<agent>/` 或 `.claude/agent-memory/<agent>/` 或 `.claude/agent-memory-local/<agent>/` | 按 scope |

### 3.4 路径校验 (`validateMemoryPath()`)

`src/memdir/paths.ts:95-150` 强制：
- 拒绝相对路径（防 CWD 注入）
- 拒绝根目录/近根（`/`、`/a`）
- 拒绝 Windows 驱动器根（`C:`）
- 拒绝 UNC 路径（`\\server\share`）
- 拒绝 null 字节
- NFC 规范化

---

## 4. 记忆类型学：4 大类与 scope 划分

`src/memdir/memoryTypes.ts:14`:

```typescript
export const MEMORY_TYPES = ['user', 'feedback', 'project', 'reference'] as const
```

### 4.1 四型定义

| 类型 | 何时保存 | 默认 scope | 示例 |
|------|---------|-----------|------|
| **user** | 用户身份、目标、职责、知识水平 | **始终 private** | "数据科学家，当前关注 observability"；"10 年 Go 经验，React 新手" |
| **feedback** | 用户纠错或明确认可的工作方式；含 **Why** + **How to apply** | 默认 private，**仅当是项目级约定**（如测试策略）才 team | "禁止 mock 数据库（上次 prod 迁移崩溃）"；"不要在每个回复末尾总结 diff" |
| **project** | 进行中的工作、目标、事件、截止日 | 偏向 team | "2026-03-05 进入 merge freeze"；"auth 改造是合规驱动，不是技术债" |
| **reference** | 外部系统指针 | 通常 team | "Pipeline bugs 在 Linear 项目 INGEST"；"延迟看板 grafana.internal/d/api-latency" |

### 4.2 type 字段对行为的影响

`src/memdir/memoryTypes.ts` 中的 `TYPES_SECTION_COMBINED`（team 模式）vs `TYPES_SECTION_INDIVIDUAL`（单目录模式）提供差异化提示：

- **team 模式**：每个类型包含 `<scope>` 标签，明确写入 private 还是 team
- **单目录模式**：去掉 scope 标签，直接说明类型语义

### 4.3 Frontmatter 模式

`src/memdir/memoryTypes.ts:261`:
```markdown
---
name: {{memory name}}
description: {{one-line description — used for relevance scoring}}
type: {{user | feedback | project | reference}}
---

{{memory content (for feedback/project: include **Why:** and **How to apply:** lines)}}
```

**关键约束**：description 字段被相关性检索器用作打分信号，**必须具体**。`scanMemoryFiles()` 只读每个文件的前 30 行解析 frontmatter（`FRONTMATTER_MAX_LINES = 22`）。

### 4.4 WHAT NOT TO SAVE（排除清单）

`src/memdir/memoryTypes.ts:183-195` 明确禁止：
- 代码模式、惯例、架构、文件路径 → 读代码
- Git 历史、who-changed-what → `git log/blame`
- 调试解决方案 / bug 修复配方 → 代码 + commit 信息
- CLAUDE.md 已有内容
- 临时任务状态（in-progress work、current conversation context）

---

## 5. MEMORY.md 加载管线

### 5.1 入口：`loadMemoryPrompt()` 的三分支调度

`src/memdir/memdir.ts:419-507`:

```
loadMemoryPrompt()
  │
  ├─ feature('KAIROS') + getKairosActive() → buildAssistantDailyLogPrompt()
  ├─ feature('TEAMMEM') + isTeamMemoryEnabled() → teamMemPrompts.buildCombinedMemoryPrompt()
  ├─ isAutoMemoryEnabled() → buildMemoryLines()
  └─ 其他 → return null + logEvent('tengu_memdir_disabled')
```

调度优先级：KAIROS > TEAMMEM > AutoMem。KAIROS 和 TEAMMEM 是**不兼容范式**（KAIROS 是 append-only 日志模式，TEAMMEM 是结构化文件+同步模式），所以互斥。

### 5.2 `ensureMemoryDirExists()` — 空目录保证

`src/memdir/memdir.ts:122-147` 会在加载前幂等创建记忆目录。这让模型可以直接 `Write` 而不用先检查目录是否存在。

### 5.3 MEMORY.md 的双阈值截断

`src/memdir/memdir.ts:34-103`:

```typescript
const MAX_ENTRYPOINT_LINES = 200
const MAX_ENTRYPOINT_BYTES = 25_000  // ~125 chars/line at p97

truncateEntrypointContent(raw): {
  content,
  lineCount,
  byteCount,
  wasLineTruncated,
  wasByteTruncated,
}
```

**算法**：
1. Trim + split 换行
2. 若 `lineCount > 200` 或 `byteCount > 25000` → 需截断
3. 优先按行截断（前 200 行）
4. 再按字节截断到最后一个 `\n` ≤ 25KB
5. 末尾附加警告，说明哪个阈值触发

**为什么双阈值**？
- 单用行数：200 行 × 500 字符 = 100KB，仍可能超标
- 单用字节：可能把"已删减的长行 index entry"截到中间
- 双阈值保证两个常见失控场景都被捕获

### 5.4 `buildMemoryLines()` — 指令+内容组合

`src/memdir/memdir.ts:199-266` 构造 5 个部分：

1. **How to save memories** — 两步流程（写文件 → 更新 MEMORY.md 索引）
2. **Types of memory** — 4 型定义（见 §4）
3. **What NOT to save** — 排除清单
4. **When to access memories** — 何时调用
5. **Before recommending from memory** — 使用前核实（drift caveat）

内容部分附加：
- MEMORY.md 内容（经截断）
- 记忆文件 manifest（经 `scanMemoryFiles()` + `formatMemoryManifest()`）

### 5.5 `scanMemoryFiles()` — 目录枚举

`src/memdir/memoryScan.ts:35`:
```typescript
async function scanMemoryFiles(memoryDir, signal): Promise<MemoryHeader[]>
```

**算法**：
1. `readdir(memoryDir, {recursive: true})`
2. 过滤到 `.md`，排除 `MEMORY.md`
3. 上限 200 文件（`MAX_MEMORY_FILES`）
4. 每个文件读前 30 行解析 frontmatter
5. 按 mtime 降序排序
6. 返回 top 200

输出格式（`formatMemoryManifest`）：
```
- [feedback] testing_policy.md (2026-04-20T14:30:00.000Z): No mocks for database
- [reference] incident_tracker.md (2026-04-15T09:12:00.000Z): Pipeline bugs in Linear
```

---

## 6. CLAUDE.md 层级发现与 @import 传递闭包

### 6.1 6 层加载优先级

`src/utils/claudemd.ts:2-26`（加载顺序，后者覆盖前者）：

```
1. Managed       /etc/claude-code/CLAUDE.md                        全局策略
2. User          ~/.claude/CLAUDE.md                                用户私有
3. Project       <cwd>/CLAUDE.md、<cwd>/.claude/CLAUDE.md、
                 <cwd>/.claude/rules/*.md                           团队共享，Git 化
4. Local         <cwd>/CLAUDE.local.md                              用户在本项目的私有
5. AutoMem       ~/.claude/projects/<slug>/memory/MEMORY.md         模型写的记忆
6. TeamMem       <autoMem>/team/MEMORY.md                           团队共享记忆
```

### 6.2 `@include` 传递闭包

`src/utils/claudemd.ts:451-535`:

**语法**：
- `@path`、`@./relative/path`、`@~/home/path`、`@/absolute/path`
- Fragment identifier 被丢弃：`@doc.md#section` → 只读 `doc.md`
- 只在**叶子文本节点**生效（code block、HTML 内不处理）

**限制**：
- `MAX_INCLUDE_DEPTH = 5`
- 循环引用防护：`processedPaths` set
- 扩展名白名单：`TEXT_FILE_EXTENSIONS`（96 种：.md/.ts/.py/.json/.yaml 等）
- 被包含文件以独立条目插入到包含文件**之前**

这形成一个**传递闭包**：CLAUDE.md 可以 `@` 引用其他规范文件、`@` 引用代码模板、甚至 `@` 引用另一个 CLAUDE.md。通过深度限制和白名单防止爆炸和任意文件读取。

### 6.3 Worktree 处理

`src/utils/claudemd.ts:868-875`：在 nested git worktree（`.claude/worktrees/<name>/`）中，跳过主 repo 目录树中的 Project-type 文件避免重复，但仍加载 CLAUDE.local.md（worktree-specific 覆盖）。

### 6.4 MEMORY_INSTRUCTION_PROMPT 包装

`src/utils/claudemd.ts:89-90` + `1153-1195`：
- 所有 CLAUDE.md / AutoMem / TeamMem 内容包裹在一个统一的"Codebase and user instructions are shown below..."提示下
- TeamMem 额外加 `<team-memory-content source="shared">` 标签让模型感知 scope

---

## 7. Relevant Memories：异步相关性预取

MEMORY.md 是"索引+高频 rules"。真正**按需投喂**的是相关性预取。

### 7.1 预取生命周期

`src/utils/attachments.ts:2346-2415` 定义：
```typescript
type MemoryPrefetch = {
  promise: Promise<Attachment[]>
  settledAt: number | null        // 由 .finally() 设置
  consumedOnIteration: number      // -1 直到被 query.ts 消费
  [Symbol.dispose](): void         // 可中止
}
```

### 7.2 `startRelevantMemoryPrefetch()` 门控

`src/utils/attachments.ts:2369-2409`:

```typescript
if (!isAutoMemoryEnabled()) return undefined
if (!feature('tengu_moth_copse')) return undefined
const lastUserMessage = messages.findLast(m => m.type === 'user' && !m.isMeta)
if (!lastUserMessage) return undefined
const input = getUserMessageText(lastUserMessage)
// 单词 prompt 信号量不够
if (!input || !/\s/.test(input.trim())) return undefined
const surfaced = collectSurfacedMemories(messages)
if (surfaced.totalBytes >= RELEVANT_MEMORIES_CONFIG.MAX_SESSION_BYTES) return undefined
```

关键点：
- 预取在**模型流式响应期间并行发起**（而非阻塞主查询）
- 会话累计 60KB 后停止（`MAX_SESSION_BYTES`）
- 单词 prompt 不触发（信号噪比低）
- Abort-aware：Esc 立即中断 Sonnet 调用

### 7.3 Sonnet 相关性选择器

`src/memdir/findRelevantMemories.ts:77-141`:

**系统提示**：
```
You are selecting memories for Claude Code. Return filenames (up to 5) that
will clearly be useful. Be selective. If unsure, exclude. If no good matches,
return empty.
```

**特殊处理：最近使用过的工具**（`src/memdir/findRelevantMemories.ts:87-95`）：
- 若工具最近被调用（如 `mcp__X__spawn`），从候选中过滤掉**普通参考文档**（避免关键词重叠误中）
- **但**：仍保留含**警告/陷阱**的记忆（正在使用时最需要这些）

**输出格式** — JSON schema 结构化：
```json
{
  "selected_memories": ["file1.md", "file2.md"]
}
```

### 7.4 已注入去重

`src/utils/attachments.ts:2251-2266`:
```typescript
collectSurfacedMemories(messages): {
  paths: Set<string>
  totalBytes: number
}
```

扫描历史消息中所有 `relevant_memories` 附件，构建"已露出过"集合。Sonnet 选择器看到的候选列表已过滤掉这些——避免重复注入同一文件。

### 7.5 读取与包装

`src/utils/attachments.ts:2279-2321`:
```typescript
readFileInRange(filePath, 0, MAX_MEMORY_LINES /*200*/, MAX_MEMORY_BYTES /*4096*/, signal, { truncateOnByteLimit: true })
```

每个被选中的文件：
- 读前 200 行 / 前 4096 字节
- 若截断 → 附加 "use the Read tool to view the complete file at: <path>"
- 返回 `{ path, content, mtimeMs, header (预计算), limit }`

---

## 8. 记忆注入点与 system-reminder 包装

### 8.1 两条注入路径

| 路径 | 内容 | 位置 | 缓存影响 |
|------|------|------|---------|
| **系统提示词段** | MEMORY.md 内容 + 4 型定义 + 行为指令 | `systemPromptSection('memory')` → `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 之后 | 会话级 memoized，不跨用户缓存 |
| **附件注入** | `relevant_memories` / `nested_memory` | `getAttachments()` 每轮重算 | `<system-reminder>` wrapped，不参与缓存 |

`src/constants/prompts.ts:491`:
```typescript
systemPromptSection('memory', () => loadMemoryPrompt())
```

这一行在 `DYNAMIC_BOUNDARY` 之后——**故意**不让记忆污染全局缓存前缀。即使不同用户有不同记忆，他们仍共享相同的静态前缀缓存命中。

### 8.2 `nested_memory` 附件

`src/utils/messages.ts:3700-3710`:
```typescript
case 'nested_memory': {
  return wrapMessagesInSystemReminder([
    createUserMessage({
      content: `Contents of ${attachment.content.path}:\n\n${attachment.content.content}`,
      isMeta: true,
    }),
  ])
}
```

触发：用户 `@path` 提及文件时，遍历文件的祖先目录寻找 `CLAUDE.md` / `.claude/rules/*.md`，把这些上下文规则临时注入。

### 8.3 `relevant_memories` 附件

`src/utils/messages.ts:3711-3722`:
```typescript
case 'relevant_memories': {
  return wrapMessagesInSystemReminder(
    attachment.memories.map(m => {
      // 使用 attachment-creation 时预计算的 header,保持字节稳定,命中缓存
      const header = m.header ?? memoryHeader(m.path, m.mtimeMs)
      return createUserMessage({
        content: `${header}\n\n${m.content}`,
        isMeta: true,
      })
    }),
  )
}
```

`isMeta: true` 让这些消息在 UI 的对话显示中**不可见**——用户只看到自己的 prompt 和模型的回复。

---

## 9. Memory Age 与新鲜度

### 9.1 `memoryAge()` 的三级粒度

`src/memdir/memoryAge.ts:6-20`:

```typescript
export function memoryAgeDays(mtimeMs: number): number {
  return Math.max(0, Math.floor((Date.now() - mtimeMs) / 86_400_000))
}

export function memoryAge(mtimeMs: number): string {
  const d = memoryAgeDays(mtimeMs)
  if (d === 0) return 'today'
  if (d === 1) return 'yesterday'
  return `${d} days ago`
}
```

**为什么不给 ISO 时间戳**？模型对日期算术不敏感，给"47 days ago"远比"2025-12-08T..."更能触发过期推理。

### 9.2 Freshness Caveat

`src/memdir/memoryAge.ts:33-42`:
```typescript
export function memoryFreshnessText(mtimeMs: number): string {
  const d = memoryAgeDays(mtimeMs)
  if (d <= 1) return ''
  return (
    `This memory is ${d} days old. ` +
    `Memories are point-in-time observations, not live state — ` +
    `claims about code behavior or file:line citations may be outdated. ` +
    `Verify against current code before asserting as fact.`
  )
}
```

只对 **> 1 天**的记忆附加"可能过时"警告。`memoryHeader()` 在 attachment 创建时决定用哪个版本：
```typescript
export function memoryHeader(path: string, mtimeMs: number): string {
  const staleness = memoryFreshnessText(mtimeMs)
  return staleness
    ? `${staleness}\n\nMemory: ${path}:`
    : `Memory (saved ${memoryAge(mtimeMs)}): ${path}:`
}
```

### 9.3 Drift Caveat 的系统级传达

除单条记忆的 freshness caveat，系统提示词中还注入通用 drift 指导（`src/memdir/memoryTypes.ts:200-202`）：

```
Memory records can become stale over time. Use memory as context for what
was true at a given point in time. Before answering the user or building
assumptions based solely on information in memory records, verify that the
memory is still correct and up-to-date by reading the current state of the
files or resources. If a recalled memory conflicts with current information,
trust what you observe now — and update or remove the stale memory rather
than acting on it.
```

### 9.4 "Before recommending from memory" 规则

`src/memdir/memoryTypes.ts:240-256` 的 `TRUSTING_RECALL_SECTION` 告诉模型：
- 记忆提到具体文件路径 → 先检查文件存在
- 记忆提到函数/flag → 先 grep
- 用户即将基于推荐行动 → 必须先验证

这是记忆系统的**防陷阱机制**——防止模型把过期信息当作事实输出。

---

## 10. Extract Memories：后台异步提取

### 10.1 概念：主会话结束后的 Perfect Fork

`src/services/extractMemories/extractMemories.ts` (615 行) 实现一个在主会话 idle 时启动的 subagent，分析刚刚 N 条消息并写入记忆文件。

### 10.2 闭包范围状态

`src/services/extractMemories/extractMemories.ts:296-587` 整个系统包裹在 `initExtractMemories()` 闭包内：

```typescript
export function initExtractMemories(): void {
  const inFlightExtractions = new Set<Promise<void>>()
  let lastMemoryMessageUuid: string | undefined
  let inProgress = false
  let turnsSinceLastExtraction = 0
  let pendingContext: {...} | undefined

  async function runExtraction(...) { ... }
  async function executeExtractMemoriesImpl(...) { ... }
  extractor = async (context, appendSystemMessage) => { ... }
  drainer = async (timeoutMs = 60_000) => { ... }
}
```

这一模式让测试可在 `beforeEach` 调用 `initExtractMemories()` 获得纯净闭包——避免模块级全局可变状态。

### 10.3 触发点

`src/query/stopHooks.ts:141-153`：
```typescript
if (
  feature('EXTRACT_MEMORIES') &&
  !toolUseContext.agentId &&           // 仅主代理,subagent 不触发
  isExtractModeActive()
) {
  void extractMemoriesModule!.executeExtractMemories(
    stopHookContext,
    toolUseContext.appendSystemMessage,
  )
}
```

触发时机：**每次查询循环结束**（模型产生最终响应且无 tool_use 时）。

### 10.4 Fork 启动

`src/services/extractMemories/extractMemories.ts:415-427`:
```typescript
const result = await runForkedAgent({
  promptMessages: [createUserMessage({ content: userPrompt })],
  cacheSafeParams: createCacheSafeParams(context),  // 共享父级 prompt cache 前缀
  canUseTool: createAutoMemCanUseTool(memoryDir),   // 工具白名单
  querySource: 'extract_memories',
  forkLabel: 'extract_memories',
  skipTranscript: true,                              // 不入主 transcript
  maxTurns: 5,                                        // 硬上限,防陷兔子洞
})
```

**工具白名单**（`createAutoMemCanUseTool`）：
- FileRead / Grep / Glob
- 只读 Bash（ls/find/cat/stat/wc/head/tail）
- Edit / Write — 仅针对 memory dir 路径

**prompt 构造**（`src/services/extractMemories/prompts.ts:50-94`）：
```
You are now acting as the memory extraction subagent.
Analyze the most recent ~N messages above and use them to update your
persistent memory systems.

[How to save memories — 2-step index]
[Memory types — 4 types]
[What NOT to save]

Execute efficiently:
  Turn 1 — parallel Read all files that might need update
  Turn 2 — parallel Write/Edit all changes
```

### 10.5 去重：主代理已写过就跳过

`src/services/extractMemories/extractMemories.ts:121-148`:
```typescript
function hasMemoryWritesSince(messages, sinceUuid): boolean {
  for (const message of messages) {
    if (message.type !== 'assistant') continue
    const content = message.message.content
    if (!Array.isArray(content)) continue
    for (const block of content) {
      const filePath = getWrittenFilePath(block)
      if (filePath !== undefined && isAutoMemPath(filePath)) {
        return true
      }
    }
  }
  return false
}
```

如果主代理在最近轮次中已直接写过记忆文件 → 跳过 fork 提取，仅推进 cursor。避免主代理和 extraction agent 重复劳动。

### 10.6 Coalescing（合并）

`src/services/extractMemories/extractMemories.ts:527-567`:
```typescript
if (inProgress) {
  pendingContext = { context, appendSystemMessage }  // 覆盖式存储
  return  // 立即返回,不阻塞
}
```

若提取进行中，新上下文**覆盖式**存入 `pendingContext`。当前提取完成后，检查是否有 pending → 再触发一次 trailing run（`isTrailingRun = true`）。

这个设计：
- 多次触发只跑最近一次（LRU 式）
- 不阻塞后续用户交互
- 不堆积任务队列

### 10.7 Throttling

`src/services/extractMemories/extractMemories.ts:381`:
```typescript
if (!isTrailingRun) {
  turnsSinceLastExtraction++
  if (
    turnsSinceLastExtraction <
    (getFeatureValue_CACHED_MAY_BE_STALE('tengu_bramble_lintel', null) ?? 1)
  ) {
    return
  }
}
```

Gate `tengu_bramble_lintel` 可远程调整"每 N 轮才提取一次"，应对高频短轮次场景。

### 10.8 游标推进与失败重试

- `lastMemoryMessageUuid` 只在**成功完成**后推进（`src/services/extractMemories/extractMemories.ts:432-435`）
- 失败不加 retry——下一轮自然重试整个窗口
- `try/catch` 吞错，记 `tengu_extract_memories_error` 事件（非阻塞）

### 10.9 优雅关机

`src/services/extractMemories/extractMemories.ts:611-615`:
```typescript
export async function drainPendingExtraction(timeoutMs?: number) {
  await drainer(timeoutMs)
}
```

`src/cli/print.ts` 在打印完响应但进程退出前调用 `drainPendingExtraction()`，防止非交互式会话中 fire-and-forget 任务被截断。

### 10.10 写入成功通知

`src/services/extractMemories/extractMemories.ts:491-496`:
```typescript
const msg = createMemorySavedMessage(memoryPaths)
if (feature('TEAMMEM')) {
  msg.teamCount = teamCount
}
appendSystemMessage?.(msg)  // inline 系统消息进 transcript
```

用户能在 transcript 中看到"Saved N memories"式通知。

---

## 11. Session Memory：会话内连续笔记

与 Extract Memories 不同，Session Memory 是**会话内的连续笔记**，不是跨会话的知识。

### 11.1 触发阈值

`src/services/SessionMemory/sessionMemoryUtils.ts:18-29` 定义默认（GrowthBook `tengu_sm_config` 可覆盖）：
- `minimumMessageTokensToInit`: 10,000 tokens（初始化门槛）
- `minimumTokensBetweenUpdate`: 5,000 tokens（增量门槛）
- `toolCallsBetweenUpdates`: 3 次工具调用

`src/services/SessionMemory/sessionMemory.ts:134-181` 的 `shouldExtractMemory()`:
```typescript
// 触发条件:
// (has token threshold AND has tool-call threshold)
// OR
// (has token threshold AND last turn has no tool calls)
```

第二个分支处理"用户停下来思考"场景——即便 tool call 不足，只要 token 到位且模型停止了调用工具，就提取。

### 11.2 10 段模板

`src/services/SessionMemory/prompts.ts:11-41`:

```markdown
# Session Title
_A short and distinctive 5-10 word descriptive title..._

# Current State
# Task specification
# Files and Functions
# Workflow
# Errors & Corrections
# Codebase and System Documentation
# Learnings
# Key results
# Worklog
```

**严格不可修改**的部分：
- `# Section Header`（精确）
- `_italic description_`（精确保留）

可修改：每段 italic 下面的正文内容。

### 11.3 Token 约束

`src/services/SessionMemory/prompts.ts:8-9`:
```typescript
const MAX_SECTION_LENGTH = 2000
const MAX_TOTAL_SESSION_MEMORY_TOKENS = 12000
```

`analyzeSectionSizes()` 和 `generateSectionReminders()` 在每轮提取前：
1. 估算每段 token 数（通过 `roughTokenCountEstimation`）
2. 若某段超 2000 或总超 12000 → 生成"紧急压缩"指令附加到 prompt

### 11.4 状态机

`src/services/SessionMemory/sessionMemoryUtils.ts:74-83`:
```typescript
export function markExtractionStarted(): void { extractionStartedAt = Date.now() }
export function markExtractionCompleted(): void { extractionStartedAt = undefined }
```

三种用途：
1. **阻塞 Compact**：`waitForSessionMemoryExtraction(timeoutMs = 15000)` 让 compact 等 SessionMemory 完成
2. **陈旧检测**：若 `extractionStartedAt` 存在 > 60s → 认为挂起，允许 compact 继续
3. **重入保护**：正在提取时不再启动

### 11.5 用户自定义

`src/services/SessionMemory/prompts.ts:86-129`:

用户可放两个文件覆盖默认：
- `~/.claude/session-memory/config/template.md` — 10 段模板
- `~/.claude/session-memory/config/prompt.md` — 提取 prompt

prompt 支持 `{{variableName}}` 占位符（由代码填充变量）。

### 11.6 持久化位置

写入：`~/.claude/projects/<slug>/.session-memory/session-notes.md`

每次提取**读取现有** → 更新 → 写回（Edit tool，不是 Write）。

### 11.7 在压缩中的首选角色

`src/services/compact/sessionMemoryCompact.ts` 的 `DEFAULT_SM_COMPACT_CONFIG`:
```typescript
{
  minTokens: 10_000,
  minTextBlockMessages: 5,
  maxTokens: 40_000,
}
```

Compact 流程：
1. `await waitForSessionMemoryExtraction()` — 先等完成
2. 读 session-notes.md
3. 若**非空**（内容不等于模板） → 作为 compact 的"首选上下文"直接注入 boundary
4. 若为空 → 回退到 legacy micro-compact

这保证了"持续笔记"作为第一道防线——避免 compact 重复压缩已经被提炼的高价值内容。

---

## 12. AutoDream：跨会话整固

`src/services/autoDream/autoDream.ts` 实现一个**慢节奏、跨会话、锁保护**的记忆整固服务。

### 12.1 概念：Dream = 多会话记忆重组

`/dream` 是一个 subagent prompt，让它：
- 读取自上次整固以来所有触及本项目的会话
- 比对 MEMORY.md 与散布的记忆文件
- 合并重复、删除过期、提升重要内容

### 12.2 分层门控

`src/services/autoDream/autoDream.ts:95-100`（**由便宜到贵排序**）:
```typescript
function isGateOpen(): boolean {
  if (getKairosActive()) return false       // KAIROS 模式独占
  if (getIsRemoteMode()) return false       // 远程/SDK 跳过
  if (!isAutoMemoryEnabled()) return false  // 自动记忆关闭
  return isAutoDreamEnabled()               // feature gate
}
```

### 12.3 时间 + 会话数门控

`src/services/autoDream/autoDream.ts:131-171`:
- **时间门**：距上次整固 ≥ `cfg.minHours`（默认 24 小时）
- **会话数门**：自上次整固以来触及本项目的不同会话数 ≥ `cfg.minSessions`（默认 5）
- **扫描节流**：即便时间到了会话不到，也 10 分钟内不再扫描磁盘列会话

这三重门确保：
- 不会每天跑多次
- 不会在只有一个会话的项目里空跑
- 扫描会话列表本身有节流

### 12.4 锁文件机制

`src/services/autoDream/consolidationLock.ts:46-84` 的精巧设计——**锁文件的 mtime 就是 lastConsolidatedAt**：

```typescript
async function tryAcquireConsolidationLock(): Promise<number | null> {
  const path = lockPath()  // <autoMem>/.consolidate-lock

  let mtimeMs, holderPid
  try {
    const [s, raw] = await Promise.all([stat(path), readFile(path, 'utf8')])
    mtimeMs = s.mtimeMs
    holderPid = parseInt(raw.trim(), 10)
  } catch { /* ENOENT — 无锁 */ }

  // 1 小时内的锁视为可能活跃
  if (Date.now() - mtimeMs < HOLDER_STALE_MS /* 60 min */) {
    if (isProcessRunning(holderPid)) {
      return null  // 真被持有
    }
    // PID 已死但 mtime 新 → 可能被 stale 了(PID 复用),仍放行
  }

  // 尝试写入
  await writeFile(path, String(process.pid))

  // 读回验证（防止并发写丢失）
  const verify = await readFile(path, 'utf8')
  if (parseInt(verify.trim(), 10) !== process.pid) return null  // 输了竞速

  return mtimeMs ?? 0  // 返回旧 mtime 供 rollback
}
```

**一石三鸟的 mtime**：
- 锁存在性 → 有无竞争
- mtime → lastConsolidatedAt（不需要额外文件）
- 锁文件内容 → 持锁 PID

`rollbackConsolidationLock(priorMtime)` 在失败时 `utimes()` 回滚到旧 mtime——就像没发生过。

### 12.5 Dream 完成后的副作用

- 成功：`utimes()` 锁文件更新 mtime → 推进 `lastConsolidatedAt`
- 失败：rollback，下次满足条件再试

---

## 13. Team Memory：团队协同与同步

### 13.1 目录结构

```
<autoMemPath>/
├── MEMORY.md              # 私有索引
├── <private memories>.md
└── team/
    ├── MEMORY.md          # 团队索引
    └── <team memories>.md
```

`team/` 是 `getAutoMemPath()` 的子目录，这保证了团队记忆在同一 repo 命名空间下。

### 13.2 Scope 感知的 Prompt

`src/memdir/teamMemPrompts.ts:69-74`:
```
There are two scope levels:
- private: memories stored at <autoMemPath>, persist only with this user
- team:    memories stored at <teamPath>, synced across all project users

<security-note>
You MUST avoid saving sensitive data within shared team memories.
For example, never save API keys or user credentials.
</security-note>
```

类型定义也调整为 `TYPES_SECTION_COMBINED`——每个类型块含 `<scope>` 标签建议默认路径。

### 13.3 同步机制 (`src/services/teamMemorySync/`)

**API-based，非 git-based**（避免 git 权限混乱、.gitignore 冲突）：

- **Pull**: `GET /api/claude_code/team_memory?repo={owner/repo}` → TeamMemoryData with SHA256 checksums
- **Push**: `PUT /api/claude_code/team_memory?repo={owner/repo}` → upsert，只上传 hash 不同的 keys

### 13.4 冲突策略

无显式冲突解决：
- **Pull 时服务端赢**：本地差异被覆盖
- **Push 时 last-write-wins**：upsert 原子覆盖
- **删除不传播**：本地删除不影响服务端（next pull 会恢复）
- **ETag 追踪**：条件请求减少无效上传

这是简化的"best-effort 同步"——不保证强一致性，但保证所有人最终看到服务端真相。

### 13.5 敏感数据守护

`src/services/teamMemorySync/teamMemSecretGuard.ts`：push 前扫描 API keys、凭据，阻止泄漏到共享空间。

### 13.6 Team Memory 写安全

`src/memdir/teamMemPaths.ts:109-206`（PSR M22186 — 符号链接逃逸防护）：

```typescript
async function realpathDeepestExisting(path): Promise<string> {
  // 向上遍历目录树,对每个存在的祖先做 realpath()
  // 再用原始未走 realpath 的尾部 rejoin
  // 结果既能抓到中途 symlink,又不因文件不存在而失败
}
```

再加：
- Key sanitization（null 字节、URL 编码、unicode fullwidth）
- String-level containment（`resolve()` + `startsWith(teamDir)`）

三层防御。

---

## 14. Agent Memory：子代理的私有记忆

### 14.1 三种 scope

`src/tools/AgentTool/agentMemory.ts:29-43`:

| scope | 位置 | VCS | 用例 |
|-------|------|-----|------|
| **user** | `~/.claude/agent-memory/<agent>/` | 否 | 个人通用知识（跨所有项目） |
| **project** | `.claude/agent-memory/<agent>/` | 是 | 团队共享的项目专属知识 |
| **local** | `.claude/agent-memory-local/<agent>/` | 否 | 机器特定的项目数据 |

### 14.2 在 Agent 定义中声明

`src/tools/AgentTool/loadAgentsDir.ts:92` Agent frontmatter：
```yaml
---
name: code-reviewer
whenToUse: "Use after completing a major change"
tools: [Read, Grep, Bash]
memory: user    # or 'project' or 'local'
---
```

### 14.3 自动注入工具

`src/tools/AgentTool/loadAgentsDir.ts:455-467, 662-674`：当 agent 声明了 `memory` 字段但 `tools` 不含 Edit/Write/Read 时，系统自动添加这三个工具——否则 agent 无法读写自己的记忆。

### 14.4 Scope-aware Prompt

`src/tools/AgentTool/agentMemory.ts:138-177`:
- **user**: "Keep learnings general — apply across all projects"
- **project**: "Shared with your team via version control"
- **local**: "Tailor to this project and machine"

### 14.5 Snapshot 机制

`src/tools/AgentTool/loadAgentsDir.ts:257-294` feature gate `AGENT_MEMORY_SNAPSHOT`：
- 项目记忆可以"快照"到本地
- 检测项目快照 mtime > 本地记忆 mtime → 提示用户"有新快照可更新"

---

## 15. 记忆在 Compact 中的存活

Compact 会压缩消息流，但多种记忆**天然跨越 compact 边界存活**：

| 记忆 | 在 compact 中的行为 |
|------|---------------------|
| **CLAUDE.md** | 在 compact 后重建的 system prompt 中再加载（无需保留） |
| **MEMORY.md / AutoMem** | 在 compact 后重建的 system prompt 中再加载 |
| **Session Memory** | 在 compact 阶段作为首选摘要内容注入 boundary（§11.7） |
| **Relevant Memories** | compact 后下一轮 prefetch 时按新 prompt 重新选择 |
| **Session Transcript (.jsonl)** | 完整保留在磁盘，compact 不动它（compact 是发给模型的视图，不是磁盘） |

`src/components/FeedbackSurvey/usePostCompactSurvey.tsx` 的反馈调查用来度量"压缩后是否仍能恢复工作"——是直接的 memory survival 效能指标。

---

## 16. 缓存稳定性与 Header 预计算

这是 memory engineering 最精巧的工程细节之一。

### 16.1 问题场景

假设一个记忆文件 3 天前创建，用户在两个相邻轮次都触发了同一记忆被选中：
- Turn N：header = "Memory (saved 3 days ago): ..."
- Turn N+1：header = "Memory (saved 3 days ago): ..."（只要 `Date.now()` 没跨天）
- Turn N+M（跨午夜）：header = "Memory (saved 4 days ago): ..."

**字节差异 → prompt cache 前缀失配 → 缓存失效**。

### 16.2 解决方案：Attachment 创建时固化 header

`src/utils/attachments.ts:2312-2315` 中，`readMemoriesForSurfacing()` 在**构建 attachment 时**就计算并存储 `header` 字段：

```typescript
{
  path: filePath,
  content,
  mtimeMs,
  header: memoryHeader(filePath, mtimeMs),  // 一次计算,永久存储
  limit: ...,
}
```

然后 `normalizeAttachmentForAPI()`（`src/utils/messages.ts:3711`）**优先用预计算的 header**：
```typescript
const header = m.header ?? memoryHeader(m.path, m.mtimeMs)
```

**注意 fallback**：为兼容旧会话（attachment 创建于 header 字段引入之前）仍支持 on-the-fly 重算。

### 16.3 这是 §9.3 在 context-engineering.md 中提到的深层细节

Memory header 预计算是 Claude Code 缓存工程的典型案例——**任何可能随时间变化的字符串进入缓存区域前都必须被"冻结"**。类似的实践还有：
- `getSessionStartDate()`（会话启动固定日期）
- `getLocalMonthYear()`（WebSearch 用月级粒度）
- 沙箱路径归一化（`/private/tmp/claude-1001/` → `$TMPDIR`）

---

## 17. 安全与路径鲁棒性

### 17.1 `validateMemoryPath()` (§3.4) 防注入

### 17.2 `validateTeamMemWritePath()` 防 symlink 逃逸

`src/memdir/teamMemPaths.ts:228-256` 两阶段校验：
1. 字符串级：`resolve(path).startsWith(teamDir)` 挡住 `..`
2. 符号链接级：`realpathDeepestExisting()` 挡住符号链接指向父目录的攻击

### 17.3 `validateTeamMemKey()` 防服务器注入

`src/memdir/teamMemPaths.ts:265-284` 校验来自 team memory API 的 key：
- 拒绝 null 字节
- 拒绝 URL 编码的 `..`（`%2e%2e%2f` → `../`）
- 拒绝 Unicode fullwidth（`．．／`）
- 拒绝反斜杠
- NFC 规范化

### 17.4 文件系统权限豁免

`src/utils/permissions/filesystem.ts`：记忆目录是始终允许访问的白名单——避免用户每次保存记忆都弹权限确认框。

### 17.5 FileStateCache 的 `isPartialView` 标记

`src/utils/fileStateCache.ts:4-15`:
```typescript
export type FileState = {
  ...
  isPartialView?: boolean
}
```

MEMORY.md 被截断（200 行 / 25KB）注入后，对应 FileStateCache 条目标记 `isPartialView: true`。FileEditTool 看到这个标记会要求模型**先 Read 完整文件再 Edit**——防止基于截断视图做修改导致数据丢失。

---

## 18. 条件规则与传递闭包

`.claude/rules/*.md` 提供"按路径激活"的指令注入。

### 18.1 Frontmatter Glob 匹配

`src/utils/claudemd.ts:254-279`:
```markdown
---
paths: ["src/**", "!src/test/**"]
---
```

匹配机制：当用户 `@` 提到 `src/foo/bar.ts` 文件时，遍历其祖先目录找 `.claude/rules/*.md`，若 frontmatter `paths` glob 命中 → 注入。

### 18.2 两阶段加载

`src/utils/claudemd.ts:1205-1397`:
- **Phase 1: Eager load** — 无 `paths` 字段的 rules 在启动时加载
- **Phase 2: Nested lookup** — 有 `paths` 字段的 rules 在 @file 提及触发祖先遍历时按需加载

这让项目可以为不同子目录设置不同规则，而不污染全局指令预算。

### 18.3 Team Memory 在 filter

`src/utils/claudemd.ts:1142-1151`:
```typescript
if (feature('tengu_moth_copse')) {
  // Moth copse 模式下,AutoMem/TeamMem 索引不注入系统 prompt
  // 改由相关性检索按需注入
  files = filterInjectedMemoryFiles(files)
}
```

这是 memory 与相关性 prefetch 的一致性协调——两条路径不重复投喂同一内容。

---

## 19. Feature Gates、环境变量与配置

### 19.1 `isAutoMemoryEnabled()` 的 5 级优先级

`src/memdir/paths.ts:22-55`（先定义者赢）：

```
1. CLAUDE_CODE_DISABLE_AUTO_MEMORY 环境变量
   - 1/true → 强制 OFF
   - 0/false → 强制 ON（即使下面的设置说 OFF）
2. CLAUDE_CODE_SIMPLE (--bare) → OFF
3. CCR (CLAUDE_CODE_REMOTE=1) 且无 CLAUDE_CODE_REMOTE_MEMORY_DIR → OFF
4. settings.json:autoMemoryEnabled（支持项目级 opt-out）
5. 默认: ON
```

### 19.2 核心 Feature Gates

| Gate | 作用 | 默认 |
|------|------|------|
| `MEMORY` | 主 memory 系统 | 通常启用 |
| `AUTO_MEMORY` | 自动记忆 | 通常启用 |
| `TEAMMEM` | 团队记忆 | 实验性 |
| `AUTO_DREAM` | 自动整固 | 实验性 |
| `KAIROS` | 日志模式 | 实验性 |
| `AGENT_MEMORY_SNAPSHOT` | agent 记忆快照 | 实验性 |
| `EXTRACT_MEMORIES` | 后台提取 | 实验性 |
| `MEMORY_SHAPE_TELEMETRY` | 记忆选择遥测 | 可选 |

### 19.3 GrowthBook 动态 Gate

| Gate | 作用 |
|------|------|
| `tengu_moth_copse` | 启用相关性 prefetch |
| `tengu_session_memory` | Session Memory 启用 |
| `tengu_sm_config` | Session Memory 动态配置 |
| `tengu_passport_quail` | Extract Memories 启用 |
| `tengu_bramble_lintel` | Extract Memories 节流（N 轮一次） |
| `tengu_herring_clock` | TeamMem 用户 cohort |
| `tengu_onyx_plover` | AutoDream 启用 |
| `tengu_dunwich_bell` | Memory survey 启用 |

### 19.4 环境变量汇总

| 环境变量 | 作用 |
|---------|------|
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 强制关闭自动记忆 |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` | 远程存储目录覆盖 base |
| `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | Cowork SDK 完整路径覆盖 |
| `CLAUDE_COWORK_MEMORY_EXTRA_GUIDELINES` | Cowork 注入的额外指导 |
| `CLAUDE_CODE_SIMPLE` / `--bare` | 关闭所有交互特性（含记忆） |
| `CLAUDE_CODE_REMOTE` | 远程/SDK 模式标志 |

---

## 20. 用户交互：/memory、MemoryFileSelector、Remember 技能

### 20.1 `/memory` 命令

`src/commands/memory/memory.tsx`:

流程：
1. `clearMemoryFileCaches()` + `await getMemoryFiles()` → 避免 React Suspense fallback
2. 打开 `MemoryFileSelector` 对话框
3. 用户选择文件 → `editFileInEditor()` 启动 `$VISUAL` / `$EDITOR`
4. 文件不存在时以 `'wx'` 标志创建（存在则失败，防覆盖）

### 20.2 `MemoryFileSelector` 组件

`src/components/memory/MemoryFileSelector.tsx`:

展示 6 类条目：
- CLAUDE.md 族（按层级）
- AutoMem 文件夹
- TeamMem 文件夹（若开启）
- 每个有 memory scope 的 agent 的 agent-memory 文件夹
- `@import` 引入的文件（展示为 `L <path>` 缩进）
- "(new)"标记不存在但可创建的入口

### 20.3 `/remember` 技能

`src/skills/bundled/remember.ts`:

不同于自动 Extract Memories，`/remember` 是**用户发起的记忆审阅**：
1. 读取所有记忆层（CLAUDE.md、AutoMem、TeamMem、Agent memory）
2. 分类 AutoMem 条目为：
   - **应晋升到 CLAUDE.md** — 项目级约定
   - **应晋升到 CLAUDE.local.md** — 个人项目偏好
   - **应晋升到 TeamMem** — 组织级知识
   - **留在 AutoMem** — 未来可能改变的工作笔记
3. 检测跨层级问题：重复、过期、冲突
4. **仅呈现建议**，不自动应用——用户决定

这是"Extract Memories 的用户驱动对偶"。

### 20.4 Memory Survey

`src/components/FeedbackSurvey/useMemorySurvey.tsx`:

- Gate: `tengu_dunwich_bell`
- 20% 随机概率
- 触发：助手 Read 了自动管理的记忆文件后
- 询问：记忆是否有用、是否准确、是否应该删除
- 上报 `tengu_memory_survey_event`

这是 memory engineering 的闭环——不仅让模型记住，还收集用户反馈知道**什么样的记忆真正有用**。

---

## 21. 观测与遥测

所有记忆操作都有结构化事件：

| 事件 | 触发 | 关键字段 |
|------|------|---------|
| `tengu_memdir_loaded` | 记忆目录扫描 | total_file_count, content_length, was_truncated, memory_type |
| `tengu_memdir_disabled` | 自动记忆关闭 | disabled_by_env_var, disabled_by_setting |
| `tengu_team_memdir_disabled` | 团队记忆 cohort 但关闭 | — |
| `tengu_extract_memories_skipped_direct_write` | 主 agent 已写,跳过 fork | — |
| `tengu_extract_memories_coalesced` | 合并触发 | — |
| `tengu_extract_memories_gate_disabled` | Gate 关闭 | — |
| `tengu_extract_memories_error` | 提取失败 | duration_ms |
| `tengu_session_memory_init` | 首次 Session Memory 初始化 | — |
| `tengu_session_memory_extraction` | Session Memory 提取完成 | tokens, duration |
| `tengu_session_memory_accessed` | Session Memory 文件被访问 | — |
| `tengu_session_memory_loaded` | Session Memory 加载 | — |
| `tengu_session_memory_gate_disabled` | Session Memory gate 关闭 | — |
| `tengu_moth_copse` | 相关性选择完成 | picked_count, scan_count |
| `tengu_claudemd__initial_load` | CLAUDE.md 初次加载 | file_count, total_content_length, per-type counts, duration_ms |
| `tengu_memory_survey_event` | 调查触发/响应 | event_type (appeared, responded, transcript_*) |
| `tengu_autodream_*` | AutoDream 启动/完成/跳过 | gate_reason, sessions_found, hours_since |

### 21.1 遥测指导的优化

- `tengu_moth_copse` 的 `scan_count - picked_count` 暴露"扫了多少、挑了多少"比例，用来调 Sonnet 选择器阈值
- `tengu_memdir_loaded.was_truncated` 暴露截断频率，用来决定是否调整 200 行/25KB 阈值
- `tengu_extract_memories_coalesced` 比例暴露"连续对话"场景频率，用来调 `tengu_bramble_lintel` 节流
- `MEMORY_SHAPE_TELEMETRY` 特别注入空选择（`picked = []`）记录，用来区分"跑了但没挑中"vs"没跑"

---

## 22. 文件索引

### 22.1 核心路径与类型

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/memdir/paths.ts` | 278 | 路径解析 + 环境变量 + Enable gate |
| `src/memdir/memdir.ts` | 507 | `loadMemoryPrompt()` + 截断 + 指令构造 |
| `src/memdir/memoryTypes.ts` | 271 | 4 型定义 + 指令片段 |
| `src/memdir/memoryScan.ts` | 94 | 目录扫描 + manifest 格式 |
| `src/memdir/memoryAge.ts` | 53 | `memoryAge()` + `memoryFreshnessText()` |
| `src/memdir/findRelevantMemories.ts` | 141 | Sonnet 相关性选择器 |
| `src/memdir/teamMemPaths.ts` | 292 | 团队记忆路径 + 安全校验 |
| `src/memdir/teamMemPrompts.ts` | 100 | 团队记忆 prompt 组装 |

### 22.2 CLAUDE.md 系统

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/utils/claudemd.ts` | 1480 | 6 层发现 + @import 闭包 + 条件规则 |
| `src/utils/memoryFileDetection.ts` | 290 | 类型判定 + 权限检查 |
| `src/utils/frontmatterParser.ts` | — | YAML frontmatter 解析 |

### 22.3 Extract / Session / AutoDream

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/services/extractMemories/extractMemories.ts` | 615 | 后台提取核心 |
| `src/services/extractMemories/prompts.ts` | 154 | 提取 prompt 构造 |
| `src/services/SessionMemory/sessionMemory.ts` | 495 | Session Memory 主流程 |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | 207 | 状态机 + 阈值计算 |
| `src/services/SessionMemory/prompts.ts` | 324 | 10 段模板 + 压缩指令 |
| `src/services/compact/sessionMemoryCompact.ts` | — | Compact 集成 |
| `src/services/autoDream/autoDream.ts` | 325 | 整固调度 |
| `src/services/autoDream/consolidationLock.ts` | 141 | 锁文件机制 |

### 22.4 Team Memory

| 文件 | 角色 |
|------|------|
| `src/services/teamMemorySync/index.ts` | API 同步客户端 |
| `src/services/teamMemorySync/teamMemSecretGuard.ts` | 敏感数据检测 |
| `src/utils/teamMemoryOps.ts` | CRUD + UI summary |

### 22.5 Agent Memory

| 文件 | 角色 |
|------|------|
| `src/tools/AgentTool/agentMemory.ts` | 3 scope 路径 + prompt |
| `src/tools/AgentTool/loadAgentsDir.ts` | Agent 定义加载 + memory 字段校验 |

### 22.6 注入与附件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/utils/attachments.ts` | 3997 | `getRelevantMemoryAttachments`、`memoryHeader` 等 |
| `src/utils/messages.ts` | — | `normalizeAttachmentForAPI` 的 memory 分支 |
| `src/utils/fileStateCache.ts` | — | `isPartialView` 标记 |
| `src/constants/prompts.ts` | 577 | `systemPromptSection('memory', ...)` 注册 |

### 22.7 UI 与命令

| 文件 | 角色 |
|------|------|
| `src/commands/memory/memory.tsx` | `/memory` 命令 |
| `src/components/memory/MemoryFileSelector.tsx` | 记忆文件选择器 |
| `src/components/FeedbackSurvey/useMemorySurvey.tsx` | 记忆使用反馈 |
| `src/components/FeedbackSurvey/usePostCompactSurvey.tsx` | Compact 后反馈 |
| `src/skills/bundled/remember.ts` | `/remember` 技能 |

### 22.8 观测

| 文件 | 角色 |
|------|------|
| `src/utils/sessionFileAccessHooks.ts` | PostToolUse memory 访问 hook |
| `src/utils/backgroundHousekeeping.ts` | 记忆相关后台任务初始化 |

---

## 23. 设计原则与工程洞察

### 23.1 原则：记忆是一等工程实体

记忆不是"附加信息"——它是和代码、配置、日志同级的工程资产：
- 有类型（4 种 + scope）
- 有生命周期（创建/提取/整固/同步/过期）
- 有权限（personal vs team, auto-managed vs user-managed）
- 有观测（20+ 遥测事件）
- 有 UI（`/memory`、`MemoryFileSelector`、`/remember`）
- 有安全边界（path traversal、symlink、secret guard）

### 23.2 原则：多层并行，职责正交

7 个记忆子系统互不替代：
- **CLAUDE.md** 是"规则" → 人写
- **AutoMem** 是"经验" → 模型写
- **TeamMem** 是"共识" → 团队写 + 同步
- **Agent Memory** 是"专项" → 子代理写
- **Session Memory** 是"进度" → 当前会话内
- **Transcript** 是"流水" → 完整审计
- **Daily Logs** 是"习惯" → 追加 + 蒸馏

正交让每层可以独立演化、独立失效、独立扩展。

### 23.3 原则：显式过期意识

- `memoryAge()` 永远使用相对时间（"3 days ago"）
- `memoryFreshnessText()` 对 > 1 天的记忆附加"可能过时"警告
- `TRUSTING_RECALL_SECTION` 系统性教 模型"用前先验证"
- `DRIFT_CAVEAT` 告知模型"当前观察 > 旧记忆"

记忆的**诚实性**比**数量**更重要。

### 23.4 原则：缓存稳定性 > 实时准确

**关键权衡**：宁可在某轮次显示"3 days ago"而实际已跨 4 天，也要保证字节稳定命中缓存。`header` 预计算是这个权衡的落地。

### 23.5 原则：异步优先，永不阻塞

- Extract Memories：fire-and-forget + coalescing
- Session Memory：post-sampling hook，对主循环透明
- AutoDream：锁保护的独立进程流
- Relevant Memories：prefetch 与模型流式响应并行
- Team Memory Sync：异步 API 调用

用户输入下一个 prompt 的速度 > 记忆同步的速度。

### 23.6 原则：双阈值保护

- MEMORY.md：200 行 + 25KB
- 单个相关记忆：200 行 + 4KB
- 会话累计：60KB
- Session Memory：每段 2000 token + 总 12000 token

每条记忆两道阈值是工程惯性——**单阈值总会在某个场景失效**。

### 23.7 原则：Cursor 推进而非失败重试

Extract Memories 失败时不重试，只不推进游标——下一轮自然覆盖。这避免：
- 重试风暴
- 失败状态持久化复杂性
- 无限循环

### 23.8 原则：主代理 vs 后台代理互斥

Extract Memories 通过 `hasMemoryWritesSince()` 检测主代理直接写记忆 → 跳过 fork。这避免：
- 重复劳动
- 竞态条件
- 用户看到"Saved 3 memories"后又看到 fork 再 save 5 个

### 23.9 原则：锁文件就是时间戳

AutoDream 的 consolidation lock：mtime = lastConsolidatedAt，PID = current holder。一个文件三种信息，零额外 sidecar。这种设计哲学在 Unix 工具里很常见，Claude Code 把它带入 AI agent。

### 23.10 原则：相关性检索优于全量注入

Claude Code 不把所有记忆都塞进 prompt——而是：
- MEMORY.md 仅索引（~200 行/25KB）
- 个别文件按 Sonnet 判断相关性按需注入
- 已注入的不重复

这让记忆**总量**可以远超上下文窗口（比如上百个 memory 文件），但任一会话只看到最相关的 ~5 个。

### 23.11 原则：记忆演化是用户协作

`/remember` 技能不自动"晋升"——仅提出建议让用户决定。这承认：
- 模型不完美判断什么是"项目约定"vs"个人偏好"
- 跨层级迁移是政治决策（是否进入 team）
- 记忆是用户资产，不是工具副产物

### 23.12 工程洞察：Memory 与 Context 的二元互补

对比 [context-engineering.md](./context-engineering.md)：
- Context Engineering 关注**单会话工作内存的调度**
- Memory Engineering 关注**跨会话知识的持久化**
- 两者通过**注入点**（`systemPromptSection('memory')` 和 `relevant_memories` 附件）交汇

记忆**写入 Context**，Context **消费 Memory**——这个界面把两个子系统解耦，各自可独立演进。

---

## 附：与其他文档的关系

| 本文档关注 | 参阅 |
|-----------|------|
| 上下文窗口调度与缓存 | [context-engineering.md](./context-engineering.md) |
| 系统 prompt 具体语料 | [prompt-system.md](./prompt-system.md) |
| Skill 系统 | [skill-system.md](./skill-system.md) |
| 端到端执行流程 | [execution-flow.md](./execution-flow.md) |
| 模块总览 | [overview/](../overview/) |
