# AgentFileHub 发版与官网同步 SOP

本文档记录 `duolabmeng6/ll-filebrowser` 发版时如何同步 `duolabmeng6/ai-agent-file-hub` 的 Release、Docker 镜像、官网资料、版本文件和 Codex 安装技能。

## 目标

一次 tag 发版必须同时完成：

- 当前源码仓库 Release 生成六个平台的 afile 压缩包与 checksums.txt。
- `duolabmeng6/ai-agent-file-hub` Release 使用同一个 tag 和同一套 afile 压缩包，不再分别分发服务端与 CLI 二进制。
- Docker Hub 镜像 `duolabmeng/agent_file_hub` 使用同一个 tag 构建和推送。
- 官网仓库资料随 tag 同步：`readme.md`、`docs/index.html`、`docs/version.json`、`docs/docker-compose.yaml`、`docs/install.sh`、`run.sh`、`docker-compose.yaml`、公开 Skill 和本 SOP。
- GitHub Pages 在官网仓库 `main` 更新后自动部署。

## 版本来源

唯一版本源是 `web/app/package.json` 的 `version` 字段。

发版 tag 必须等于：

```text
v<web/app/package.json version>
```

示例：`web/app/package.json` 为 `1.0.1` 时，tag 必须是 `v1.0.1`。

## 需要的 Secrets

在 `duolabmeng6/ll-filebrowser` 仓库的 GitHub Actions Secrets 中配置：

| Secret | 用途 |
| --- | --- |
| `FILE_HUB_TOKEN` | 写入 `duolabmeng6/ai-agent-file-hub` Release、文件和 push |
| `DOCKERHUB_USERNAME` | 登录 Docker Hub |
| `DOCKERHUB_TOKEN` | 推送 `duolabmeng/agent_file_hub` 镜像 |

`FILE_HUB_TOKEN` 至少需要目标仓库 `duolabmeng6/ai-agent-file-hub` 的 contents 写权限，能创建/编辑 Release、上传 assets、提交并推送 `main`。

## 发版前检查

在产品仓库执行：

```bash
cd /Users/ll/Desktop/2026/ll-filebrowser
npm run typecheck --prefix web/app
npm run build --prefix web/app
go test ./...
```

如果只修改发版、官网或文档流程，也至少执行：

```bash
git diff --check
ruby -e 'require "yaml"; YAML.load_file(".github/workflows/release.yml"); puts "workflow yaml ok"'
python3 -m json.tool /Users/ll/Desktop/2026/ai-agent-file-hub/docs/version.json >/dev/null
```

### 手动验证构建

工作流合入 `main` 后，管理员可在源码仓库执行以下命令，验证前端构建、六个平台的并行编译和统一打包校验。

```bash
gh workflow run release.yml --ref main
```

在 GitHub Actions 的 **Release Builds** 运行记录中，确认六个 `Compile` 任务和 `Package and verify all platforms` 均成功。可下载 `release-packages` 检查压缩包与校验清单。手动触发（`workflow_dispatch`）会跳过 `publish`，不会创建或更新 Release、推送 Docker 镜像或同步官网。

## 发版步骤

1. 更新 `web/app/package.json` 的 `version`，同步更新 `web/app/package-lock.json` 中的版本号。
2. 确认 `readme.md`、`.agents/skills/agent-file-hub/SKILL.md` 和官网资料源已经更新。
3. 提交产品仓库变更。
4. 创建并推送 tag：

   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```

5. GitHub Actions 自动执行 `.github/workflows/release.yml`。

## 自动同步链路

推送 tag 后，GitHub Actions 依次执行 `web` → `build` → `package` → `publish`。任一平台构建失败、产物缺失或校验失败，流程都会在发布前停止。

| 任务 | 执行内容 |
| --- | --- |
| `web` | 校验 `web/app/package-lock.json` 与 `package.json` 版本一致，发版时再核对 tag。前端只构建一次，由 `scripts/pack-web-assets.py` 将 `web/dist` 打包成 `internal/webassets/dist.zip`。 |
| `build` | Linux、macOS（`darwin`）、Windows 各编译 `amd64` 和 `arm64` 两种架构，共六个并行任务。每个任务校验 Go 依赖，下载同一份 `dist.zip`，设置 `CGO_ENABLED=0`，使用 `embedweb,nomsgpack` 构建标签编译 `./cmd/afile`，独立上传本平台的二进制文件。 |
| `package` | 六个任务全部成功后，汇总二进制文件，统一执行 `scripts/package-release.py`，生成四个 Linux/macOS gzip 包、两个 Windows ZIP 包和一份 `checksums.txt`。按清单验证全部压缩包的 SHA-256。 |
| `publish` | 仅由推送 tag 触发。下载 `release-packages` 并再次核对 SHA-256，校验通过后执行以下发布步骤。 |

1. 将六个压缩包和校验清单依次上传到源码仓库和 `duolabmeng6/ai-agent-file-hub` 的同名 tag Release。
2. 生成 Dockerfile 和官网材料。Docker Buildx 从 `duolabmeng6/ai-agent-file-hub` 当前 tag 的 Release 下载并校验对应的 Linux 压缩包，构建 `linux/amd64` 和 `linux/arm64` 镜像并推送到 Docker Hub。
3. 写入 `duolabmeng6/ai-agent-file-hub` 的 Release Notes，调用 `scripts/sync-file-hub-release-docs.sh` 同步官网资料并检查版本清单、安装脚本和 Compose 配置。
4. 如有变更，提交并推送到官网仓库的 `main`，由 Pages workflow 自动部署 `docs/`。

同步脚本：

```bash
scripts/sync-file-hub-release-docs.sh /path/to/ai-agent-file-hub
```

脚本会更新：

- `readme.md`
- `docs/index.html`
- `docs/afile.html`（由产品仓库同名命令参考文档同步）
- `docs/version.json`
- `docs/docker-compose.yaml`
- `docs/install.sh`
- `docs/skills/agent-file-hub/SKILL.md`
- `docs/release-sop.md`
- `run.sh`
- `docker-compose.yaml`
- `Dockerfile`

## 官网资料约定

官网仓库是发布和分发仓库，产品仓库是源头。

| 内容 | 源头 | 官网位置 |
| --- | --- | --- |
| 产品介绍与安装说明 | `scripts/sync-file-hub-release-docs.sh` | `ai-agent-file-hub/readme.md` |
| 用户安装 Skill | `.agents/skills/agent-file-hub/SKILL.md` | `docs/skills/agent-file-hub/SKILL.md` |
| 发版 SOP | `docs/release-sop.md` | `docs/release-sop.md` |
| 当前版本 | tag / `web/app/package.json` | `docs/version.json`、官网页面、安装脚本、公开 Compose、Docker 配置 |

官网页面上的版本号和页脚版本、Agent 使用的压缩包清单及 Docker 标签必须随 tag 更新。官网与公开 README 只呈现 Agent 安装和服务器 Docker Compose，不展示系统下载列表或独立 CLI 模式。`docs/docker-compose.yaml` 是官网手动 Docker 部署与安装脚本共同读取的公开配置，禁止再在 `install.sh` 内维护第二份 Compose 内容。`docs/version.json` 同时作为应用内检查更新、CLI 下载入口和 `install.sh` 默认版本解析的 manifest。

公开配置由 `scripts/templates/docker-compose.yaml` 生成，使用 `./data` 和 `./storage`。用户只需 Docker Compose v2 和这一份配置。官网安装命令、面板复制和下载链接均指向 `docs/docker-compose.yaml`。自动安装脚本默认在 `/opt/stacks/agent-file-hub` 部署，直接运行模式仍默认使用 `~/agent-file-hub`。通过 Git 克隆的部署沿用仓库根目录配置和已有的 Docker 命名卷。升级时保持原部署目录和挂载方式。

两个容器共用同一个版本标签和相同的数据挂载，`AGENT_FILE_HUB_VERSION` 可以同时覆盖它们。只有一次性、无网络的 `init-permissions` 以 root 身份运行，设置挂载目录及已有认证文件的权限。拒绝符号链接和多重硬链接，禁止递归修改用户文件。初始化成功后主程序以镜像的 `app` 用户启动。检查 `docker compose ps -a`，初始化容器应已退出且退出码为 0，主程序的 `/api/auth/status` 健康检查应通过。

## AI Agent 安装技能发版规则

`agent-file-hub` skill 面向最终用户安装 AgentFileHub 应用。

源文件：

```text
/Users/ll/Desktop/2026/ll-filebrowser/.agents/skills/agent-file-hub/SKILL.md
```

公开地址：

```text
https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md
```

发给智能体的一句话：

```text
请帮我安装 AgentFileHub，安装技能: https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md
```

官网只展示这一句话和 Skill 文件地址。详细安装命令、环境判断、Docker Compose、直接运行和排障流程保留在 `SKILL.md`。

## 发版后验收

检查 Release：

```bash
gh release view v1.0.1 --repo duolabmeng6/ll-filebrowser
gh release view v1.0.1 --repo duolabmeng6/ai-agent-file-hub
```

检查官网：

```bash
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/version.json | python3 -m json.tool
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/docker-compose.yaml | docker compose -f - config >/dev/null
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md | sed -n '1,20p'
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/install.sh | sed -n '1,40p'
```

检查 Docker：

```bash
docker pull duolabmeng/agent_file_hub:v1.0.1
docker pull duolabmeng/agent_file_hub:latest
```

检查页面：

- 官网首页显示当前版本。
- 只保留 Agent 与 Docker Compose 两张安装卡片，无独立下载区或 CLI 模式。
- Docker 部署命令保留换行，复制后可执行，并链接到实际使用的仓库 Compose 文件。
- 智能安装技能区块显示一句话安装入口和公开 Skill 地址。
- 命令行、平台选择和压缩包下载细节保留在 Agent Skill 与版本清单中；后续发版不得重新插入公开页面。
- GitHub 图标跳转到 `https://github.com/duolabmeng6/ai-agent-file-hub`。

## 失败恢复

Release 上传失败：

- 修复 token 或 workflow 后重新运行同一个 tag workflow。
- workflow 使用 `gh release upload --clobber` 覆盖同名资产。

官网资料未同步：

```bash
TAG_NAME=v1.0.1 \
FILE_HUB_REPOSITORY=duolabmeng6/ai-agent-file-hub \
SOURCE_REPOSITORY=duolabmeng6/ll-filebrowser \
scripts/sync-file-hub-release-docs.sh /Users/ll/Desktop/2026/ai-agent-file-hub
```

确认 diff 后在官网仓库提交并 push：

```bash
cd /Users/ll/Desktop/2026/ai-agent-file-hub
git add readme.md docs/index.html docs/afile.html docs/version.json docs/docker-compose.yaml docs/install.sh docs/skills/agent-file-hub/SKILL.md docs/release-sop.md run.sh docker-compose.yaml Dockerfile
git commit -m "docs: 同步 v1.0.1 官网资料"
git push
```

Docker 镜像失败：

- 检查 `DOCKERHUB_USERNAME` 和 `DOCKERHUB_TOKEN`。
- 重新运行 workflow。
- Dockerfile 必须从 `duolabmeng6/ai-agent-file-hub` 当前 tag Release 下载 Linux 二进制。

Pages 未部署：

- 检查 `duolabmeng6/ai-agent-file-hub` 的 `.github/workflows/pages.yml`。
- 确认官网仓库 `main` 已收到 `docs/**` 更新。
- 手动触发 Pages workflow。

## 单文件版本迁移

各平台只发布一个 `afile`，无参数运行启动 Web，子命令提供 CLI 与 MCP。旧版自动更新器写死旧资产名，首次切换需停止旧服务并重新运行 direct 安装脚本；数据目录保持原位置。安装脚本保留已有文件备份，不删除业务数据。

压缩包只含一个程序；内嵌前端存入 dist.zip，在启动时解压到内存并维持 Seek/Range 支持。应用自动更新下载并校验 gzip 后有界解压，任何错误均不进入程序替换阶段；解压成功后沿用原 helper 预检和失败回滚。

## afile 命令参考

独立文档源为 `ll-filebrowser/docs/afile.html`，同步到官网同名路径；首页导航和页脚提供链接。命令或参数变化时按真实 `--help` 更新文档，核对默认地址、后台进程边界、Workspace 访问码、文本输入三选一与删除确认。命令文档不作为第三种安装模式。
