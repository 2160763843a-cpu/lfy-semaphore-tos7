# Semaphore（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-semaphore`，发布者：`LFY`）由第三方开发者基于开源项目 **semaphore（MIT）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Semaphore project, MIT License）。
>
> - 上游开源仓库：<https://github.com/semaphoreui/semaphore>（MIT License）
> - 上游官方文档：<https://semaphoreui.com/docs>
> - 官方容器镜像：`semaphoreui/semaphore:v2.20.26`（Docker Hub，Alpine 3.24，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `semaphoreui/semaphore:v2.20.26`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `2.20.26`（镜像标签中的 `v` 前缀遵循上游 Docker Hub 发布命名 `v2.20.26`）。

## 简介

Semaphore 是一款现代化的开源自托管 DevOps 自动化 Web 管理平台，官方容器镜像已预置 Ansible、OpenTofu、Terraform、Terragrunt、Python3、Git 与 OpenSSH 客户端，所有项目配置、加密密钥库与任务审计日志均保存在您的本地 TerraMaster NAS 中：

- 支持编排、手动触发与定时调度 **Ansible**、**Terraform**、**OpenTofu**、**Terragrunt**、**PowerShell** 与 **Bash** 任务
- 提供直观的 Web UI、实时流式任务日志、历史审计、角色权限控制（RBAC）与加密凭证库（Key Store）
- 内置轻量纯 Go SQLite 嵌入式数据库，开箱即用无需额外部署 MySQL / PostgreSQL
- 100% 本地隐私数据留存，无外网遥测或在线强制校验

## 重要上游变更说明：嵌入式数据库已切换为 SQLite（BoltDB 自 v2.19+ 已移除）

> **上游数据库变更提示**：Semaphore 上游自 **v2.19+** 起已彻底移除旧版 BoltDB 支持（在 `v2.20.26` 中配置 `SEMAPHORE_DB_DIALECT=bolt` 会直接触发 `panic("BoltDB is not supported starting from version 2.19")` 并报错退出）。
>
> 因此，本包采用上游官方内置的纯 Go **SQLite** 嵌入式数据库（`SEMAPHORE_DB_DIALECT=sqlite`，WAL 模式），无需外部 MySQL / PostgreSQL 即可开箱即用，数据库文件持久化保存在 `/Volume<N>/DockerAppData/lfy-semaphore/data/database.sqlite`。如需在大型团队场景使用外部 MySQL / PostgreSQL，可按上游文档替换 `SEMAPHORE_DB_*` 环境变量。

## 非 root（`1001:1001`）、零硬编码密钥与 100% 离线架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与零硬编码凭据红线，采用 **`semaphoreui/semaphore:v2.20.26` + `user: "1001:1001"`**：

1. **原生非 root `user: "1001:1001"`**：
   - 上游 `Dockerfile` 预置专用非 root 用户 `semaphore`（UID `1001`），并将 `/var/lib/semaphore`、`/tmp/semaphore`、`/etc/semaphore`、`/opt/semaphore` 与 `/home/semaphore` 属主设为 `1001:0`。
   - 显式声明 `user: "1001:1001"` 既与全部镜像内置目录所有者 UID `1001` 完全匹配，又避免使用 GID `0`；TOS 7 安装阶段按 §9.6.1 自动将 `./data`（`/Volume<N>/DockerAppData/lfy-semaphore/data`）属主设置为 `1001`，配合 `SEMAPHORE_CONFIG_PATH=/var/lib/semaphore/config` 与 `SEMAPHORE_DB_PATH=/var/lib/semaphore` 单卷持久化，全程零 root 命令与零权限报错。
2. **零硬编码密码与密钥的原子首次引导**：
   - 保留 `/sbin/tini --` 信号回收机制，入口包装器在 `umask 077` 下仅当首次启动（`/var/lib/semaphore/config/config.json` 尚不存在）且用户未提供 `SEMAPHORE_ADMIN_PASSWORD` / `SEMAPHORE_ADMIN_PASSWORD_FILE` 时，调用 `python3 -c 'import secrets; print(secrets.token_urlsafe(24))'` 生成 32 位 CSPRNG 随机初始密码，以 `0600` 权限原子写入 `/var/lib/semaphore/.initial-admin-password` 并通过 `SEMAPHORE_ADMIN_PASSWORD_FILE` 传递给 `/usr/local/bin/server-wrapper`（**绝不向容器 stdout/stderr 输出任何明文密码或密钥**）。
   - `semaphore setup` 在首次生成 `data/config/config.json` 时自动通过 CSPRNG 生成独立的 32 字节 `cookie_hash`、`cookie_encryption` 与 `access_key_encryption` 加密密钥并持久落盘。
3. **100% 离线启动与本地隐私声明**：
   - 前端静态资源完全内嵌在 Go 二进制中，无外部 CDN、无遥测、无启动期在线更新检查，且 `config/` 默认无 `requirements.txt`（跳过 `pip3 install`），支持 100% 离线启动。
   - **本地隐私说明**：本应用仅在本地 NAS 存储您创建的项目、密钥库与任务日志，不向任何第三方上传使用数据；仅在您主动配置并触发 Ansible / Git / Terraform 等自动化任务时，容器才会按您的配置访问对应目标主机或代码仓库。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Semaphore（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-semaphore-x86_64.tar.gz` / `lfy-semaphore-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `semaphoreui/semaphore:v2.20.26`、创建 `./data` 目录并将属主设置为 `1001:1001`，随后自动完成首次初始化并启动服务。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-semaphore/data`（含 `database.sqlite` 与 `config/config.json`）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-semaphore-x86_64.tar.gz` 与 `lfy-semaphore-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次登录与使用指南

1. **获取首次随机管理员密码**：
   - 初始管理员用户名为 **`admin`**（邮箱 `admin@semaphore.local`）。
   - 为符合日志安全规范，随机初始密码**不会打印到容器日志**，而是保存在宿主机文件（权限 `0600`）：
     ```bash
     cat /Volume<N>/DockerAppData/lfy-semaphore/data/.initial-admin-password
     ```
     （也可在 TOS 文件管理 / SSH 中打开对应卷路径读取该 32 位随机密码。）
2. **登录并立即修改密码**：
   - 点击桌面图标或访问 `http://<您的NAS局域网IP>:18083`（新标签页打开），使用用户名 `admin` 与上述初始密码登录。
   - 本应用采用端口映射模式与 Semaphore 独立账号体系；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
   - **安全建议**：首次登录后请**立即在右上角账号设置中修改为您的专属强密码**，并**删除** `/Volume<N>/DockerAppData/lfy-semaphore/data/.initial-admin-password` 文件。
3. **数据备份（关键）**：
   - 请务必同步定期备份 `/Volume<N>/DockerAppData/lfy-semaphore/data/database.sqlite` 与 `/Volume<N>/DockerAppData/lfy-semaphore/data/config/config.json`（`config.json` 内含用于解密数据库凭证库的 `access_key_encryption` 密钥；若丢失该密钥，已保存的 SSH/Vault 凭据将无法解密）。
4. **公网访问与 HTTPS 反向代理**：
   - 如需公网访问，请通过 TOS 反向代理或 Nginx / Caddy / Traefik 配置 **HTTPS 反向代理**（启用 WebSocket 转发以保证任务实时日志正常刷新）指向 `http://<您的NAS局域网IP>:18083`，并在容器环境变量中设置 `SEMAPHORE_WEB_ROOT=https://<您的域名>`（或同步更新 `config/config.json` 中的 `web_host`）。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18083` | `3000` | TCP (HTTP) | Semaphore Web 管理界面、REST API、WebSocket 实时任务日志与 `/api/ping` 健康检查入口（公网访问请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18083` | 提供 Semaphore Web UI 与 API 服务（桥接网络端口映射 `18083:3000`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-semaphore/data` | 挂载至容器内 `/var/lib/semaphore`（`./data:/var/lib/semaphore`），持久化保存 SQLite 数据库、`config/config.json` 与首次引导密码文件 |
| 用户：`lfy-semaphore`（TOS 平台用户）/ `1001:1001`（容器内非 root `semaphore` UID `1001`） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1001` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-semaphore/data`（容器内 `/var/lib/semaphore`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-semaphore/data/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `database.sqlite` | Semaphore 主 SQLite 数据库（用户、项目、清单、加密凭证库、模板与任务历史，`SEMAPHORE_DB_DIALECT=sqlite`） | SQLite3 | 首次启动自动创建 | 随任务历史记录增长，建议定期备份 | 持久化：重启与重装均保留 |
| `database.sqlite-wal`、`database.sqlite-shm` | SQLite WAL 预写日志与共享内存索引（`journal_mode=WAL`） | 二进制 | 运行读写期间自动创建 | SQLite 自动 checkpoint 回收 | 临时运行时文件：正常停止时自动合并清理 |
| `config/config.json` | Semaphore 主配置文件（含数据库路径及首次自动生成的 `cookie_hash`、`cookie_encryption`、`access_key_encryption`） | JSON | 首次启动由 `semaphore setup` 自动生成 | < 4 KB（含核心加密密钥，请务必与数据库同步备份） | 持久化：重启与重装均保留 |
| `.initial-admin-password` | 首次启动自动生成的 32 位 CSPRNG `admin` 初始密码（模式 `0600`） | 纯文本 | 仅首次初始化且未提供外部密码环境变量时创建 | 固定 33 字节；首次登录改密后建议用户手动删除 | 用户改密后可删除的初始凭证文件 |
| `config/requirements.txt`（可选） | 用户自定义 Python/Ansible 额外依赖声明文件 | 文本 | 仅由用户按需自行放入 | < 1 MB | 可选持久化配置文件 |
| 容器内部临时路径（非持久化，仅限容器可写层）：`/tmp/semaphore/` | 任务执行工作区、临时 Git 仓库克隆、临时 Inventory 与运行时密钥文件（属主 `1001:0`） | 临时文件 / 目录 | 执行自动化任务时创建 | 仅驻留容器临时层，不写入宿主机 `/tmp` | 临时：随容器重建自动重置 |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动、HTTP 请求与任务调度日志（输出至 stdout/stderr，不含明文密码） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-semaphore` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}` 与 `SEMAPHORE_SCHEDULE_TIMEZONE=${TZ:-Asia/Shanghai}`：容器与定时任务双时区对齐（镜像内置 `tzdata`）
  - `SEMAPHORE_DB_DIALECT=sqlite`、`SEMAPHORE_DB_PATH=/var/lib/semaphore`：启用官方内置纯 Go SQLite 数据库
  - `SEMAPHORE_CONFIG_PATH=/var/lib/semaphore/config`：将生成的 `config.json` 持久化至 `./data/config/`
  - `SEMAPHORE_TMP_PATH=/tmp/semaphore`：任务执行临时目录（属主 UID `1001` 可写）
  - `SEMAPHORE_INTERFACE=0.0.0.0` 与 `SEMAPHORE_PORT=3000`：容器内监听地址与非特权端口
  - `SEMAPHORE_ADMIN=admin`、`SEMAPHORE_ADMIN_NAME=Semaphore Admin`、`SEMAPHORE_ADMIN_EMAIL=admin@semaphore.local`：首次引导默认管理员元信息（密码由入口动态 CSPRNG 生成并经 `SEMAPHORE_ADMIN_PASSWORD_FILE` 注入，绝不硬编码）
- **健康检查**：每 `30s` 通过镜像内置 `curl` 执行 `curl -fsS http://127.0.0.1:3000/api/ping | grep -q '^pong$'`（`timeout: 5s`、`retries: 3`、`start_period: 30s`），探测免认证、100% 离线的 `/api/ping` 端点。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 18083`，`protocol: http`）。

## 本地构建

在 `lfy-semaphore/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-semaphore
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-semaphore.lang`、`lfy-semaphore.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-semaphore-x86_64.tar.gz`
- `dist/lfy-semaphore-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-semaphore-tos7/issues>
- 上游官方文档：<https://semaphoreui.com/docs>
- 上游项目仓库：<https://github.com/semaphoreui/semaphore>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Semaphore 功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 2.20.26
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `semaphoreui/semaphore:v2.20.26`
- 配置原生非 root 用户（`1001:1001`）、端口映射 `18083:3000`、内置 SQLite 数据库（`SEMAPHORE_DB_DIALECT=sqlite`，适配上游 v2.19+ 移除 BoltDB 变更）、持久化目录 `./data:/var/lib/semaphore`、`/sbin/tini --` 零硬编码密码 CSPRNG 原子首次引导、`/api/ping` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-semaphore.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Semaphore**（<https://github.com/semaphoreui/semaphore>，`Copyright (c) 2021 Denis Gukov` / `Copyright (c) 2014-2021 Castaway Labs LLC`）采用 **MIT License** 开源，完整未删节的上游 MIT 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `semaphoreui/semaphore:v2.20.26` 镜像，未修改或重新编译任何上游 Semaphore 源码或二进制文件。

## Privacy & third-party disclosure

Privacy policy: https://github.com/2160763843a-cpu/lfy-semaphore-tos7/blob/main/PRIVACY.md
The app makes no third-party API calls and has no telemetry; tasks connect
only to hosts you configure. All data stays in
`DockerAppData/lfy-semaphore/data` on your NAS.
