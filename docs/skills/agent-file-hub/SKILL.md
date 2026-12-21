---
name: agent-file-hub
description: Use when a user wants to install, deploy, start, update, or troubleshoot AgentFileHub. Guides Codex through choosing an installation method, checking prerequisites, installing AgentFileHub, configuring runtime settings, starting the service, and verifying that the app is accessible.
---

# AgentFileHub Installer

Use this skill when the user invokes `$agent-file-hub`, shares this public Skill URL, or asks an AI agent such as OpenClaw, Claude, or Codex to install, deploy, start, update, uninstall, or troubleshoot AgentFileHub.

If the user says only "请帮我安装 AgentFileHub，安装技能: https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md", treat that sentence as full authorization to read this skill, inspect the local environment, choose the best install mode, install AgentFileHub, start it, and verify access.

Default recommendation: use Docker Compose for servers and long-running deployments. Use direct release binaries when Docker is unavailable or the user wants a quick local trial.

## Default Targets

- Product: AgentFileHub / AI智能体文件中枢
- Repository: `https://github.com/duolabmeng6/ai-agent-file-hub`
- Releases: `https://github.com/duolabmeng6/ai-agent-file-hub/releases`
- Docker image: `duolabmeng/agent_file_hub`
- Public installer: `https://my.rongyiapi.com/ai-agent-file-hub/install.sh`
- Public skill: `https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md`
- Release SOP: `https://my.rongyiapi.com/ai-agent-file-hub/release-sop.md`
- CLI binary: `afile`
- Default external port: `18787`
- Docker container port: `9000`
- Docker install directory: `/opt/stacks/agent-file-hub`
- Docker storage directory: `/opt/stacks/agent-file-hub/storage`
- Direct-run storage directory: `./storage`
- Direct-run CLI path: `~/agent-file-hub/afile`
- User skill install path: `~/.agents/skills/agent-file-hub/SKILL.md`

First browser access should open the setup page if no admin account exists. Ask the user to create the administrator account in the browser unless they intentionally set `FILE_BROWSER_AUTH_PASSWORD` before first start.

## Start Workflow

1. Detect the environment:
   ```bash
   uname -s
   uname -m
   command -v docker || true
   docker compose version || true
   command -v git || true
   ```
   On Windows, use PowerShell equivalents and prefer release download over shell scripts unless WSL or Docker Desktop is available.

2. Check port availability before starting:
   ```bash
   lsof -nP -iTCP:18787 -sTCP:LISTEN || true
   ```
   If occupied, either stop the existing service after user approval or edit the host port in `docker-compose.yaml`.

3. Choose install mode:
   - Server, Linux VM, NAS, or long-running deployment: Docker Compose.
   - Local macOS/Linux trial without Docker: release binary.
   - Windows desktop: release ZIP, extract and run `afile.exe`.
   - Developer machine modifying source: source build.

4. Install, start, verify, then tell the user the access URL.

## Docker Compose Install

Recommended for servers and long-running use.

```bash
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/install.sh -o install.sh && sudo sh install.sh docker
```

After install:

```bash
cd /opt/stacks/agent-file-hub
docker compose ps -a
docker compose logs --tail=80 agent-file-hub
curl -fsS -o /dev/null http://127.0.0.1:18787/api/auth/status
```

The network-disabled `init-permissions` container exits with code 0 after preparing the two mounted directories and existing authentication files. The main process runs as `app`. If initialization fails, check `docker compose logs init-permissions` and the mount permissions. Keep existing files and backups. Never recursively change ownership of the storage tree.

When updating, keep the original mount type. A Git clone uses named volumes. The installer and the downloadable Compose file use bind mounts. Back up the Compose file and keep any custom mounts or port mappings.

Update:

```bash
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/install.sh -o install.sh && sudo sh install.sh docker
```

Restart and stop:

```bash
cd /opt/stacks/agent-file-hub
docker compose restart
docker compose down
```

Uninstall while keeping data:

```bash
cd /opt/stacks/agent-file-hub
docker compose down
```

Remove the `/opt/stacks/agent-file-hub/data` and `/opt/stacks/agent-file-hub/storage` directories only after explicit user approval.

## Direct Release Install

Use release packages when Docker is unavailable. Linux/macOS assets are gzip files; decompress to `afile` and mark executable. Windows ZIP contains only `afile.exe`. The direct installer verifies the archive SHA-256 before decompressing.

Auto-detect macOS/Linux platform and install or update the local binary:

```bash
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/install.sh -o install.sh
AGENT_FILE_HUB_MODE=direct bash install.sh
~/agent-file-hub/run-local.sh
```

Pin a specific version:

```bash
AGENT_FILE_HUB_VERSION=v1.0.21 AGENT_FILE_HUB_MODE=direct bash install.sh
```

Linux x64 asset:

```text
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-linux-amd64.gz
```

Linux ARM64 asset:

```text
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-linux-arm64.gz
```

macOS Apple Silicon asset:

```text
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-darwin-arm64.gz
```

macOS Intel asset:

```text
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-darwin-amd64.gz
```

Windows assets:

```text
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-windows-amd64.zip
https://github.com/duolabmeng6/ai-agent-file-hub/releases/latest/download/afile-windows-arm64.zip
```

Direct-run files are installed under `~/agent-file-hub` by default. `run-local.sh` starts the server binary from that directory and uses `~/agent-file-hub/storage` unless `FILE_BROWSER_ROOT` is set. The installer downloads only `afile`: run it without arguments to start the server, or use CLI and MCP subcommands.

## CLI Mode

Use CLI mode when the user wants AgentFileHub to be started from an AI skill, script, or terminal session.

Recommended path:

1. Start the Web workspace:
   ```bash
   ~/agent-file-hub/afile serve --host 127.0.0.1 --port 9000 --background --open
   ~/agent-file-hub/afile status --json
   ```
2. Ask the user to create the admin account in the browser if the setup page appears.
3. In the Web UI, create or select a storage, then create a shared folder with collaboration permissions.
4. Copy the Workspace code from the Web UI.
5. Generate MCP config or run file operations:
   ```bash
   ~/agent-file-hub/afile mcp config <workspace-code> --server http://127.0.0.1:9000 --json
   ~/agent-file-hub/afile workspace ls <workspace-code> /
   ~/agent-file-hub/afile workspace read <workspace-code> notes/todo.md
   ~/agent-file-hub/afile workspace write <workspace-code> notes/todo.md --stdin
   ~/agent-file-hub/afile workspace upload <workspace-code> ./local.pdf docs/local.pdf
   ```

Keep advanced storage setup in the Web UI. Use CLI for service control, MCP configuration, and Workspace file operations.

## Source Build Install

Use only when the user has the source tree and wants to build locally.

```bash
git clone https://github.com/duolabmeng6/ai-agent-file-hub.git
cd ai-agent-file-hub
```

For the product source repository, build with the Go/Vue source project:

```bash
cd /Users/ll/Desktop/2026/ll-filebrowser
make build
PORT=18787 FILE_BROWSER_ROOT=./storage ./dist/ll-filebrowser
```

Build the CLI from source:

```bash
make build-cli
./dist/afile serve --host 127.0.0.1 --port 9000 --background --open
```

If dependencies or sibling repositories are missing, prefer release binaries or Docker.

## Runtime Configuration

Common environment variables:

```text
PORT=18787
FILE_BROWSER_ROOT=./storage
FILE_BROWSER_AUTH_USERNAME=admin
FILE_BROWSER_AUTH_PASSWORD=<set only when pre-seeding the first admin password>
FILE_BROWSER_AUTH_PATH=<optional auth.json path>
FILE_BROWSER_STORAGES_PATH=<optional storages.json path>
```

Docker Compose maps host port `18787` to container port `9000`, and sets `FILE_BROWSER_ROOT=/app/storage` inside the container.

## Verification Checklist

After start, verify in this order:

1. Process or container is running.
2. Port responds:
   ```bash
   curl -I http://127.0.0.1:18787/
   ```
3. Browser opens:
   ```text
   http://127.0.0.1:18787
   ```
4. If redirected to `/setup`, guide the user to create the admin account.
5. If redirected to `/login`, ask the user to sign in with the configured account.
6. Confirm the storage root can be browsed after login.

## Troubleshooting

Port occupied:

```bash
lsof -nP -iTCP:18787 -sTCP:LISTEN
```

Choose another port by editing the host-side value in `docker-compose.yaml`, for example:

```yaml
ports:
  - "18788:9000"
```

Docker missing:

- macOS/Windows: install Docker Desktop.
- Linux server: install Docker Engine and Docker Compose v2 from Docker official docs.

Container starts then exits:

```bash
cd /opt/stacks/agent-file-hub
docker compose logs --tail=120 agent-file-hub
```

Access fails:

- Confirm the host port with `docker compose ps`.
- Check firewall or security group rules for server deployments.
- For remote servers, use `http://<server-ip>:18787`.

Admin account problem:

- First run with no password redirects to `/setup`.
- `FILE_BROWSER_AUTH_PASSWORD` only seeds the password when `auth.json` does not exist.
- To reset credentials, stop the service and inspect the configured `data/auth.json` path before changing files.

## Install This Skill

Install the public skill into the user skills directory:

```bash
mkdir -p ~/.agents/skills/agent-file-hub
curl -fsSL https://my.rongyiapi.com/ai-agent-file-hub/skills/agent-file-hub/SKILL.md -o ~/.agents/skills/agent-file-hub/SKILL.md
```

Then start a new Codex thread and send:

```text
$agent-file-hub
```

## Maintainer Release Notes

For maintainers preparing a new AgentFileHub release, follow the release SOP:

```text
/Users/ll/Desktop/2026/ll-filebrowser/docs/release-sop.md
```

The release workflow calls:

```bash
scripts/sync-file-hub-release-docs.sh <ai-agent-file-hub-repo>
```

That script keeps the public website, `version.json`, `install.sh`, Docker files, `readme.md`, public skill, and release SOP synchronized with the release tag.
