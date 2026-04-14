# Claude Code Skill 系统深度分析

## 目录

- [一、Skill 系统总览](#一skill-系统总览)
- [二、Skill 的定义与格式](#二skill-的定义与格式)
- [三、Skill 的发现与加载](#三skill-的发现与加载)
- [四、Skill 的注册与聚合](#四skill-的注册与聚合)
- [五、Skill 如何融入工作流](#五skill-如何融入工作流)
- [六、Skill 的执行流水线](#六skill-的执行流水线)
- [七、Skill 的生命周期管理](#七skill-的生命周期管理)
- [八、设计哲学总结](#八设计哲学总结)

---

## 一、Skill 系统总览

### 1.1 什么是 Skill

Skill 是 Claude Code 中的**可复用指令包**。每个 Skill 本质上是一段结构化的 Markdown 文档，包含 YAML frontmatter 元数据和 Markdown 正文指令。当被调用时，Skill 的内容作为上下文注入到对话中，引导模型按照特定的工作流完成任务。

Skill 在系统内部统一表示为 `Command` 对象 (type = `'prompt'`)，与斜杠命令共享同一套基础设施，但拥有更丰富的元数据和执行能力。

### 1.2 核心架构

```
                    ┌──────────────────────────────────┐
                    │         Skill 来源 (6 种)         │
                    ├──────────┬───────────┬───────────┤
                    │ Bundled  │ User/Proj │ Plugin/MCP│
                    │ (编译内置) │ (文件系统)  │ (动态发现)  │
                    └────┬─────┴─────┬─────┴─────┬─────┘
                         │           │           │
                         ▼           ▼           ▼
                    ┌──────────────────────────────────┐
                    │    Command 注册表 (commands.ts)    │
                    │  bundled + user + plugin + MCP    │
                    └──────────┬───────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
     ┌─────────────┐  ┌──────────────┐  ┌────────────────┐
     │ System Prompt│  │  SkillTool   │  │ 斜杠命令解析器   │
     │ (技能列表)    │  │ (模型调用入口) │  │ (用户调用入口)   │
     └─────────────┘  └──────────────┘  └────────────────┘
              │                │                │
              ▼                ▼                ▼
     ┌──────────────────────────────────────────────────┐
     │              Skill 执行引擎                       │
     │  inline (当前上下文) / fork (子 Agent 隔离执行)    │
     └──────────────────────────────────────────────────┘
```

### 1.3 关键文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/skills/loadSkillsDir.ts` | ~1087 | Skill 发现、加载、解析、动态监听 |
| `src/skills/bundledSkills.ts` | ~180 | 内置 Skill 注册表 |
| `src/skills/bundled/index.ts` | ~80 | 内置 Skill 初始化入口 |
| `src/skills/bundled/*.ts` | 17 个文件 | 各内置 Skill 定义 |
| `src/skills/mcpSkillBuilders.ts` | - | MCP Skill 构建器注册 |
| `src/tools/SkillTool/SkillTool.ts` | ~860 | SkillTool 工具实现 |
| `src/tools/SkillTool/prompt.ts` | ~200 | SkillTool 提示词与列表格式化 |
| `src/commands.ts` | ~755 | Command 聚合与过滤 |
| `src/types/command.ts` | ~217 | Command 类型定义 |
| `src/utils/hooks/registerSkillHooks.ts` | ~64 | Skill Hooks 注册 |
| `src/utils/suggestions/skillUsageTracking.ts` | - | 使用频率追踪 |

---

## 二、Skill 的定义与格式

### 2.1 文件结构

用户创建的 Skill 采用**目录 + SKILL.md** 格式:

```
.claude/skills/
└── my-skill/
    └── SKILL.md
```

### 2.2 Frontmatter 元数据

每个 SKILL.md 以 YAML frontmatter 开头，完整字段如下:

```yaml
---
# === 核心元数据 ===
description: "一行描述 (用于列表展示和搜索匹配)"
when_to_use: "使用场景说明 (模型自动触发的判断依据)"
argument-hint: "[filename] [options]"      # 参数提示 (UI 展示)
arguments: [arg1, arg2]                    # 命名参数 (支持 $arg1 替换)

# === 执行控制 ===
allowed-tools: [Bash, Read, Write, Edit]   # 可用工具白名单
model: "sonnet"                            # 模型覆盖 (sonnet/opus/haiku/inherit)
effort: "high"                             # 思考深度 (low/medium/high/max)
context: "fork"                            # 执行上下文 (inline/fork)
agent: "code-reviewer"                     # fork 时的 Agent 类型
shell: "bash"                              # Shell 类型 (bash/powershell)

# === 可见性 ===
user-invocable: "true"                     # 用户是否可通过 /skill-name 调用
version: "1.0.0"                           # 版本号

# === 条件激活 ===
paths:                                     # 仅在匹配路径时激活 (gitignore 风格)
  - "src/components/**"
  - "*.tsx"

# === 自动化 ===
hooks:                                     # 技能触发时注册的 Hooks
  PreToolUse:
    - matcher: "Edit"
      hooks:
        - command: "echo pre-edit hook"
          once: true
---

# Skill 正文 (Markdown 指令)

指导模型执行的详细指令...

可使用变量:
- ${ARGUMENT}         — 用户传入的参数
- ${CLAUDE_SKILL_DIR} — Skill 所在目录路径
- ${CLAUDE_SESSION_ID} — 当前会话 ID
- !`shell command`    — 内联 Shell 命令 (执行结果替换)
```

### 2.3 内置 Skill 的编程式定义

内置 Skill 使用 `BundledSkillDefinition` 接口:

```typescript
type BundledSkillDefinition = {
  name: string
  description: string
  aliases?: string[]
  whenToUse?: string
  argumentHint?: string
  allowedTools?: string[]
  model?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  isEnabled?: () => boolean          // Feature Flag 控制
  hooks?: HooksSettings
  context?: 'inline' | 'fork'
  agent?: string
  files?: Record<string, string>     // 附带文件 (首次调用时解压)
  getPromptForCommand: (args: string, context: ToolUseContext)
    => Promise<ContentBlockParam[]>  // 动态生成提示内容
}
```

### 2.4 内置 Skill 列表

| Skill | 类型 | 执行方式 | 说明 | 可用条件 |
|-------|------|---------|------|---------|
| `updateConfig` | 配置 | inline | 配置 settings.json、hooks、权限、环境变量 | 所有用户 |
| `keybindings` | 配置 | inline | 自定义快捷键 (~/.claude/keybindings.json) | 所有用户 |
| `simplify` | 代码审查 | fork (3 并发 Agent) | 检查代码复用、质量、效率 | 所有用户 |
| `claudeApi` | 参考 | inline | Claude API/SDK 开发指导 + 内联文档 (247KB) | Feature: BUILDING_CLAUDE_APPS |
| `loop` | 调度 | inline | 定时循环执行任务 (cron 表达式) | Feature: AGENT_TRIGGERS |
| `scheduleRemoteAgents` | 调度 | inline | 调度远程 Agent (云端) | Feature: AGENT_TRIGGERS_REMOTE |
| `batch` | 编排 | fork | 跨 Git Worktree 并行执行 (5-30 Agent) | 内部 + Feature |
| `skillify` | 创建 | inline | 将当前会话捕获为可复用 Skill | ANT |
| `remember` | 记忆 | inline | 审查自动记忆，推广到 CLAUDE.md | ANT |
| `debug` | 诊断 | inline | 读取调试日志诊断问题 | ANT |
| `stuck` | 诊断 | inline | 诊断卡住/缓慢的会话 | ANT |
| `verify` | 测试 | fork | 端到端验证测试 | ANT |
| `loremIpsum` | 工具 | inline | 生成 Token 计数的填充文本 | ANT |
| `claudeInChrome` | 浏览器 | fork | Chrome 扩展浏览器自动化 | 条件检测 |

---

## 三、Skill 的发现与加载

### 3.1 六种来源

Skill 从六种不同的来源加载，按优先级排列:

```
来源            │ 路径                                │ 加载时机   │ 格式
────────────────┼─────────────────────────────────────┼───────────┼──────────
1. Bundled      │ (编译在二进制中)                      │ 启动时     │ 编程式注册
2. Managed      │ ${MANAGED_PATH}/.claude/skills/     │ 启动时     │ name/SKILL.md
3. User         │ ~/.claude/skills/                   │ 启动时     │ name/SKILL.md
4. Project      │ .claude/skills/ (向上遍历)           │ 启动时     │ name/SKILL.md
5. Plugin       │ ~/.claude/plugins/<plugin>/skills/  │ 启动时     │ 插件清单声明
6. MCP          │ MCP 服务器动态提供                    │ 运行时     │ MCP prompt 对象
7. Dynamic      │ 子目录 .claude/skills/ (嵌套发现)    │ 运行时     │ name/SKILL.md
```

### 3.2 加载流程

**文件**: `src/skills/loadSkillsDir.ts`

`getSkillDirCommands(cwd)` 是核心加载函数 (memoized):

```
getSkillDirCommands(cwd)
  │
  ├─ [并行加载四类目录]
  │   ├─ loadSkillsFromSkillsDir(managedPath)   — 策略管理的 Skills
  │   ├─ loadSkillsFromSkillsDir(userPath)       — 用户全局 Skills
  │   ├─ loadSkillsFromSkillsDir(projectPaths[]) — 项目级 Skills (向上遍历)
  │   └─ loadSkillsFromSkillsDir(addDirPaths[])  — --add-dir 指定的额外目录
  │
  ├─ [Legacy 兼容]
  │   └─ loadSkillsFromCommandsDir(cwd)          — .claude/commands/ (已废弃)
  │
  ├─ [去重]
  │   └─ realpath() 解析符号链接 → 相同物理文件只加载一次
  │       先加载的来源优先
  │
  ├─ [条件 Skill 分离]
  │   ├─ 无条件 Skills → 直接返回
  │   └─ 有 paths 字段的 Skills → 存入 conditionalSkills Map
  │       通过 ignore 库 (gitignore 风格匹配) 按需激活
  │
  └─ 返回 Command[] + 注册条件 Skills 和动态发现钩子
```

### 3.3 单文件解析流程

```
读取 SKILL.md
  → parseFrontmatter(content)           — 提取 YAML frontmatter
  → parseSkillFrontmatterFields(fm)     — 解析各字段
  → createSkillCommand(parsed, source)  — 创建 Command 对象
```

`createSkillCommand()` 返回的 `Command` 包含关键的 `getPromptForCommand(args, context)` 函数，该函数在调用时:

1. 替换 `${ARGUMENT}` 占位符为实际参数
2. 替换 `${CLAUDE_SKILL_DIR}` 为 Skill 目录路径
3. 替换 `${CLAUDE_SESSION_ID}` 为当前会话 ID
4. 执行 `` !`shell command` `` 内联命令并替换结果 (MCP Skills 除外)
5. 返回 `ContentBlockParam[]`

### 3.4 动态发现 (运行时)

当文件操作触及新目录时，系统会动态发现嵌套的 Skills:

```
discoverSkillDirsForPaths(touchedFiles)
  ├─ 从被操作文件的父目录开始
  ├─ 向上遍历，直到 cwd (cwd 的 Skills 已在启动时加载)
  ├─ 查找 ${currentDir}/.claude/skills/
  ├─ 跳过已检查路径和 gitignored 目录
  └─ 发现新 Skill → addSkillDirectories() → 发出 skillsLoaded 信号
```

### 3.5 条件激活

Skill 可以声明 `paths` 字段，仅在操作匹配路径时激活:

```yaml
paths:
  - "src/components/**"
  - "*.test.ts"
```

- 使用 `ignore` 库 (gitignore 风格模式匹配)
- 初始存储在 `conditionalSkills` Map 中
- 文件操作触发 `activateConditionalSkillsForPaths()` 检查
- 匹配后从 `conditionalSkills` 移入 `dynamicSkills`，正式可用

### 3.6 文件监听与热重载

**文件**: `src/utils/skills/skillChangeDetector.ts`

```
chokidar 监听 .claude/skills/ 和 .claude/commands/ 目录
  → 防抖 300ms (防止级联重载)
  → 稳定阈值 1000ms (等待文件写入完成)
  → 变更时:
      ├─ clearSkillCaches()     — 清除 memoization 缓存
      ├─ clearCommandsCache()   — 清除命令缓存
      ├─ 重置已发送 Skill 列表追踪
      ├─ 运行配置变更 Hooks
      └─ 发出 skillsChanged 信号 → UI 更新
```

---

## 四、Skill 的注册与聚合

### 4.1 Command 统一注册

**文件**: `src/commands.ts`

所有 Skill 最终统一为 `Command` 对象，通过 `getCommands(cwd)` 聚合:

```
getCommands(cwd)
  │
  ├─ loadAllCommands(cwd)        [memoized]
  │   聚合顺序 (先加载的优先):
  │   ├─ 1. bundledSkills        — 内置 Skills
  │   ├─ 2. builtinPluginSkills  — 内置插件的 Skills
  │   ├─ 3. skillDirCommands     — 文件系统 Skills
  │   ├─ 4. workflowCommands     — 工作流
  │   ├─ 5. pluginCommands       — 插件命令
  │   ├─ 6. pluginSkills         — 插件 Skills
  │   └─ 7. COMMANDS()           — 内置命令 (非 Skill)
  │
  ├─ meetsAvailabilityRequirement() 过滤  — 认证门控
  ├─ isCommandEnabled() 过滤              — Feature Flag 门控
  └─ 插入 dynamicSkills                   — 运行时发现的 Skills
```

### 4.2 两种关键过滤视图

```typescript
// 模型可调用的 Skills (SkillTool 使用)
getSkillToolCommands():
  filter: type === 'prompt'
       && !disableModelInvocation
       && source !== 'builtin'

// 用户可见的斜杠命令 Skills
getSlashCommandToolSkills():
  filter: type === 'prompt'
       && source !== 'builtin'
       && (hasUserSpecifiedDescription || whenToUse)
       && loadedFrom in ['skills', 'plugin', 'bundled', ...]
```

### 4.3 策略限制

| 模式 | 行为 |
|------|------|
| Bare Mode | 跳过自动发现，仅加载 `--add-dir` 路径的 Skills |
| Plugin-Only Policy | `isRestrictedToPluginOnly('skills')` 阻止非插件 Skills |
| Managed Policy | 策略管理的 Skills 优先级最高 |
| CLAUDE_CODE_DISABLE_POLICY_SKILLS | 禁用策略管理的 Skills |

---

## 五、Skill 如何融入工作流

### 5.1 模型感知：System Prompt 中的 Skill 列表

模型并不直接"看到" Skill 内容。系统通过两个渠道让模型知道可用的 Skills:

#### 渠道一：系统提示中的指令

**文件**: `src/constants/prompts.ts`

系统提示包含一段动态生成的指令:

```
/<skill-name> (e.g., /commit) is shorthand for users to invoke a user-invocable skill.
When executed, the skill gets expanded to a full prompt. Use the Skill tool to execute them.
IMPORTANT: Only use Skill for skills listed in its user-invocable skills section
```

#### 渠道二：system-reminder 附件中的 Skill 列表

**文件**: `src/utils/attachments.ts` → `getSkillListingAttachments()`

每个 Turn 的附件中包含可用 Skills 列表:

```xml
<system-reminder>
The following skills are available for use with the Skill tool:

- commit: Create a git commit with generated message
- review-pr: Code review a pull request
- loop: Run a prompt or slash command on a recurring interval
- update-config: Configure settings.json, hooks, permissions
...
</system-reminder>
```

**列表生成逻辑**:

```
getSkillListingAttachments(agentId)
  ├─ 获取所有 Skills: getSkillToolCommands() + MCP Skills
  ├─ 追踪已发送 Skills (per Agent): sentSkillNames Map
  ├─ 初始 Turn: 发送全部 Skills, isInitial = true
  ├─ 后续 Turn: 仅发送新增 Skills (如动态发现的)
  ├─ 预算控制: formatCommandsWithinBudget()
  │   ├─ 上下文窗口的 1% 用于 Skill 列表
  │   ├─ 每条描述最多 250 字符
  │   ├─ 内置 Skills 永不截断
  │   └─ 超出预算时截断插件/用户 Skills 描述
  └─ 会话恢复时: suppressNextSkillListing() 防止重复注入
```

### 5.2 两种调用路径

#### 路径一：用户直接调用 (斜杠命令)

```
用户输入 "/commit -m 'fix bug'"
  → processSlashCommand()
  → parseSlashCommand() → { commandName: 'commit', args: "-m 'fix bug'" }
  → findCommand('commit', commands)
  → 命令类型检查: type === 'prompt' → 作为 Skill 处理
  → getPromptForCommand(args, context) → 加载 Skill 内容
  → 创建 isMeta UserMessage 注入对话
  → 模型接收 Skill 指令，按其引导执行
```

#### 路径二：模型自主调用 (SkillTool)

```
模型在推理中决定需要使用某个 Skill
  → 输出 tool_use: { name: "Skill", input: { skill: "commit", args: "-m 'fix bug'" } }
  → SkillTool.validateInput() → 查找命令、验证可调用性
  → SkillTool.checkPermissions() → 权限检查
  → SkillTool.call() → 执行 Skill
  → 根据 context 字段走 inline 或 fork 路径
  → 返回 tool_result 给模型
```

### 5.3 Skill 内容注入机制

无论哪种调用路径，Skill 内容最终都通过**消息注入**进入对话:

```
processPromptSlashCommand()
  ├─ getPromptForCommand(args, context) → 获取 Skill 内容
  ├─ registerSkillHooks() → 注册 Skill 定义的 Hooks (如果有)
  ├─ addInvokedSkill() → 记录已调用 Skill (用于压缩恢复)
  ├─ 构建消息:
  │   ├─ UserMessage (元数据: 命令名, 来源)
  │   ├─ UserMessage (isMeta: true, 内容: Skill 正文) ← 核心注入
  │   ├─ AttachmentMessages (文件变更等)
  │   └─ AttachmentMessage (command_permissions: 允许的工具列表)
  └─ 返回 { messages, shouldQuery: true, allowedTools, contextModifier }
```

`isMeta: true` 标记确保 Skill 内容被模型视为系统指令而非用户对话。

### 5.4 ContextModifier：Skill 对后续执行的影响

Skill 调用返回的 `contextModifier` 函数会修改后续执行上下文:

```typescript
contextModifier = (ctx) => {
  // 1. 添加 Skill 声明的工具到白名单
  if (allowedTools) {
    ctx.alwaysAllowRules.command.push(...allowedTools)
  }
  // 2. 覆盖模型 (如果 Skill 指定了)
  if (model) {
    ctx.mainLoopModel = resolvedModel
  }
  // 3. 覆盖思考深度 (如果 Skill 指定了)
  if (effort) {
    ctx.effortValue = effort
  }
  return ctx
}
```

### 5.5 Skill 在上下文压缩中的存活

Skill 内容需要在 auto-compact 压缩后仍然可用:

```
调用 Skill 时:
  addInvokedSkill(skillName, skillPath, content, agentId)
  → 存入 STATE.invokedSkills Map (key: agentId:skillName)

压缩发生时:
  createSkillAttachmentIfNeeded(agentId)
  → 从 invokedSkills 取出该 Agent 的所有已调用 Skills
  → 创建 invoked_skills 附件 (按预算截断)
  → 压缩后通过附件重新注入，确保 Skill 指令不丢失
```

---

## 六、Skill 的执行流水线

### 6.1 SkillTool 完整执行路径

**文件**: `src/tools/SkillTool/SkillTool.ts`

```
SkillTool.call(input, toolUseContext)
  │
  ├─ [1. 命令查找]
  │   getAllCommands() → 合并本地 + MCP Skills
  │   findCommand(skillName, commands)
  │   找不到 / 不是 prompt 类型 / disableModelInvocation → 报错
  │
  ├─ [2. 分支: Fork 还是 Inline?]
  │
  │   ┌─ command.context === 'fork' ─────────────────────────┐
  │   │  [Fork 路径]                                         │
  │   │  executeForkedSkill()                                │
  │   │    ├─ prepareForkedCommandContext() → 隔离上下文      │
  │   │    ├─ getPromptForCommand(args) → 加载内容           │
  │   │    ├─ runAgent() → 启动子 Agent                     │
  │   │    ├─ 收集结果文本                                    │
  │   │    └─ 返回 { status: 'forked', agentId, result }    │
  │   └─────────────────────────────────────────────────────┘
  │
  │   ┌─ command.context !== 'fork' (默认 inline) ──────────┐
  │   │  [Inline 路径]                                       │
  │   │  processPromptSlashCommand()                         │
  │   │    ├─ getPromptForCommand(args) → 加载内容           │
  │   │    ├─ registerSkillHooks() → 注册 Hooks              │
  │   │    ├─ addInvokedSkill() → 记录调用                   │
  │   │    ├─ 构建 isMeta UserMessages                      │
  │   │    └─ 返回 { newMessages, contextModifier }         │
  │   │                                                      │
  │   │  SkillTool 包装结果:                                  │
  │   │    ├─ contextModifier: 链式修改 (工具/模型/深度)      │
  │   │    └─ 返回 { status: 'inline', allowedTools, model } │
  │   └─────────────────────────────────────────────────────┘
  │
  ├─ [3. 遥测]
  │   logEvent('tengu_slash_command_forked')
  │   recordSkillUsage(skillName) → 更新使用频率分数
  │
  └─ [4. 返回 ToolResult]
```

### 6.2 权限检查

```
SkillTool.checkPermissions(input, context)
  ├─ 检查 deny 规则 → 如有匹配直接拒绝
  ├─ 远程规范 Skill (_canonical_*) → 自动允许 (实验性, 内部)
  ├─ 检查 allow 规则 → 如有匹配直接允许
  ├─ 安全属性检查 → 仅声明安全属性的 Skill 自动允许
  └─ 否则 → 询问用户，建议添加永久许可规则
```

### 6.3 Skill Hooks 注册

**文件**: `src/utils/hooks/registerSkillHooks.ts`

当 Skill 定义了 `hooks` 字段时:

```
registerSkillHooks(setAppState, sessionId, hooks, skillName, skillRoot)
  ├─ 遍历 HOOK_EVENTS (PreToolUse, PostToolUse, Stop 等)
  ├─ 对每个事件的 hook 条目:
  │   ├─ addSessionHook() 注册为会话级 Hook
  │   ├─ 设置 CLAUDE_PLUGIN_ROOT 环境变量 (指向 skillRoot)
  │   └─ once: true 的 Hook 在首次成功执行后自动移除
  └─ Hooks 在会话期间持续生效
```

---

## 七、Skill 的生命周期管理

### 7.1 完整生命周期

```
[创建]
  用户编写 .claude/skills/my-skill/SKILL.md
  或使用 /skillify 从会话捕获
      ↓
[发现]
  启动时文件系统扫描 / 运行时动态发现 / MCP 服务器提供
      ↓
[解析]
  parseFrontmatter() → parseSkillFrontmatterFields() → createSkillCommand()
      ↓
[注册]
  getCommands() 聚合 → 进入 Command 注册表
      ↓
[展示]
  system-reminder 附件 → 模型感知可用 Skills 列表
      ↓
[调用]
  用户 /skill-name 或 模型 SkillTool 调用
      ↓
[加载]
  getPromptForCommand() 动态生成内容 (变量替换、Shell 执行)
      ↓
[注入]
  isMeta UserMessage 注入对话 + contextModifier 修改执行上下文
      ↓
[执行]
  模型按 Skill 指令引导执行任务 (使用声明的工具)
      ↓
[存活]
  invokedSkills 记录 → 上下文压缩时通过附件恢复
      ↓
[追踪]
  使用频率指数衰减 (7 天半衰期) → 优化推荐排序
      ↓
[更新]
  文件监听 → 变更检测 → 缓存失效 → 热重载
```

### 7.2 缓存策略

| 缓存点 | 机制 | 失效条件 |
|--------|------|---------|
| `getSkillDirCommands()` | memoize by cwd | `clearSkillCaches()` |
| `loadAllCommands()` | memoize by cwd | `clearCommandsCache()` |
| `getSkillToolCommands()` | memoize by cwd | `clearCommandsCache()` |
| `getSlashCommandToolSkills()` | memoize by cwd | `clearCommandsCache()` |
| 已发送 Skill 列表 | `sentSkillNames` Map per Agent | 文件变更/新 Agent |
| 内置 Skill 解压文件 | 首次调用后 per-process 缓存 | 进程重启 |

**失效触发**:
- 文件系统变更 (chokidar 监听，300ms 防抖)
- GrowthBook Feature Flag 刷新
- 手动 `/reload-plugins`

### 7.3 使用频率追踪

**文件**: `src/utils/suggestions/skillUsageTracking.ts`

```
recordSkillUsage(skillName)
  → 记录使用时间戳
  → 存储在全局配置的 skillUsage 字段
  → 60s 防抖写入

getSkillUsageScore(skillName)
  → 指数衰减: 7 天半衰期
  → 越近期/频繁使用 → 分数越高
  → 用于推荐排序和列表优先级
```

### 7.4 Skill 创建 (Skillify)

**文件**: `src/skills/bundled/skillify.ts`

`/skillify` 命令引导用户将当前会话经验捕获为可复用 Skill:

```
/skillify 流程:
  ├─ 分析会话记忆 + 用户消息
  ├─ 4 轮交互式访谈 (通过 AskUserQuestion):
  │   ├─ 第 1 轮: 确认 Skill 名称、描述、目标
  │   ├─ 第 2 轮: 高层步骤、参数、执行上下文
  │   ├─ 第 3 轮: 各步骤细节 (产物、成功标准、执行方式)
  │   └─ 第 4 轮: 触发短语、注意事项
  ├─ 生成 SKILL.md (frontmatter + 结构化正文)
  └─ 保存到用户选择的位置 (项目级或个人级)
```

---

## 八、设计哲学总结

### 8.1 Skill 即提示词 (Skill as Prompt)

Claude Code 的 Skill 系统采用了一个极简而强大的核心抽象: **Skill 本质上就是一段结构化的提示词**。

它不是传统意义上的"插件"或"脚本"——Skill 不包含可执行代码，不定义 API，不操作数据结构。它只是一段 Markdown 文档，通过 `isMeta: true` 注入对话后，引导模型按特定方式行动。这意味着:

- **零运行时开销**: Skill 不引入新的运行时概念
- **创建门槛极低**: 写一个 Markdown 文件就是创建一个 Skill
- **能力与模型对齐**: Skill 能做什么完全取决于模型能理解和执行什么
- **天然可扩展**: 新能力 = 新的 Markdown 文件，无需编译或部署

### 8.2 统一抽象 (Command as Universal Interface)

Skill 系统最精妙的设计之一是将所有 Skill——无论来源、格式、复杂度——统一为 `Command` 对象:

```
内置 Skill    ─┐
文件 Skill    ─┤
插件 Skill    ─┼─→  Command { type: 'prompt', getPromptForCommand() }
MCP Skill     ─┤
动态 Skill    ─┘
```

这种统一抽象意味着:
- **单一查找路径**: `findCommand()` 不关心 Skill 来源
- **一致的执行流**: 所有 Skill 走相同的注入→执行管线
- **透明的优先级**: 聚合顺序决定冲突解决
- **统一的权限模型**: 同一套 allow/deny 规则适用于所有 Skill

### 8.3 懒加载与按需激活

Skill 系统采用**两阶段加载**策略:

- **注册阶段** (启动时): 仅读取 frontmatter 元数据 (name, description, whenToUse)。元数据体积小，用于列表展示和搜索匹配。
- **执行阶段** (调用时): 才通过 `getPromptForCommand()` 加载完整 Skill 正文，执行变量替换和 Shell 命令。

大型内容 (如 claudeApi 的 247KB 文档) 通过动态 import 实现更深层的懒加载。条件 Skills (`paths` 字段) 更进一步：即使元数据已加载，也直到文件操作匹配路径时才激活。

### 8.4 双入口对称设计

Skill 同时支持两种等价的调用方式:

| | 用户调用 | 模型调用 |
|---|---|---|
| **触发方式** | `/skill-name args` | `Skill tool: { skill: "name", args }` |
| **解析路径** | processSlashCommand() | SkillTool.call() |
| **权限检查** | 命令类型检查 | checkPermissions() |
| **最终执行** | 相同的 processPromptSlashCommand() | 相同的 processPromptSlashCommand() |

两条路径最终汇合到同一个执行函数，确保行为一致性。`disableModelInvocation` 字段可以限制 Skill 仅由用户调用 (如敏感操作)，实现精细化的访问控制。

### 8.5 上下文感知与隔离执行

Skill 系统通过 `context` 字段提供两种执行模式:

- **Inline** (默认): Skill 内容直接注入当前对话，模型在完整上下文中执行。适合需要感知对话历史的轻量任务。
- **Fork**: 启动独立子 Agent，拥有隔离的 Token 预算和消息历史。适合复杂任务 (如 `simplify` 启动 3 个并行审查 Agent)，避免污染主对话上下文。

`contextModifier` 机制允许 Skill 在不修改全局状态的情况下，临时改变后续执行的工具白名单、模型选择和思考深度。

### 8.6 声明式能力边界

Skill 通过 frontmatter 声明自己的能力边界，而非在执行时自由发挥:

```yaml
allowed-tools: [Read, Grep, Bash(npm:*)]  # 只能用这些工具
model: "sonnet"                            # 用这个模型
effort: "high"                             # 这个思考深度
paths: ["src/tests/**"]                    # 只在这些路径激活
```

这是一种**最小权限原则**的声明式实现: Skill 的作者提前声明需要什么，运行时严格执行。这既降低了 Skill 的风险面，也让用户能在授权前清楚了解 Skill 的能力范围。

### 8.7 渐进式复杂度

Skill 系统的设计支持从极简到复杂的渐进式使用:

| 层级 | 复杂度 | 示例 |
|------|--------|------|
| **Level 0** | 一个纯文本 SKILL.md | 简单的指令提示 |
| **Level 1** | + frontmatter 元数据 | 声明工具、模型、描述 |
| **Level 2** | + 变量替换 | `${ARGUMENT}`, `${CLAUDE_SKILL_DIR}` |
| **Level 3** | + 内联 Shell | `` !`git status` `` 动态内容 |
| **Level 4** | + 条件激活 | `paths` 字段按路径激活 |
| **Level 5** | + Hooks 自动化 | PreToolUse/PostToolUse 钩子 |
| **Level 6** | + Fork 隔离执行 | 子 Agent 并行处理 |
| **Level 7** | + 附带文件 | `files` 字段解压参考资料 |

用户可以从最简单的形式开始，随着需求增长逐步引入更多特性，无需一次性理解整个系统。

### 8.8 经验的可复用化

`/skillify` 命令体现了一个核心理念: **将一次性的问题解决经验转化为可复用的组织知识**。

```
一次性会话经验 → /skillify 捕获 → SKILL.md → 团队共享 → 组织级复用
```

这形成了一个正向飞轮:
1. 工程师在 Claude Code 中解决问题
2. 将成功的模式通过 `/skillify` 提取为 Skill
3. Skill 存入项目 `.claude/skills/` (随代码版本控制)
4. 团队其他成员自动获得该 Skill
5. Skill 在使用中被改进 (文件监听热重载)

### 8.9 总结

Claude Code 的 Skill 系统本质上是一个**提示词管理与分发框架**，它将软件工程中插件系统的理念 (发现、注册、权限、生命周期) 应用于提示词管理，同时保持了提示词的天然优势 (低门槛、灵活性、与模型能力对齐)。

它的设计可以用三个关键词概括:

- **Markdown-native**: 以 Markdown 为一等公民，frontmatter 为元数据，正文为指令
- **Command-unified**: 所有来源统一为 Command 对象，共享基础设施
- **Context-injected**: 通过消息注入而非代码执行，Skill 能力 = 模型能力
