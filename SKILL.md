---
name: tradewise
description: Start the TradeWise US stock learning platform. Use when the user asks to launch, open, start, or run the 美股学习平台 / trading platform / TradeWise. Also use when the user says they can't access localhost:8000 or asks to restart the platform server.
---

# TradeWise - 美股新手学习平台启动器

一键启动美股学习平台本地服务器。

## 操作步骤

### 1. 释放端口（如果被占用）

```bash
npx kill-port 8000
```

### 2. 启动服务器

```bash
npx http-server "./us-stock-learning-platform" -p 8000 -o -c-1
```

> `-c-1` 禁用缓存，确保每次加载最新版本。
> `-o` 自动打开浏览器。

### 3. 确认运行

验证服务器是否正常响应：

```bash
timeout 3 curl -s -o NUL -w "%{http_code}" http://localhost:8000/index.html 2>nul || echo "checking..."
```

成功后输出：

```
✅ 平台已启动：http://localhost:8000
```

## 故障排查

- **端口被占用**：运行 `npx kill-port 8000` 后重试
- **页面空白**：Ctrl+F5 强制刷新清除缓存
- **样式异常**：确认 `index.html` 中 `<script src="./app.js?v=X">` 版本号已更新
- **无法访问**：检查 `start.bat` 是否从 `us-stock-learning-platform` 目录运行

## 平台文件结构

```
us-stock-learning-platform/
├── index.html      ← 主页面（11个功能视图）
├── app.js          ← 业务逻辑
├── styles.css      ← 样式
├── start.bat       ← 一键启动
├── README.md       ← 说明文档
└── 分享指南.md     ← 分享指南
```
