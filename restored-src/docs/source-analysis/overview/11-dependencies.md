# 依赖关系与构建

## 关键依赖

### API SDK

| 包名 | 说明 |
|------|------|
| `@anthropic-ai/sdk` | Claude API 客户端 (139 处 import) |
| `@anthropic-ai/vertex-sdk` | Google Vertex AI 集成 |
| `@anthropic-ai/bedrock-sdk` | AWS Bedrock 集成 |
| `@anthropic-ai/foundry-sdk` | Anthropic Foundry |
| `@anthropic-ai/sandbox-runtime` | 沙箱执行环境 |
| `@anthropic-ai/mcpb` | MCP 服务器工具 |

### UI 渲染

| 包名 | 说明 |
|------|------|
| `react` | React 核心 |
| `react-reconciler` | React 自定义渲染器 (Ink 底层) |

### 协议与数据

| 包名 | 说明 |
|------|------|
| `@modelcontextprotocol/sdk` | Model Context Protocol SDK |
| `protobufjs` | Protocol Buffers |
| `zod` (v4) | 运行时 Schema 验证 (Tool 定义) |
| `ajv` | JSON Schema 验证 |
| `axios` | HTTP 客户端 |

### CLI 与终端

| 包名 | 说明 |
|------|------|
| `commander` | CLI 参数解析 |
| `@inquirer` | 交互式提示 |
| `chalk` | 终端彩色输出 |
| `strip-ansi` | ANSI 编码移除 |

### 可观测性

| 包名 | 说明 |
|------|------|
| `@opentelemetry` | OpenTelemetry (tracer, metrics, logs) |

### 工具类

| 包名 | 说明 |
|------|------|
| `lodash-es` | 工具函数 (memoize, last 等) |
| `chokidar` | 文件监听 |
| `sharp` | 图像处理 (可选 fallback) |

### 总计

- **npm 包数**: 199 个
- **核心 SDK import**: `@anthropic-ai/sdk` 被 139 处代码引用

## 构建系统

### Bun 构建

- 使用 `feature()` from `bun:bundle` 进行**死代码消除**
- 编译时确定 feature flag，未启用的代码完全移除
- 输出优化后的单文件 bundle

### Feature Flags (编译时)

| Flag | 说明 |
|------|------|
| `COORDINATOR_MODE` | 多 Agent 协调器 |
| `KAIROS` | 助手模式 |
| `VOICE_MODE` | 语音输入/输出 |
| 其他内部 flag | 仅限 Anthropic 内部使用 |

### Feature Flags (运行时)

- **GrowthBook**: 运行时 feature gate 管理
- 基于用户/组织动态启用功能
- A/B 测试支持

### 条件编译

```typescript
// 编译时 feature flag
if (feature("COORDINATOR_MODE")) {
  // 仅在启用时包含
  import("./coordinator/coordinatorMode");
}
```

### 懒加载

- 重型模块动态 import (React, MCP, Voice, Coordinator)
- 原生模块懒加载 + 缓存
- 插件/技能按需加载

## 多 Provider 支持

Claude Code 支持多个 AI 模型提供商：

| Provider | SDK |
|----------|-----|
| **Anthropic Direct** | `@anthropic-ai/sdk` |
| **Google Vertex AI** | `@anthropic-ai/vertex-sdk` |
| **AWS Bedrock** | `@anthropic-ai/bedrock-sdk` |
| **Anthropic Foundry** | `@anthropic-ai/foundry-sdk` |

## 状态持久化

### 存储位置

| 数据 | 位置 |
|------|------|
| 全局设置 | `~/.claude/settings.json` |
| 项目设置 | `.claude/settings.json` |
| 会话数据 | `.claude/sessions/` |
| 记忆数据 | `.claude/memory/` |
| 插件数据 | `.claude/plugins/` |

### 持久化模式

- 项目配置：JSON 文件读写
- 会话存储：序列化到 `.claude/sessions/`
- 迁移机制：启动时运行迁移函数
- 会话恢复：支持断点续传
