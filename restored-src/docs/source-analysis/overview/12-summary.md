# 架构亮点总结

## 核心架构特征

### 1. 企业级权限系统

- **三模式权限控制**: default (询问) / auto (自动) / bypass (绕过)
- **策略引擎**: allow/deny/ask 规则，支持多层级来源
- **远程 MDM 管理**: 企业可远程下发权限策略
- **审计轨迹**: 所有权限决策记录可追溯

### 2. 自定义终端渲染引擎

- 基于 **React Reconciler** 的自定义 Ink 框架
- **Yoga (Flexbox)** 布局引擎
- **60 FPS** 帧率目标
- 完整的终端 I/O 管理 (ANSI, CSI, Raw Mode)
- 支持 Vim 模式

### 3. 可扩展工具体系

- **60+ 内置工具**: 文件操作、Shell 执行、网络访问、Agent 管理等
- **MCP 代理**: 通过 Model Context Protocol 连接外部工具服务器
- **第三方插件**: 插件加载器、版本管理、自动发现
- **19 内置技能**: 从 batch 到 verify 的完整开发辅助

### 4. 多 Agent 协调

- **7 种任务类型**: local_bash, local_agent, remote_agent 等
- **协调器模式**: 多 Agent 编排、Scratchpad、智能分配
- **Bridge 系统**: 本地 ↔ 远程 ↔ claude.ai 的实时同步
- **团队协作**: Agent 间消息传递与协同工作

### 5. 多 Provider 支持

- **Anthropic Direct**: `@anthropic-ai/sdk`
- **Google Vertex AI**: `@anthropic-ai/vertex-sdk`
- **AWS Bedrock**: `@anthropic-ai/bedrock-sdk`
- **Anthropic Foundry**: `@anthropic-ai/foundry-sdk`

### 6. 会话持久化与恢复

- 完整的会话存储 (`.claude/sessions/`)
- 断点续传 (resume)
- 历史回溯
- 会话费用跟踪与恢复

### 7. Prompt 缓存优化

- Token 使用量估算
- 自动压缩 (auto-compact, reactive, snip, microcompact)
- 上下文窗口管理
- 缓存命中率追踪

### 8. IDE 深度集成

- **Bridge 系统**: Unix Domain Socket 通信
- **VS Code 扩展**: 编辑器内 Claude Code
- **JetBrains 插件**: IntelliJ 系列 IDE 支持
- **Desktop App**: 独立桌面应用 (Mac/Windows)
- **MCP 服务器模式**: 其他工具可调用 Claude Code

## 代码规模统计

| 维度 | 数值 |
|------|------|
| **TypeScript/TSX 文件** | 1,902 个 |
| **工具** | 45+ 目录, 184 文件 |
| **命令** | 66+, 189 文件 |
| **UI 组件** | 389 个 |
| **Hooks** | 104 个 |
| **服务** | 200+ 文件, 38 目录 |
| **工具函数** | 290+ 文件 |
| **npm 依赖** | 199 个 |
| **最大文件** | REPL.tsx (868KB), main.tsx (803KB) |

## 设计模式

| 模式 | 应用场景 |
|------|---------|
| **Zustand Store** | 全局状态管理 |
| **React Provider** | 状态注入与订阅 |
| **Feature Flags** | 编译时 (bun:bundle) + 运行时 (GrowthBook) |
| **懒加载** | 重型模块按需加载 |
| **Memoization** | 上下文缓存、系统信息缓存 |
| **幂等迁移** | 配置/数据 schema 演进 |
| **规则引擎** | 权限控制 |
| **事件驱动** | Hook 系统、通知、消息传递 |
| **插件架构** | MCP 服务器、插件、技能 |

## 技术栈总结

```
┌─────────────────────────────────────────────┐
│              Claude Code CLI                 │
├─────────────────────────────────────────────┤
│  UI: React + Custom Ink + Yoga Layout       │
│  State: Zustand + React Provider            │
│  Query: QueryEngine + Streaming API         │
├─────────────────────────────────────────────┤
│  Tools: 60+ built-in + MCP proxy            │
│  Commands: 66+ slash commands               │
│  Skills: 19 bundled + extensible            │
│  Plugins: dynamic loading + versioning      │
├─────────────────────────────────────────────┤
│  Auth: OAuth + Keychain + Secure Storage    │
│  Perms: 3-mode + policy engine + MDM        │
│  Cost: token tracking + session persistence │
├─────────────────────────────────────────────┤
│  Multi-Agent: 7 task types + coordinator    │
│  Bridge: UDS + WebSocket + remote daemon    │
│  IDE: VS Code + JetBrains + Desktop App     │
├─────────────────────────────────────────────┤
│  Providers: Anthropic | Vertex | Bedrock    │
│  Native: audio | image | keyboard | URL     │
│  Build: Bun bundle + feature flags          │
└─────────────────────────────────────────────┘
```
