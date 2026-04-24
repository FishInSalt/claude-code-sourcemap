# Claude Code v2.1.88 源码分析报告 — 项目概览

## 项目信息

| 属性 | 值 |
|------|-----|
| **包名** | `@anthropic-ai/claude-code` |
| **版本** | 2.1.88 |
| **来源** | 从 sourcemap 还原的源码 |
| **语言** | TypeScript / TSX |
| **源码文件数** | 1,902 个 (`src/`) |
| **运行环境** | Node.js 18+, ES Modules |
| **UI 框架** | 自定义 Ink (React Terminal Rendering) |

## 简介

这是 Anthropic 官方的 CLI 工具 -- Claude Code 的完整源码，包含终端 UI、工具系统、MCP 集成、多 Agent 协调、权限控制、语音输入等企业级功能。

## 目录结构

```
restored-src/
├── src/                # 主源码 (55 个子目录, 1902 个文件)
│   ├── entrypoints/    # 入口文件 (cli.tsx, init.ts, mcp.ts)
│   ├── main.tsx        # 主协调器 (~4683 行)
│   ├── setup.ts        # 初始化逻辑
│   ├── state/          # 状态管理 (Zustand 模式)
│   ├── bootstrap/      # 启动状态 (state.ts ~1758 行)
│   ├── QueryEngine.ts  # 查询引擎 (46KB)
│   ├── query.ts        # 会话查询 (68KB)
│   ├── Tool.ts         # 工具接口定义 (29KB)
│   ├── tools.ts        # 工具注册 (17KB)
│   ├── tools/          # 45+ 工具实现 (184 文件)
│   ├── commands.ts     # 命令注册 (25KB)
│   ├── commands/       # 66+ 斜杠命令 (189 文件)
│   ├── components/     # UI 组件 (389 文件)
│   ├── ink/            # 自定义终端渲染引擎 (96 文件)
│   ├── hooks/          # React Hooks (104 文件)
│   ├── services/       # 服务层 (200+ 文件)
│   ├── plugins/        # 插件系统
│   ├── skills/         # 技能系统 (19 内置技能)
│   ├── tasks/          # 任务系统 (7 种类型)
│   ├── bridge/         # IDE 集成 (33 文件)
│   ├── remote/         # 远程会话
│   ├── server/         # 直连会话
│   ├── coordinator/    # 多 Agent 协调
│   ├── context/        # 上下文管理
│   ├── constants/      # 常量定义
│   ├── schemas/        # 数据模式
│   ├── types/          # 类型定义
│   ├── migrations/     # 数据迁移 (11 个)
│   ├── utils/          # 工具函数 (290+ 文件)
│   ├── vim/            # Vim 模式 (8 文件)
│   ├── voice/          # 语音支持
│   └── ...
├── vendor/             # 原生组件源码 (4 个模块)
│   ├── audio-capture-src/
│   ├── image-processor-src/
│   ├── modifiers-napi-src/
│   └── url-handler-src/
└── node_modules/       # 199 个 npm 依赖
```

## 文档索引

### overview/ — 模块概览

各子系统的结构、组成和关键文件速查。

| 文档 | 内容 |
|------|------|
| [01-architecture.md](overview/01-architecture.md) | 核心架构与启动流程 |
| [02-tool-system.md](overview/02-tool-system.md) | 工具系统 |
| [03-command-system.md](overview/03-command-system.md) | 命令系统 |
| [04-ui-layer.md](overview/04-ui-layer.md) | UI 层与渲染引擎 |
| [05-plugin-skill-system.md](overview/05-plugin-skill-system.md) | 插件与技能系统 (概览，详见 deep-dive) |
| [06-mcp-integration.md](overview/06-mcp-integration.md) | MCP 集成 |
| [07-multi-agent.md](overview/07-multi-agent.md) | 多 Agent 系统 |
| [08-permission-security.md](overview/08-permission-security.md) | 权限与安全 |
| [09-services.md](overview/09-services.md) | 服务层 |
| [10-native-components.md](overview/10-native-components.md) | 原生组件 |
| [11-dependencies.md](overview/11-dependencies.md) | 依赖关系与构建 |
| [12-summary.md](overview/12-summary.md) | 架构亮点总结 |

### deep-dive/ — 专题深度分析

对特定子系统的完整代码路径追踪与设计分析。

| 文档 | 内容 |
|------|------|
| [execution-flow.md](deep-dive/execution-flow.md) | 端到端执行流程 (启动 → 输入 → API → 工具 → 渲染) |
| [skill-system.md](deep-dive/skill-system.md) | Skill 系统 (发现/加载/注册/执行/设计哲学) |
| [prompt-system.md](deep-dive/prompt-system.md) | Prompt 系统 (分层架构/组装流水线/缓存策略/条件变体/安全指令) |
| [context-engineering.md](deep-dive/context-engineering.md) | Context Engineering (分层模型/附件/压缩/记忆/多 Agent 隔离/缓存保护) |
| [memory-engineering.md](deep-dive/memory-engineering.md) | Memory Engineering (7 子系统/4 类型/提取/整固/同步/缓存稳定性/安全) |
