# 用 Docker 打包 pi / Claude Code / Python / Node 开发环境

> 目标：换电脑时拉取（或导入）镜像，快速恢复 AI agent + 数仓脚本开发环境，不必逐项重装软件。
> 编写时间：2026-12-26。基于本机实际环境调查（Windows + Git Bash）。

---

## 1. Docker 是什么（30 秒版）

| 概念 | 类比 |
|---|---|
| **Dockerfile** | 安装配方：一步步写着装 Node、Python、pi…… |
| **镜像 image** | 按配方做好的"系统盘模板"，只读，可复制、可分发 |
| **容器 container** | 镜像运行起来的隔离进程（类似一台精简 Linux 小主机） |
| **卷 volume / 目录挂载** | 把宿主机代码、配置挂进容器，容器删除后数据仍在 |
| **镜像仓库 registry** | 存镜像的"Git 服务器"，可 `push/pull`；也可 `docker save` 成 tar 拷贝 |

前置：Windows 上需安装 **Docker Desktop**（依赖 WSL2）。

```powershell
# 管理员 PowerShell（或当前用户 winget 安装后按提示重启）
winget install Docker.DockerDesktop
```

安装后启动一次 Docker Desktop，按提示完成 WSL2 初始化，必要时注销/重启。
验证：

```bash
docker --version
docker run --rm hello-world
```

---

## 2. 哪些能打包，哪些不能

| 组件 | 能否进 Linux Docker | 说明 |
|---|---|---|
| Node.js / pi / Claude Code CLI | ✅ 适合 | 都是 npm 全局包，`npm i -g` 即可 |
| Python 3.11 + pymysql/pymssql 等 | ✅ 适合 | Debian 12 自带 Python 3.11，与 dw 项目 CI 要求对齐 |
| **Orca** | ❌ **不能** | Stably AI 的 **Electron Windows 桌面程序**（`Orca.exe`），Linux 容器无法运行 Windows GUI，新电脑需重装 |
| Orca 管理的 pi 扩展（`orca-*.ts`） | ⚠️ 能挂载但联动失效 | 文件在 `~/.pi/agent/extensions/`，容器会加载；但扩展回调宿主机 Orca 本地端口，容器内 `localhost` 指向容器自身，**Orca 状态联动不可用**，pi 本身功能正常 |
| 代码、会话、`.env`、登录凭证 | ❌ 不进镜像 | 走目录挂载或加密备份 |

### ⚠️ 安全红线

以下文件含明文密钥/凭证，**严禁 `COPY` 进镜像，严禁提交到公开 Git 仓库**：

- `~/.pi/agent/models.json`（ ark API key 明文）
- `~/.pi/agent/auth.json`
- `dw/.env`（Doris / SQL Server / 钉钉密钥）
- `~/.claude/`、`~/.claude.json`（Claude 登录态）

镜像层中的文件即使后续删除也能被还原。**镜像只装软件，密钥全部走宿主机挂载。**

---

## 3. 推荐架构：镜像装软件，挂载放状态

```
镜像 pi-devbox:1.0（可分发，不含任何密钥）
  ├─ Node 26 + pi 1.12 + Claude Code 2.1.358
  ├─ Python 3.11 + pymysql / pymssql / pyyaml / openpyxl / sqlfluff / sqlglot
  └─ git / ssh / ca-certificates / 时区

宿主机目录（换电脑时单独恢复）
  ├─ E:\Code                    → /workspaces         （dw、1-docs 等代码，含 dw/.env）
  ├─ ~/.pi                      → /root/.pi           （models.json、agents、sessions…）
  ├─ ~/.claude                  → /root/.claude
  ├─ ~/.claude.json             → /root/.claude.json  （别漏，Claude 主配置在这）
  └─ ~/code/claude-skills       → /root/code/claude-skills（wrapper.py 探测路径）
```

### 为什么挂 `~/code/claude-skills`

`dw/0-scripts/wrapper.py` 是薄壳，会依次探测：

1. 环境变量 `SQL_QUERY_SKILL`（指向 `scripts/db_query.py`）
2. `D:/Consun/Code/claude-skills/sql-query/scripts/db_query.py`
3. `~/code/claude-skills/sql-query/scripts/db_query.py`

容器内 HOME 为 `/root`，把 skill 挂到 `/root/code/claude-skills/sql-query` 正好命中第 3 条，无需额外设环境变量。

---

## 4. 落地文件

建议放在**独立目录** `E:\Code\pi-devbox\`，不要放进团队 `dw` 数仓仓（避免个人环境文件走 MR、干扰 SQL lint）。

### 4.1 Dockerfile

```dockerfile
FROM node:26-bookworm-slim

# Debian 12 自带 Python 3.11（与 dw 项目 CI 的 $PYTHON_BIN 对齐；勿用 3.12+）
RUN apt-get update && apt-get install -y --no-install-recommends \
        python3 python3-pip python3-venv \
        git openssh-client ca-certificates curl tzdata \
    && ln -sf /usr/bin/python3 /usr/local/bin/python \
    && rm -rf /var/lib/apt/lists/*

# Python 依赖（pymssql 2.4.x 提供 manylinux wheel，无需编译）
# 版本可按 dw/requirements-dev.txt 与实际需要调整
RUN pip3 install --break-system-packages --no-cache-dir \
        pymysql pymssql pyyaml openpyxl \
        sqlfluff==4.3.0 sqlglot==30.8.0 "pre-commit>=3.7,<4"

# AI CLI：锁定本机验证过的版本
RUN npm install -g \
        @earendil-works/pi-coding-agent@1.12.0 \
        @anthropic-ai/claude-code@2.1.358

ENV PYTHONUTF8=1 \
    PYTHONIOENCODING=utf-8 \
    TZ=Asia/Shanghai

WORKDIR /workspaces/dw
CMD ["bash"]
```

国内网络构建慢时，可在 `pip3 install` 后加 `-i https://pypi.tuna.tsinghua.edu.cn/simple`，
在 `npm install -g` 后加 `--registry=https://registry.npmmirror.com`。

### 4.2 compose.yaml

```yaml
services:
  devbox:
    build: .
    image: pi-devbox:1.0
    stdin_open: true
    tty: true
    working_dir: /workspaces/dw
    environment:
      # 如 wrapper 路径探测有变化，可显式指定：
      SQL_QUERY_SKILL: /root/code/claude-skills/sql-query/scripts/db_query.py
    volumes:
      - E:\Code:/workspaces
      - C:\Users\Administrator\.pi:/root/.pi
      - C:\Users\Administrator\.claude:/root/.claude
      - C:\Users\Administrator\.claude.json:/root/.claude.json
      - C:\Users\Administrator\code\claude-skills:/root/code/claude-skills
```

> 换电脑若 Windows 用户名不同，把 `C:\Users\Administrator` 换成 `%USERPROFILE%` 对应的实际路径；
> compose 支持 `${USERPROFILE}` 变量，例如 `${USERPROFILE}\.pi:/root/.pi`。

### 4.3 构建与使用

在 `E:\Code\pi-devbox` 下：

```bash
docker compose build          # 构建镜像
docker compose run --rm devbox # 进入容器 bash
```

容器内验证：

```bash
python --version              # Python 3.11.x
pi --version
claude --version

cd /workspaces/dw
PYTHONUTF8=1 PYTHONIOENCODING=utf-8 python 0-scripts/wrapper.py --sql "SELECT DATABASE()"
```

---

## 5. 换电脑迁移流程

### 5.1 镜像分发（三选一）

**方式 A：离线 tar（最简单、私密）**

```bash
# 旧电脑
docker save pi-devbox:1.0 -o pi-devbox.tar     # 约 1~2 GB，放移动硬盘/内网网盘

# 新电脑装好 Docker Desktop 后
docker load -i pi-devbox.tar
```

**方式 B：内网 registry**

- 确认 GitLab（`192.168.50.71:8088`）是否启用 Container Registry（通常在另一端口，需管理员确认）；
- 或在任意内网机器运行 `registry:2`；
- 之后 `docker tag` / `docker push` / `docker pull`。
- HTTP registry 需在 Docker Desktop 的 `daemon.json` 配置 `insecure-registries`。

**方式 C：只带 Dockerfile**

新电脑 clone / 拷贝 `pi-devbox` 目录后 `docker compose build`，相当于按配方重装。
适合网络顺畅、且希望偶尔升级依赖的情况。

### 5.2 镜像之外必须恢复的"状态"

| 内容 | 位置 | 迁移方式 |
|---|---|---|
| pi 配置 / 密钥 / agent | `~/.pi`（约 8.5 MB） | 加密压缩包或**私有** dotfiles 仓（含明文 key，切勿公开） |
| Claude 登录态 | `~/.claude`（约 51 MB）+ `~/.claude.json` | 一起拷贝；或新机器重新 `claude login` |
| 数据库/钉钉配置 | `dw/.env` | 从团队密码管理器恢复，不进 git / 镜像 |
| 代码 | `E:\Code` | 重新 `git clone`（`dw`、`db_query` 等） |
| glab 登录 | keyring + `~/.config/glab-cli` | 新机器执行 `glab auth login` 最省事 |
| Orca | Windows 安装包 | **必须重装 Windows 版**，登录后配置可同步 |

pi 配置备份示例（Git Bash，密码请自行设置）：

```bash
# 旧电脑：打包（排除体积大且可重建的 sessions 也可，按需）
tar -czf pi-config.tar.gz -C "$USERPROFILE" .pi .claude .claude.json

# 新电脑：解压到 %USERPROFILE%
tar -xzf pi-config.tar.gz -C "$USERPROFILE"
```

> 更稳妥的做法是用 7-Zip / age / GPG 加密后再经网盘传输。

### 5.3 新电脑完整 checklist

1. 安装 Docker Desktop（含 WSL2）并启动。
2. 恢复 `E:\Code`（clone 代码）与 `dw/.env`。
3. 恢复 `~/.pi`、`~/.claude`、`~/.claude.json`。
4. `docker load` 导入镜像或 `docker compose build`。
5. `docker compose run --rm devbox` 进入，执行第 4.3 节验证。
6. 重装 Orca 桌面端并登录。
7. 如需在宿主机用 glab / Git，单独安装并认证。

---

## 6. 已知坑与注意事项

1. **内网数据库连通性**：容器经 Docker NAT 访问 `192.168.50.x` / `192.168.22.x` 一般正常；
   若连公司 **VPN**，WSL2 子网可能与 VPN 路由冲突，需要实测，必要时调整 WSL 网络
   （`.wslconfig` 的 mirrored 模式等）。
2. **Git hooks 跨平台冲突**：Windows 上执行过 `pre-commit install` 后，
   `.git/hooks/pre-commit` 的 shebang 指向 Windows Python；在容器内提交会失败，反之亦然。
   建议 hooks 只在宿主机或只在容器内安装一侧。
3. **文件 IO 性能**：Windows 盘（`E:\Code`）挂载进 Linux 容器，git 大量小文件操作偏慢；
   若很在意，可把代码迁到 WSL 文件系统（`\\wsl$\...`），但会改变现有目录布局。
4. **子 agent**：pi 的 subagent 扩展会 spawn 子 `pi` 进程，镜像内已全局安装，可正常工作。
5. **Orca 联动**：容器内 pi 加载 `orca-*.ts` 扩展时无法回调宿主机 Orca；
   如需避免无谓告警，可在容器用单独的 `PI_CODING_AGENT_DIR`，或接受静默超时。
6. **换行符**：Windows 挂载下注意 Git `core.autocrlf` 配置，避免 shell 脚本 CRLF 问题。
7. **架构差异**：若新电脑是 ARM（如骁龙本），`docker save` 的 x86_64 镜像需平台模拟或重新构建；
   构建时可显式 `--platform linux/amd64`。

---

## 7. 备选方案：脚本化装机（可能更省心）

如果目的只是"一两年换一次电脑少装软件"，**`setup.ps1` + 加密配置备份**往往比 Docker 更简单：

```powershell
winget install Git.Git
winget install OpenJS.NodeJS.LTS
winget install Python.Python.3.11
npm install -g @earendil-works/pi-coding-agent@1.12.0 @anthropic-ai/claude-code@2.1.358
python -m pip install pymysql pymssql pyyaml openpyxl -r requirements-dev.txt
pre-commit install
```

Docker 的价值在于**环境一致性、隔离、与 CI 对齐、随时销毁重建**；
代价是挂载、网络、Git hooks、IO 性能等摩擦。两者不冲突——
本文的 Dockerfile 本身就是一份精确的软件清单，可直接作为 `setup` 脚本的依据。

---

## 8. Docker 与 Linux 的关系、镜像如何上云/跨电脑

### 8.1 Docker 相当于一个 Linux 吗？

**不完全是。** Docker 容器不是完整虚拟机，它与宿主机**共享操作系统内核**：

- **Linux 宿主机**：容器直接共享 Linux 内核，容器里是完整的 Linux 用户态
  （文件系统、bash、apt、Python 等），用起来像一台精简 Linux 机器。
- **Windows 宿主机**：Docker Desktop 会在后台用 **WSL2** 启动一个轻量 Linux 虚拟机提供内核，
  我们构建/运行的是 **Linux 容器**。因此容器里不能运行 `.exe`、Orca、Notepad++ 等 Windows 程序。
- 容器没有独立内核，也不负责硬件驱动；它更像“被隔离的一组进程 + 独立文件系统”。

### 8.2 打包好的镜像能放到云端、其他电脑下载吗？

**可以。** 镜像推送到镜像仓库（registry），换电脑后 `docker pull` 即可：

| 途径 | 适用场景 | 说明 |
|---|---|---|
| **Docker Hub** | 个人公开/少量私有镜像 | 官方默认 registry；私有仓库数量有限额，国内拉取可能慢 |
| **阿里云 ACR / 腾讯云 TCR** | 国内个人或团队 | 有免费个人版，国内下载快；可设命名空间和访问凭证 |
| **内网 GitLab Container Registry** | 公司团队 | 需管理员确认是否启用（通常与 GitLab 主站不同端口），可复用 GitLab 账号权限 |
| **自建 `registry:2`** | 纯内网、离线环境 | 在任意内网 Docker 主机运行；HTTP 需在客户端配 `insecure-registries` |
| **`docker save` / `docker load`** | 不经过云端 | 导出 tar 放移动硬盘、内网网盘，适合一次性迁移或隔离网络 |

典型流程（以 Docker Hub 或 ACR 为例）：

```bash
# 旧电脑：登录、打标签、推送
docker login <registry-domain>
docker tag pi-devbox:1.0 <registry-domain>/<namespace>/pi-devbox:1.0
docker push <registry-domain>/<namespace>/pi-devbox:1.0

# 新电脑：登录后拉取
docker login <registry-domain>
docker pull <registry-domain>/<namespace>/pi-devbox:1.0
```

> ⚠️ 推到云端（包括私有 registry）前务必确认镜像中**没有** `.env`、`models.json`、
> `auth.json`、`.claude` 等含密钥/登录态的文件。本文的镜像只装软件，这些全部通过挂载提供。
> 私有 registry 的访问凭证也要妥善保管，不要写进镜像或提交到 Git。

---

## 9. 工具/资产划分：哪些进镜像，哪些不用

| 工具 / 资产 | 进 Docker 镜像？ | 原因 |
|---|---|---|
| **git** | ✅ **要进** | 容器内需要 clone/pull `dw`、`db_query`，开发流程与 subagent 也依赖 git |
| **glab** | ❌ 不必（可选） | 主要在宿主机建 MR、管 GitLab；容器内用 git + 浏览器即可。需要时也可装单个二进制 |
| **gh** | ❌ 不必（可选） | 用于 GitHub；主仓在内网 GitLab，宿主机保留即可 |
| **dw 数仓仓** | ❌ 不进镜像 | 代码频繁变化；挂载 `E:\Code` 或容器内 `git clone`，不应 bake 进镜像 |
| **db_query 薄壳 skill** | ❌ 不进镜像 | 独立 git 仓，容器内 clone 到 `~/code/claude-skills/sql-query`，`wrapper.py` 自动探测 |
| **`.env`** | ❌ **绝不进镜像** | 含数据库/钉钉密钥，随 `dw` 目录挂载或通过密钥管理注入 |
| **Notepad++（Windows GUI）** | ❌ 不能进 Linux 容器 | 与 Orca 同理；宿主机用 winget 重装，配置在 `%APPDATA%\Notepad++` |
| 容器内文本编辑 | 可用 vim/nano | 但更推荐继续用宿主机编辑器修改挂载的 `E:\Code`，文件共享、互不影响 |

容器内首次准备代码（若不通过 `E:\Code` 挂载）：

```bash
mkdir -p ~/code/claude-skills
git clone http://192.168.50.71:8088/dw/db_query.git ~/code/claude-skills/sql-query
git clone http://192.168.50.71:8088/dw/dw.git ~/code/dw   # 仓库地址以实际为准
```

> 若 `dw` 已通过 `E:\Code` 挂载进容器，不要在同一路径重复 clone，二选一。
> 内网 GitLab 的 clone 凭据可通过 SSH agent 转发、Git Credential Manager 或一次性 token 提供，
> 不要把 token 写进 Dockerfile。

Notepad++ 新电脑安装与配置迁移：

```powershell
winget install Notepad++.Notepad++
```

```bash
# 旧电脑迁移个人配置（可选）
tar -czf notepadpp-config.tar.gz -C "$APPDATA" Notepad++
# 新电脑解压到 %APPDATA% 后重启 Notepad++
```

---

## 10. 本机环境基线（2026-12-26 调查）

| 项 | 当前值 |
|---|---|
| OS shell | Windows + Git Bash（`E:\Code\dw`） |
| Node | v26.15.1（`D:\Program Files\nodejs`） |
| npm | 11.21.3 |
| pi | 1.12.0（npm 全局） |
| Claude Code | 2.1.358（`@anthropic-ai/claude-code`，npm 全局） |
| Python | 3.11.9（`%LOCALAPPDATA%\Programs\Python\Python311`） |
| 已装 Python 包 | pymysql 2.2.8、pymssql 2.4.8、pyyaml、openpyxl、sqlfluff 4.3.0、sqlglot 30.8.0、pre-commit |
| Docker | 未安装；WSL2 尚未初始化 |
| Orca | Electron 桌面应用，`D:\Program Files\Orca`，不能容器化 |
| pi 配置 | `~/.pi` 约 8.5 MB |
| Claude 配置 | `~/.claude` 约 51 MB + `~/.claude.json` |
| 数据库 | Doris `192.168.50.89:9030` / `192.168.50.114:9030`；SQL Server `192.168.22.25:1433` / `192.168.22.26:1433` |
| 共享 skill | `C:\Users\Administrator\code\claude-skills\sql-query`（已合入前缀大小写修复 MR !2） |

### 10.1 2026-12-26 当天安装记录

来源：注册表卸载项 `InstallDate=20261226`、程序目录创建时间、npm/pip 安装时间交叉核对。

| 时间 | 软件 / 包 | 版本 | 安装位置 / 方式 |
|---|---|---|---|
| 09:03 | **Orca** | —（Electron 桌面应用） | `D:\Program Files\Orca` |
| 09:11 | **Node.js** | 26.15.1 | `D:\Program Files\nodejs` |
| 09:17 | **GitHub CLI（gh）** | 2.108.0 | `C:\Program Files\GitHub CLI` |
| 09:28 | **pi** | 1.12.0 | npm 全局：`@earendil-works/pi-coding-agent` |
| 09:49 | **Git for Windows** | 2.56.1.2 | `D:\Program Files\Git` |
| 10:00 | **Claude Code** | 2.1.358 | npm 全局：`@anthropic-ai/claude-code` |
| 10:30 | **glab** | 1.141.0 | `%LOCALAPPDATA%\Programs\glab` |
| 14:17 | **Python 3.11.9**（含 Launcher、pip、Tcl/Tk 等组件） | 3.11.9150.0 | `%LOCALAPPDATA%\Programs\Python\Python311` |
| 14:18–14:22 | **Python 依赖** | 见下 | `python -m pip install ...` |

Python 包明细：

- 运行依赖：`pymysql 2.2.8`、`pymssql 2.4.8`、`pyyaml`、`openpyxl`（含 `et_xmlfile`）。
- 开发门禁：`sqlfluff 4.3.0`（连带 `diff-cover`、`jinja2`、`click`、`chardet` 等）、
  `sqlglot 30.8.0`、`pre-commit`（连带 `cfgv`、`identify`、`nodeenv`、`virtualenv` 等）。
- 已执行 `pre-commit install`，写入 `dw/.git/hooks/pre-commit`。

当天获得/产生的代码与文档资产：

| 时间 | 资产 | 说明 |
|---|---|---|
| 10:29 起 | `E:\Code\dw` | 数仓主仓（原有仓库，当天使用） |
| 14:22 | `C:\Users\Administrator\code\claude-skills\sql-query` | 当天 clone；修复命名连接大小写问题并合入 MR !2 |
| 14:49 | `E:\Code\1-docs\pi-devbox-docker.md` | 本说明文档 |

当天**未安装**：Docker / Docker Desktop、Notepad++、WSL2 Linux 发行版。

---

## 11. 本机打包实操教程（2026-12-26 检查）

### 11.1 当前前置条件检查结果

| 检查项 | 结果 | 含义 |
|---|---|---|
| 当前 shell 管理员权限 | ❌ NOT_ADMIN | 启用 Windows 功能、安装 Docker Desktop 需提权 |
| CPU | Intel i5-8350U | 支持 VT-x（`VMMonitorModeExtensions=True`） |
| 固件虚拟化 | ❌ `VirtualizationFirmwareEnabled=False`，systeminfo 显示“固件中已启用虚拟化：否” | **需先进 BIOS/UEFI 开启 Intel VT-x**，否则 WSL2/Docker 无法运行 |
| Docker / WSL2 发行版 | 未安装 | 需安装 Docker Desktop（自带 WSL2 后端） |
| winget 中的 Docker Desktop | ✅ `Docker.DockerDesktop 4.103.0` | 可直接用 winget 安装 |

> 若 BIOS 中确认已启用 VT-x 但 Windows 仍显示关闭，先完成第 2 步启用
> “适用于 Linux 的 Windows 子系统”和“虚拟机平台”，重启后再复查。
> 公司电脑若有 BIOS 密码或安全策略限制，需要联系 IT 处理。

### 11.2 第 1 步：BIOS 开启虚拟化（必须，需重启）

1. 保存工作，重启电脑，在开机自检时按 BIOS 热键：
   - ThinkPad：连续按 **F1**（部分机型先按 Enter 再选 F1）
   - Dell：**F2**；HP：**F10**；其他品牌注意开机画面提示。
2. 找到并启用（名称因品牌而异）：
   - **Intel Virtualization Technology / Intel VT-x / Vanderpool**
   - 如有 **Intel VT-d** 也一并启用。
3. 保存并退出（通常 **F10**）。
4. 进入 Windows 后确认：任务管理器 →「性能」→ CPU → 右下角“虚拟化：已启用”；
   或在 PowerShell 执行：

   ```powershell
   Get-CimInstance Win32_Processor | Select-Object VirtualizationFirmwareEnabled
   # 期望为 True
   ```

### 11.3 第 2 步：安装 Docker Desktop

开始菜单搜索 **PowerShell** → 右键「以管理员身份运行」，执行：

```powershell
winget install -e --id Docker.DockerDesktop `
  --accept-source-agreements --accept-package-agreements
```

安装结束后**注销或重启一次**。然后启动 **Docker Desktop**：

1. 首次启动会提示启用 WSL2 / 接受服务协议，按提示操作，必要时再次重启；
2. 等待左下角鲸鱼图标变为 **Engine running**；
3. 若提示 WSL 版本过旧，在管理员 PowerShell 执行 `wsl --update`。

在普通终端（Git Bash 或 PowerShell）验证：

```bash
docker --version
docker compose version
docker run --rm hello-world
```

能看到 `Hello from Docker!` 即安装成功。

### 11.4 第 3 步：生成构建目录与文件

建议目录：`E:\Code\pi-devbox\`（与 `dw` 平级，**不放进 dw 仓**）。

需要两个文件，内容见本文第 4 章：

```
E:\Code\pi-devbox\
├── Dockerfile
└── compose.yaml
```

也可直接在 Git Bash 中创建目录：

```bash
mkdir -p /e/Code/pi-devbox
```

> 注意：`compose.yaml` 中的挂载路径要与新电脑的实际 Windows 用户名一致；
> 推荐写成 `${USERPROFILE}\.pi:/root/.pi` 形式，避免换电脑后用户名不同导致失效。

### 11.5 第 4 步：构建镜像

在 `E:\Code\pi-devbox` 目录执行（Git Bash 均可）：

```bash
cd /e/Code/pi-devbox
docker compose build
```

首次构建需要下载基础镜像和 npm/pip 包，约 **5–15 分钟**（取决于网络）。
看到 `naming to docker.io/library/pi-devbox:1.0 done` 一类输出即成功。

查看镜像：

```bash
docker images | grep pi-devbox
```

### 11.6 第 5 步：启动并验证

```bash
docker compose run --rm devbox
```

进入容器后依次验证：

```bash
# 工具版本
python --version          # Python 3.11.x
node --version             # v26.x
pi --version               # 1.12.0
claude --version           # 2.1.358
git --version

# 代码与 skill 已挂载
ls /workspaces/dw/.env
ls /root/code/claude-skills/sql-query/scripts/db_query.py

# 数据库连接（默认 Doris）
cd /workspaces/dw
PYTHONUTF8=1 PYTHONIOENCODING=utf-8 \
  python 0-scripts/wrapper.py --sql "SELECT 1 AS ok, DATABASE() AS db"

# 命名连接（需 .env 中有 otc_DB_* / rx_DB_* / dwtest_DB_*）
PYTHONUTF8=1 PYTHONIOENCODING=utf-8 \
  python 0-scripts/wrapper.py --conn otc --sql "SELECT 1 AS ok, DB_NAME() AS db"
```

常见问题：

- **`python` 找不到 / 指向别的版本**：确认 Dockerfile 中 `ln -sf /usr/bin/python3 /usr/local/bin/python` 已执行；
- **wrapper 报找不到 skill**：检查 compose 挂载和 `SQL_QUERY_SKILL` 环境变量；
- **数据库连不上**：先在宿主机确认网络/VPN，再在容器内测试 `nc -zv 192.168.50.89 9030`；
- **pi 启动后 Orca 状态异常**：预期现象，Orca 桌面联动在容器内不可用（见第 2、6 章）。

### 11.7 第 6 步：导出 / 推送到云端（可选）

**导出 tar（适合拷贝到其他电脑或内网网盘）：**

```bash
docker save pi-devbox:1.0 -o /e/Code/pi-devbox/pi-devbox.tar
# 新电脑：
docker load -i pi-devbox.tar
```

**推送到镜像仓库（适合多台电脑 pull）：**

```bash
docker login <registry-domain>
docker tag pi-devbox:1.0 <registry-domain>/<namespace>/pi-devbox:1.0
docker push <registry-domain>/<namespace>/pi-devbox:1.0
# 新电脑：
docker pull <registry-domain>/<namespace>/pi-devbox:1.0
```

再次强调：**镜像中不得包含 `.env`、`models.json`、`auth.json`、`.claude` 等密钥/登录态**；
这些目录只通过 compose 挂载或加密备份迁移。

### 11.8 换电脑时的最短恢复路径

1. 新电脑开启 BIOS 虚拟化 → 安装 Docker Desktop；
2. 恢复代码：clone `dw` 与 `db_query`（或直接拷贝 `E:\Code`）；
3. 恢复 `dw/.env`、`~/.pi`、`~/.claude`、`~/.claude.json`（加密传输）；
4. `docker load -i pi-devbox.tar` 或 `docker pull ...`；
5. 按实际路径调整 `compose.yaml`，`docker compose run --rm devbox`；
6. 重装 Orca / Notepad++ / glab / gh 等宿主机软件。

---

## 12. 2026-12-26 实际安装记录与排障（照此可复现）

本节记录本机从零到 Docker 可用的真实过程，新电脑可直接参考。

### 12.1 实际执行顺序

1. **BIOS 开启 Intel VT-x**（重启进入 BIOS，启用 Intel Virtualization Technology）。
   进入 Windows 后验证：

   ```powershell
   Get-CimInstance Win32_Processor | Select-Object VirtualizationFirmwareEnabled
   # True 表示固件虚拟化已开启
   ```

2. **管理员 PowerShell 安装 Docker Desktop 4.103.0**：

   ```powershell
   winget install -e --id Docker.DockerDesktop `
     --accept-source-agreements --accept-package-agreements
   ```

3. **重启 Windows**。重启后 Docker Desktop 可能不会自动启动，手动从开始菜单启动
   **Docker Desktop**；首次启动会初始化 WSL2。

4. 若引擎起不来，先检查 WSL：

   ```powershell
   wsl --status
   wsl --update
   wsl -l -v
   ```

   本机当时的现象与处理：

   - `wsl --status` 提示 **WSL2 内核需要更新 / 未找到 WSL2 内核文件**；
   - 执行 `wsl --update` 完成安装（输出“正在安装适用于 Linux 的 Windows 子系统”）；
   - 再次启动 Docker Desktop，等待 1–3 分钟，引擎就绪。

5. 验证：

   ```bash
   docker info
   docker run --rm hello-world
   ```

   本机最终状态：Docker Engine 29.10.2、Compose v5.8.1、x86_64、8 CPU、约 4 GB 内存。

### 12.2 Git Bash 中 `docker: command not found`

安装后当前已打开的终端（以及 pi 进程）继承的是旧 PATH。**关闭并重新打开终端**即可；
临时使用可写完整路径：

```bash
"/c/Program Files/Docker/Docker/resources/bin/docker.exe" --version
```

### 12.3 Docker Hub 拉取超时：配置国内镜像加速

本机首次 `docker run hello-world` 报错：

```
failed to resolve reference "docker.io/library/hello-world":
dial tcp ...:443 ... failed to respond
```

这是 Docker Hub 网络不通，不是安装失败。编辑
`C:\Users\Administrator\.docker\daemon.json`，在保留原有配置的前提下加入：

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io",
    "https://docker.1panel.live"
  ]
}
```

重启 Docker Desktop 使配置生效（或托盘菜单 Restart），然后确认：

```bash
docker info --format '{{range .RegistryConfig.Mirrors}}mirror={{.}} {{end}}'
docker run --rm hello-world
```

> 公共加速器可用性会随时间变化；若某个失效，可增删条目后重启。
> 镜像加速只影响 **Docker Hub** 镜像；阿里云 ACR、GHCR、内网 registry 不受影响。

---

## 13. 阿里云 ACR 个人版：从开通到推拉镜像（已按此跑通）

> 结论：**个人版免费**，适合本项目；创建时务必选「个人版」，不要选收费的企业版。
> 本文以华东 1（杭州）为例，其他地域把 `cn-hangzhou` 换成对应地域即可。
> 控制台界面可能更新，按钮名称以阿里云页面为准。

### 13.1 开通并创建个人实例

1. 打开容器镜像服务控制台：<https://cr.console.aliyun.com/>，用阿里云 / 支付宝 / 淘宝账号登录。
2. 首次进入会提示**开通服务**，选择 **个人版**（免费），按提示完成。
3. 首次使用会要求设置 **Registry 登录密码**（固定密码，用于 `docker login`；
   不是阿里云账号密码）。设置并牢记。
4. 在左侧「实例列表」进入个人版实例，记录 **Registry 域名**，例如：

   ```
   registry.cn-hangzhou.aliyuncs.com
   ```

### 13.2 创建命名空间

1. 左侧菜单「命名空间」→「创建命名空间」。
2. 名称建议用你的账号标识（全局唯一，可能被占用，按提示调整）。
   本机实际命名空间为 **`yeyangchen2009`**；最初假设的 `yyc` 无权限，  
   推送报 `insufficient_scope`，换成真实命名空间后成功。
3. 类型选 **私有**（推荐）。

### 13.3 创建镜像仓库

1. 左侧「镜像仓库」→「创建镜像仓库」。
2. 填写：
   - 命名空间：上一步创建的 `yyc`
   - 仓库名称：`pi-devbox`
   - 仓库类型：**私有**
   - 代码源：选 **本地仓库**（我们直接 `docker push`，不绑定 Git 构建）
3. 创建后，仓库完整地址为：

   ```
   registry.cn-hangzhou.aliyuncs.com/yyb/pi-devbox
   ```

4. 进入仓库详情页，可看到官方给出的登录 / 推送命令，与下面基本一致。

### 13.4 登录 Registry（只需一次）

在装有 Docker 的电脑终端执行（替换地域和命名空间无关，只需 registry 域名）：

```bash
docker login --username=<你的阿里云账号名> registry.cn-hangzhou.aliyuncs.com
```

```
docker login --username=叶隐易 crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com
```

- 用户名通常是阿里云账号全名或 RAM 用户名；仓库详情页的「操作指南」会直接给出带用户名的命令。
- 密码输入 **13.1 第 3 步设置的 Registry 密码**，输入时不回显。
- 成功后显示 `Login Succeeded`，凭证保存在 `~/.docker/config.json`，以后推送无需重复登录。

> 若提示 `unauthorized`，可在 ACR 控制台「访问凭证」页重新设置 Registry 密码；
> 如果使用 RAM 子账号，需要授予 `AliyunContainerRegistryFullAccess` 或相应推拉权限。

### 13.5 构建、打标签、推送

前提：已按第 4 章准备好 `E:\Code\pi-devbox\Dockerfile` 并构建出镜像。

```bash
cd /e/Code/pi-devbox

# 1) 构建（若尚未构建）
docker compose build

# 2) 给镜像打完整标签（注意末尾的 :1.0）
docker tag pi-devbox:1.0 \
  registry.cn-hangzhou.aliyuncs.com/yyc/pi-devbox:1.0

# 3) 推送
docker push registry.cn-hangzhou.aliyuncs.com/yyc/pi-devbox:1.0
```

第一次推送会上传所有层（约几百 MB 到 1–2 GB，取决于镜像体积）；
之后只推送变化的层。可在 ACR 控制台「镜像仓库 → 镜像版本」看到 `1.0` tag。

### 13.6 新电脑拉取并运行

新电脑同样先完成第 11.2–11.3 节（虚拟化 + Docker Desktop），然后：

```bash
# 私有仓库需先登录（同一 Registry 密码）
docker login --username=<账号名> registry.cn-hangzhou.aliyuncs.com

# 拉取
docker pull registry.cn-hangzhou.aliyuncs.com/yyc/pi-devbox:1.0

# 验证
docker run --rm registry.cn-hangzhou.aliyuncs.com/yyc/pi-devbox:1.0 pi --version
```

如果使用本文的 compose.yaml，把 `image:` 改成完整地址，例如：

```yaml
services:
  devbox:
    build: .
    image: registry.cn-hangzhou.aliyuncs.com/yyc/pi-devbox:1.0
```

然后：

```bash
docker compose run --rm devbox
```

> `build: .` 与 `image:` 同时存在时，`docker compose run` 可能先尝试本地构建。
> 新电脑若只想用云端镜像，可删掉 `build: .`，或执行
> `docker compose pull && docker compose run --rm devbox`。

### 13.7 换电脑仍需单独恢复的内容

镜像里**只有软件**，以下内容不在 ACR 镜像中，必须另行恢复（见第 5.2 节）：

- `dw` 与 `db_query` 代码（Git clone 即可）；
- `dw/.env`（数据库 / 钉钉密钥，从密码管理器恢复）；
- `~/.pi`（models.json、agents、extensions、sessions）；
- `~/.claude` 与 `~/.claude.json`（或重新 `claude login`）；
- Orca、Notepad++、glab、gh 等宿主机软件。

### 13.8 费用与安全提示

- **个人版 ACR 本身免费**；公网拉取流量/加速的免费额度以阿里云官方计费说明为准，
  个人低频使用通常不会产生费用。不要创建「企业版」实例。
- 仓库建议设为**私有**；即使镜像不含密钥，也避免软件版本和内部路径信息公开。
- 不要把 Registry 密码写进 Dockerfile、compose.yaml、脚本或 Git；
  登录由 `docker login` 写入本机 Docker 配置即可。
- 若怀疑凭证泄露，在 ACR 控制台「访问凭证」重置密码，并在新电脑重新登录。

### 13.9 操作完成后需要提供的信息

为便于后续帮你执行构建和推送，只需提供（**不要提供密码**）：

1. Registry 域名，例如 `registry.cn-hangzhou.aliyuncs.com`；
2. 命名空间，例如 `yyb`；
3. 仓库名（若按教程为 `pi-devbox` 则无需说明）；
4. 登录用的用户名（可选，`docker login` 命令可在终端交互输入）。

---

## 14. 2026-12-26 实战记录：镜像已构建、验证并推送成功

### 14.1 最终成果

| 项 | 值 |
|---|---|
| 构建目录 | `E:\Code\pi-devbox\`（Dockerfile、compose.yaml、.dockerignore） |
| 本地镜像 | `pi-devbox:1.0`（解压后约 1.9 GB；压缩层约 562 MB） |
| ACR 完整地址 | `crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.0` |
| 镜像 digest | `sha256:efd9d4aac2179cbeed340904a9273c8dd7fa5b5e50972139cf12957ce0ab45a0` |
| 容器内版本 | Python 3.11.2、Node v26.15.1、pi 1.12.0、Claude Code 2.1.358、git 2.39.5 |
| 依赖验证 | pymysql / pymssql / pyyaml / openpyxl / sqlfluff / sqlglot 均可导入 |
| 数据库验证 | default、dwtest（Doris）与 otc、rx（SQL Server）在容器内均 `SELECT 1` 成功 |
| 云端拉取验证 | 删除本地 ACR 标签后重新 `docker pull` 成功，远端镜像可正常运行 |

### 14.2 实际完整操作流程（可复述版）

```bash
# 0) 确认 Docker 就绪
docker info

# 1) 进入构建目录
cd /e/Code/pi-devbox

# 2) 构建（关键：--provenance=false，否则 ACR 个人版推送报错，见 14.3 坑 4）
docker build --provenance=false -t pi-devbox:1.0 .

# 3) 登录 ACR（首次需要；输入 Registry 密码）
docker login --username=<ACR用户名> \
  crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com

# 4) 打标签
docker tag pi-devbox:1.0 \
  crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.0

# 5) 推送
docker push \
  crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.0

# 6) 使用（compose 已指向云端镜像）
docker compose run --rm devbox
```

### 14.3 踩过的坑与解决办法

#### 坑 1：阿里云「镜像加速器」对本机返回 403

配置控制台的专属加速器 `https://v0bbs4d9.mirror.aliyuncs.com` 后，拉取报：

```
unexpected status from HEAD request ... 403 Forbidden
This request is forbidden. Please proceed to ... ACR镜像加速器功能调整公告
```

原因：根据阿里云 2024-07-02 的调整公告，**镜像加速器仅限在阿里云公网云产品（如 ECS）上使用**，
公司/家庭电脑不在适用范围。该方案在本机不可行，已从 `daemon.json` 移除。

#### 坑 2：Docker Hub 与多个公共加速器大层下载卡死

现象：`hello-world`、alpine 等小镜像可拉取，但 `node:26-bookworm-slim`、
`python:3.11-slim` 的大层长时间 0 进度；排查发现 blob 重定向到 CDN 后 SSL 握手超时。

**最终可行方案**：显式使用 `docker.1panel.live` 前缀拉取：

```bash
docker pull docker.1panel.live/library/node:26-bookworm-slim
docker tag docker.1panel.live/library/node:26-bookworm-slim node:26-bookworm-slim
```

随后 Dockerfile `FROM node:26-bookworm-slim` 直接命中本地镜像，构建不再依赖外网。

> 经验：公共加速器可用性随时间/网络变化，某个源卡住时换源或显式带域名前缀拉取，
> 不要在一棵树上等太久。

#### 坑 3：推送报 `insufficient_scope: authorization failed`

```
push access denied, repository does not exist or may require authorization:
server message: insufficient_scope: authorization failed
```

原因：标签里的命名空间 `yyb` 不是本账号可用的命名空间（或仓库未创建）。
改为控制台实际命名空间 `yeyangchen2009`、并确认仓库 `pi-devbox` 已创建后解决。

#### 坑 4：层全部 Pushed，但最后 `unknown manifest class for application/vnd.oci.empty.v1+json`

原因：Buildx 默认附加 OCI attestation/provenance 清单，ACR 个人版不支持该 manifest 类型。
解决：构建时关闭 provenance（和 sbom）：

```bash
docker build --provenance=false --sbom=false -t pi-devbox:1.0 .
```

重新 push 即成功（已存在的层显示 `Layer already exists`，只补传 manifest）。

### 14.4 新电脑完整恢复步骤（最终版）

1. **开启 BIOS 虚拟化**，安装 Docker Desktop，确认 `docker run --rm hello-world` 可用；
   若 WSL 异常，执行 `wsl --update`。
2. 恢复代码与配置（这些**不在镜像里**）：
   - clone `dw`、`db_query`，或拷贝 `E:\Code`；
   - 恢复 `dw/.env`；
   - 恢复 `~/.pi`、`~/.claude`、`~/.claude.json`（或重新登录 Claude）。
3. 登录 ACR 并拉取镜像：

   ```bash
   docker login --username=<ACR用户名> \
     crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com
   docker pull \
     crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.0
   ```

4. 把 `E:\Code\pi-devbox\compose.yaml` 拷到新电脑（或放进私有 dotfiles 仓），
   按实际 Windows 用户名确认 `${USERPROFILE}` 挂载，然后：

   ```bash
   cd E:\Code\pi-devbox
   docker compose run --rm devbox
   ```

5. 容器内验证：

   ```bash
   pi --version && claude --version && python --version
   cd /workspaces/dw
   python 0-scripts/wrapper.py --sql "SELECT 1"
   ```

6. 宿主机另行安装：Orca、Notepad++、glab、gh（按需）。

### 14.5 后续更新镜像的流程

修改 Dockerfile（例如升级 pi 版本）后：

```bash
cd /e/Code/pi-devbox
docker build --provenance=false -t pi-devbox:1.1 .
docker tag pi-devbox:1.1 \
  crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.1
docker push \
  crpi-l34z2lmmg7me09xf.cn-guangzhou.personal.cr.aliyuncs.com/yeyangchen2009/pi-devbox:1.1
```

然后把 compose 的 tag 从 `1.0` 改成 `1.1`。建议保留旧 tag 以便回滚；
不要只用 `latest` 反复覆盖，否则新电脑无法确定拉到的是哪一版。

### 14.6 安全检查

- 构建上下文有 `.dockerignore`，排除 `.env`、`models.json`、`auth.json`、`sessions` 等；
- Dockerfile 中不含任何密钥；
- ACR 仓库为私有，拉取需要登录；
- 登录密码只存在于 Docker Desktop 凭证库，未写入本文档、脚本或 Git。

