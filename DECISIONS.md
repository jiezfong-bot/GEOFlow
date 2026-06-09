# DECISIONS.md

## 2026-06-10

- 使用 `jiezfong-bot/GEOFlow` 作为用户主维护仓库。
- 保留 `yaojingang/GEOFlow` 作为 `upstream`，用于后续同步上游更新。
- 本地完整 clone 放在当前工作区的 `GEOFlow/` 目录。
- AI 或人工修改默认走 `codex/...` 分支，不直接改 `main`。
- 服务器部署应固定到用户 fork 的明确 commit、tag 或 release。
- 根目录新增 `AGENTS.md`、`PROJECT.md`、`DEPLOY.md` 和 `DECISIONS.md`，作为 Codex、Claude Code 和其他 AI 工具的协作入口。
- 当前工作区原有 `generated/`、`scripts/`、`remote-work/` 暂不纳入 canonical repo，后续如需迁移应单独审查差异。
