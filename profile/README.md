<div align="center">
  <img src="https://raw.githubusercontent.com/DreamSeekTeam/.github/main/profile/logo-512.png" width="120" alt="DreamSeek" />
  <h1>DreamSeek</h1>
  <p>统一开发环境 · 平台抽象层（DSAL） · 多芯片解决方案</p>
  <p>
    <a href="https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/DreamSeek.tar">WSL 镜像</a> ·
    <a href="https://github.com/DreamSeekTeam/dream_seek_tool_repo">项目/芯片配置</a> ·
    <a href="https://github.com/DreamSeekTeam/dream_seek_tool_dreamseek">开发工具</a>
  </p>
</div>

---

## 🚀 快速开始

前置：Windows 10 2004+ / Windows 11，已启用 WSL2（`wsl --version` 有输出），预留约 10GB 磁盘。

```mermaid
flowchart LR
    A["下载 install.ps1"] --> B["安装镜像<br/>wsl --import"]
    B --> C["导入 GitHub 密钥"]
    C --> D["dreamseek update<br/>dreamseek wsl install"]
    D --> E["dreamseek init"]
    E --> F["build.sh 编译"]
```

1. **下载安装脚本**（镜像 2.1GB 会由脚本自动下载）：

   | 文件 | 地址 |
   | --- | --- |
   | `install.ps1` | https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/install.ps1 |
   | `install.bat` | https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/install.bat |
   | `README.md` | https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/README.md |

2. **安装**（把 `install.ps1` 与 `install.bat` 放同一目录，双击 `install.bat`，或）：

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1
   ```

   默认导入为发行版 `DreamSeek`，磁盘位置 `F:\WSL\DreamSeek`，登录用户 `dreamseek`。

   也可以手动下载镜像与校验文件再安装：

   ```
   https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/DreamSeek.tar
   https://dreamseek-wsl-1254005403.cos.ap-shanghai.myqcloud.com/wsl/v1.0.0/DreamSeek.tar.sha256
   ```

3. **进入开发环境**：

   ```powershell
   wsl -d DreamSeek
   ```

4. **导入 GitHub 密钥**（拉取私仓代码的前提；镜像本身不含任何密钥）：

   已有密钥——从 Windows 直接拷进 WSL（文件名必须叫 `github` / `github.pub`）：

   ```powershell
   $dst = "\\wsl$\DreamSeek\home\dreamseek\.ssh"
   Copy-Item $HOME\.ssh\github     "$dst\github"
   Copy-Item $HOME\.ssh\github.pub "$dst\github.pub"
   ```

   没有密钥——在 WSL 里生成一把（把邮箱换成自己的）：

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/github -C "you@example.com"
   cat ~/.ssh/github.pub        # 整段粘到 GitHub → Settings → SSH and GPG keys
   ```

   然后统一权限并验证（`~/.ssh/config` 已把 github.com 指向 `~/.ssh/github`）：

   ```bash
   chmod 700 ~/.ssh && chmod 600 ~/.ssh/github && chmod 644 ~/.ssh/github.pub
   ssh -T git@github.com        # 首次确认 host key 输 yes，看到 Hi <你的账号>! 即成功
   ```

5. **升级工具并安装 WSL 依赖**（拿到新镜像后先做一次，保证工具与依赖是最新的）：

   ```bash
   dreamseek update             # 从 GitHub Release/源码仓检查并升级到最新版
   dreamseek wsl install        # 安装/更新 WSL 依赖（按提示选类别/包，可反复执行）
   dreamseek wsl list           # 查看依赖状态与版本
   ```

6. **拉取工程并编译**：

   ```bash
   dreamseek init main esp32s3 ~/work/dream_seek_main_esp32s3 -V dreamseek
   cd ~/work/dream_seek_main_esp32s3
   echo 1 | ./build.sh -c          # 首次会提示选择 SDK 导入方式，选 1 自动下载
   ```

   首次编译前如需 SDK 离线包，按提示选「自动导入」即可（COS 公有读，无需授权）。

### 镜像内容

| 类别 | 版本/说明 |
| --- | --- |
| 系统 | Ubuntu 26.04 LTS（WSL2，systemd，默认用户 `dreamseek`） |
| Shell | zsh + oh-my-zsh + powerlevel10k，按平台配置的 SSH 别名与补全 |
| Docker | docker-ce 29.7.2 + compose + buildx，国内镜像加速器已配置 |
| Node.js | v26.13.0（npm 走 npmmirror） |
| Python | python3 + pip（清华源）+ venv + pipx |
| 工具 | `dreamseek` 0.2.0、`repo`（bfsu）、`gh`、cmake、ninja、ccache、git-lfs、7z |
| 安全 | **不含任何私钥/公钥/token/登录态**，`~/.ssh` 只有 config 模板 |

镜像 sha256（v1.0.0）：

```
2386d45a93046799c02fbe93fd0cd41c862b2e87087fceaec465242e086e8262  DreamSeek.tar
```

---

## 🧭 仓库分组

仓库统一命名：`dream_seek_<组>_<功能>`。组名与 `dream_seek_tool_repo` 的 manifest 分组保持一致。

| 组 | 说明 | 示例 |
| --- | --- | --- |
| `solutions` | 面向具体产品的解决方案工程（入口仓库，含 `build.sh`） | `dream_seek_solutions_esp32s3` |
| `chip` | 芯片适配层（DSKL：HAL、OS 后端、芯片驱动） | `dream_seek_chip_esp32s3` |
| `sdk` | 芯片 SDK 与离线包 | `dream_seek_sdk_idf` |
| `sample` | 各芯片的样例工程 | `dream_seek_sample_esp32s3` |
| `foundation` | 与芯片无关的平台层 | `dream_seek_foundation_dsal` / `_services` / `_libraries` / `_drivers` / `_devices` / `_os` / `_script` |
| `lib` | 通用工具库 | `dream_seek_lib_micro` |
| `tool` | 开发工具与项目配置 | `dream_seek_tool_dreamseek` / `dream_seek_tool_repo` |
| `docker` | 编译环境镜像定义 | `dream_seek_docker_idf` |
| `external` | 第三方上游镜像（只读，固定 tag，不做修改） | `dream_seek_external_lvgl` / `_mbedtls` / `_fatfs` / `_littlefs` / `_cjson` / `_coremqtt` / `_corehttp` |
| `docs` | 架构与芯片文档 | `dream_seek_docs_architecture` / `dream_seek_docs_esp32s3` |

**分层依赖（单向）**：上层只依赖相邻下层，箭头表示「依赖/调用」方向。

```mermaid
flowchart TD
    APP["applications<br/>app / factory"]
    SVC["services<br/>base · connectivity · session · capability · ecosystem"]
    DEV["devices<br/>als · imu · button · light · audio · storage · display · camera · time"]
    LIB["libraries<br/>eventbus · kv · thingmodel · tz · cjson · mbedtls · fatfs · littlefs · lvgl · mqtt · http"]
    DRV["drivers<br/>扩展 IO · 编解码器 · 外部 PHY"]
    DSAL["DSAL<br/>契约 + 通用实现"]
    DSKL["DSKL<br/>OS 内核 + 芯片适配"]
    SDK["芯片 SDK / 硬件"]

    APP --> SVC
    SVC --> DEV
    SVC --> LIB
    DEV --> DRV
    DEV --> LIB
    DRV --> DSAL
    LIB --> DSAL
    DSAL --> DSKL
    DSKL --> SDK
```

- services 可以直接使用 DSAL / libraries / devices；**禁止直接依赖 drivers 与 DSKL**（经 DSAL / devices 传递实现不受此限）；
- 上层不 include DSKL / drivers 的内部头，只通过 DSAL 契约；
- `external` 组只放上游原始代码（只读），适配与配置放在 `foundation/libraries` 对应库的 `adapter/` 下；
- `dream_seek_tool_repo` 的 `project.jsonc` 是**厂商 → 项目 → 芯片**的唯一配置入口（manifest、镜像映射、芯片别名），新增芯片/项目先改 registry，再用 `dreamseek init` 检出。

**服务层五组（单向）**：

```mermaid
flowchart LR
    ECO["ecosystem<br/>cloud · matter"] --> CAP["capability<br/>media"]
    CAP --> SES["session<br/>mqtt · prov"]
    SES --> CON["connectivity<br/>net · ble"]
    CON --> BASE["base<br/>event · vault"]
```

---

## 🛠 开发环境与工具链

```bash
dreamseek init      # 按 厂商 → 项目 → 芯片 检出工程（repo init/sync + 切分支 + 拉编译镜像）
dreamseek project   # 项目管理
dreamseek switch    # 切换分支
dreamseek sync      # 同步代码（含子仓）
dreamseek docker    # 编译镜像管理（拉取/查看）
dreamseek version   # 版本
```

- 编译统一走工程根目录的 `build.sh`，不要在容器里直接调 `idf.py`；
- 编译在 docker 容器内执行（镜像 `esp32s3:v6.1.1`，内含 ESP-IDF），宿主只负责编排；
- 切换芯片/样例后按提示全量编译（`-c`），避免增量目录残留上一份配置；
- 串口烧录用 Windows 侧 `COMx`（WSL2 不能直接访问 `/dev/ttyUSB*`），J-Link/串口可用 `usbipd` 直通到 WSL。

### SSH 约定

镜像内 `~/.ssh/config` 已按平台配好，私钥按平台命名即可直接 `git clone`：

| 平台 | 私钥 |
| --- | --- |
| GitHub | `~/.ssh/github` |
| Gitee | `~/.ssh/gitee` |
| GitLab | `~/.ssh/gitlab` |
| GitCode | `~/.ssh/gitcode` |
| Codeup（阿里云） | `~/.ssh/aliyun` |

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github -C "you@example.com"
cat ~/.ssh/github.pub     # 添加到对应平台
```

---

## 🤝 贡献规范

- 分支：默认 `main`；改动从 `main` 拉短期分支，合并后删除；
- 提交信息统一带类型前缀：`【新增】`、`【修改】`、`【修复】`、`【同步】`（主仓同步子仓指针）、`【文档】`；
- **多仓结构**：功能提交进各自子仓，主仓只提交子仓指针同步；
- 提交前检查：0 告警、真机验证并写样例 README 的「验证记录」、文档与 API 同步；
- 新增组件/驱动/服务/样例按 `doc/architecture/standards/` 下的对应规范执行。

---

## 🔐 安全

- 仓库内**不要**提交私钥、token、COS 凭证、产品授权码；
- WSL 镜像已脱敏（无密钥、无历史、无个人配置），拿到镜像的人需要自己生成 SSH 密钥；
- 发布产物（固件/镜像）请附 sha256，并只放到公开只读位置。

---

## 📬 反馈

问题与建议请开 Issue；涉及平台层/工具链的改动建议先在对应用仓提 Issue 讨论方案。
