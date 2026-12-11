# DreamSeek WSL 统一开发镜像

DreamSeek 团队的统一 Linux 开发环境：基于 **Ubuntu 26.04 LTS**（构建时若官方镜像不可用会自动回落
24.04，构建日志与文件名会标明），WSL2 + systemd，默认登录用户 **dreamseek**，开箱即用。

镜像内**不含任何个人 SSH 私钥、平台 token、账号登录态、shell 历史**。所有凭据需要使用者自己配置。

---

## 一、包含什么

| 类别 | 内容 |
| --- | --- |
| 发行版 | Ubuntu 26.04 LTS（回落时 24.04），WSL2，systemd 作为 PID 1 |
| 默认用户 | `dreamseek`（uid/gid 1000，免密 sudo，登录 shell `zsh`） |
| Shell | zsh + oh-my-zsh + powerlevel10k + 语法高亮 / 自动建议 / 补全（git、repo、dreamseek） |
| Docker | docker-ce + compose 插件 + buildx，三个国内镜像加速器 |
| Node.js | v26.13.0（npm 11.x，registry 走 npmmirror，全局包安装到家目录） |
| Python | python3 + pip + venv + pipx（pip 源走清华，阿里为备用索引） |
| DreamSeek 工具 | `dreamseek` 0.2.0（`/usr/local/bin/dreamseek`，源码保留在 `/opt/dreamseek-src`） |
| repo | repo 启动器 2.74，`REPO_URL` 指向 bfsu 镜像 |
| 构建工具链 | build-essential、cmake、ninja、ccache、git + git-lfs、7z、xz、rsync、jq、tree 等 |
| 硬件调试 | libusb、dfu-util、usbutils、xmlstarlet（USB 设备在 WSL 内需要 usbipd，见下） |
| 其它 | `gh` CLI（apt 源版本）、tmux、vim、nano、htop、sshpass、lsd |

配置约定：

- apt：`/etc/apt/sources.list.d/ubuntu.sources` 仅启用清华主源，阿里源以注释保留；
- pip：`/etc/pip.conf` 清华 `index-url` + 阿里 `extra-index-url`；
- npm：`~/.npmrc` → npmmirror，`prefix=~/.npm-global`；
- docker：`/etc/docker/daemon.json` → `docker.1ms.run` / `docker.m.daocloud.io` / `docker.1panel.live`；
- repo：`REPO_URL=https://mirrors.bfsu.edu.cn/git/git-repo`；
- git：系统级占位身份 `dreamseek <dev@dreamseek.local>`（务必自己改，见「首次使用」）。

## 二、不包含什么（安全边界）

- 无私钥：无 `id_*`、`*.pem`、`authorized_keys`、`known_hosts`、`~/.keychain`；
  `~/.ssh/` 只有一个 `config` **模板**（GitHub/Gitee/GitLab/GitCode/Codeup 五个 Host，
  按平台名引用 `~/.ssh/github`、`~/.ssh/gitee`、`~/.ssh/gitlab`、`~/.ssh/gitcode`、`~/.ssh/aliyun`，
  不含任何内部域名或 IP）；
- 无凭据：无 `gh` OAuth、无 `~/.docker/config.json`、无云厂商 AK/SK、无 `dreamseek` 个人配置；
- 无个人数据：无 shell 历史、无 `.cache`、无构建机用户名/邮箱痕迹；
- 不提供 SSH 服务端：cloud 基线的 `ssh.socket` / `ssh.service` 已 mask（远程入口统一走 `wsl.exe`），
  `ssh` 客户端、`scp`、`git@...` 正常可用；
- 无 `esp32s3:v6.1.1` 等大镜像预拉（按需自行 `dreamseek docker` 拉取）。

## 三、安装

要求：Windows 10 2004+ / Windows 11，已启用 WSL2（`wsl --version` 能输出版本），
预留约 10GB 磁盘（导入后 vhdx 会随使用增长）。

把 `install.ps1`、`install.bat` 放在同一目录即可；**默认会从 COS 自动下载镜像**（也可提前把
`DreamSeek.tar` 与 `DreamSeek.tar.sha256` 放同目录，脚本会优先用本地文件）：

```
https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/DreamSeek.tar
https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/DreamSeek.tar.sha256
```

**方式一（双击）**：双击 `install.bat`。

**方式二（命令行）**：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

可选项：

```powershell
# 换安装位置 / 发行版名，并设为默认发行版
.\install.ps1 -InstallDir 'D:\WSL\DreamSeek' -DistroName DreamSeek -SetDefault

# 换镜像地址（例如内网镜像或新版本）
.\install.ps1 -TarUrl 'https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.1/DreamSeek.tar'
```

安装脚本会：本地没有 tar 时从 COS 下载 → 校验 SHA256 → `wsl --import`（默认 `F:\WSL\DreamSeek`）
→ 首次启动确认默认用户。

进入环境：

```powershell
wsl -d DreamSeek
```

> 首次启动会应用 `/etc/wsl.conf`：`systemd=true` + `[user] default = dreamseek`，
> 所以 `wsl -d DreamSeek` 直接就是 dreamseek 用户。若先以 root 进去过，执行 `wsl --terminate DreamSeek`
> 再进一次即可。

## 四、首次使用（必做）

1. **生成自己的 SSH 密钥**（镜像里没有）。镜像约定**一把钥匙一个平台**，私钥名即平台名：

   | 平台 | 私钥 | 公钥 |
   | --- | --- | --- |
   | GitHub | `~/.ssh/github` | `~/.ssh/github.pub` |
   | Gitee | `~/.ssh/gitee` | `~/.ssh/gitee.pub` |
   | GitLab | `~/.ssh/gitlab` | `~/.ssh/gitlab.pub` |
   | GitCode | `~/.ssh/gitcode` | `~/.ssh/gitcode.pub` |
   | Codeup（阿里云） | `~/.ssh/aliyun` | `~/.ssh/aliyun.pub` |

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/github -C "you@example.com"
   cat ~/.ssh/github.pub       # 粘到 GitHub → Settings → SSH and GPG keys
   ssh -T git@github.com       # 首次会提示确认 host key，输入 yes

   # 其它平台同理，例如：
   ssh-keygen -t ed25519 -f ~/.ssh/gitee -C "you@example.com"
   ```

   如果密钥已经在 Windows 上（如 `C:\Users\you\.ssh\github`），也可以直接拷进来（文件名保持
   `github` / `github.pub`）：

   ```powershell
   $dst = "\\wsl$\DreamSeek\home\dreamseek\.ssh"
   Copy-Item $HOME\.ssh\github     "$dst\github"
   Copy-Item $HOME\.ssh\github.pub "$dst\github.pub"
   ```

   拷入后统一权限：

   ```bash
   chmod 700 ~/.ssh && chmod 600 ~/.ssh/github && chmod 644 ~/.ssh/github.pub
   ssh -T git@github.com       # 看到 Hi <你的账号>! 即成功
   ```

   `~/.ssh/config` 已按平台配好 `IdentityFile`（`IdentitiesOnly yes`），只要密钥按上表命名即可直接
   `git clone git@github.com:...`。zsh 的 keychain 插件只在私钥存在时启用，生成后重开 shell 自动加载；
   只用其中一个平台时，其余平台不生成密钥也不会报错。

2. **升级工具并安装 WSL 依赖**（镜像里的 `dreamseek` 会持续更新，拉代码前先对齐一次）：

   ```bash
   dreamseek update          # 检查并升级到最新版（走 GitHub 源码仓，需要上一步的密钥）
   dreamseek wsl install     # 安装/更新 WSL 依赖（按提示选类别/包，可重复执行）
   dreamseek wsl list        # 查看依赖状态与版本
   ```

3. **改 git 身份**（系统级是占位值，个人级优先）：

   ```bash
   git config --global user.name  "你的名字"
   git config --global user.email "you@company.com"
   ```

4. **（可选）gh 登录**（dreamseek 取私有 Release 时可用）：

   ```bash
   gh auth login
   ```

5. **（可选）Docker 加速器验证**：

   ```bash
   docker info | grep -A3 'Registry Mirrors'
   docker run --rm hello-world
   ```

## 五、日常用法

```bash
dreamseek version          # 工具自检（当前 0.2.0）
dreamseek wsl              # WSL 依赖检查/安装（工具自带）
dreamseek docker           # 拉取/管理 DreamSeek 编译镜像（如 esp32s3:v6.1.1）
dreamseek init             # 初始化工程
repo --version             # repo 可用，REPO_URL 已指向 bfsu

# 编译 ESP32-S3 工程（在工程目录）
echo 1 | ./build.sh -c
```

Windows 侧配套（不在镜像内，按需一次性安装）：

- **烧录**：`build.sh -d bin COM8` 调用的是 Windows 的 esptool，需要在 Windows 侧 Python 环境安装
  `esptool`，并用 `COMx` 串口号（WSL2 不能直接访问 `/dev/ttyUSB*`）；
- **USB 设备直通**（J-Link、串口等）：管理员 PowerShell 执行 `usbipd list` / `usbipd bind` /
  `usbipd attach --wsl --busid <id>`；
- **终端字体**：powerlevel10k 需要 Nerd Font（如 `MesloLGLDZ Nerd Font`），在 Windows Terminal
  的配置文件里设置，否则提示符图标显示为方块。

## 六、镜像源与加速器

| 用途 | 位置 | 当前值 |
| --- | --- | --- |
| apt | `/etc/apt/sources.list.d/ubuntu.sources` | 清华（阿里注释保留） |
| pip | `/etc/pip.conf` | 清华 + 阿里 extra |
| npm | `~/.npmrc` | npmmirror |
| docker | `/etc/docker/daemon.json` | 1ms.run / daocloud / 1panel |
| repo | `~/.zshrc`、`~/.bashrc` | bfsu |

加速器失效时直接改对应文件即可（改 docker 后 `sudo systemctl restart docker`）。

## 七、卸载 / 重置

```powershell
wsl --terminate DreamSeek
wsl --unregister DreamSeek       # 删除发行版与磁盘数据，不可恢复
```

## 八、从源码重建镜像

构建脚本在 `E:\bin\dreamseek`（Windows 侧 PowerShell）：

```powershell
cd E:\bin\dreamseek
powershell -ExecutionPolicy Bypass -File .\build.ps1
# 指定基线 / 保留临时发行版排查
.\build.ps1 -Base 24.04 -KeepBuild
```

流程：下载并校验基础 rootfs（26.04 cloud 根文件系统，失败回落 24.04 WSL rootfs）→
导入临时发行版 `DreamSeekBuild` → 注入 `provision/`、`config/`、`vendor/` → 执行装机脚本 →
重启验证（`logs/verify-*.log`）→ 瘦身 → 导出 `F:\DreamSeek\DreamSeek.tar` → 干净导入自测 → 注销临时发行版。

## 九、已知限制

- 26.04 官方**没有**稳定 WSL rootfs，本镜像用 cloud 根文件系统改造（已禁用 cloud-init、网络等待单元）；
  若构建时 26.04 不可用会自动回落 24.04，`build.ps1` 输出与验证日志里会记录实际基线；
- 镜像不预装 `esp32s3:v6.1.1`、`.esp_idf`、`sdk.tgz`：首次编译按 `build.sh` 提示下载或手动放入；
- `gh` 来自 Ubuntu 源，版本低于上游最新（只作为 dreamseek 的 token 兜底）；
- 触摸屏/摄像头等外设调试仍建议在 Windows 侧用厂商工具，WSL 内仅做编译与串口/J-Link 直通。
