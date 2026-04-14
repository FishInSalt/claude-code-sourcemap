# 服务层

## 概览

- **目录数**: 38 个
- **文件数**: 200+
- **位置**: `src/services/`

## 核心服务

### API 服务 (22 个文件)

| 模块 | 说明 |
|------|------|
| Claude API 客户端 | 与 Claude API 通信 |
| 错误分类 | API 错误分类与处理 |
| 重试逻辑 | 自动重试策略 |
| 文件上传 | 文件上传到 API |
| Bootstrap 数据 | 启动数据获取 |
| Token 估算 | 消息 Token 数估算 |

### 分析服务 (11 个文件)

| 模块 | 说明 |
|------|------|
| GrowthBook | Feature Flag 管理 |
| 事件日志 | 分析事件记录 |
| 诊断追踪 | 诊断数据追踪 |
| 费用追踪 | 使用费用统计 |

### MCP 服务 (25 个文件)

详见 [06-mcp-integration.md](./06-mcp-integration.md)

### 认证服务

| 模块 | 说明 |
|------|------|
| `oauth/` | OAuth 认证流程 |
| `secureStorage/` | 安全凭证存储 |
| API Key 管理 | API 密钥管理 |
| Keychain | 系统 Keychain 集成 |

### 压缩服务 (12 个文件)

消息历史压缩策略：

| 策略 | 说明 |
|------|------|
| `auto-compact` | 自动压缩 -- 上下文窗口接近限制时触发 |
| `reactive` | 响应式压缩 -- 基于使用模式动态压缩 |
| `snip` | 裁剪 -- 移除不重要的中间内容 |
| `microcompact` | 微压缩 -- 小规模优化 |

### 权限服务

| 模块 | 说明 |
|------|------|
| `policyLimits/` | 策略引擎 |
| `remoteManagedSettings/` | 远程 MDM 设置 |

### 技能服务

| 模块 | 说明 |
|------|------|
| `skills/` | 技能加载 |
| 18 内置技能 | 见 [05-plugin-skill-system.md](./05-plugin-skill-system.md) |
| 技能搜索索引 | 关键词匹配 |

### 记忆服务

| 模块 | 说明 |
|------|------|
| `SessionMemory/` | 会话记忆持久化 |
| `extractMemories/` | 从对话中提取记忆 |

### 通知服务

- 桌面通知推送
- 终端内通知
- Chrome 扩展通知

### LSP 服务

- 语言服务器协议客户端
- 代码智能提示集成

## 工具服务层

| 模块 | 说明 |
|------|------|
| 工具可用性 | 根据环境判断工具是否可用 |
| 权限规则 | 工具级别权限规则 |
| 工具权限上下文 | 执行上下文传递 |

## 数据迁移 (src/migrations/)

11 个迁移函数处理配置/数据 schema 演进：

### 模型升级迁移

| 迁移 | 说明 |
|------|------|
| Fennel → Opus | 模型名称变更 |
| Opus → Opus1m | 1M 上下文窗口 |
| Sonnet1m → Sonnet4.5 | 版本升级 |
| Sonnet4.5 → Sonnet4.6 | 最新版本 |

### 设置迁移

| 迁移 | 说明 |
|------|------|
| bypass permissions | 权限绕过设置格式变更 |
| auto-updates | 自动更新设置 |
| MCP server config | MCP 服务器配置格式 |
| permission resets | 默认模型提供者权限 |

### 迁移模式

- 幂等执行 (安全重复运行)
- 从 `userSettings`/`globalSettings` 读取
- 条件写入 (仅需要时变更)
