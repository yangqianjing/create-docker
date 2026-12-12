# create-docker

使用 GitHub Actions 在云端构建 Docker 镜像，验证 HTTP 服务正常后，发布到 GitHub Container Registry（GHCR）。本地无需安装 Docker 来完成构建。

示例程序只使用 Python 标准库：

- `GET /`：返回欢迎消息。
- `GET /health`：返回 `{"status": "ok"}`。
- 其他路径：返回 HTTP 404。

## 在线构建

推送代码到 `main` 分支会自动构建，也可以进入仓库 **Actions → Build Docker Image → Run workflow** 手动构建。点击某次运行可查看日志；所有步骤出现绿色勾号即表示构建、测试和推送成功。

发布的镜像地址：

```text
ghcr.io/yangqianjing/create-docker:latest
```

每次构建也会发布 `sha-提交完整SHA` 标签，用于指定某一次构建。当前工作流默认构建 Linux AMD64 镜像。

## 拉取并运行

GHCR 镜像首次发布默认是私有的，代码仓库公开不代表镜像会自动公开。

- 需要公开下载时，打开对应镜像的 **Package settings → Change visibility → Public**。
- 保持私有时，服务器需要先运行 `docker login ghcr.io -u yangqianjing`，在密码提示中使用有 `read:packages` 权限的 Personal Access Token（classic）。不要将 Token 写入代码、命令历史或发到聊天中。

在已安装 Docker 的服务器执行：

```bash
docker pull ghcr.io/yangqianjing/create-docker:latest
docker run -d --name create-docker --restart unless-stopped -p 8000:8000 ghcr.io/yangqianjing/create-docker:latest
```

在服务器访问：

```bash
curl http://127.0.0.1:8000/health
```

也可以使用本仓库的 `compose.yaml`：

```bash
docker compose pull
docker compose up -d
```

Python 是容器的前台主进程。进程退出导致容器退出后，`unless-stopped` 会自动重启容器；手动停止时保持停止。进程卡死但未退出时，该策略不会触发。

## 替换为自己的项目

替换 `app.py` 为实际代码，并相应修改 Dockerfile 的 `COPY` 和启动命令。存在第三方依赖时，添加 `requirements.txt`，在 Dockerfile 中先复制并安装依赖，再复制代码。Web 服务需监听 `0.0.0.0`；端口改变时也需要修改 Compose 和工作流中的测试端口。

当前工作流不需要手动配置仓库 Secrets，使用 GitHub 自动提供的 `GITHUB_TOKEN` 发布镜像。不要提交 `.env`、密码或密钥；`.dockerignore` 只控制镜像打包内容，`.gitignore` 用于 Git 的忽略规则。
