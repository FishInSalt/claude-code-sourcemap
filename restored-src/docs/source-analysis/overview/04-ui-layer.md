# UI 层与渲染引擎

## 概览

- **组件总数**: 389 个
- **渲染引擎**: 自定义 Ink (基于 React Terminal Rendering)
- **布局引擎**: Yoga (Flexbox)
- **帧率目标**: 60 FPS

## 渲染引擎 (src/ink/)

### 核心文件 (96 个文件)

| 文件/目录 | 说明 |
|-----------|------|
| `ink.ts` | 自定义 Ink 包装器，暴露 Box, Text, Button, Link 等组件 |
| `root.ts` | Ink 渲染引擎，管理终端状态、布局、帧更新 |
| `frame.ts` | 帧率管理 (60 FPS 目标) |
| `layout/engine.ts` | Yoga 布局计算 (Flexbox) |
| `layout/yoga.ts` | 原生 Yoga 绑定 |
| `termio/` | 终端 I/O (ANSI 编码, CSI 序列, Raw 模式) |

### 基础组件

| 组件 | 说明 |
|------|------|
| `Box` | 容器组件 (Flexbox 布局) |
| `Text` | 文本组件 |
| `Button` | 按钮组件 |
| `Link` | 链接组件 |
| `Spacer` | 间距组件 |
| `RawAnsi` | 原始 ANSI 输出 |
| `NoSelect` | 不可选择区域 |
| `AlternateScreen` | 备用屏幕缓冲区 |

## 高级 UI 组件 (src/components/)

### REPL 核心

| 文件 | 大小 | 说明 |
|------|------|------|
| `REPL.tsx` | 868KB | 主交互界面 |
| `App.tsx` | - | 应用根组件 |
| `ResumeConversation.tsx` | - | 会话恢复界面 |
| `Doctor.tsx` | - | 诊断检查界面 |

### 消息展示

| 组件 | 说明 |
|------|------|
| `MessageDisplay` | 消息内容渲染 |
| `ToolUse` | 工具调用展示 |
| `AssistantMessage` | 助手消息渲染 |

### 对话框

| 组件 | 说明 |
|------|------|
| `ConsoleOAuthFlow` | OAuth 认证流程 |
| `AutoModeOptInDialog` | 自动模式确认 |
| `BypassPermissionsModeDialog` | 权限绕过确认 |
| `BridgeDialog` | Bridge 连接对话框 |

### 专用界面

| 组件 | 说明 |
|------|------|
| `CompactSummary` | 压缩摘要 |
| `ContextVisualization` | 上下文可视化 |
| `CoordinatorAgentStatus` | 多 Agent 状态 |
| `ExportDialog` | 导出对话框 |
| `Feedback` | 反馈组件 |
| `FullscreenLayout` | 全屏布局 (84KB) |
| `GlobalSearchDialog` | 全局搜索 |

## Hooks 系统 (src/hooks/)

### 概览

- **文件数**: 104 个
- **核心 Hook**: `useCanUseTool` (40KB) -- 工具权限检查

### 分类

| 类型 | 数量 | 主要 Hooks |
|------|------|-----------|
| **输入/导航** | 15 | useArrowKeyHistory (34KB), useGlobalKeybindings, useCommandKeybindings |
| **工具权限** | 8 | useCanUseTool (40KB), toolPermission/* |
| **数据管理** | 12 | useAssistantHistory, useDiffData, useFileHistorySnapshotInit |
| **终端/UI** | 10 | useTerminalFocus, useTerminalViewport, useAnimation*, useInterval, useSelection |
| **集成** | 10 | useIDEIntegration, useChromeExtensionNotification, useClaudeCodeHintRecommendation |
| **通知** | 8 | notifs/* -- 各类通知 |

### Hook 执行流程

```
React 组件 → Hook 调用 → 状态更新 → 副作用 → 重渲染
```

## UI 数据流

```
AppStateProvider
  → REPL 屏幕
  → 消息循环
  → 组件更新
  → Ink 渲染引擎
  → 终端输出
```

## Vim 模式 (src/vim/)

8 个文件实现完整 Vim 操作支持：

| 文件 | 说明 |
|------|------|
| `motions` | 光标移动 (h/j/k/l, w/b, 0/$) |
| `operators` | 操作符 (d/c/y) |
| `textObjects` | 文本对象 (iw/aw, i"/a") |
| `transitions` | 模式切换 (i/a/v/V) |
| `modes` | 模式管理 (Normal/Insert/Visual) |
