# 插件与技能系统

## 插件系统

### 架构

- **内置插件**: `src/plugins/bundled/index.ts` (4KB) -- 内置插件初始化
- **插件管理**: `src/utils/plugins/` (9 个文件)

### 插件管理模块

| 文件 | 说明 |
|------|------|
| `loader` | 插件加载器 |
| `versioning` | 版本管理 |
| `installedPlugins` | 已安装插件管理器 |
| `orphanFilter` | 孤儿插件清理 |

### 特性

- 动态加载：基于 feature flag 在编译时启用/禁用插件类型
- 版本控制：插件版本管理与兼容性检查
- 孤儿清理：自动清理不再使用的插件

## 技能系统

### 概览

- **加载器**: `src/skills/loadSkillsDir.ts` (34KB)
- **内置技能数**: 19 个
- **支持**: 从文件系统自动发现第三方技能

### 技能加载流程

```
启动 → loadSkillsDir()
  → 扫描技能目录
  → 解析技能 frontmatter (name, description, type)
  → 验证技能定义
  → 注册到技能索引
  → SkillTool 可调用
```

### 内置技能列表

| 技能 | 说明 |
|------|------|
| `batch` | 批量操作 |
| `claudeApi` | Claude API 开发辅助 |
| `claudeApiContent` | Claude API 内容处理 |
| `claudeInChrome` | Chrome 扩展集成 |
| `debug` | 调试辅助 |
| `keybindings` | 快捷键管理 |
| `loop` | 循环执行 |
| `schedule` | 远程 Agent 调度 |
| `simplify` | 代码简化 |
| `skillify` | 技能创建 |
| `stuck` | 卡住恢复 |
| `updateConfig` | 配置更新 |
| `verify` | 验证检查 |

### 技能定义格式

```markdown
---
name: skill-name
description: 技能描述 (用于触发匹配)
---

技能指令内容...
```

### 技能工具 (SkillTool)

- 将技能作为工具执行
- 支持自动发现 (从文件系统)
- 支持参数传递
- 技能搜索索引，按关键词匹配最佳技能
