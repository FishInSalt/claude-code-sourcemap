# 工具系统

## 框架设计

### Tool.ts (29KB) -- 工具接口定义

使用 Zod 模式定义的通用工具框架：

- `Tool` 接口 -- 工具的完整定义
- `ToolDef` -- 工具定义类型
- `ToolCallProgress` -- 工具执行进度
- `BuiltTool<D>` -- 构建后的工具实例
- `ToolUseContext` -- 工具执行上下文
- `ToolInputJSONSchema` -- 输入 JSON Schema
- `ToolPermissionContext` -- 权限上下文

支持特性：

- 输入/输出验证 (Zod)
- 权限检查
- 进度追踪
- 流式结果

### tools.ts (17KB) -- 工具注册

`getTools()` 工厂函数：

- 60+ 工具条件加载
- 基于 feature flag 动态启用/禁用
- 基于环境变量和平台检查
- 懒加载重型工具

## 工具分类 (45 个目录, 184 个文件)

### 文件操作

| 工具 | 说明 |
|------|------|
| **FileReadTool** | 读取文件内容 |
| **FileEditTool** | 精确字符串替换编辑文件 |
| **FileWriteTool** | 写入/创建文件 |
| **NotebookEditTool** | Jupyter Notebook 编辑 |
| **GlobTool** | 文件模式匹配搜索 |
| **GrepTool** | 基于 ripgrep 的内容搜索 |

### 执行工具

| 工具 | 说明 |
|------|------|
| **BashTool** | Shell 命令执行 |
| **PowerShellTool** | PowerShell 命令 (Windows) |
| **REPLTool** | Python REPL (内部使用) |

### 网络工具

| 工具 | 说明 |
|------|------|
| **WebSearchTool** | 网络搜索 |
| **WebFetchTool** | 网页内容获取 |
| **WebBrowserTool** | 浏览器操作 (feature-gated) |

### AI/Agent 工具

| 工具 | 说明 |
|------|------|
| **AgentTool** | 子 Agent 执行 (17 个文件) |
| **SkillTool** | 技能调用 |
| **TaskCreateTool** | 创建后台任务 |
| **TaskGetTool** | 获取任务状态 |
| **TaskListTool** | 列出任务 |
| **TaskUpdateTool** | 更新任务 |
| **TaskStopTool** | 停止任务 |

### MCP 集成工具

| 工具 | 说明 |
|------|------|
| **MCPTool** | MCP 服务器工具代理 |
| **ListMcpResourcesTool** | 列出 MCP 资源 |
| **ReadMcpResourceTool** | 读取 MCP 资源 |
| **ListPeersTool** | 列出 MCP Peers |
| **McpAuthTool** | MCP 认证 |

### 工作区工具

| 工具 | 说明 |
|------|------|
| **EnterWorktreeTool** | 进入 Git Worktree 隔离环境 |
| **ExitWorktreeTool** | 退出 Worktree |
| **EnterPlanModeTool** | 进入计划模式 |
| **ExitPlanModeV2Tool** | 退出计划模式 |

### 协作工具

| 工具 | 说明 |
|------|------|
| **TeamCreateTool** | 创建团队 |
| **TeamDeleteTool** | 删除团队 |
| **SendMessageTool** | 发送消息给 Agent |
| **AskUserQuestionTool** | 向用户提问 |

### 调度工具

| 工具 | 说明 |
|------|------|
| **CronCreateTool** | 创建定时任务 |
| **CronDeleteTool** | 删除定时任务 |
| **CronListTool** | 列出定时任务 |
| **RemoteTriggerTool** | 远程触发 |

### 其他工具

| 工具 | 说明 |
|------|------|
| **ConfigTool** | 配置管理 |
| **LSPTool** | 语言服务器协议 |
| **ToolSearchTool** | 工具搜索 |
| **MonitorTool** | 进程监控 |
| **BriefTool** | 简要模式 |
| **SyntheticOutputTool** | 合成输出 |
| **VerifyPlanExecutionTool** | 计划验证 |
| **TerminalCaptureTool** | 终端捕获 |
| **SnipTool** | 内容裁剪 |

## 执行流水线

```
API 响应中的工具调用
  → findToolByName()
  → Tool.validate() -- 输入验证
  → 权限检查 (useCanUseTool hook)
  → Tool.execute(ToolUseContext) -- 执行
  → 结果存储 (toolResultStorage.ts)
  → ToolResultBlockParam 返回模型
  → 模型继续推理或完成
```

## 工具权限

工具执行前必须通过权限检查：

1. 检查 PermissionMode (default/auto/bypass)
2. Auto 模式下运行分类器
3. 需要时弹出确认对话框 (useCanUseTool)
4. 允许/拒绝并记录审计轨迹
