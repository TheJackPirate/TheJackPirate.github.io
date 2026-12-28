# 困难问题与排错记录

> 用途：记录环境搭建和日常使用中反复踩坑、需要查资料才能解决的问题。每条按「现象 → 根因 → 解决 → 验证」记录，新增条目追加到文末并在下方索引表登记一行。
> 环境基线见 [双系统与 WSL2 开发环境安装清单](../setup/env-setup-checklist.md)。

## 索引

| 编号 | 日期 | 问题 | 环境 |
| --- | --- | --- | --- |
| T-001 | 2026-12-27 | Ubuntu 双系统无法使用 Windows 版 VPN | 台式机 Ubuntu 24.04 双系统 |
| T-002 | 2026-12-27 | 安装 Clash Verge Rev 报 `:arm64` 依赖不可安装 | 台式机 Ubuntu 24.04 双系统 |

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
