# TradeWise Skill - 美股学习平台一键启动

Claude Code Skill：一句话启动美股新手学习平台。

## 安装

将本仓库克隆到 `.claude/skills/tradewise/`：

```bash
mkdir -p .claude/skills
git clone https://github.com/zouzouer/stock-learning-skill.git .claude/skills/tradewise
```

## 使用

在 Claude Code 中说以下任意一句即可：

- "启动美股平台"
- "打开 TradeWise"  
- "localhost:8000 打不开了"
- "/tradewise"

Skill 会自动：
1. 释放端口 8000
2. 启动本地服务器
3. 打开浏览器

## 平台简介

TradeWise 是基于 Top5 对冲基金经理投资哲学的中文美股学习平台，包含 11 个功能模块：

- **投资决策**：总览、核心理念、选股漏斗、交易清单
- **实战操作**：看盘中心、仓位管理、交易复盘
- **学习成长**：学习中心、术语词典、工具库、我的日程

纯前端 HTML/CSS/JS，零依赖，浏览器直接运行。

## 要求

- Node.js（用于 http-server）
- Claude Code

## 许可

MIT
