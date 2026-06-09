# DEPLOY.md

## 部署原则

- 服务器应部署用户 fork，而不是直接部署上游仓库。
- 线上版本必须记录到明确的 commit、tag 或 release。
- 不在服务器上直接手改代码；线上改动应先进入 Git，再部署。
- 任何 `.env.prod`、密钥、数据库密码和服务器凭据都不应提交到仓库。

## 推荐远端关系

```bash
git remote -v
origin   https://github.com/jiezfong-bot/GEOFlow.git
upstream https://github.com/yaojingang/GEOFlow.git
```

## 同步上游

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

如果有本地定制，先在分支上解决冲突并验证，再合并到 `main`。

## 生产部署参考

完整生产部署说明见：

```text
docs/deployment/DEPLOYMENT.md
```

生产 Compose 入口：

```bash
docker compose --env-file .env.prod -f docker-compose.prod.yml up -d --build
```

更新代码后，通常需要重新构建镜像：

```bash
git fetch origin
git checkout <commit-or-tag>
docker compose --env-file .env.prod -f docker-compose.prod.yml build
docker compose --env-file .env.prod -f docker-compose.prod.yml up -d
```

## 待补充的服务器信息

这些信息不要包含密码或 token：

- 服务器系统:
- 部署目录:
- 对外域名:
- 反向代理方式:
- 当前线上 commit:
- Docker Compose 文件:
- 环境变量文件路径:
- 备份策略:
- 回滚方式:
