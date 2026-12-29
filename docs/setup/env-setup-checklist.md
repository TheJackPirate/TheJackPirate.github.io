# 双系统与 WSL2 开发环境安装清单（2026-12）

> 适用场景：**Win10 台式机安装 Ubuntu 24.04 双系统（主力）**；**Win10 笔记本安装 WSL2 + Ubuntu 24.04（备选）**。
> 目标环境：Ubuntu 24.04 LTS + ROS 2 Jazzy + Gazebo Harmonic（`gz sim` 8.x）+ Nav2 + MoveIt 2。
> 用法：按编号顺序执行，每一步都有验证命令，通过后再勾下一项。环境选型依据见 [学习路线](../roadmap/learning-roadmap.md)，与本清单对应的验收项见 [第一周任务执行清单 0.2 节](../roadmap/week1-execution.md#02-环境检查)。

## 〇、总览

| 机器 | 系统 | 定位 | 必装核心环境 | 主要限制 |
| --- | --- | --- | --- | --- |
| Win10 台式机 | Windows 10 + Ubuntu 24.04 双系统 | 主力：W1–W10 全部任务、Gazebo/Nav2、W8 真机硬件 | ROS 2 Jazzy、Gazebo Harmonic、Nav2、SLAM Toolbox、MoveIt 2、CodeBuddy（或 VS Code）、Git | 需要分区（100–150GB）和重启切换；AMD 显卡不支持 Isaac Sim |
| Win10 笔记本 | Windows 10 + WSL2（Ubuntu 24.04） | 备选：文档写作、W1–W2 通信练习、W6 MoveIt 轻量 demo | 与台式机同一套 ROS 2 包（至少 `ros-jazzy-desktop` + `ros-gz` + Nav2 + MoveIt） | USB 需 `usbipd-win` 透传；性能与内存受限；Win10 不支持 WSL 镜像网络 |

两台机器共用同一份 GitHub 代码：`ros2-learning`（学习代码）和博客仓库 `<账号>.github.io`。**每台机器各自 clone，一份工作树只在 Windows 或 Linux 其中一端使用**，通过 `git push/pull` 同步，不要把同一个目录同时挂给 Windows 和 WSL/双系统编辑。

预计耗时（视网速）：台式机双系统 2–4 小时；笔记本 WSL2 1–2 小时；每台机器装 ROS 与验证 1–2 小时。建议在 2026-12-28（Day 1）之前完成，不要在环境上反复追求完美。

### 0.1 版本与工具基线

| 组件 | 目标版本 | 获取方式 |
| --- | --- | --- |
| Ubuntu | 24.04 LTS 最新点版本（当前 24.04.5.1 desktop amd64） | 官方 ISO / WSL 官方镜像 |
| ROS 2 | Jazzy Jalisco | 官方 apt 源（`ros2-apt-source`） |
| Gazebo | Harmonic（`gz sim` 8.x） | 随 `ros-jazzy-ros-gz` 拉入，不单独混装 |
| Python | 系统自带 3.12 | apt + venv |
| C/C++ | GCC 13 / CMake / make | `build-essential`、`cmake` |
| IDE | CodeBuddy IDE 最新版（备选 VS Code） | 官网 codebuddy.cn/ide 下载 `.deb` / Windows `.exe`；WSL 远程连接或 CodeBuddy Code CLI |
| Git | Ubuntu 自带 2.43+ | apt，配置 SSH key |
| WSL | Microsoft Store 版 WSL（含 WSLg，≥2.4.10） | `wsl --update` |

## 一、开工前检查与备份

### 1.1 Win10 台式机（双系统）

- [ ] 确认 Windows 版本：`Win + R` 输入 `winver`，建议 **Windows 10 22H2（19045）**，至少 21H2（19044）。Windows 10 已于 2025-10-14 结束支持，继续使用请确认已注册 ESU（消费者计划覆盖至 2027-10-12）或至少装完最新更新。
- [ ] 确认硬件：x86_64；**内存建议 ≥16GB**（8GB 能装，但 Gazebo + RViz + Nav2 会紧张）；**SSD 空闲 ≥150GB**（给 Ubuntu 100–150GB）；AMD 显卡可用（Linux 内核 `amdgpu` + Mesa），不装 Isaac Sim。
- [ ] 确认启动与分区：`msinfo32` 中“BIOS 模式”为 **UEFI**、“安全启动状态”按需；`diskmgmt.msc` 中磁盘分区样式为 **GPT**。如果是 Legacy/MBR，先停下来评估，不要直接照 UEFI 步骤操作（Legacy/MBR 转换步骤见 1.1.1）。
- [ ] 确认 BitLocker：管理员 PowerShell 执行 `manage-bde -status`。若已加密，先备份恢复密钥，并在“设置/控制面板 → BitLocker”中**暂停保护**（或关闭并等待解密完成），装完 Ubuntu 后再恢复。
- [ ] 关闭快速启动：控制面板 → 电源选项 → 选择电源按钮的功能 → 取消“启用快速启动”；再用管理员 PowerShell 执行 `powercfg /h off` 关闭休眠（避免 NTFS 休眠残留导致挂载异常，同时释放休眠文件占用的空间）。
  - 若控制面板里**没有“启用快速启动”复选框**：先管理员执行 `powercfg /a`，显示休眠“不可用”说明休眠已关闭、快速启动本来就不生效，可直接跳过；若休眠仍可用，点“选择电源按钮的功能”页顶部的**“更改当前不可用的设置”**，再取消勾选并保存；仍没有就直接执行 `powercfg /h off`。
- [ ] 备份重要数据到移动硬盘或云盘；确认两个 GitHub 仓库已推送（当前本地与远端一致）。
- [ ] 下载 ISO：访问 <https://releases.ubuntu.com/24.04/>，下载 `ubuntu-24.04.5.1-desktop-amd64.iso`（或当时最新的 24.04.x desktop amd64）。**不要下载 24.10/26.04**，ROS 2 Jazzy 只对应 Ubuntu 24.04。
- [ ] 校验 ISO（PowerShell）：
  ```powershell
  Get-FileHash .\ubuntu-24.04.5.1-desktop-amd64.iso -Algorithm SHA256
  ```
  与同目录 `SHA256SUMS` 中对应值比对，一致再使用。
- [ ] 准备 8GB 以上 U 盘（会被清空），用 Rufus 或 balenaEtcher 写入 ISO。Rufus 选择“GPT + UEFI（非 CSM）”，默认 ISO 模式即可。
- [ ] 记下主板启动菜单键（常见 F12、F11、F8、Esc）和进入 BIOS 的键（Del、F2）。

#### 1.1.1 Legacy/MBR → UEFI/GPT 转换步骤（通用）

> 适用：`msinfo32` 显示“BIOS 模式”为**传统**且系统盘为 MBR 的机器（固件需支持 UEFI，约 2012 年后的主板通常都支持）。操作前确认系统盘是**磁盘 N**（下面以 N 代替实际编号，如 `Get-Disk` 中 `IsBoot`/`IsSystem` 为 `True` 的那块盘）。**转换前不要修改 BIOS 启动模式**（Legacy 下切 UEFI 会导致现有 Windows 无法启动）。

- [ ] 备份重要数据；管理员 PowerShell 执行 `manage-bde -status`，若 BitLocker 已加密先暂停保护并保存恢复密钥。
- [ ] 确认启动方式与系统盘（管理员 PowerShell / cmd）：
  ```cmd
  bcdedit /enum {current}
  ```
  `path` 为 `\Windows\system32\winload.exe` 表示 Legacy 启动（`winload.efi` 则为 UEFI）；`{current}` 是 BCD 中指向当前系统启动项的别名。
  ```powershell
  Get-Disk | Format-Table Number,FriendlyName,PartitionStyle,IsBoot,IsSystem -AutoSize
  ```
  记下系统盘的磁盘编号 N，且 `PartitionStyle` 应为 `MBR`。
- [ ] 只读验证（管理员 cmd）：`mbr2gpt /validate /disk:N /allowFullOS`，输出验证成功才继续；失败常见原因是主分区超过 3 个或存在扩展分区，按报错处理后重新验证。
- [ ] 转换系统盘（保留数据）：管理员 cmd 执行 `mbr2gpt /convert /disk:N /allowFullOS`，等待成功提示。
- [ ] 重启按 `Del`（或 `F2`）进 BIOS，`F7` 进入 Advanced Mode：在 `Settings → Advanced → Windows OS Configuration`（MSI/AMI 常见）或 `Boot → CSM`（华硕 `Launch CSM`、技嘉 `CSM Support`）关闭 CSM / 将 `BIOS UEFI/CSM Mode` 改为 `UEFI`；`Security → Secure Boot` 按需设为 `Windows UEFI mode` 或保持默认，装 Ubuntu 不要求关闭。按 `F10` 保存并重启。
- [ ] 进 Windows 验证：`msinfo32` 的“BIOS 模式”显示 **UEFI**，磁盘管理（`diskmgmt.msc`）中系统盘分区样式为 **GUID 分区表(GPT)**。两项都通过后，回到 1.1 继续制作 U 盘（Rufus 选“GPT + UEFI（非 CSM）”）。
- [ ] 若 `bcdedit` 显示已是 UEFI/`winload.efi`，或 `mbr2gpt /validate` 不通过：记录实际输出，不要直接改 BIOS 启动模式；无法转换时改用 1.2 的笔记本 WSL2 路线或另行评估。

### 1.2 Win10 笔记本（WSL2）

- [ ] `winver`：**Windows 10 21H2/22H2（build 19044+，建议 22H2 19045）**。WSLg 和 Store 版 WSL 需要 21H2 及以上。
- [ ] 确认虚拟化已开启：任务管理器 → 性能 → CPU → “虚拟化：已启用”。若“已禁用”，重启进 BIOS，开启 **AMD SVM / Intel VT-x**（名称因主板而异）。
- [ ] 确认资源：内存建议 ≥16GB（16GB 给 WSL 分 8GB，8GB 机器分 4–6GB 且不要同时跑 Gazebo + Nav2）；目标磁盘（C: 或 D:）空闲建议 ≥80–100GB（ROS + Gazebo + MoveIt 安装后约 15–25GB，加上后续日志、模型、缓存）。
- [ ] 关闭旧版第三方虚拟机软件（旧 VirtualBox/VMware 可能与 WSL2 冲突；新版支持 Hyper-V 的版本可共存）。
- [ ] 保持 Windows 最新（含 ESU 状态检查）；WSL 从 Microsoft Store 更新，不使用 Windows 10 自带的旧版 inbox WSL 运行 Ubuntu 24.04 新镜像。
- [ ] 笔记本不需要 U 盘和分区，但需要确认 Windows 账户可登录 Microsoft Store（或后续用 `--web-download`）。

### 1.3 两台机器共同的账号与 Git 信息

- [ ] GitHub 账号：`<GITHUB_USER>`，仓库：`<GITHUB_USER>/<GITHUB_USER>.github.io`、`<GITHUB_USER>/ros2-learning`，默认分支 `main`。
- [ ] Git 提交身份（与当前 Windows 仓库保持一致）：
  - `user.name`：`<GIT_USER_NAME>`
  - `user.email`：`<GIT_USER_EMAIL>`
- [ ] 每台机器单独生成一个 SSH key（不要复制私钥），分别添加到 GitHub。

## 二、台式机：安装 Ubuntu 24.04 双系统

### 2.1 Windows 侧压缩分区

- [ ] `Win + X` → 磁盘管理 → 右键 C:（或空间足够的系统盘）→ **压缩卷** → 输入压缩量 **102400–153600 MB（100–150GB）** → 压缩。
- [ ] 也可以压缩 D: 等其他数据盘，前提是它和系统盘在**同一块物理磁盘**上（磁盘管理里同一行“磁盘 N”）：效果与压缩 C: 相同，D: 原有数据和盘符不变；若 D: 在另一块盘上也能装，但引导器仍应装到系统盘所在磁盘，双盘引导风险略高，不是首选。
- [ ] 压缩完成后保留这块“未分配”空间，**不要在 Windows 里新建分区或格式化**；安装时手动分区只能选中这块“未分配”空间，不要选错到 C: 或 D: 原有分区。
- [ ] 若“压缩卷”不可用或可压缩量很小：先关闭休眠/虚拟内存/系统保护，确认 BitLocker 已暂停；仍不可用再考虑第三方分区工具。
- [ ] 记录分区布局：EFI 系统分区、MSR、Windows 分区、恢复分区。**安装时绝对不能格式化或删除 EFI 系统分区和 Windows 分区。**
- [ ] 若 Ubuntu 安装程序看不到硬盘（常见于 Intel RST/RAID 模式），先检查 BIOS 的 SATA 模式。需要从 RST/RAID 改为 AHCI 时，务必先备份并按主板/Windows 方法处理（常见顺序：`bcdedit /set {current} safeboot minimal` → 重启进 BIOS 改 AHCI → 进安全模式 → `bcdedit /deletevalue {current} safeboot` → 正常重启），不熟悉就跳过并先查资料。

### 2.2 BIOS 与启动 U 盘

- [ ] 插入制作好的 U 盘（建议插机箱后置 USB 口），**关机后再开机**（用“重启”会跳过 BIOS 自检），开机瞬间连按启动菜单键（MSI 为 `F11`，华硕 `F8`，技嘉 `F12`，联想 `F12`/`F8`，惠普 `F9`，戴尔 `F12`），在 “Please select boot device” 中选择带 **`UEFI:` 前缀**的 U 盘条目（如 `UEFI: SanDisk..., Partition 1`）；不带 `UEFI:` 的那条是 Legacy 方式，不要选。若只看到不带 `UEFI:` 的条目，说明 CSM 未关或启动模式还不是 UEFI，回 BIOS 确认（见 1.1.1）。
- [ ] **Secure Boot 可以保持开启**：Ubuntu 有微软签名，AMD `amdgpu` 是内核自带签名驱动。只有 U 盘无法启动或驱动异常时再临时关闭，装完可重新开启。
- [ ] 进入 “Try or Install Ubuntu”（试用或安装）；先试用能进桌面、能联网再安装。

### 2.3 Ubuntu 安装程序

- [ ] 语言建议选 **English（English, United States）**（英文系统可减少路径/编码类问题，中文输入法可进系统后再加）；键盘 English (US)；时区 **Asia/Shanghai**。
- [ ] 联网并勾选可用的更新；第三方驱动/编解码器按需勾选（AMD 显卡不需要额外驱动，可不勾）。
- [ ] 安装类型：
  - 首选 **“Install Ubuntu alongside Windows Boot Manager”**（与 Windows 共存），拖动分区条给 Ubuntu 100–150GB。
  - 若没有“共存”选项（Ubuntu 24.04 新版安装器已取消滑块，或已提前预留未分配空间时常见），选 **“Manual installation / Something else”**，不要改选擦除磁盘：
    - 选中“未分配”空间（free space）→ 新建分区 → 大小用全部或 ≥100GB → 类型 `ext4` → 挂载点 **`/`**，允许格式化该新分区。
    - 根分区可以只建一个 `/`，不强制单独 `/home`；交换空间用默认 swapfile 即可。
    - EFI 分区：找到系统盘原有约 100–500MB、FAT32、类型为 **EFI System Partition** 的小分区（不要按大小猜，看清类型），**不要勾选格式化**：
      - 新版安装器：选中该分区 → Edit → “Use as” 选 `EFI System Partition`，格式化开关保持关闭，挂载点自动对应 `/boot/efi`。
      - 旧版 Ubiquity（Something else）：选中 → Change → “Use as” 选 `EFI System Partition`，Mount point 选 `/boot/efi`，**不勾** “Format the partition”。
    - MSR、Windows C:、D: 数据分区、恢复分区一律保持原样，不做任何改动。
    - “Device for boot loader installation”：选择 Windows 所在的同一块磁盘（如 `/dev/nvme0n1` 或 `/dev/sda`），不要选 U 盘。
    - 若手动安装里看不到“未分配”空间：退出安装回 Windows，用磁盘管理确认压缩卷确实产生了未分配空间且未新建分区。
  - **不要选 “Erase disk and install Ubuntu”**，那会清除 Windows。
- [ ] 创建用户：用户名用**小写 ASCII**（如 `jk`，避免空格/中文），主机名 `ros-desktop`，设置密码；自动登录按需。
- [ ] 安装完成后重启，拔出 U 盘。

#### 2.3.1 安装器点 Next 后无提示闪退（Ubuntu 24.04 已知 bug）

> 现象：`ubuntu-desktop-bootstrap`（Flutter 界面）在语言选择或手动分区页随机消失。在试用桌面终端运行安装器可见：
> ```text
> [xcb] Most likely this is a multi-threaded client and XInitThreads has not been called
> ubuntu_bootstrap: ../../src/xcb_io.c:278: poll_for_event: Assertion `!xcb_xlib_threads_sequence_lost' failed.
> Aborted (core dumped)
> ```
> 属 Launchpad bug #2063028，与分区操作无关；崩溃发生在写盘前，磁盘未被改动。

- [ ] 方法 1（首选）：在试用桌面按 `Ctrl+Alt+T` 打开终端，用软件渲染启动安装器：
  ```bash
  sudo env BAMF_DESKTOP_FILE_HINT=/var/lib/snapd/desktop/applications/ubuntu-desktop-bootstrap_ubuntu-desktop-bootstrap.desktop LIBGL_ALWAYS_SOFTWARE=1 /snap/bin/ubuntu-desktop-bootstrap
  ```
  若报 snap 命令错误改用：`sudo LIBGL_ALWAYS_SOFTWARE=1 snap run ubuntu-desktop-bootstrap`。
- [ ] 方法 2：重启按启动菜单键重新选 U 盘，在 GRUB 菜单选 **“Try or Install Ubuntu (safe graphics)”**，进试用桌面后再点安装。
- [ ] 方法 3（需联网）：`sudo snap refresh ubuntu-desktop-bootstrap --channel=candidate` 后重开安装器（候选通道含修复）。
- [ ] 仍闪退时：确认 U 盘用 Rufus **DD 模式**重写、ISO SHA256 校验一致；可临时关闭 Secure Boot 排除干扰；排查可用 `journalctl -b | grep -iE "bootstrap|installer|segfault" | tail -40` 和 `ls -lah /var/crash`。

### 2.4 首次启动与双系统验证

- [ ] GRUB 菜单应同时出现 **Ubuntu** 与 **Windows Boot Manager**。先进入 Ubuntu，再重启进一次 Windows，确认两边都能启动。
- [ ] 如果 GRUB 里没有 Windows：
  ```bash
  sudo apt install -y os-prober
  grep GRUB_DISABLE_OS_PROBER /etc/default/grub
  # 若为 true，改为 GRUB_DISABLE_OS_PROBER=false（没有该行则追加一行）
  sudo update-grub
  ```
- [ ] 确认系统版本与显卡：
  ```bash
  lsb_release -a          # Ubuntu 24.04.x LTS，codename noble
  uname -r                # 24.04 内核
  lspci | grep -E "VGA|3D"
  ```
- [ ] 解决 Windows/Ubuntu 时间差 8 小时（二选一，推荐前者）：
  ```bash
  sudo timedatectl set-local-rtc 1 --adjust-system-clock
  timedatectl
  ```
- [ ] 可选：调整 GRUB 双系统选择菜单的等待时间（默认 5 秒，不操作则倒计时进入 Ubuntu；不改也能在开机时按 `Esc`/`Shift` 调出菜单）。用一条命令修改，不必用 nano：
  ```bash
  sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=5/' /etc/default/grub && sudo update-grub
  ```
  验证：`grep '^GRUB_TIMEOUT=' /etc/default/grub` 应输出 `GRUB_TIMEOUT=5`；想调短可把 `5` 改成 `3`。也可用图形编辑器：`sudo gedit /etc/default/grub`（或 `sudo gnome-text-editor`）修改后执行 `sudo update-grub`。**改完必须执行 `sudo update-grub` 重新生成 `/boot/grub/grub.cfg` 才生效。**
- [ ] 可选：GNOME 设置 → Power → 关闭自动挂起（长时间仿真/录屏时有用）。
- [ ] 可选：添加中文输入法（Ubuntu 24.04 GNOME 中 Region & Language 与 Input Sources 是分开的，两步都要做）：
  1. 确认引擎已装：`sudo apt update && sudo apt install -y ibus ibus-libpinyin`。
  2. **Settings → System → Region & Language**（旧版为 Settings → Region & Language）→ 在 **Language** 中先添加 `Chinese`（中文/简体），否则下一步搜不到中文输入源。
  3. **Settings → Keyboard → Input Sources** → 点 **+** → 搜索 `Chinese` → 选择 **Chinese (Intelligent Pinyin)** → Add。
  4. 注销并重新登录（或重启）后生效；用 `Super + Space`（Win 键 + 空格）或点击右上角输入源指示器切换。
  5. 验证：`ibus version` 有输出；`ibus engine libpinyin` 能切到拼音。搜不到 Chinese 时先确认 `ibus-libpinyin` 已安装并已重新登录。
- [ ] 如果误操作导致 Windows 暂时进不去：不要重装，先备份 Ubuntu 数据，用 Ubuntu Live U 盘配合 `boot-repair` 或 Windows 安装介质修复引导。

## 三、笔记本：安装 WSL2 + Ubuntu 24.04

### 3.1 安装并更新 WSL

- [ ] 以**管理员身份**打开 PowerShell：
  ```powershell
  wsl --install --no-distribution
  ```
  按提示重启。若命令不存在或提示版本过旧，先按 3.2 的手动步骤启用功能。
- [ ] 重启后检查：
  ```powershell
  wsl --version
  wsl --status
  ```
  `wsl --version` 应输出版本号、内核版本和 **WSLg 版本**。如果输出的是 `wsl` 帮助文本，说明还是旧版 inbox WSL：
  ```powershell
  wsl --update --web-download
  ```
  仍不行则在 Microsoft Store 搜索安装 “Windows Subsystem for Linux”，再检查 `wsl --version`。
- [ ] 确认默认版本为 WSL2：`wsl --set-default-version 2`。

### 3.2 手动兜底（仅当 `wsl --install` 不可用）

- [ ] “启用或关闭 Windows 功能”中勾选 **“虚拟机平台”** 和 **“适用于 Linux 的 Windows 子系统”**，重启。
- [ ] 安装 Store 版 WSL（或从 GitHub `microsoft/WSL` Releases 下载最新 `.msi`），管理员 PowerShell 执行 `wsl --update`，确认 `wsl --version` 正常。
- [ ] 若 `wsl --install -d Ubuntu-24.04` 卡在 0%：加 `--web-download`：
  ```powershell
  wsl --install --web-download -d Ubuntu-24.04
  ```

### 3.3 安装 Ubuntu 24.04 发行版

> 本机实际情况：笔记本的 Ubuntu 24.04 已安装在 **`D:\devtools\WSL\Ubuntu-24.04`**（D 盘 devtools 目录下）。如果 `wsl -l -v` 已能看到 `Ubuntu-24.04` 且 `VERSION` 为 2，可跳过 3.3 直接做 3.4；需要重装或迁移时，下面命令里的路径已按该位置填写。

- [ ] 查看可用发行版并安装（Windows 10 上必须带 `-d`）：
  ```powershell
  wsl --list --online
  wsl --install -d Ubuntu-24.04
  ```
- [ ] 首次启动会解压并提示创建 Linux 用户：用户名用小写 ASCII（如 `jk`），设置密码；不要直接用 root 日常使用。
- [ ] **装到 D 盘（如果 C 盘紧张）**：
  - 较新 WSL 支持安装时指定位置（先 `wsl --install --help` 确认有 `--location`）：
    ```powershell
    wsl --install -d Ubuntu-24.04 --location D:\devtools\WSL\Ubuntu-24.04
    ```
  - 已装在 C 盘则先停止再迁移（需要 WSL 2.3.11+）：
    ```powershell
    wsl --shutdown
    wsl --manage Ubuntu-24.04 --move D:\devtools\WSL\Ubuntu-24.04
    ```
  - 极老版本兜底：`wsl --export Ubuntu-24.04 D:\wsl-backup.tar` → `wsl --unregister Ubuntu-24.04` → `wsl --import Ubuntu-24.04 D:\devtools\WSL\Ubuntu-24.04 D:\wsl-backup.tar`；导入后需在 `/etc/wsl.conf` 写 `[user] default=<用户名>`，并重新 `wsl --shutdown` 生效。操作前确认备份文件存在。
- [ ] 验证：
  ```powershell
  wsl -l -v
  ```
  `VERSION` 应为 **2**。如果是 1：`wsl --set-version Ubuntu-24.04 2`。

### 3.4 配置 `.wslconfig` 与 `/etc/wsl.conf`

- [ ] 在 Windows 用户目录创建/编辑 `%UserProfile%\.wslconfig`（`C:\Users\<Windows用户名>\.wslconfig`），按笔记本内存调整：
  ```ini
  [wsl2]
  memory=8GB
  processors=4
  swap=4GB
  ```
  - 16GB 内存笔记本：`memory=8GB`；32GB：`memory=12GB`；8GB 笔记本：`memory=4GB` 或 `5GB`（并避免同时跑 Gazebo + Nav2）。
  - `processors` 不超过物理核心数，给 Windows 留出核心。
  - **Windows 10 不支持 `networkingMode=mirrored`**（那是 Windows 11 22H2+ 的功能），不要照搬 Win11 教程。
- [ ] 应用配置：
  ```powershell
  wsl --shutdown
  ```
  重新打开 Ubuntu，检查内存与 CPU 是否符合预期：
  ```bash
  free -h
  nproc
  ```
- [ ] 进入 Ubuntu 后检查 systemd 与默认用户（新的 Ubuntu 24.04 tar 镜像通常默认已启用 systemd）：
  ```bash
  systemctl is-system-running   # running 或 degraded 均可；若提示没有 systemd 见下
  whoami
  ```
  若确实没有 systemd，在 `/etc/wsl.conf` 写：
  ```ini
  [boot]
  systemd=true
  ```
  确认 `whoami` 是普通用户；若不对，在 `/etc/wsl.conf` 增加：
  ```ini
  [user]
  default=<你的Linux用户名>
  ```
  修改后 Windows 侧执行 `wsl --shutdown` 再重进。

### 3.5 验证 WSLg 与 GPU 直通

- [ ] 在 Ubuntu 内安装基础验证工具并测试 GUI：
  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt install -y x11-apps mesa-utils libgl1-mesa-dri
  xclock                         # 应弹出窗口，关闭即可
  ```
- [ ] 检查 GPU（WSLg 走 D3D12 转译，**NVIDIA 和 AMD 卡最终都显示 D3D12**）：
  ```bash
  ls -l /dev/dxg                 # 应存在
  glxinfo -B | grep -E "OpenGL renderer|OpenGL version"
  ```
  期望显示真实 GPU：NVIDIA 卡为 `D3D12 (NVIDIA GeForce ...)`，AMD 卡为 `D3D12 (AMD Radeon ...)`，**不是 `llvmpipe`**。
- [ ] **NVIDIA 卡额外确认驱动透传**：
  ```bash
  nvidia-smi                     # 应列出 Windows 侧驱动版本与显卡型号
  ls /usr/lib/wsl/lib | grep -i nvidia
  ```
  `nvidia-smi` 报 `command not found` 时，先确认 `/usr/lib/wsl/lib` 下有 `nvidia-smi`，再尝试：
  ```bash
  export PATH=/usr/lib/wsl/lib:$PATH
  export LD_LIBRARY_PATH=/usr/lib/wsl/lib:$LD_LIBRARY_PATH
  nvidia-smi
  ```
  仍不行就更新 Windows 侧 NVIDIA 驱动后 `wsl --shutdown` 重进；**不要**在 WSL 内安装 `nvidia-driver-*` 或 CUDA 驱动包（只装 CUDA Toolkit 也不影响透传）。
- [ ] 若 `glxinfo` 显示 `llvmpipe`（**Mesa 24.3+ 在 WSL 中默认会回退软件渲染**，Ubuntu 24.04 的 Mesa 25.x 即如此，必须显式指定后端）：
  ```bash
  # 1) 先强制 D3D12 后端
  GALLIUM_DRIVER=d3d12 glxinfo -B | grep "OpenGL renderer"
  # 2) 双显卡笔记本若仍显示 llvmpipe 或只显示核显，再指定 NVIDIA 适配器
  MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA GALLIUM_DRIVER=d3d12 glxinfo -B | grep "OpenGL renderer"
  # 3) 兼容写法（前两种都无效时再试）
  MESA_LOADER_DRIVER_OVERRIDE=d3d12 glxinfo -B | grep "OpenGL renderer"
  ```
  哪种生效就把对应变量追加到 `~/.bashrc`（如 `export GALLIUM_DRIVER=d3d12` 与 `export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA`），并 `source ~/.bashrc`。
- [ ] 若仍不行，检查环境变量与 Mesa 来源：
  ```bash
  echo $DISPLAY                      # WSLg 应为 :0；写成 IP 的 VcXsrv 旧配置会绕开 GPU 通道，删掉
  env | grep -E "LIBGL|GALLIUM|MESA" # 清掉 LIBGL_ALWAYS_SOFTWARE=1 / LIBGL_ALWAYS_INDIRECT=1 等旧变量
  apt list --installed | grep -i mesa
  ```
  若装过 `kisak-mesa`/`oibaf` 等第三方 Mesa PPA，先移除并降级回 Ubuntu 官方 Mesa，否则 d3d12 后端可能被覆盖。以上都正常仍显示 `llvmpipe` 时，先以 `llvmpipe` 跑通第 1–2 周（Turtlesim、URDF、RViz 可用，只是慢），Gazebo/Nav2 的渲染重活留到台式机双系统做。
- [ ] **不要在 WSL 内安装 Linux 版 AMD/NVIDIA 显卡驱动**。GPU 透传依赖 Windows 侧已安装的最新显卡驱动；更新 Windows 显卡驱动后执行 `wsl --shutdown` 再进。
- [ ] **笔记本 NVIDIA 显卡的定位**：GTX 16 系等没有 RT Core 的显卡可以跑 Gazebo Harmonic、RViz2、MuJoCo，但**不能跑 Isaac Sim / Isaac Lab**（要求 RTX 显卡）；显存较小的笔记本在 Gazebo 中尽量少开相机/深度相机等渲染传感器。

## 四、两机通用：Ubuntu 基础配置

> 以下命令在**台式机 Ubuntu 原生**和**笔记本 WSL Ubuntu** 中相同；差异会单独标注。

### 4.1 Locale、时区与系统更新

- [ ] Locale 检查（应为 UTF-8）：
  ```bash
  locale
  ```
  如果不是 UTF-8（或想统一英文环境）：
  ```bash
  sudo apt update && sudo apt install -y locales
  sudo locale-gen en_US en_US.UTF-8
  sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
  export LANG=en_US.UTF-8
  ```
- [ ] 时区：
  ```bash
  sudo timedatectl set-timezone Asia/Shanghai
  timedatectl
  ```
  WSL 若 systemd 未启用可用 `date` 检查；休眠/睡眠后 WSL 时间可能漂移，`wsl --shutdown` 重进即可。
- [ ] 系统更新：
  ```bash
  sudo apt update && sudo apt upgrade -y
  ```
  WSL 中若已升级，仍建议在装 ROS 前再执行一次。

### 4.2 基础软件与开发工具链

- [ ] 必装基础包：
  ```bash
  sudo apt install -y \
    build-essential cmake pkg-config git curl wget ca-certificates gnupg lsb-release \
    unzip zip vim nano htop tree jq ripgrep \
    mesa-utils graphviz \
    python3-pip python3-venv python3-full
  ```
  - 语言工具链：Python 3.12（系统自带）、GCC/G++ 13（`build-essential` 提供）、CMake、make；
  - `mesa-utils` 用于 `glxinfo`，`graphviz` 用于 W1/Day5 的 TF 树 PDF。
- [ ] 可选工具（按需）：
  ```bash
  sudo apt install -y terminator tmux fd-find ninja-build gdb flameshot
  ```
  - `terminator`/`tmux`：多终端分屏；`fd-find`：快速找文件（命令 `fdfind`）；`flameshot`：截图标注。

### 4.3 Git 身份、SSH 与多机同步

- [ ] 配置 Git（两个系统下保持同一提交身份）：
  ```bash
  git config --global user.name "<GIT_USER_NAME>"
  git config --global user.email "<GIT_USER_EMAIL>"
  git config --global init.defaultBranch main
  git config --global core.autocrlf input   # Linux 侧；避免 CRLF 进入仓库
  git config --list --show-origin | grep -E "user\.|core\.autocrlf"
  ```
- [ ] 生成该机器专属 SSH key 并添加到 GitHub（台式机与笔记本各一把，命名区分）：
  ```bash
  ssh-keygen -t ed25519 -C "<GIT_USER_EMAIL>" -f ~/.ssh/id_ed25519
  cat ~/.ssh/id_ed25519.pub
  ```
  把 `cat` 输出的一整行公钥（以 `ssh-ed25519` 开头、以邮箱结尾，**只复制 `.pub` 公钥，不要复制私钥 `id_ed25519`**）添加到 GitHub：
  1. 浏览器登录 GitHub → 右上角头像 → **Settings** → 左侧 **SSH and GPG keys** → **New SSH key**。
  2. **Title** 填机器标识（如 `desktop-ubuntu` / `laptop-wsl`）；**Key type** 保持 `Authentication Key`；**Key** 粘贴整行公钥（不要多出换行或漏掉首尾）。
  3. 点 **Add SSH key**，按提示输入 GitHub 密码或 2FA 验证码确认。
  4. 回 Ubuntu 终端验证：
  ```bash
  ssh -T git@github.com
  ```
  首次会询问 `Are you sure you want to continue connecting (yes/no/[fingerprint])?`，输入 `yes` 回车；看到 `Hi <GITHUB_USER>! You've successfully authenticated...` 即通过。Ubuntu 终端里可用鼠标选中输出后 `Ctrl+Shift+C` 复制。
  如果 SSH 22 端口超时，可在 `~/.ssh/config` 写：
  ```sshconfig
  Host github.com
    HostName ssh.github.com
    Port 443
    User git
  ```
  或改用 HTTPS + PAT。

### 4.4 显卡与显示

- [ ] **台式机 Ubuntu 原生**（AMD）：内核自带 `amdgpu` + Mesa，不要从 AMD 官网安装 Linux 驱动。验证：
  ```bash
  glxinfo -B | grep -E "OpenGL renderer|OpenGL version"
  ```
  应为 AMD Radeon 型号；若显示 `llvmpipe`：
  ```bash
  sudo apt install -y mesa-utils libgl1-mesa-dri linux-firmware
  ```
  重启后再测。若未来换 NVIDIA 卡，再用 `ubuntu-drivers autoinstall` 并按 MOK 提示操作。
- [ ] **笔记本 WSL2**（NVIDIA 或 AMD 卡）：只安装 Windows 侧显卡驱动，不装 Linux 驱动；验证方法见 3.5。NVIDIA 卡先跑 `nvidia-smi` 确认驱动透传，再看 `glxinfo -B` 是否为 `D3D12 (NVIDIA GeForce ...)`；Gazebo 黑屏时先查 `glxinfo -B` 是否落到 `llvmpipe`，不要先重装 ROS。

## 五、两机通用：安装 ROS 2 Jazzy 与机器人软件栈

### 5.1 添加 ROS 2 官方 apt 源

- [ ] 启用 Universe 并确认 Ubuntu 源套件完整（24.04 若缺少 updates/backports，安装 `ros-dev-tools` 可能冲突）：
  ```bash
  sudo apt install -y software-properties-common curl
  sudo add-apt-repository universe -y
  grep Suites /etc/apt/sources.list.d/ubuntu.sources
  ```
  若输出只有 `Suites: noble`，编辑该文件改为：
  ```
  Suites: noble noble-updates noble-backports
  ```
  然后：
  ```bash
  sudo apt clean && sudo apt update && sudo apt full-upgrade -y
  ```
- [ ] 安装 `ros2-apt-source`（官方新方式，替代手写 key）：
  ```bash
  export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
  echo "$ROS_APT_SOURCE_VERSION"    # 应输出版本号（如 1.x.x），为空说明网络/代理有问题
  curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
  sudo dpkg -i /tmp/ros2-apt-source.deb
  sudo apt update
  ```
  如果 GitHub API/下载被限流或不可达：手动打开 `https://github.com/ros-infrastructure/ros-apt-source/releases` 下载对应版本的 `ros2-apt-source_<版本>.noble_all.deb` 后 `sudo dpkg -i`；或按学习路线使用 FishROS 一键脚本（选择 Jazzy），但 Gazebo/MoveIt 仍建议用下面官方 apt 包，便于排查。

### 5.2 安装 ROS 2 Jazzy 桌面版与开发工具

- [ ] 安装：
  ```bash
  sudo apt install -y ros-jazzy-desktop ros-dev-tools
  echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
  source ~/.bashrc
  echo $ROS_DISTRO          # 应输出 jazzy
  ```
- [ ] 初始化 rosdep（首次；若已初始化跳过 `init`，只执行 `update`）：
  ```bash
  sudo rosdep init
  rosdep update             # 不要加 sudo
  ```
  `rosdep init/update` 需要访问 GitHub 原始文件；国内网络失败时先记录，不影响第一周学习，后续做源码依赖时再处理（FishROS 的 `rosdepc` 可作为替代）。

### 5.3 安装 Gazebo Harmonic、Nav2、MoveIt 2 与常用工具

- [ ] 一次装齐第一周至第六周需要的包：
  ```bash
  # Gazebo Harmonic（由 ros_gz 拉入对应 vendor 包；不要另装 gz-harmonic / gazebo11，避免混装）
  sudo apt install -y ros-jazzy-ros-gz

  # Nav2 + SLAM Toolbox + TurtleBot3/4 仿真
  sudo apt install -y ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-slam-toolbox 'ros-jazzy-nav2-minimal-tb*'

  # MoveIt 2 + Panda 演示配置（W6 用；ros-jazzy-moveit 元包不包含该 demo 配置）
  sudo apt install -y ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config

  # 常用工具与 URDF/TF 依赖
  sudo apt install -y ros-jazzy-rmw-cyclonedds-cpp ros-jazzy-tf2-tools ros-jazzy-tf2-ros ros-jazzy-urdf-tutorial ros-jazzy-xacro ros-jazzy-joint-state-publisher-gui
  ```
- [ ] 可选（后续周次需要时再装，但现在装也不影响）：
  ```bash
  # W7：MoveIt Python 接口、Gazebo ros2_control 插件
  sudo apt install -y ros-jazzy-pymoveit2 ros-jazzy-gz-ros2-control
  ```
- [ ] 关于中间件：`ros-jazzy-rmw-cyclonedds-cpp` 已装但**不要**默认在 `.bashrc` 写 `export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`；混用不同 RMW 的节点会互相发现不到。默认 Fast DDS 足以跑通教程；确有需要时临时设置，并让同一组节点统一使用。
- [ ] 磁盘检查：安装完成后 `df -h /`，剩余空间建议 ≥20GB；后续 bag、地图、模型权重不要塞进系统盘根目录爆满。

### 5.4 验证环境（务必逐条通过）

- [ ] 基础通信（两个终端）：
  ```bash
  # 终端 A
  ros2 run demo_nodes_cpp talker
  # 终端 B
  ros2 run demo_nodes_py listener     # 看到 "I heard [Hello World]"
  ```
- [ ] Gazebo 与环境变量：
  ```bash
  gz sim --version                    # 应显示 Gazebo Sim, version 8.x
  gz sim -v 4                         # 应弹出 Gazebo 空窗口；看到后 Ctrl+C 退出
  glxinfo -B | grep "OpenGL renderer" # 台式机：AMD 显卡；WSL：D3D12 (NVIDIA GeForce ...)，非 llvmpipe
  nvidia-smi                          # 仅笔记本 NVIDIA 卡：确认驱动透传（AMD 卡跳过）
  ros2 pkg list | grep -E "ros_gz|nav2_minimal|urdf_tutorial|moveit_resources_panda"
  ```
- [ ] Turtlesim（第一周工具）：
  ```bash
  ros2 run turtlesim turtlesim_node   # 弹出窗口后 Ctrl+C
  ```
- [ ] Nav2 + TurtleBot3 全栈（**台式机必须通过；笔记本内存不足时先调大 `.wslconfig` 再试，确实 OOM 就记录后留到台式机做**）：
  ```bash
  ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False
  ```
  看到 RViz 和 Gazebo 正常启动、无报错后 `Ctrl+C` 结束。注意 `headless` 默认是 true，必须显式传 `headless:=False`。
- [ ] MoveIt Panda 轻量验证（可选，W6 前做一次能提前发现 RViz/Qt 问题）：
  ```bash
  ros2 launch moveit_resources_panda_moveit_config demo.launch.py
  ```
  看到 RViz 的 MotionPlanning 面板后 `Ctrl+C` 退出。WSL 下如果卡住或报 Qt 平台错误，先试 `QT_QPA_PLATFORM=xcb ros2 launch ...`。

## 六、代码仓库与工作空间

> `ros2-learning` 仓库已初始化并有 `README.md`，**不要再执行 `git init` 后强行 push**；直接 clone 到统一的 `~/ros2_learning` 路径（注意目录名用下划线，与 [第一周任务执行清单](../roadmap/week1-execution.md) 一致）。

- [ ] 克隆两个仓库（两台机器都执行；路径保持完全一致）：
  ```bash
  cd ~
  git clone git@github.com:<GITHUB_USER>/ros2-learning.git ~/ros2_learning
  git clone git@github.com:<GITHUB_USER>/<GITHUB_USER>.github.io.git ~/<GITHUB_USER>.github.io
  ```
  如果 Windows 仓库已经用 HTTPS remote 并已提交，Linux 端用 SSH 另建 clone 即可；两边通过 GitHub 同步。
- [ ] 建立工作空间 `src` 与 `.gitignore`（在 `~/ros2_learning` 下）：
  ```bash
  cd ~/ros2_learning
  mkdir -p src
  cat > .gitignore <<'EOF'
  build/
  install/
  log/
  __pycache__/
  *.pyc
  .vscode/
  *.bag
  *.db3
  *.mcap
  EOF
  ```
  - 检查 `.gitignore` 不误伤仓库已有文件；`build/ install/ log/` 必须忽略。
- [ ] 创建 Python 包（第一周 Day 1 再做也可以，环境就绪后执行）：
  ```bash
  cd ~/ros2_learning/src
  ros2 pkg create --build-type ament_python ros2_learning --dependencies rclpy geometry_msgs turtlesim
  cd ~/ros2_learning
  colcon build --symlink-install
  source install/setup.bash
  ros2 pkg executables ros2_learning
  ```
  之后每个新终端执行 `source ~/ros2_learning/install/setup.bash`；不想每次输入可在 `~/.bashrc` 加带判断的语句（构建前不会有报错）：
  ```bash
  [ -f ~/ros2_learning/install/setup.bash ] && source ~/ros2_learning/install/setup.bash
  ```
  **`.bashrc` 自动加载与 `source` / `colcon build` 的区别**：
  - `.bashrc` 只在**新开交互式终端**时执行一次；刚加过 `.bashrc` 的已有终端要 `source ~/.bashrc` 或新开终端。
  - `source install/setup.bash` 只设置 `PATH`、`PYTHONPATH`、`AMENT_PREFIX_PATH` 等环境变量，不会编译代码，也不会生成新节点入口。
  - 修改已有 `.py` 文件：`--symlink-install` 下安装路径指向源码，保存后重新 `ros2 run` 即生效，一般不用重新 build。
  - 新增 Python 节点、在 `setup.py` 增加 `console_scripts`，或修改 `package.xml` / `data_files` 后：必须重新 `colcon build --symlink-install`，再 `source install/setup.bash`（或新开终端）；只 source 不会让 `ros2 run` 找到新可执行文件。
  - `bash -c` 脚本、IDE 任务、systemd 等非交互式场景不读 `~/.bashrc`，需要在命令里显式 source `/opt/ros/jazzy/setup.bash` 与工作空间 `install/setup.bash`。
  - 当前终端出现“改了代码但行为没变”或“找不到新节点”时，按顺序检查：是否在 `~/ros2_learning` 重新 build、当前终端是否已 source、是否误在非交互式 shell 中运行。
- [ ] 每天结束 `git add`（具体文件）→ `git commit` → `git push`；换机器 `git pull`。切换后先确认 `git status` 干净，避免双端同时改同一工作树。
- [ ] Python 虚拟环境约定（非 ROS 依赖才用 venv，避免污染系统 Python）：
  ```bash
  mkdir -p ~/.venvs
  python3 -m venv ~/.venvs/<项目名>
  source ~/.venvs/<项目名>/bin/activate
  ```
  - `mkdir -p ~/.venvs`：创建统一的虚拟环境存放目录（已存在时不报错）。
  - `python3 -m venv ~/.venvs/<项目名>`：创建独立环境，该目录内有自己的 `python`、`pip` 和 `site-packages`，不会修改系统 Python。
  - `source ~/.venvs/<项目名>/bin/activate`：激活环境，提示符前出现 `(项目名)`，之后 `pip install` 只装进该环境；`deactivate` 退出。
  - **环境准备阶段不用为具体项目建 venv**：只需确认 `python3-venv`、`python3-full` 已装（见 4.2），并做一次可用性验证：
    ```bash
    python3 -m venv /tmp/venv-test && /tmp/venv-test/bin/python -c "import sys; print(sys.prefix)" && rm -rf /tmp/venv-test
    ```
    可以顺手 `mkdir -p ~/.venvs` 建好空目录；真正按项目创建时再到对应周做（第 8 周 `~/.venvs/lerobot`，第 9 周 `~/.venvs/llm-bridge` 等）。
  - ROS 2 的 Python 节点使用系统 Python 与 apt 包；**运行 ROS 节点（`ros2 run`/`ros2 launch`/`colcon build`）前不要激活无关 venv**，否则虚拟环境的 Python 可能覆盖系统的 `rclpy` 等包，报 `ModuleNotFoundError`。需要同时用时，一个终端跑 ROS（不激活），另一个终端激活 venv 跑工具脚本。
  - PEP 668 下系统 Python 直接 `pip install` 会报 `externally-managed-environment`，属正常保护，不要用 `--break-system-packages` 绕过。

## 七、IDE 与开发软件

### 7.1 CodeBuddy（主推）与 VS Code（备选）

> 默认用 CodeBuddy 开发；CodeBuddy IDE 基于 VS Code，扩展市场与快捷键基本一致。VS Code + CodeBuddy 插件作为备选保留。

- [ ] **台式机 Ubuntu 原生**：从 <https://www.codebuddy.cn/ide> 下载 Linux `.deb`（x86_64），然后：
  ```bash
  sudo apt install -y ./codebuddy*.deb    # 文件名以实际下载为准
  ```
  启动后打开 `~/ros2_learning` 并**信任文件夹**；在命令面板执行“安装 shell 命令”（输入 `buddy`），之后可用 `buddy .` 打开当前目录；没有该命令时直接用 IDE 的“打开文件夹”。
- [ ] **笔记本 WSL2（三种方式任选，推荐前两种）**：
  - **方式 A（WSL 内直接跑 CLI，当前采用）**：在 WSL 终端安装 CodeBuddy Code CLI，适合 WSL 里写代码、跑 `colcon`：
    ```bash
    npm install -g @tencent-ai/codebuddy-code     # 需要 Node.js ≥ 18.20
    # 或原生二进制（不需要 Node）：curl -fsSL https://www.codebuddy.cn/cli/install.sh | bash
    codebuddy --version
    cd ~/ros2_learning && codebuddy               # 在项目目录启动
    ```
    CLI 2.42+ 会自动识别 WSL 并使用 Linux 路径。**用 CLI 时不需要安装下面的 VS Code 类扩展**；需要图形化编辑时再用 `nano/vim`、直接装 VS Code 扩展，或改用方式 B/C。
  - **方式 B（Windows 侧 CodeBuddy IDE 远程连 WSL）**：CodeBuddy IDE 内置 Remote-SSH / Dev Container 能力（不要另装 VS Code 的 Remote 插件，会冲突）。在 Windows 安装 CodeBuddy IDE 后，通过远程资源管理器 / 命令面板连接 WSL 目标并打开 `~/ros2_learning`；若看不到 WSL 目标，用 Remote-SSH 兜底：
    ```bash
    # WSL 内
    sudo apt install -y openssh-server && sudo service ssh start
    # Windows 的 ~/.ssh/config 追加
    # Host wsl
    #   HostName 127.0.0.1
    #   User <Linux 用户名>
    ```
    然后用 Remote-SSH 连接 `wsl`。若连接报 WebSocket/1006 或 server 下载失败，检查 `%UserProfile%\.wslconfig` 的 `localhostForwarding` 是否为 `true`，并确认 CodeBuddy IDE 已更新到最新版。
  - **方式 C（VS Code 备选）**：Windows 装 VS Code + Remote - WSL（`ms-vscode-remote.remote-wsl`）+ CodeBuddy 插件，在 WSL 终端 `code .` 打开。
- [ ] 图形化 IDE 必装扩展（仅当使用 CodeBuddy IDE / VS Code，装在远程 WSL 侧而不是只装 Windows 侧；纯 CLI 方式可跳过）：
  - 安装方式：在远程 WSL 窗口按 `Ctrl+Shift+X`，搜扩展名或 ID，点 **Install in WSL: Ubuntu-24.04**；或用命令行批量装（把 `<cli>` 换成 `buddy` 或 `code`）：
    ```bash
    for ext in ms-python.python ms-vscode.cpptools ms-vscode.cmake-tools \
      ranch-hand-robotics.rde-ros-2 Ranch-Hand-Robotics.urdf-editor \
      redhat.vscode-yaml redhat.vscode-xml timonwong.shellcheck eamodio.gitlens; do
      <cli> --install-extension "$ext"
    done
    ```
  - Python（`ms-python.python`）
  - C/C++（`ms-vscode.cpptools`）
  - CMake Tools（`ms-vscode.cmake-tools`）
  - Robot Developer Extensions for ROS 2（`ranch-hand-robotics.rde-ros-2`）
  - Robot Developer Extensions for URDF（`Ranch-Hand-Robotics.urdf-editor`）
  - YAML（`redhat.vscode-yaml`）、XML（`redhat.vscode-xml`）
  - ShellCheck（`timonwong.shellcheck`）
  - 可选：GitLens（`eamodio.gitlens`）
  - 验证：扩展面板切到 Installed，每个条目旁显示 `WSL: Ubuntu-24.04`；搜索扩展提示“版本不兼容”时，设置中搜 `gallery` 配成 `https://marketplace.visualstudio.com` 重启；Python 扩展若提示 Pylance 不可用，卸载 Pylance 改装 BasedPyright；C/C++ 装不上就装较低版本或 clangd；终端命令不生效时设置搜 `shell` 开启 Shell Integration。
  - 注意：旧微软 ROS 扩展 `ms-iot.vscode-ros` 已弃用（2025-07），用 Ranch Hand Robotics 的 RDE 系列替代。
- [ ] 验证（图形化 IDE 方式）：打开含 `package.xml` 的工作空间后，RDE 自动识别 `jazzy` 并生成 IntelliSense/构建任务；Python 解释器选 `/usr/bin/python3`。若 C++ IntelliSense 缺头文件：
  ```bash
  colcon build --symlink-install --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
  ```
  重新加载窗口即可。

### 7.2 终端与系统软件

- [ ] 台式机 Ubuntu：GNOME Terminal（自带）+ 可选 `terminator`；用 `Ctrl+Shift+T` 开多标签页跑 talker/listener/turtlesim。
- [ ] 笔记本 Windows：安装 Windows Terminal（`winget install --id Microsoft.WindowsTerminal -e`，或 Store 安装），把 Ubuntu-24.04 加到配置文件；固定其到任务栏。
- [ ] 截图/录屏：Ubuntu 自带截图（PrintScreen/区域截图），`flameshot` 可标注；周交付的演示视频可用 `obs-studio`（可选安装）。
- [ ] 其他常用：PDF 阅读用内置 Document Viewer；浏览器 Chrome/Firefox；压缩 `zip/unzip` 已装；可选 `gh`（GitHub CLI）按需安装。

### 7.3 Docker（第 8 周 micro-ROS Agent 用，可选现在装）

- [ ] 台式机 Ubuntu：
  ```bash
  sudo apt install -y docker.io
  sudo usermod -aG docker $USER
  # 重新登录后验证
  docker --version
  docker run --rm hello-world
  ```
- [ ] 笔记本 WSL：确认 `/etc/wsl.conf` 已启用 systemd，再按上面安装 `docker.io`；也可以使用 Docker Desktop（Windows 侧）并在设置中启用 WSL Integration，但资源开销更大。
- [ ] 若国内拉取 Docker Hub 镜像失败，按需配置镜像加速；不要因为 Docker 装不上阻塞前 7 周学习。

## 八、验收清单

### 8.1 台式机（Ubuntu 原生）

> 验收状态：**2026-12-27 已全部通过**（Ubuntu 24.04 双系统）。

- [x] Windows 10 和 Ubuntu 24.04 均能从 GRUB 正常启动
- [x] `lsb_release -a` 为 Ubuntu 24.04.x LTS（noble）
- [x] `glxinfo -B` 显示 AMD 显卡，不是 `llvmpipe`
- [x] `echo $ROS_DISTRO` 输出 `jazzy`
- [x] talker / listener 互通
- [x] `gz sim --version` 输出 8.x；`gz sim -v 4` 能弹出 Gazebo 窗口
- [x] `ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False` 能起来
- [x] `ros2 run turtlesim turtlesim_node` 能弹出窗口
- [x] MoveIt Panda demo（可选）能打开 RViz
- [x] CodeBuddy IDE 打开 `~/ros2_learning`，RDE 识别 `jazzy`，Python/C++ 扩展可用（或 `codebuddy` CLI 可在项目目录启动）
- [x] `git config --list` 身份正确，`ssh -T git@github.com` 成功
- [x] `~/ros2_learning`、`~/<GITHUB_USER>.github.io` 已 clone，`.gitignore` 已建，`colcon build` 成功
- [x] Python venv 能创建（`python3 -m venv`），不直接用系统 pip 装包

### 8.2 笔记本（WSL2）

> 验收状态：**2026-12-26 已全部通过**（Ubuntu-24.04 安装于 `D:\devtools\WSL\Ubuntu-24.04`，开发方式为 WSL 内 CodeBuddy Code CLI）。

- [x] `wsl --version` 显示 WSL 版本和 WSLg；`wsl -l -v` 中 Ubuntu-24.04 为 VERSION 2
- [x] `.wslconfig` 生效：`free -h`、`nproc` 符合预期
- [x] `xclock` 能弹出窗口；`/dev/dxg` 存在
- [x] `glxinfo -B` 显示 `D3D12 (NVIDIA GeForce ...)`（非 `llvmpipe`）；若是 `llvmpipe` 已按 3.5 配置并记录
- [x] NVIDIA 卡：`nvidia-smi` 能输出显卡型号与驱动版本（报错已按 3.5 排查）
- [x] `echo $ROS_DISTRO` 输出 `jazzy`，talker / listener 互通
- [x] `gz sim --version` 为 8.x；`gz sim -v 4` 能弹出 Gazebo 窗口（黑屏问题已按排查记录处理）
- [x] Nav2 全栈已尝试或已记录“资源不足，转台式机验证”；MoveIt Panda demo 已尝试
- [x] WSL 内 `codebuddy --version` 正常、`cd ~/ros2_learning && codebuddy` 能启动（方式 A）；或 Windows 侧 CodeBuddy IDE 能远程连接 WSL 打开 `~/ros2_learning`（方式 B）；图形化方式已安装必装扩展并显示在 WSL 侧，纯 CLI 方式可跳过扩展
- [x] Git SSH 可用；两个仓库已 clone 到 WSL 的 `~` 下
- [x] 不在 `/mnt/c` 下创建/运行 ROS 工作空间

### 8.3 两机联调

- [ ] 台式机做一次测试提交并 push，笔记本 `git pull` 能看到；笔记本修改后再 push，台式机 `git pull` 同步
- [ ] 对应 [第一周任务执行清单 0.2 环境检查](../roadmap/week1-execution.md#02-环境检查) 全部可勾选

## 九、注意事项与排错速查

### 9.1 双系统

- **备份永远优先**：压缩分区、改 BIOS、装系统前先备份；BitLocker 未暂停不要动分区，恢复密钥要留好。
- **只动未分配空间**：安装器里不要格式化 EFI、MSR、Windows 分区或恢复分区；引导器装到 Windows 所在的同一块盘。
- **Secure Boot 不是必须关**：Ubuntu 与 `amdgpu` 已签名；只有启动失败或第三方驱动问题时才临时关闭。NVIDIA 第三方驱动会涉及 MOK 注册，按提示操作。
- **不要照搬 MBR/Legacy 教程**：`msinfo32` 确认 UEFI + GPT 后再按本文操作；Legacy 机器先按 1.1.1 评估/转换。
- **Windows 更新可能影响启动顺序/快速启动**：大版本更新后如果直接进 Windows，进 BIOS 把 Ubuntu 调回第一启动项，或检查快速启动是否被重新开启。
- **时间差 8 小时**：按 2.4 的 `timedatectl set-local-rtc 1 --adjust-system-clock` 处理即可，不要手动频繁改时间。
- **不要在 Ubuntu 里用 `amdgpu-pro`/官网脚本覆盖内核驱动**（除非有明确需求）；AMD 日常使用内核 `amdgpu` + Mesa 足够。
- **不要跨系统直接编辑同一个 NTFS 工作目录**：Windows 休眠/快速启动下的 NTFS 挂载可能只读或损坏文件；统一用 Git 同步。
- 长时间仿真前关闭自动挂起；台式机如果 CPU 风扇/温度告警，检查散热，不要边跑 Gazebo 边编译大包。

### 9.2 WSL2

- **先更新 Store WSL**：Ubuntu 24.04 新 tar 格式镜像需要 WSL ≥2.4.10；`wsl --version` 只打印帮助说明是旧 inbox 版，执行 `wsl --update --web-download` 或安装 Store 版。
- **Ubuntu-24.04 安装命令必须带 `-d`**（Win10 上 `wsl --install` 默认的 Ubuntu 可能不是目标版本）；卡 0% 加 `--web-download`。
- **内存给太多会拖垮 Windows**：`.wslconfig` 的 `memory` 不要超过物理内存一半以上；改完必须 `wsl --shutdown` 再进。
- **不装 Linux 显卡驱动**：WSL 的 GPU 通过 `/dev/dxg` 走 Windows 驱动；NVIDIA 卡先用 `nvidia-smi` 确认透传，黑屏/`llvmpipe` 先查 Windows 显卡驱动是否最新、WSL 是否更新，再试 `GALLIUM_DRIVER=d3d12` / `MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA` / `MESA_LOADER_DRIVER_OVERRIDE=d3d12`（Mesa 24.3+ 默认回退 llvmpipe，需显式指定）；不要先重装 ROS，也不要装第三方 Mesa PPA。
- **Win10 不支持镜像网络**：不要写 `networkingMode=mirrored`；WSL 只作为单机 Linux 使用，不必要和 Windows 侧 ROS 2 节点互通。若同网段出现多设备 DDS 互相发现/串扰，可在 WSL 的 `~/.bashrc` 临时设置 `export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`（注意：这样只允许本机节点通信）。
- **USB 设备默认不可见**：WSL2 无原生 USB 直通，需要 `usbipd-win`；第 8 周的真机/ESP32/串口操作**优先在台式机 Ubuntu 双系统完成**，笔记本 WSL 作为备选。
- **磁盘只增不减**：WSL2 的 `ext4.vhdx`（本机位于 `D:\devtools\WSL\Ubuntu-24.04`）删除文件后不会自动缩容；当前版本已禁用稀疏 VHD（不要使用 `--set-sparse true --allow-unsafe`）。空间不足时先备份，再用 `wsl --export/--import` 重建。
- **代码放 Linux 家目录**：`~/` 下性能、权限、换行符都正常；`/mnt/c` 只用于临时读写 Windows 文件，不要建 ROS 工作空间。
- **时钟漂移**：Windows 睡眠/休眠后 WSL 时间可能不准，影响 Git 提交时间和 ROS 日志；在 Windows 执行 `wsl --shutdown` 后重进即可。
- **笔记本分工建议**：W1–W2（talker/listener/Turtlesim/Action/Launch/TF）、文档和博客优先用笔记本；W3–W5（Gazebo/Nav2 调参）、W7（MoveIt + Gazebo）、W8（真机）、W9（LLM→Action 项目）用台式机；W6 春节轻量周可用笔记本跑 Panda demo。

### 9.3 WSL2 USB 透传（第 8 周需要时再看）

- [ ] Windows 侧安装 usbipd-win：
  ```powershell
  winget install --interactive --exact dorssel.usbipd-win
  ```
  重新打开 PowerShell，确认 `usbipd --version` 可用。
- [ ] 插入 ESP32/串口设备，管理员 PowerShell 查看并共享一次：
  ```powershell
  usbipd list
  usbipd bind --busid <总线ID>
  ```
- [ ] 保持 WSL 终端打开，在普通 PowerShell / CMD 附加：
  ```powershell
  usbipd attach --wsl --busid <总线ID>
  # ESP32-S3 原生 USB 复位会重新枚举时可加 --auto-attach
  ```
- [ ] 在 WSL 内验证串口与权限：
  ```bash
  lsusb
  ls -l /dev/ttyUSB* /dev/ttyACM*
  sudo usermod -aG dialout $USER
  # 在 Windows 执行 wsl --shutdown 后重进，再确认 groups 含 dialout
  ```
- [ ] 注意：Microsoft 文档把 Windows 11 列为 usbipd 先决条件，Windows 10 需 Store 版 WSL 且内核 ≥5.10.60.1（`wsl --update` 后检查 `uname -r`），可能可行但不保证；失败就改用台式机 Ubuntu 原生串口。设备附加到 WSL 期间 Windows 无法同时使用该设备，用完 `usbipd detach --busid <总线ID>` 或拔掉。

### 9.4 ROS 2 / Gazebo / MoveIt

- **不要混装 Gazebo**：Jazzy 用 `ros-jazzy-ros-gz`（拉入 Harmonic 对应 vendor 包）；不要额外添加 Gazebo apt 源安装 `gz-harmonic`/`gazebo11`，也不要照搬 Humble 教程的 `ign gazebo`、ROS 1 的 `catkin_make`/`devel/setup.bash`。
- **环境加载**：每个新终端需要 `source /opt/ros/jazzy/setup.bash`（已写入 `.bashrc`）；工作空间构建后还要 `source ~/ros2_learning/install/setup.bash`。若已把工作空间 source 写进 `.bashrc`，用 6 节带文件判断的写法避免构建前报错。
- **Ubuntu 24.04 的 `Suites` 坑**：`ros-dev-tools` 报依赖冲突时，先按 5.1 检查 `/etc/apt/sources.list.d/ubuntu.sources` 是否包含 `noble-updates` 和 `noble-backports`。
- **GitHub 下载失败**：`ros2-apt-source` 版本号变量为空时，手动下载对应 `.deb`；不要让网络问题阻塞安装，国内也可用 FishROS（只用于装 ROS，Gazebo/MoveIt 仍走官方 apt）。
- **Gazebo 黑屏/闪退**：排查顺序固定为 `glxinfo -B`（是否 `llvmpipe`）→ Windows 显卡驱动/WSL 更新（WSL）或 Mesa/内核（双系统）→ 环境变量（WSL 的 `GALLIUM_DRIVER=d3d12`、`MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA` 或 `MESA_LOADER_DRIVER_OVERRIDE=d3d12`）；不要在图形栈没通时重装 ROS。
- **RMW 不要乱设**：默认 Fast DDS 能跑通；`RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` 只应在需要时临时设置，且同一组节点全部使用同一种 RMW。
- **Nav2 命令**：用 `tb3_simulation_launch.py` 并传 `headless:=False`；不要单独跑 `bringup_launch.py use_sim_time:=true`（缺地图/机器人模型会卡住）。
- **MoveIt**：`ros-jazzy-moveit` 不包含 Panda 演示配置，已单独安装 `ros-jazzy-moveit-resources-panda-moveit-config`；WSL 下 Qt/RViz 卡住可尝试 `QT_QPA_PLATFORM=xcb`。
- **Python 包管理**：PEP 668 下系统 `pip install` 报 `externally-managed-environment` 是正常的；用 venv 或 apt（`python3-xxx`），不要删除 `EXTERNALLY-MANAGED` 或长期用 `--break-system-packages`。
- **GPU 与训练**：AMD 显卡和 NVIDIA GTX 16 系（无 RT Core）都不支持 Isaac Sim/Isaac Lab，不要在安装上花时间；第 8/9 周需要 GPU 训练时，NVIDIA 卡可装 CUDA Toolkit 用 PyTorch CUDA，AMD 桌面 Linux 可研究 ROCm，显存不足就用云 GPU；WSL2 下不做 ROCm 训练。
- **安全**：GitHub SSH 私钥、API Key、`.env` 不提交到仓库；截图/日志分享前检查是否含密钥、内网地址或个人信息。

## 十、后续周次按需安装（现在不用做）

| 周次 | 需要补充的环境 | 命令 / 说明 |
| --- | --- | --- |
| W2 | URDF/TF 工具 | 已装在 5.3（`urdf-tutorial`、`tf2-tools`、`graphviz`） |
| W3 | Gazebo 键盘遥控 | 按 W3 教程装对应 teleop 包（如 `ros-jazzy-turtlebot3-teleop`/`teleop-twist-keyboard` 按实际文档） |
| W4–W5 | Nav2 调参、`plotjuggler` 可选 | `sudo apt install -y ros-jazzy-plotjuggler-ros`（可选） |
| W6 | MoveIt Panda demo | 已装 `ros-jazzy-moveit-resources-panda-moveit-config`，直接 `ros2 launch moveit_resources_panda_moveit_config demo.launch.py` |
| W7 | MoveIt Setup Assistant + `ros2_control` | `moveit_setup_assistant` 随 `ros-jazzy-moveit`；`ros-jazzy-gz-ros2-control`、`ros-jazzy-pymoveit2` 已在 5.3 列为可选 |
| W8 | micro-ROS Agent（Docker）、ESP-IDF、LeRobot | 台式机 Ubuntu：Docker 见 7.3；ESP-IDF 按官方脚本安装（需串口权限）；LeRobot 用独立 venv：`python3 -m venv ~/.venvs/lerobot && source ~/.venvs/lerobot/bin/activate && pip install lerobot`（以当时 LeRobot 文档为准） |
| W9 | LLM API Key、pydantic | Key 放 `~/.bashrc` 或 `.env`（加入 `.gitignore`）；`pydantic` 在 venv 中安装或 `sudo apt install python3-pydantic` |
| 全程 | 大文件存储 | bag、地图、模型权重放移动硬盘/网盘，不进 Git；`.gitignore` 已排除常见 bag 后缀 |

## 十一、完成后的目录约定

```text
# 台式机 Ubuntu / 笔记本 WSL Ubuntu（路径一致）
~
├── ros2_learning/                 # clone: <GITHUB_USER>/ros2-learning
│   ├── src/                       # ROS 2 功能包
│   ├── build/ install/ log/       # colcon 生成，已 gitignore
│   └── .gitignore
├── <GITHUB_USER>.github.io/       # clone: 博客仓库
├── .venvs/                        # 可选：非 ROS 的 Python 虚拟环境
└── .bashrc                        # source /opt/ros/jazzy/setup.bash

# Windows 侧
D:\Workspace\robot\<GITHUB_USER>.github.io\   # 已有博客仓库工作树
D:\Workspace\robot\ros2-learning\             # 已有学习仓库工作树（只读/同步用，日常开发在 Linux 侧）
D:\devtools\WSL\Ubuntu-24.04\                 # 笔记本 WSL 发行版安装位置（本机实际路径）
```
