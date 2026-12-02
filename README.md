# 思维导图工作台（xima-mindmap）

单文件前端 + （可选）多用户服务端的思维导图工具。**当前唯一线上环境：阿里云 ECS**（https://mindmap.dobtoo.com/）。NAS 内网部署已于 2026-12-02 下线并移除。

## 部署位置

| | |
|---|---|
| 访问 | https://mindmap.dobtoo.com/ （公网，HTTPS） |
| 服务器 | 阿里云 ECS 8.133.182.126（华东2） |
| 线上目录 | `/opt/apps/mindmap/root`（静态文件，nginx 直接托管） |
| nginx 配置 | `/etc/nginx/conf.d/mindmap.conf` |
| 部署脚本 | `scripts/deploy-mindmap-aliyun.sh`（拉 GitHub 最新 → scp → 校验哈希） |

> NAS 上的 `xima-mindmap` 容器与 `/volume2/docker/AA-my/xima-mindmap` 已于 2026-12-02 删除；数据备份在 `/volume2/docker/AA-my/_trash/xima-mindmap-spaces-20261202.tar.gz`，目录整体移到 `_trash/xima-mindmap-20261202/`。

## 部署 / 更新

```bash
cd /home/node/.openclaw/workspace
scripts/deploy-mindmap-aliyun.sh      # git fetch github main → scp index.html 等 → 校验线上哈希
```

手工应急：

```bash
scp -i .secrets/servers/aliyun-99-key index.html root@8.133.182.126:/opt/apps/mindmap/root/
```

前端是单文件 `index.html`，改完只需覆盖文件，无需重启任何服务。

## 意见建议链路（2026-12-02 接通）

用户点「💬 意见建议」提交后：

1. 浏览器先存一份到 `localStorage`（key `duobao-mindmap-feedback-v1`，离线兜底、可导出）；
2. 同时 `POST /api/feedback`（同源）→ nginx 反代到 `127.0.0.1:8788/feedback`（`jianye-feedback.service`）→ 追加写入 `/opt/apps/jianye/feedback/data/feedback.jsonl`，记录里 `page=mindmap`；
3. 网关定时任务「建议箱反馈提醒」每 30 分钟通过 SSH 读取该 JSONL，有新记录就发邮件到 110340651@qq.com（脚本 `项目/pdf-studio/scripts/feedback-watch.mjs`，状态文件 `.state/feedback-seen.json`）。

> ⚠️ 2026-12-02 修复：`feedback.jsonl` 曾被 root 持有（`-rw-r--r--`），服务以 www-data 运行写不进去，导致 11-05 之后所有提交都返回 500。已改为 `www-data:www-data 640`。

## 目录结构

```
.
├── index.html              # 前端（单文件，无依赖）
├── server.mjs              # 可选的多用户空间服务（本地/自建部署用；阿里云静态托管未使用）
├── docker-compose.yml      # 可选的容器部署（历史 NAS 用法）
├── 犀码互联商业地图.json    # 示例图（起始页「打开」按钮用）
├── smoke-test.sh           # server.mjs 接口冒烟测试
└── spaces/                 # server.mjs 运行数据（仅本地/容器部署时存在，不入库）
```

## 仓库

- 源码：`http://192.168.31.10:8888/cocow/xima-mindmap`（私有）
- GitHub 镜像：<https://github.com/coowishwinter/MindMap>（公开，main 分支）
- 推送：`GIT_SSH_COMMAND="ssh -i .secrets/github_mindmap_deploy -o IdentitiesOnly=yes" git push github master:main`

## 历史：NAS 多用户模式（已下线）

服务端 `server.mjs` 用 cookie `mm_space=<令牌>` 映射到 `spaces/<令牌>/`，实现每用户独立空间（图 / 历史 / 草稿），口令只存 sha256。该模式代码仍在仓库里，需要自建多用户服务时可复用；NAS 线上实例已删除。
