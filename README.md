# TYFZA1 FerroOS 固件

面向 **天邑 TYFZA1**（Realtek RTL9617C / Taurus，4×Cortex-A55 + 双核 Taroko MIPS 协处理器，512 MiB DDR3 / 256 MiB SPI-NAND）的 **FerroOS** 固件云编译仓库。

本仓库是**轻量覆盖层**：不含上游源码，Actions 构建时实时 clone 上游 [`Heroicus/FerroOS`](https://github.com/Heroicus/FerroOS)@`main`，复用其 `tools/multi-board/build-taurus.sh`（再由脚本拉取 `crysister/rtl9617c-immortalwrt` 内核/目标树、挂 ferroos feed、套用本仓库 defconfig）后编译并发布 Release；上游有新提交就自动紧跟编译。

- 版本：**v1.0.5**
- 上游发行版：[`Heroicus/FerroOS`](https://github.com/Heroicus/FerroOS) 的 `main` 分支（每次构建实时记录 commit SHA）
- 内核/目标树：`crysister/rtl9617c-immortalwrt`（由 `build-taurus.sh --upstream crysister` 拉取）
- 界面：**FerroOS 原生 `ferro-web`（zero-LuCI）**，纯 Rust `zte-core` 控制面 + `ferro-ipsec-gw` IPsec 网关
- 变体矩阵：`tianyi_tyfza1_2p5g`（2.5G + Pango FPGA）、`tianyi_tyfza1_2p5g_asic`（2.5G + UMM1001M ASIC）

## 变体说明

| Profile | 网口 | PON 协处理器 | 备注 |
|---|---|---|---|
| `tianyi_tyfza1_2p5g` | 1×2.5G(RTL8221B)+3×GE | Pango Cane FPGA | 含 `squashfs-tools-unsquashfs`（提取 FPGA 比特流 top.bin） |
| `tianyi_tyfza1_2p5g_asic` | 1×2.5G+3×GE | UMM1001M ASIC | 无 FPGA 比特流，不需要 unsquashfs |

> 4GE 变体（`tianyi_tyfza1_4ge` / `tianyi_tyfza1_4ge_asic`）虽在 crysister 上游 DTS 内存在，但 FerroOS 官方 `board-profile` 尚未定义；本仓库矩阵暂不编译，等上游 FerroOS 补齐后再加。

## 产物（每个变体一份）

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.itb` | 正式固件；恢复页 / 内存版内 `sysupgrade -T` 预检后刷入 |
| `*-recovery.itb` | 内存引导 / 救砖镜像，U-Boot 恢复页或 TFTP `bootm` 引导 |
| `SHA256SUMS-<profile>.txt` | 对应变体的全产物校验和 |

固件内置 FerroOS / 9617c 原生组件：PON 控制套件、PE 双核协处理器、Wi-Fi 6 rtw89（RTL8852CE + RTL8192XBE）+ WFO 卸载、FTTR OLT（openwrt-fttr）、FXS 电话口、zRAM、UPnP、DDNS、strongSwan IPsec、硬件流卸载。

**zero-LuCI 红线**：FerroOS 严格不安装任何 LuCI 包；`build-taurus.sh` 与本仓库 workflow 都有守卫，defconfig 里出现 `CONFIG_PACKAGE_luci` 直接编译失败。需要 SSH/文件传输走 `openssh-sftp-server`，Web 界面只用 ferro-web。

### 透明代理（原生 mihomo，不用 PassWall）

- 后端 `zte-core` 内置应用商店，提供 **mihomo（Clash.Meta）**、sing-box、xray-core 三个透明代理引擎，界面在 ferro-web 的「代理 / proxy_sec」分类管理。
- **代理内核二进制不打进固件**：首次使用在 ferro-web 页面在线拉取 arm64 发行版（MetaCubeX/mihomo）或分片上传到 `/usr/bin/mihomo`；配置 `/etc/mihomo/config.yaml`、订阅元数据 `/etc/ferro/proxy-mihomo.json` 由后端生成，init 脚本 `/etc/init.d/mihomo` 自动落地。
- 默认端口：TPROXY `7893`，external-controller `9090`（Web 面板 `/ui`）；规则体系为 Clash/YAML，fake-ip 默认 `198.18.0.0/15`。
- TPROXY nftables 钩子所需内核模块已在 defconfig 固化（`kmod-nft-tproxy` / `kmod-nf-tproxy` / `kmod-nft-socket`）。
- **不集成 PassWall / `luci-app-passwall`**：它强依赖 LuCI 基础栈，zero-LuCI 环境装不上，也会触发编译守卫。

## 用法

1. 仓库 Actions → **Build TYFZA1 FerroOS** → Run workflow（手动触发会强制编译，不管上游有没有变化）
2. 两个变体同时并行编译，全部成功后汇总到同一个 Release；只有一个开关 `publish_release`（默认 true）
3. 首次编译约 60~90 分钟（建工具链 / ccache），后续靠 ccache 明显提速
4. 正式固件只进 Release；Actions Artifacts 仅作双变体并行编译的跨 job 中转，保留 **1 天** 即自动清除，不长期占用存储

命令行同等操作：

```bash
gh workflow run build.yml -f publish_release=true
```

### 定时编译

workflow 每天**北京时间 01:00**（UTC 17:00）自动全量编译一次并发 Release，带上滚动的 crysister 目标树最新；不再做每 2 小时上游变更轮询，也不做"上游有变化才编"的判断。手动可在 Actions → Run workflow 强制编译。

### 变体与红线

TYFZA1 的 **FPGA / ASIC 严禁互刷**；光口仅支持 10G-EPON（非对称）/ XG-PON，不支持传统 GPON。刷机流程、变体识别、分区备份与救砖见 [`docs/FLASH-TYFZA1.md`](docs/FLASH-TYFZA1.md)；上游 FerroOS 构建口径与已知差异见 [`docs/UPSTREAM-FERROOS.md`](docs/UPSTREAM-FERROOS.md)。

## 仓库结构

```
.github/workflows/build.yml          # 云编译流水线：跟随 FerroOS → build-taurus.sh → defconfig 守卫 → 编译 → Release
configs/ferroos-tyfza1-2p5g.defconfig       # 2.5G FPGA 变体 FerroOS defconfig
configs/ferroos-tyfza1-2p5g-asic.defconfig  # 2.5G ASIC 变体 FerroOS defconfig
docs/FLASH-TYFZA1.md                  # 刷机、变体识别、分区备份与救砖指南
docs/UPSTREAM-FERROOS.md              # FerroOS 上游口径、构建脚本与已知差异
```

## 版本记录

### v1.0.5

- **修复发布步骤同名资产重复上传竞态（#11 卡草稿）**：双变体并行编译，`profiles.json` / `version.buildinfo` / `config.buildinfo` / `feeds.buildinfo` 在两个变体目录同名，汇总发布时 softprops 对同名资产重复更新元数据触发 404 竞态，导致 Release 停在草稿、缺 `feeds.buildinfo`。
  - `Collect artifacts` 只收固件镜像（`*.itb`）与 `*.manifest`；构建诊断用的 buildinfo / json 不再收集，SHA256SUMS 只校验 itb + manifest。
  - `Publish Release` 的 `files` 通配由 `artifacts/**` 收紧为 `artifacts/**/*.itb` / `*.manifest` / `*.txt`，杜绝重名小文件进 Release。
- **压缩 Actions Artifacts 保留期 30 天 → 1 天**：双变体必须并行编译（串行约 5.5 小时，超 300 分钟 job 上限），产物仍需经 artifact 中转到汇总 Release job；保留 1 天、发布后次日自动清除，不再 30 天滚动堆积占用存储。
- 清理 #11 带病草稿 Release（缺 `feeds.buildinfo`、未发布）及 8 个历史残留 artifact（约 414 MiB）；正式 Release 固件不受影响。

### v1.0.4

- **取消每 2 小时上游变更轮询，改为每天凌晨自动编译**：删除 cron `0 */2 * * *` 及 check 阶段"上游 commit 是否已编入 Release"的比对判断；只保留一条 cron `0 17 * * *`（GitHub Actions cron 用 UTC，北京 01:00 = UTC 17:00 前一天），每天北京时间 01:00 无条件全量编译并发 Release，顺带把滚动拉取的 `crysister/rtl9617c-immortalwrt` 目标树最新驱动/补丁编进固件。build 与 Release 门禁不再受 `changed` 跳过判断影响。

### v1.0.3

- 上游自动检查周期由每小时改为**每 2 小时**（cron `0 */2 * * *`）；上游 FerroOS main 无新提交时只跑 check 判断、不触发编译，有新提交才紧跟编译并发 Release。

### v1.0.2

- 明确原生透明代理口径：采用 FerroOS 内置 **mihomo（Clash.Meta）**，由 ferro-web / zte-core 管理，不集成 PassWall（zero-LuCI）
- 两份 defconfig 补齐 TPROXY nftables 内核模块（`kmod-nft-tproxy` / `kmod-nf-tproxy` / `kmod-nft-socket`），并记录 mihomo 路径、端口（tproxy 7893 / 控制器 9090）与安装方式（网页在线拉取 arm64 或分片上传）
- 代理内核二进制不预打进固件，首用在 ferro-web 安装；sing-box / xray-core 后端同样支持

### v1.0.1

- 构建轨道由 crysister-LuCI 切换为 **FerroOS（zero-LuCI ferro-web）**：workflow 改为复用上游 `tools/multi-board/build-taurus.sh`，Rust 工具链 + Node 22 构建 ferro-web 前端
- defconfig 固化为两份 2.5G 变体（FPGA / ASIC），均保持 zero-LuCI 守卫；ASIC 去掉 `squashfs-tools-unsquashfs`
- 矩阵暂只编 FerroOS 官方覆盖的两个 2.5G 变体；4GE 待上游 board-profile 补齐
- 上游快照：`Heroicus/FerroOS@da471006d8182ce138e131cb606081bc7bd59996`

### v1.0.0

- 建立仓库：覆盖层模式 clone 上游 `crysister/rtl9617c-immortalwrt@master`（早期 LuCI 轨道，已被 v1.0.1 替换）

## 免责

仅限自有设备。刷机涉及引导层写入，一条红线写错就是不可逆事故。本仓库不含任何厂商闭源组件，与天邑、天翼、中国电信及 Realtek 无关联。
