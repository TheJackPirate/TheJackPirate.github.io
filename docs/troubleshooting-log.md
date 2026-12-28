# 困难问题与排错记录

> 用途：记录环境搭建和日常使用中反复踩坑、需要查资料才能解决的问题。每条按「现象 → 根因 → 解决 → 验证」记录，新增条目追加到文末并在下方索引表登记一行。
> 环境基线见 [双系统与 WSL2 开发环境安装清单](env-setup-checklist.md)。

## 索引

| 编号 | 日期 | 问题 | 环境 |
| --- | --- | --- | --- |
| T-001 | 2026-12-27 | Ubuntu 双系统无法使用 Windows 版 VPN | 台式机 Ubuntu 24.04 双系统 |
| T-002 | 2026-12-27 | 安装 Clash Verge Rev 报 `:arm64` 依赖不可安装 | 台式机 Ubuntu 24.04 双系统 |
| T-003 | 2026-12-27 | Ubuntu 下 Chrome 界面由英文改中文不生效 | 台式机 Ubuntu 24.04 双系统 |

## T-001 Ubuntu 双系统无法使用 Windows 版 VPN

**现象**：Ubuntu 下 Chrome 打不开 Google；VPN 客户端只有 Windows 版，没有 Linux 版。

**根因**：双系统同一时间只运行一个系统，Windows 上的 VPN 客户端无法给 Ubuntu 用。但该类 VPN 底层是 Clash 内核，有对应的 Linux 客户端 Clash Verge Rev，把订阅迁移过去即可，不需要找“Linux 版 VPN”。

**解决**：

1. 在 Windows 打开 <https://github.com/clash-verge-rev/clash-verge-rev/releases/latest>，下载 `Clash.Verge_2.6.0_amd64.deb`，拷到 U 盘或 Windows 分区（Ubuntu 可在文件管理器「其他位置」挂载读取）。
2. 在 Ubuntu 安装并启动：

   ```bash
   sudo apt install ./Clash.Verge_2.6.0_amd64.deb
   ```

3. 找到订阅链接：Windows 客户端数据目录为 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\`（Win+R 输入 `%APPDATA%` 回车）。用记事本打开 `profiles.yaml`，`url:` 后那一行的 `https://...` 即订阅链接。没有链接或链接失效时，可把 `profiles\` 下正在用的 `.yaml` 拷到 Ubuntu，用「新建本地配置」导入。
4. 在 Clash Verge「订阅」页粘贴链接导入并选中该配置；到「设置」页打开「系统代理」，默认混合端口 `7897`。
5. 重新打开 Chrome 访问 google.com。只给浏览器用不必开 TUN 模式；需要命令行程序也走代理时再安装服务并开 TUN。

**验证**：

```bash
curl -I --max-time 10 https://www.google.com                      # 走系统代理
curl -x http://127.0.0.1:7897 -I --max-time 10 https://www.google.com   # 手动指定端口
```

第一条超时、第二条成功 → Clash 正常，问题在系统代理开关或 Chrome 未跟随系统代理（`chrome://settings/system` 检查，并彻底退出 Chrome 再开）。

**备注**：订阅链接等同账号密码，不要发到公开场合或提交进仓库。导入报 `client error(Connect)` 时，改用「订阅链接配置」方式并勾选“允许无效证书”重试。

## T-002 安装 Clash Verge Rev 报 `:arm64` 依赖不可安装

**现象**：执行 `sudo apt install ./Clash.Verge_2.6.0_arm64.deb` 失败：

```text
clash-verge:arm64 : Depends: libayatana-appindicator3-1:arm64 but it is not installable
                    Depends: libwebkit2gtk-4.1-0:arm64 but it is not installable
                    Depends: libgtk-3-0:arm64 but it is not installable
E: Unable to correct problems, you have held broken packages.
```

**根因**：下载的是 ARM 架构包（`arm64`），机器是 x86_64（`amd64`），apt 源里没有 arm64 包索引，依赖自然无法满足。

**解决**：

```bash
uname -m                          # 确认架构：x86_64 → 用 amd64 包；aarch64 → 才用 arm64 包
sudo dpkg --remove clash-verge:arm64   # 清理装了一半的 arm64 包（删不掉改用 --purge）
sudo apt install "./Clash.Verge_2.6.0_amd64.deb"   # 路径含空格，必须加引号
```

**教训**：下载 .deb 前先 `uname -m`（或 `dpkg --print-architecture`）确认架构，文件名结尾是 `_amd64.deb` 还是 `_arm64.deb` 要看清楚。

## T-003 Ubuntu 下 Chrome 界面由英文改中文不生效

**现象**：已在 `chrome://settings/languages` 添加「中文（简体）」并勾选「将 Google Chrome 显示为此语言」，重启后界面仍是英文。

**根因**：Linux 下 Chrome 的界面语言由系统 locale 和中文语言包决定；系统缺少 `zh_CN` locale 时，设置页里的语言选项不会真正生效。

**解决**：

1. 检查中文 locale 是否存在：

   ```bash
   locale -a | grep -i zh
   ```

2. 没有输出则安装中文语言包并生成 locale：

   ```bash
   sudo apt install language-pack-zh-hans fonts-noto-cjk
   sudo locale-gen zh_CN.UTF-8
   sudo update-locale LANG=zh_CN.UTF-8 LANGUAGE=zh_CN:zh
   ```

3. 彻底退出 Chrome（只关窗口不算）后重新启动验证：

   ```bash
   pkill -f google-chrome
   LANGUAGE=zh_CN:zh google-chrome-stable
   ```

4. 生效后让从应用菜单启动也固定为中文：给桌面入口的启动命令加 `--lang=zh-CN`：

   ```bash
   cp /usr/share/applications/google-chrome.desktop ~/.local/share/applications/
   sed -i 's|/usr/bin/google-chrome-stable|/usr/bin/google-chrome-stable --lang=zh-CN|g' ~/.local/share/applications/google-chrome.desktop
   update-desktop-database ~/.local/share/applications
   ```

5. 注销重新登录一次让系统 locale 生效，再从应用菜单打开 Chrome。

**验证**：`chrome://version` 的「命令行」一栏应包含 `--lang=zh-CN`；没有则说明不是从改过的桌面入口启动的。

**备注**：若 `locale -a` 已有 `zh_CN.utf8`，跳过第 2 步直接做第 3 步。只想让 Ubuntu 整个桌面变中文，到「设置 → 区域与语言」把语言改为中文后注销重登。
