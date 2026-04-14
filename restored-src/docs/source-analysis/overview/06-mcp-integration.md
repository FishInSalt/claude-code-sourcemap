# MCP (Model Context Protocol) 集成

## 概览

MCP 集成是 Claude Code 的核心扩展机制之一，允许连接外部工具服务器、资源提供者和认证系统。

- **文件数**: 25+ 个
- **位置**: `src/services/mcp/`, `src/tools/` (MCP 相关工具)

## 架构

```
Claude Code CLI
  ↕ MCP 客户端
  ↕ MCP 服务器 (本地/远程)
    ├── 工具服务器 (提供自定义工具)
    ├── 资源服务器 (提供上下文资源)
    └── 认证服务器
```

## MCP 工具

| 工具 | 说明 |
|------|------|
| **MCPTool** | MCP 服务器工具代理 -- 将远程工具映射为本地工具调用 |
| **ListMcpResourcesTool** | 列出 MCP 服务器提供的资源 |
| **ReadMcpResourceTool** | 读取特定 MCP 资源内容 |
| **ListPeersTool** | 列出连接的 MCP Peers |
| **McpAuthTool** | MCP 服务器认证 |

## 服务层

### MCP 客户端

- 连接管理：建立/维护与 MCP 服务器的连接
- 协议实现：遵循 Model Context Protocol 规范
- 错误处理：连接失败恢复、超时处理

### 配置解析

- 从项目配置 (`.claude/settings.json`) 读取 MCP 服务器配置
- 支持本地和远程服务器
- 动态服务器发现

### 权限处理

- MCP 工具调用需通过权限系统
- 支持预授权规则
- 审计日志记录

### 官方注册表

- 连接 Anthropic 官方 MCP 服务器注册表
- 验证服务器身份与安全性

## MCP 服务器模式

Claude Code 本身也可以作为 MCP 服务器运行：

- **入口**: `src/entrypoints/mcp.ts` (5KB)
- 暴露 Claude Code 的工具能力给其他 MCP 客户端
- 支持 IDE 集成场景

## 配置示例

MCP 服务器在 `.claude/settings.json` 中配置：

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@example/mcp-server"],
      "env": {}
    }
  }
}
```
