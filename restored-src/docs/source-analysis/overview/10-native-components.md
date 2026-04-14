# 原生组件 (Vendor)

## 概览

`vendor/` 目录包含 4 个平台特定的原生模块 TypeScript 包装器，通过 NAPI (Node.js Native API) 与编译好的 `.node` 二进制文件交互。

## audio-capture (音频捕获)

### 基本信息

- **文件**: `vendor/audio-capture-src/index.ts` (4.4KB)
- **支持平台**: macOS, Linux, Windows
- **加载方式**: 懒加载 `.node` 二进制从 `vendor/audio-capture/{arch}-{platform}/`

### API

| 函数 | 说明 |
|------|------|
| `startRecording()` | 开始麦克风录制 |
| `stopRecording()` | 停止录制 |
| `startPlayback()` | 开始播放 |
| `isNativeRecordingActive()` | 检查录制状态 |
| `microphoneAuthorizationStatus()` | 麦克风权限状态 |

### 用途

用于语音输入功能 (Voice Mode)，将语音转换为文本输入。

## image-processor (图像处理)

### 基本信息

- **文件**: `vendor/image-processor-src/index.ts` (4.7KB)
- **支持平台**: 全平台 (有 sharp 库 fallback)
- **兼容性**: API 兼容 sharp 库

### API

| 函数 | 说明 |
|------|------|
| `processImage()` | 图像处理 (缩放、编码) |
| `readClipboardImage()` | 读取剪贴板图像 |
| `hasClipboardImage()` | 检测剪贴板是否有图像 |

### 支持格式

- 输入：各种图像格式
- 输出：JPEG, PNG, WebP
- 操作：resize (缩放), 质量调整

### 用途

处理用户粘贴或附加的图像，转换为适合 API 传输的格式。

## modifiers-napi (键盘修饰键)

### 基本信息

- **文件**: `vendor/modifiers-napi-src/index.ts` (1.6KB)
- **支持平台**: macOS only

### API

| 函数 | 说明 |
|------|------|
| `getModifiers()` | 获取当前按下的修饰键 |
| `isModifierPressed(modifier)` | 检查特定修饰键是否按下 |
| `prewarm()` | 预热 (预加载原生模块) |

### 支持的修饰键

- Shift
- Ctrl (Control)
- Alt (Option)
- Cmd (Command)

### 用途

用于检测键盘修饰键状态，支持快捷键组合和 Vim 模式等功能。

## url-handler (URL 处理)

### 基本信息

- **文件**: `vendor/url-handler-src/index.ts` (1.6KB)
- **支持平台**: macOS only

### 功能

- 等待 macOS URL 事件 (Apple Events `kAEGetURL`)
- 处理自定义 URL scheme

### 用途

用于 macOS 原生集成，处理 `claude://` 等自定义 URL scheme 的回调（如 OAuth 认证回调）。
