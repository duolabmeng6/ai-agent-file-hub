# AI 智能体文件中枢

Agent File Hub 是人与 AI Agent 共用的文件工作台，一处管理文件、文档与项目知识。

## 开始使用

### 交给 Agent 安装

把下面这句话发给 Codex、Claude 或 OpenClaw，Agent 会检查系统环境，完成安装、启动并验证访问地址。

```text
请阅读下面的安装技能，帮我安装并启动 Agent File Hub：
https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md
```

### 用 Docker Compose 部署到服务器

在已安装 Docker Compose v2 的服务器上，新建部署目录并启动服务。

```sh
mkdir agent-file-hub && cd agent-file-hub &&
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/docker-compose.yaml -o docker-compose.yaml &&
docker compose up -d
```

使用面板时，可以[下载 Compose 配置](https://my.rongyiapi.com/ai-agent-file-hub/docker-compose.yaml)或在[官网](https://my.rongyiapi.com/ai-agent-file-hub/#server)复制 YAML。配置和文件保存在部署目录的 `data` 和 `storage` 中。启动后访问 `http://服务器IP:18787` 设置管理员账号。

首次启动时，`init-permissions` 设置两个挂载目录及认证文件的权限，成功后退出。主程序以 `app` 用户运行。若启动失败，请运行 `docker compose logs init-permissions` 查看原因。

已有服务请在原部署目录更新。先备份原配置和数据。如果旧配置没有 `init-permissions`，请更新 YAML，保留自定义端口和挂载。只拉取镜像不会更新配置。通过 Git 克隆安装的服务继续使用[仓库根目录配置](https://github.com/duolabmeng6/ai-agent-file-hub/blob/main/docker-compose.yaml)和原有命名卷。

```sh
export AGENT_FILE_HUB_VERSION=v1.0.21
docker compose pull
docker compose up -d
```

[afile 命令参考](https://my.rongyiapi.com/ai-agent-file-hub/afile.html) · [打开官网](https://my.rongyiapi.com/ai-agent-file-hub/)

## 产品能力

- 统一管理本地目录、对象存储、SFTP 和 Git 仓库。
- 用 Markdown 与目录保存文档、知识和项目记忆。
- 通过 MCP 与授权目录连接 Agent，把文档分享给团队。

版本：v1.0.21 · [源代码](https://github.com/duolabmeng6/ll-filebrowser)
