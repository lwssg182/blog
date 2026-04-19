# 技术博客

## Obsidian Claudian 插件配置 npm 安装的 Claude Code（2026 最新）

### 问题描述

使用 Obsidian 的 Claudian 插件时，遇到以下错误：
- `Claude Code native binary not found at C:\Users\xxx\AppData\Roaming\npm\claude`
- `Claude Code process exited with code 1`

### 原因分析

1. Claudian 插件期望 `cli.js` 路径，但 npm 安装的 Claude Code 新版本（2.1.114+）bin 指向 `bin/claude.exe`，不再提供 `cli.js`
2. Electron 环境下环境变量可能未传递，导致 API 调用失败

### 解决方案

#### 1. 创建 cli.js 包装文件

在 `C:\Users\你的用户名\AppData\Roaming\npm\node_modules\@anthropic-ai\claude-code\` 目录下创建 `cli.js` 文件：

```javascript
#!/usr/bin/env node
import { spawn } from 'child_process';
import path from 'path';
import { fileURLToPath } from 'url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const binPath = path.join(__dirname, 'bin', 'claude.exe');
const args = process.argv.slice(2);
const child = spawn(binPath, args, { stdio: 'inherit' });
child.on('exit', (code) => process.exit(code || 0));
```

#### 2. 配置 Claudian 插件

打开 Obsidian → Settings → Claudian → Advanced：

- **Claude CLI path** 填入：
```
C:\Users\你的用户名\AppData\Roaming\npm\node_modules\@anthropic-ai\claude-code\cli.js
```

如果使用国内 API（如 MiniMax），在 **Environment** 中添加：
- `ANTHROPIC_BASE_URL=https://api.minimaxi.com/anthropic`
- `ANTHROPIC_AUTH_TOKEN=你的API Token`

#### 3. 重启 Obsidian

### 参考文档

- [Claudian 插件](https://github.com/YishenTu/claudian)
- [Claude Code CLI](https://github.com/anthropics/claude-code)
