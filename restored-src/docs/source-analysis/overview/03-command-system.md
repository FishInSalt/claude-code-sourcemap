# 命令系统

## 框架

- **文件**: `src/commands.ts` (25KB)
- **命令数量**: 66+ 个斜杠命令
- **文件总数**: 189 个 (含实现文件)
- **Feature-gated**: 多个命令受 proactive, kairos, daemon, bridge 等 feature flag 控制

## 命令处理流程

```
用户输入 "/" + 命令名
  → 消息队列解析
  → executeCommand() 匹配命令
  → 命令 handler 执行
  → 工具/状态更新
  → UI 刷新
```

## 命令分类

### 编辑器/IDE 命令 (30+)

| 命令 | 说明 |
|------|------|
| `/ide` | IDE 集成管理 |
| `/config` | 配置管理 |
| `/keybindings` | 快捷键设置 |
| `/theme` | 主题切换 |
| `/settings` | 设置管理 |

### Git/VCS 命令 (15+)

| 命令 | 说明 |
|------|------|
| `/commit` | Git 提交 |
| `/commit-push-pr` | 提交、推送并创建 PR |
| `/review` | 代码审查 |
| `/branch` | 分支管理 |
| `/teleport` | 分支传送 |

### 工作区命令 (20+)

| 命令 | 说明 |
|------|------|
| `/tasks` | 任务管理 |
| `/session` | 会话管理 |
| `/resume` | 恢复会话 |
| `/plans` | 计划管理 |
| `/memory` | 记忆管理 |

### MCP/插件命令 (8+)

| 命令 | 说明 |
|------|------|
| `/mcp` | MCP 服务器管理 |
| `/plugin` | 插件管理 |
| `/skills` | 技能管理 |

### 协作命令 (5+)

| 命令 | 说明 |
|------|------|
| `/agents` | Agent 管理 |
| `/assistant` | 助手模式 (Kairos, feature-gated) |
| `/buddy` | 伙伴模式 (feature-gated) |

### 工具命令 (25+)

| 命令 | 说明 |
|------|------|
| `/help` | 帮助信息 |
| `/clear` | 清屏 |
| `/status` | 状态查看 |
| `/cost` | 费用查看 |
| `/doctor` | 诊断检查 |
| `/version` | 版本信息 |

### 高级命令 (15+)

| 命令 | 说明 |
|------|------|
| `/compact` | 手动压缩对话 |
| `/context` | 上下文查看 |
| `/brief` | 简要模式 |
| `/thinkback` | 思考回溯 |
| `/workflows` | 工作流管理 |
| `/share` | 分享会话 |
| `/diff` | 查看差异 |

## 命令模式

每个命令是一个独立模块，遵循 init/handler 模式：

```typescript
// 典型命令结构
{
  name: "command-name",
  description: "命令描述",
  isEnabled: () => boolean,       // 是否启用 (feature flag)
  handler: async (args, context) => {
    // 命令逻辑
  }
}
```
