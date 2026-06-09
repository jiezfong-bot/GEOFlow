# PROJECT.md

## 项目定位

GEOFlow 是一套面向 GEO（生成式引擎优化）的开源内容工程与多站点分发系统。当前仓库是用户维护的 fork，用于跟踪上游更新，并支撑用户自己的服务器部署和后续定制。

## 仓库关系

- 用户 fork: `https://github.com/jiezfong-bot/GEOFlow`
- 上游仓库: `https://github.com/yaojingang/GEOFlow`
- 默认分支: `main`
- 本地维护分支前缀: `codex/`

## 技术栈

- 后端: Laravel 12, PHP 8.2+
- 数据库: PostgreSQL, pgvector
- 队列与缓存: Redis, Laravel Horizon
- 实时服务: Laravel Reverb
- 前端构建: Vite, Tailwind CSS
- 部署: Docker Compose，生产环境使用 Nginx + PHP-FPM

## 当前维护目标

- 让用户 fork 成为可追溯的主维护仓库。
- 让服务器部署版本固定到用户 fork 的明确 commit 或 tag。
- 保持上游可同步，减少无必要分叉。
- 让 Codex、Claude Code 和其他 AI 工具能通过根目录文档快速理解项目边界、修改规则和验证标准。

## 非目标

- 不默认重写产品方向、信息架构或核心交互。
- 不默认把项目改成完全私有闭源版本。
- 不默认替换上游技术栈或部署方式。
- 不在未确认前做大规模 UI 改版。

## 常用入口

- 项目说明: `README.md`
- 生产部署: `docs/deployment/DEPLOYMENT.md`
- 上游 agent 说明: `docs/agent-config/`
- Laravel Boost 规范: `.boost/guidelines.md`
- 本 fork 协作规则: `AGENTS.md`
- 部署维护记录: `DEPLOY.md`
- 决策记录: `DECISIONS.md`
