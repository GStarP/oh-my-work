---
name: work-with-cloud
description: 当需要借助云端进行多机器间工作协同时使用。
---

## lark-cli

https://github.com/larksuite/cli

### 安装

1. 检查本机是否已安装并认证
   1. 若否，按照 README 补做
2. 删除 lark-cli 自动安装的技能中，所有与“云文档”“云盘”不相关的技能

### 使用规范

- 文档、表格、多维表格
  - 走云文档
  - 只允许在知识库 `workspace` 中操作
- 其它文件
  - 走云盘
  - 只允许在文件夹 `workspace` 中操作

## cloudflare

1. 安装 CLI：`npm install --global cf@latest`
2. 安装技能：`npx skills add https://github.com/cloudflare/skills --skill cloudflare cf-cli wrangler workers-best-practices`
