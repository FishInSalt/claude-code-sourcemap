# 权限与安全

## 权限系统

### 三种权限模式

| 模式 | 说明 |
|------|------|
| **default** | 默认模式 -- 执行敏感操作前询问用户确认 |
| **auto** | 自动模式 -- 使用分类器自动判断是否允许 |
| **bypass** | 绕过模式 -- 跳过权限检查 (需额外确认) |

### 权限规则引擎

```
工具执行请求
  → 检查 PermissionMode (default/auto/bypass)
  → auto 模式: 运行分类器
  → 需要确认: 弹出对话框 (useCanUseTool)
  → 允许/拒绝
  → 记录审计轨迹
```

### 规则类型

| 规则 | 说明 |
|------|------|
| `allow` | 允许执行 |
| `deny` | 拒绝执行 |
| `ask` | 询问用户 |

### 规则来源追踪

权限规则可以来自多个层级：

1. 全局设置 (`~/.claude/settings.json`)
2. 项目设置 (`.claude/settings.json`)
3. 远程 MDM 设置
4. 运行时用户选择

### 核心 Hook

- **`useCanUseTool`** (40KB) -- 最核心的权限检查 Hook
- 每次工具执行前调用
- 综合所有规则源做出判断
- 管理确认对话框生命周期

## 策略限制

### policyLimits/

- 策略引擎执行
- 基于组织策略限制操作

### remoteManagedSettings/

- 远程 MDM (移动设备管理) 设置
- 企业级远程配置下发
- 覆盖本地设置

## 费用追踪

### cost-tracker.ts

追踪以下指标：

| 指标 | 说明 |
|------|------|
| **USD 费用** | 美元费用 |
| **Token 使用量** | 输入/输出 Token 数 |
| **缓存命中** | Prompt Cache 命中统计 |
| **API 耗时** | API 调用持续时间 |
| **工具耗时** | 工具执行持续时间 |
| **代码行变更** | 变更的代码行数 |

### 功能

- `getStoredSessionCosts()` -- 获取存储的会话费用
- `restoreCostStateForSession()` -- 恢复会话费用状态
- `saveCurrentSessionCosts()` -- 保存当前会话费用

### costHook.ts

- `useCostSummary()` Hook
- 进程退出时展示费用摘要
- 与项目配置和模型定价计算器集成

## 安全特性

### 认证

- OAuth 流程 (`src/services/oauth/`)
- 安全凭证存储 (`src/services/secureStorage/`)
- API Key 管理
- Keychain 集成

### 拒绝追踪

- 记录用户拒绝工具执行的历史
- 用于 auto 模式学习

### 文件历史

- 文件操作快照，支持回退
- 文件状态缓存用于权限检查
