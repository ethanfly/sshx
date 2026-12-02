<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo.svg">
    <img src="assets/logo.svg" alt="sshx - Modern SSH Host Manager" width="780">
  </picture>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@ethanfly/sshx"><img src="https://img.shields.io/npm/v/@ethanfly/sshx?color=22d3ee&labelColor=0f172a&logo=npm" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/@ethanfly/sshx"><img src="https://img.shields.io/npm/dm/@ethanfly/sshx?color=818cf8&labelColor=0f172a" alt="npm downloads"></a>
  <a href="https://github.com/ethanfly/sshx/actions"><img src="https://img.shields.io/github/actions/workflow/status/ethanfly/sshx/build.yml?branch=master&color=34d399&labelColor=0f172a&label=build" alt="build status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-e879f9?labelColor=0f172a" alt="license"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/node-%3E%3D22.12-67e8f9?labelColor=0f172a&logo=node.js&logoColor=67e8f9" alt="node version"></a>
</p>

<p align="center">
  <b>现代化跨平台 SSH 客户端与主机管理工具</b><br>
  终端交互 TUI · 快速命令行 CLI · AI Agent 原生 MCP 协议支持
</p>

---

# sshx

跨平台 SSH 客户端。TypeScript + Node.js 实现，提供三种用法：

- **CLI**：命令行连接、执行、SFTP、隧道，以及主机增删改查
- **TUI**：交互式主机启动器，操作方式参考 [sshs](https://github.com/quantumsheep/sshs)
- **MCP**：给 AI Agent 用的 Model Context Protocol 服务

支持 Linux、macOS、Windows。不依赖本机 C++ 编译。

## 功能

- 密码、私钥（Ed25519 / RSA，可带口令）、SSH Agent 认证
- 主机配置里保存的密码会在 CLI 和 TUI 连接时自动使用，不再询问
- **分屏会话与实时监控看板**：连接后右侧实时展示 IP、账号、CPU、内存、硬盘、网络吞吐、NVIDIA 显卡状态，支持多路 CPU、多块硬盘、多网卡、多显卡；按 `F2` 自由折叠/展开（可在 `config.json` 中配置 `sidebarDefault` 与 `sidebarHotkey`）
- **备用屏幕与边界隔离**：采用 Alternate Screen Buffer 与 DECAWM 终端防护，无缝隔绝历史滚动遮挡，像素级边框对齐
- **端到端加密云同步（`sshx sync`）**：支持 WebDAV（坚果云 / Nextcloud / 群晖）与 GitHub Gist，AES-256-GCM 客户端加密保护
- 主机增删改查，标签、备注、跳板机（ProxyJump）、ProxyCommand
- 导入 OpenSSH `~/.ssh/config`，导入 / 导出 JSON 配置
- 本地转发 `-L`、远程转发 `-R`、SOCKS5 动态转发 `-D`
- SFTP 列目录、上传、下载、删除
- SFTP 上传先写远端临时文件再改名；覆盖已有文件需要服务器支持 OpenSSH POSIX rename 扩展，否则为保护原文件会拒绝覆盖
- 会话可录制成 Asciinema v2 `.cast`
- 主机密钥校验，写入 `~/.ssh/known_hosts`

## 环境要求

- Node.js 22.12 或更高（依赖 `commander@15` 要求）
- npm、pnpm 或 yarn 任一即可

## 安装

### 通过 npm 全局安装（推荐）

```bash
npm install -g @ethanfly/sshx
```

使用 pnpm 或 yarn 安装：

```bash
pnpm add -g @ethanfly/sshx
# 或
yarn global add @ethanfly/sshx
```

安装完成后，在终端直接输入 `sshx` 即可默认进入 TUI 启动器：

```bash
sshx --help
sshx
```

### 免安装直接体验

```bash
npx @ethanfly/sshx
```

### 从源码安装

```bash
git clone https://github.com/ethanfly/sshx.git
cd sshx
npm install
npm run build
npm link
```

使用 pnpm 时把上面的 `npm` 换成 `pnpm`。`npm link` 之后，任意目录都可以直接运行 `sshx`。

确认安装：

```bash
sshx --help
sshx --version
```

不想全局链接时，在仓库目录里用：

```bash
node bin/sshx.js --help
```

### 仅作为当前项目的命令

```bash
npm install
npm run build
npx sshx host list
```

### 配置文件位置

三端共用同一份配置：

| 系统 | 目录 |
|------|------|
| Linux / macOS | `~/.config/sshx/`（或 `$XDG_CONFIG_HOME/sshx`） |
| Windows | `%APPDATA%\sshx\` |

- `hosts.json`：主机列表。密码和私钥路径写在这里，文件权限 `0600`
- `config.json`：客户端设置
- `keys/`：`sshx keygen` 生成的密钥

换机器时拷贝整个目录，或：

```bash
sshx host export hosts.json
# 到另一台机器
sshx host import hosts.json
```

也可以用环境变量改位置：

```bash
export SSHX_CONFIG_DIR=~/shared/sshx
export SSHX_HOSTS_FILE=~/shared/sshx/hosts.json
export SSHX_CONFIG_FILE=~/shared/sshx/config.json
```

## 快速开始

```bash
# 保存一台用密码登录的主机
sshx host add --name dev --host 192.168.1.10 --username root \
  --auth password --password 'your-password'

# 保存一台用私钥登录的主机
sshx host add --name prod --host 10.0.0.5 --username ubuntu \
  --auth key -i ~/.ssh/id_ed25519

# 列出、查看、修改、删除
sshx host list
sshx host show dev
sshx host edit dev --port 2222
sshx host remove dev

# 直接输入 sshx，默认直接打开交互式 TUI 启动器
sshx

# 也可以在打开 TUI 时预先输入搜索词或指定配色
sshx -s "prod"
sshx --color dracula

# 带有目标参数时直接连接；已保存密码的主机会自动填入密码，不再询问
sshx dev
sshx connect prod

# 不进交互界面，直接执行一条命令
sshx exec dev "uname -a"
```

> **提示**：命令行直接输入 `sshx` 不带子命令时，默认直接进入 TUI 交互式启动器。也可显式运行 `sshx tui`。

## CLI

```bash
sshx connect user@192.168.1.100 -p 22
sshx connect internal-db -J bastion
sshx connect prod --record session.cast
sshx connect user@example.com -L 8080:localhost:80 -D 1080

sshx exec user@example.com "uptime" --json
sshx sftp ls user@example.com /var/log
sshx sftp get user@example.com /var/log/syslog ./syslog
sshx sftp put user@example.com ./config.json /etc/myapp/config.json
sshx sftp rm user@example.com /tmp/old.log

sshx tunnel user@remote -L 8080:127.0.0.1:80 -D 1080
sshx tunnel user@remote -R 9000:localhost:3000

sshx ls
sshx host list --json
sshx host list --json --show-secrets
sshx host show prod --json
sshx host test prod
sshx host import-ssh-config
sshx host export hosts.json
sshx host import hosts.json

sshx keygen -t ed25519 -f ~/.ssh/id_ed25519_new -C "me@laptop"
```

`sshx exec` 默认最多缓存 32 MiB 的标准输出与错误输出总和；大输出可用 `--max-output-bytes` 调整。`--timeout`（秒）从请求 SSH 命令通道开始计时。

`-R 9000:localhost:3000` 在远端监听 `9000`，转发到运行 `sshx` 的本机 `localhost:3000`。

`sshx keygen` 生成 OpenSSH 格式的 Ed25519 密钥。如果指定的私钥或对应的 `.pub` 文件已存在，请改用新路径；命令不会覆盖旧文件。

`sshx host add` 不带参数时会进入交互向导。常用参数：

| 参数 | 含义 |
|------|------|
| `-n, --name` | 配置名称 |
| `-H, --host` | 地址 |
| `-p, --port` | 端口，默认 22 |
| `-u, --username` | 用户名 |
| `-a, --auth` | `key` 或 `password` |
| `--password` | 要保存的密码 |
| `-i, --identity` / `-k, --key` | 私钥路径 |
| `-J, --jump` | 跳板机配置名 |
| `-t, --tags` | 标签 |
| `--notes` | 备注 |
| `-f, --force` | 明确允许替换同名主机，保留原主机 ID |

主机名不区分大小写；同名主机默认不覆盖。`--force` 替换到不同连接目标时，不沿用旧目标的认证和代理设置。

`sshx sftp rm -r` 删除目录时，目录里的符号链接只会被删除，不会遍历它指向的目录。

## TUI

```bash
sshx tui
sshx tui -s "prod web"
sshx tui --color dracula
sshx tui --sort fancy
```

`--color` 可选 `default`、`dracula`、`nord`、`catppuccin`。`--sort` 可选 `name`（默认）、`none`（保持保存顺序）、`fancy`（收藏优先，其次最近连接）。

| 按键 | 作用 |
|------|------|
| `/` | 进入实时搜索模式（输入关键词，空格分隔表示 AND；支持粘贴；`Ctrl-U` 清空；`Esc` 退出搜索模式） |
| ↑ ↓ / k j / Ctrl-K Ctrl-J | 移动 |
| PgUp PgDn / Home End | 翻页、跳到头尾 |
| Enter | 连接。已保存密码自动填入，结束后回到列表 |
| a | 新建主机 |
| e | 编辑选中主机（清空可选字段后保存会清除原值） |
| d | 删除（需要输入 `yes`） |
| t | 测试延迟 |
| S | 云同步（选择 `pull` / `push` / `overwrite`，按需输入主密码） |
| i | 导入 `~/.ssh/config` |
| * | 收藏 / 取消收藏 |
| Ctrl-R | 从磁盘重新加载 |
| Esc | 搜索模式下退出搜索；普通模式下先清空过滤词，无过滤词时退出 |
| Ctrl-C | 退出 |

新建和编辑表单里：Tab 或 ↑↓ 切换字段，Ctrl-S 保存，Esc 取消。密码显示为 `*`。

## 实时监控分屏会话

连接任意主机后，`sshx` 会在窗口右侧自动开启实时系统监控看板（终端宽度 ≥ 90 列时默认开启）。下面是一台双路 CPU、两块数据盘、两张网卡、4 张显卡的服务器：

```
┌────────────────────────────────┐
│ ✦ sshx monitor [F2]            │
├─ 📌 SYSTEM ────────────────────┤
│ User: root @ gpu-node-01       │
│ IP:   10.0.0.62                │
│ OS:   Ubuntu 22.04.5 LTS       │
│ Up:   37 days                  │
├─ ⚡ CPU · 128C ────────────────┤
│ 2× Intel Xeon Gold 6462C       │
│ ALL  ███░░░░░░░░░░░░░░░░ 14.0% │
│ CPU0 ██░░░░░░░░░░░░░░░░░ 10.0% │
│ CPU1 ████░░░░░░░░░░░░░░░ 22.0% │
│ Load: 12.10 11.80 11.42        │
├─ 🧠 MEMORY ────────────────────┤
│ ██████████░░░░░░░░░░░░░░░  40% │
│ Used: 402.3G / 1007.4G         │
├─ 💾 DISK ×2 ───────────────────┤
│ /                  231G / 491G │
│ █████████████░░░░░░░░░░░░  50% │
│ /data              1.7T / 1.9T │
│ ███████████████████████░░  92% │
├─ 🌐 NETWORK ×2 ────────────────┤
│ eth0                 10.0.0.62 │
│  ↓ 974.6 KB/s  ↑ 2.9 MB/s      │
│ eth1             192.168.10.62 │
│  ↓ 48.7 KB/s   ↑ 19.5 KB/s     │
├─ 🎮 GPU ×4 ────────────────────┤
│ #0 L40S            64°C 37/45G │
│ UTIL ████████████████████  98% │
│ #1 L40S             31°C 0/45G │
│ UTIL ░░░░░░░░░░░░░░░░░░░░   0% │
│ #2 RTX 4090        58°C 22/24G │
│ UTIL ███████████████░░░░░  77% │
│ #3 RTX 4090       35°C 1.2/24G │
│ UTIL █░░░░░░░░░░░░░░░░░░░   3% │
└────────────────────────────────┘
```

看板内容：

| 区块 | 多设备时的展示 |
|------|----------------|
| CPU | 多路服务器显示 `2× 型号`，总占用之外每颗 CPU（物理插槽）单独一条占用条 |
| 硬盘 | 列出所有真实挂载点（自动排除 tmpfs、overlay、loop、`/boot`、容器层等），根分区在前，其余按容量从大到小 |
| 网络 | 每张网卡单独显示 IP 与上下行速率（自动排除 `lo`、`docker*`、`veth*`、`br-*` 等虚拟网卡，以及未启用且无 IP 的网卡） |
| 显卡 | 通过 `nvidia-smi` 读取全部 NVIDIA 显卡，逐卡显示温度、显存、利用率 |

终端高度不够时，看板会自动从详细视图切换到每设备一行的紧凑视图，所有设备都会列出；只有在实在放不下时才把末尾的设备折叠成 `… +N more`。

- **分屏会话**：左侧为完整 PTY 远程交互终端，右侧为监视看板。
- **快捷键**：会话中随时按 **`F2`** 即可一键折叠或展开右侧看板（折叠后终端铺满 100% 宽度；可在 `config.json` 设置 `"sidebarHotkey": "f2+ctrl-o"` 同时启用 `Ctrl+O`，或 `"sidebarDefault": "never"` 默认关闭）。
- **命令行选项**：若不希望显示看板，添加 `--no-sidebar` 参数即可：
  ```bash
  sshx connect prod --no-sidebar
  sshx prod --no-sidebar
  ```

## 云同步（sshx sync）

`sshx sync` 提供**端到端加密（E2EE）**的配置同步能力。导出的主机数据在离开本机前全部使用 **AES-256-GCM + Scrypt** 通过你的主密码加密，即便第三方云盘泄露也无法解密配置、密码与私钥路径。

### 1. 配置同步源

```bash
sshx sync setup
```

通过交互向导配置，支持两种提供商：
- **WebDAV**：坚果云、Nextcloud、ownCloud、群晖 NAS、Alist 等
- **GitHub Gist**：使用 Personal Access Token 自动创建/更新私有密文 Gist

> **GitHub Gist 提示**：
> - **Token 权限**：建议使用 GitHub [Classic Personal Access Token](https://github.com/settings/tokens/new) 并勾选 **`gist`** 权限（Create gists）。
> - **Gist ID 说明**：在交互向导中，`Existing Gist ID` **直接回车留空**即可，`sshx sync push` 会自动在您的 GitHub 上创建名为 `sshx-hosts.enc` 的私密 Gist；若需连接已有设备创建的备份，输入 32 位十六进制 Gist ID 或粘贴完整 Gist 网页链接均可（系统会自动提取并容错）。

也支持直接通过命令行参数快速配置：

```bash
# 配置 WebDAV
sshx sync setup --provider webdav \
  --url "https://dav.jianguoyun.com/dav/sshx/" \
  --username "your@email.com" \
  --password "your-app-token" \
  --passphrase "your-master-password"

# 配置 GitHub Gist（可加 --no-save-passphrase 不落盘主密码，同步时通过 SSHX_SYNC_PASSPHRASE 提供）
sshx sync setup --provider gist \
  --token "ghp_your_personal_access_token" \
  --passphrase "your-master-password"
```

### 2. 同步操作

```bash
# 将本地主机列表加密上传到云端
sshx sync push

# 从云端下载并解密合并到本地
sshx sync pull

# 覆盖本地配置（不合并）
sshx sync pull --overwrite

# 查看同步状态与远端连通性
sshx sync status
```

如果本地 `hosts.json` 不存在、无法读取、格式损坏或有重复主机，`sshx sync push` 会停止。新设备要恢复云端备份时，请先运行 `sshx sync pull`。

> **TUI 快捷键**：在 `sshx tui` 启动器列表中直接按 **`S`** 键，亦可快速同步最新主机列表。

## MCP

在 Claude Code 或支持 MCP 的客户端中登记：

```json
{
  "mcpServers": {
    "sshx": {
      "command": "sshx",
      "args": ["mcp"]
    }
  }
}
```

免全局安装也可以直接用 `npx`：

```json
{
  "mcpServers": {
    "sshx": {
      "command": "npx",
      "args": ["-y", "@ethanfly/sshx", "mcp"]
    }
  }
}
```

工具：

1. `ssh_list_hosts` 列出主机（默认脱敏隐藏明文凭据）
2. `ssh_get_host` 查看一台主机（默认脱敏，传入 `includeSecrets: true` 可读取已存凭据）
3. `ssh_add_host` 新建
4. `ssh_update_host` 修改（可选字段传 `null` 可清空）
5. `ssh_delete_host` 删除
6. `ssh_list_keys` 列出本机私钥
7. `ssh_test_connection` 测连通和延迟
8. `ssh_exec` 执行远程命令
9. `ssh_sftp_list` / `ssh_upload_file` / `ssh_download_file`（直读内容默认上限 10 MiB，可用 `maxBytes` 调整）文件操作
10. `ssh_system_info` 查看系统信息
11. `ssh_generate_key` 生成密钥

命令行也可以直接调：

```bash
sshx skill hosts
sshx skill exec dev "uname -a"
sshx skill inspect dev
sshx skill sftp-ls dev /var/log
```

## 开发

```bash
pnpm install
pnpm run build          # 编译到 dist/
pnpm test               # 编译并跑测试
pnpm run dev:tui        # 不编译，直接开 TUI
pnpm run dev:cli -- --help
pnpm run dev:mcp
```

`scripts/build.sh` 是一条从干净依赖到可执行文件的构建脚本，CI 和本地都能用：

```bash
bash scripts/build.sh
```

它会安装依赖、用 `tsc` 编译、检查 `node bin/sshx.js --version` 能跑。默认用 npm；已经装了 pnpm 时用 pnpm。

推送到 `master` 或 `main`，以及打开 Pull Request 时，GitHub Actions 会在 Ubuntu 上执行同一套构建和测试。

## 测试

```bash
pnpm test
```

测试使用内置的模拟 SSH 服务，覆盖配置读写、密钥生成、连接与命令执行、SFTP、端口转发、CLI 和 MCP。

## 安全说明

`hosts.json` 里的密码是明文，只靠文件权限 `0600` 保护。不要把这个文件提交到 git，也不要放进共享目录以外的不受信任位置。导出文件同样包含密码。

## 版本历史

### v1.2.16 (2026-12-02)

- 🖥️ **分屏看板光标**：修复在不支持 DECLRMM（左右边距）的终端里，右侧监控看板每次刷新（2.5 秒）都把 shell 光标拽回左上角、画面持续抖动的问题。此前收尾时会重设边距：DECSTBM 会把光标归位，而 `CSI Pl ; Pr s` 在不支持 DECLRMM 的终端上被解析成"保存光标"，随后 `ESC 8` 恢复出来的就是左上角。现在只在 kitty / WezTerm / ghostty / contour 上启用边距，其余终端跳过全部边距序列；可用 `SSHX_DECSLRM=1` 或 `SSHX_DECSLRM=0` 强制覆盖。
- 🧪 **回归验证**：新增看板光标位置回归用例；隧道连接计数测试改为等待服务端 socket 关闭，消除与客户端 `close` 事件的竞态。全量 166 项测试通过。

### v1.2.15 (2026-11-25)

- 🔐 **凭据脱敏与清空**：CLI 与 MCP 的 JSON 输出默认隐藏明文密码、私钥和密钥口令，仅在显式传入 `--show-secrets` 或 `includeSecrets` 时返回；编辑主机与 MCP 更新可用空值/`null` 清除可选凭据、代理和备注字段。
- 🔑 **认证与连接**：加密私钥缺少口令时会安全提示输入；banner 与 keyboard-interactive 认证提示接入 CLI/SFTP/隧道/远程命令；直接连接支持 `defaultPort`、`defaultUsername`、`defaultKeyPath` 与 `id_ecdsa`，Windows 自动使用 OpenSSH Agent 管道。
- 🔀 **ProxyJump**：支持逗号分隔的多跳代理与内联 `[user@]host[:port]`（含 IPv6），并正确传递交互认证回调、阻断循环跳转。
- 🧩 **OpenSSH 导入**：支持 `Host *` 默认值、多别名 Host 块、等号语法、行内注释、Include 的位置与目录通配展开；`Match` 块不会误导入，端口和 keepalive 值严格校验。
- 🖥️ **TUI**：`/` 进入独立搜索模式，搜索与表单支持粘贴和中文/emoji 光标编辑；表单字段过多时可滚动；编辑页可清空可选字段；云同步可选择 `pull`、`push` 或 `overwrite` 并按需输入主密码。
- 📊 **监控看板**：补充 macOS 的 CPU、内存、网络与系统信息采集，连续失败后指数退避；侧边栏默认显示与快捷键可通过 `sidebarDefault`、`sidebarHotkey` 配置。
- 📁 **SFTP 与隧道**：上传/下载目标已是目录时自动补全文件名；直接读取远端文件限制最大字节数；转发解析支持 IPv6 方括号写法，停止远程转发不再因服务器未回调而悬挂。
- ☁️ **云同步**：`sync setup` 支持 `--no-save-passphrase`，未保存主密码时可通过 `SSHX_SYNC_PASSPHRASE` 提供；MCP 系统信息改为单通道采集，密钥扫描跳过大型非密钥文件。
- 🧪 **回归验证**：修复 Windows 下 CLI 入口加载，整理测试专用依赖；全量 165 项测试通过。

### v1.2.14 (2026-11-24)

- 🔒 **known_hosts 兼容 OpenSSH**：支持通配符（`*`、`?`）、否定（`!host`）与大小写不敏感的主机模式；`@revoked` 吊销的密钥一律拒绝，`@cert-authority` 不再被当成普通主机密钥；文件末尾缺少换行时，新密钥不会粘到上一条记录上。
- 🛡️ **ProxyCommand 防注入**：`%h`/`%n`/`%r` 中含 shell 元字符的主机名或用户名会被拒绝（同 OpenSSH CVE-2023-51385 的修复）；新增 `%r`、`%n`、`%%` 支持。
- 📼 **会话录制**：被拆分到两个数据块的多字节字符（中文、emoji）不再录成乱码；录制头不再写入虚假的 `SHELL=/bin/bash`。
- 🧹 **无副作用初始化**：导入库或构造 `ConfigManager`、`KnownHostsManager` 时不再创建任何目录；目录在首次写入时以 `0700` 权限创建。
- 🤖 **MCP 工具**：所有工具统一以 `isError` 结果报告失败（含重复添加主机等此前直接抛出的情况）；上传在建立 SSH 连接前先校验参数。
- 🔧 **可维护性**：统一错误格式化（`errorMessage`/`toError`），移除全部 `catch (err: any)`；合并重复的连接生命周期与 Gist 错误构造代码；独立使用 `Tunnel` 时启动失败只通过 Promise 报告。全量 149 项测试通过。

### v1.2.13 (2026-11-24)

- 🔒 **密码输入安全**：隐藏输入不再明文回显字符；粘贴的密码带回车时会立即提交，退格能正确删除多字节字符。
- 📥 **脚本化输入**：管道输入时，多个提示会依次读取各行；输入提前结束会报错退出，不再静默返回成功。
- 🔁 **连接重试**：连接失败后立即重试，不会再被上一次连接的关闭事件误判或触发未捕获异常；`onBanner`、`onKeyboardInteractive` 选项正式生效。
- 🏷️ **版本信息**：CLI 与 MCP 服务统一从 package.json 读取版本号。
- 🧪 **测试隔离**：CLI 与 MCP 测试改用临时 HOME 与配置目录，不再读写本机 `~/.ssh/known_hosts` 与 sshx 配置；全量 138 项测试通过。

### v1.2.12 (2026-11-24)

- ☁️ **云同步边界**：WebDAV 建目录失败时停止上传，Gist 拉取拒绝截断备份。
- 🔑 **密钥可靠性**：规避 ssh2 偶发生成的无效 Ed25519 密钥，保证新密钥能够用于 SSH 登录。
- 🧪 **发布验证**：补齐异常回归测试，并在发布前运行全量 132 项测试。

### v1.2.11 (2026-11-24)

- ⚠️ GitHub Release 已创建，但 npm 发布步骤因加密 Ed25519 密钥的偶发格式错误而中止；修复及云同步改动由 v1.2.12 发布。

### v1.2.10 (2026-11-24)

- ⚙️ **远程命令可靠性**：超时从请求 SSH 通道开始计时；连接、通道、标准输入和标准错误流异常均会结束命令并清理资源，迟到的通道不会遗留。
- 🛡️ **内存边界**：合并计算 stdout/stderr 输出大小，默认最多缓存 32 MiB，超限时关闭通道；CLI 可用 `--max-output-bytes` 调整。
- 🔎 **参数与回归验证**：校验超时和输出上限，保留环境变量值中的 `=`；新增异常边界测试并修正监控测试的 SSH 事件模拟。

### v1.2.9 (2026-11-24)

- 🔐 **SFTP 路径安全**：递归传输拒绝符号链接及异常远端文件名，上传目录拒绝特殊文件；下载验证本地目录的所有祖先，防止穿透符号链接。
- 🗑️ **删除防护**：递归删除拒绝根目录、当前目录及父目录遍历路径；逐项确认远端文件类型后再操作。
- 📥 **传输可靠性**：单文件上传拒绝符号链接和非普通文件；进度回调出错时中断传输并清理临时文件，保留既有目标。
- 🧪 **回归验证**：新增目录遍历、符号链接、特殊文件、进度回调失败等安全测试。

### v1.2.8 (2026-11-24)

- 🔐 **连接目标安全**：覆盖已保存主机的用户名、端口或认证方式时，不再沿用不适用的旧凭据；直接目标支持 IPv6，并严格校验 SSH 端口与选项优先级。
- 🔌 **转发生命周期**：停止远程转发后移除 SSH 事件监听器；SSH 已断开时仍能完成本地清理；连接计数与 SSH 通道异常关闭保持一致。
- 🧦 **SOCKS5 可靠性**：正确解析分片或合并的握手与请求、拒绝不支持的认证方式，并保留首个请求中随带的应用数据。
- 🧪 **输入与回归验证**：拒绝无效转发端口和格式；新增连接、转发、SOCKS5 协议的回归测试。

### v1.2.7 (2026-11-24)

- 🔐 **主机凭据隔离**：编辑主机地址、端口或用户名时清除旧认证凭据与代理配置，避免连接新端点时误用原主机的秘密信息。
- 📤 **安全导出**：主机配置导出改为同目录临时文件原子替换，始终限制为仅所有者可读写，并自动创建私有目录。
- 🧩 **配置职责拆分**：路径解析和 OpenSSH 配置导入独立模块，保留现有公开 API 并复用统一的凭据清理规则。
- 🧪 **回归验证**：覆盖端点变更后的凭据清理与已有导出文件的原子安全替换。

### v1.2.6 (2026-11-24)

- 🖥️ **SSH 会话生命周期**：并发启动共用一次 shell 请求；关闭中的启动会取消并清理迟到的通道，录制初始化失败时也会关闭已打开的 shell。
- 🔐 **录制文件安全**：录制文件仅所有者可读写，shell 启动失败不再留下空录制文件；磁盘写入背压会暂停 SSH 输出，录制或通道错误会关闭会话并完成资源清理。
- ⌨️ **终端状态恢复**：重复附着不再累积监听器；会话结束时恢复原始 raw mode 与输入暂停状态。
- 🧪 **回归验证**：新增会话启动取消、录制失败/权限、通道错误及终端恢复测试。

### v1.2.5 (2026-11-24)

- 📤 **安全上传**：上传文件与文本先写同目录临时文件，写入失败即尝试清理；覆盖已有文件时保留权限，要求服务器支持原子 POSIX rename，否则拒绝覆盖，避免误删或截断原文件。
- 🧪 **回归验证**：新增模拟 SSH/SFTP 上传空文件与临时文件清理测试，以及覆盖失败、符号链接和不支持原子改名时的保护测试。

### v1.2.4 (2026-11-24)

- 📁 **SFTP 稳定性**：并发操作复用同一连接请求，通道关闭后按需重新建立；目录创建不再将权限错误或创建失败当成成功。
- 📥 **安全下载**：先写入同目录临时文件，完整传输后替换目标；失败时清理临时文件，保留已有本地文件。
- 📤 **传输校验**：上传异常和未写完便关闭的通道明确报错，文本写入等待服务器确认；增加真实 SSH/SFTP 和失败路径回归测试。

### v1.2.3 (2026-11-24)

- 🔐 **主机信任**：损坏的客户端设置与无法读取的 `known_hosts` 不再静默回退；首次连接无法保存主机密钥时拒绝连接
- 🔀 **SSH 连接**：修复 ProxyCommand 流背压、失败与断开清理；并发连接共用握手，使用 ssh2 原生 keepalive
- ☁️ **云同步**：配置原子写入并校验；请求增加超时，Gist 查询错误不再误建备份，分页查找已有备份
- ⚡ **性能与维护**：同步密钥派生改为异步且兼容现有备份；合并 OpenSSH 解析逻辑，主机名纠错降低内存占用
- 📦 **发布**：仅在 GitHub Release 发布时触发 npm 工作流，避免 tag 与 Release 两次重复发布

### v1.2.2 (2026-11-23)

- 🛡️ **主机配置**：同名主机默认拒绝新增，`--force` 才覆盖并保留原 ID；`hosts.json` 以 `0600` 原子写入，读取时严格校验
- ☁️ **云同步**：`sync push` 拒绝缺失、损坏或含重复主机的本地配置；导入保留全部字段并重映射跳板机引用；OpenSSH 导入跳过已有别名
- 🔑 **密钥生成**：Ed25519 私钥改为 OpenSSH 格式；私钥或 `.pub` 已存在时拒绝覆盖
- 🗑️ **SFTP 删除**：`sftp rm -r` 只删除符号链接本身，不再进入其指向的目录
- 🔀 **端口转发**：修正 `-R` 转发方向；SSH 断开后 `sshx tunnel` 释放本地端口并以非零码退出
- ⚙️ **exec**：远程命令被信号终止时返回 `128+N`；通道未给出退出状态时报错
- 🖥️ **TUI / 看板**：表单中 `Ctrl+S` 可保存；看板仅在可见时采集，采集失败时显示重试提示
- 📦 **环境要求**：明确声明 Node.js `>=22.12.0`

### v1.2.1 (2026-11-20)

- 🖥️ **看板重绘**：终端尺寸变化时重绘分屏视图

### v1.2.0 (2026-10-30)

- 🖥️ **多设备监控**：看板支持多路 CPU（按物理插槽分别显示占用）、多块硬盘、多网卡（逐卡 IP 与速率）、多张 NVIDIA 显卡
- 📐 **自适应布局**：终端高度不足时自动切换紧凑视图，优先保证所有设备都能列出
- 🎨 **截断修复**：修复带颜色文字截断时可能破坏控制码、双宽字符导致的边框错位

### v1.1.0 (2026-10-30)

- 🚀 **端到端加密云同步（`sshx sync`）**：支持 WebDAV（坚果云 / Nextcloud / 群晖）与 GitHub Gist，AES-256-GCM + Scrypt 客户端加密，TUI 支持按 `S` 快捷同步
- ⚡ **分屏实时监控看板**：连接远程服务器后右侧自动呈现 IP、系统、CPU、内存、磁盘、网络吞吐、NVIDIA 显卡状态；支持 `F2` / `Ctrl+O` 快捷折叠/展开
- 🖥️ **终端缓冲区隔离**：启用 Alternate Screen Buffer (`\x1b[?1049h`)，解决原终端历史命令遮挡重叠问题
- 🎨 **终端边框字符对齐优化**：适配现代终端 Unicode 双宽 Emoji 识别与 DECAWM 自动折行防护，解决边框符号换行错位
- 📦 **CLI 版本动态同步**：命令行版本与 `package.json` 保持动态同步

### v1.0.0 (2026-10-30)

- 初始正式版本发布：跨平台 TUI 交互式启动器、CLI 命令行工具、AI Agent 原生 MCP 协议支持
- 主机配置增删改查、存密免交互直接登录、端口转发与 SFTP

## 许可

MIT
