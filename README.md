# TYFZA1 ImmortalWrt 固件

面向 **天邑 TYFZA1**（Realtek RTL9617C / Taurus，4×Cortex-A55 + 双核 Taroko MIPS 协处理器，512 MiB DDR3 / 256 MiB SPI-NAND）的 ImmortalWrt 固件云编译仓库。

本仓库是**轻量覆盖层**：不含上游源码，Actions 构建时实时 clone 上游 `crysister/rtl9617c-immortalwrt@master`，铺本地 `configs/` 后编译并发布 Release；上游有新提交就自动紧跟编译。

- 版本：**v1.0.0**
- 上游：[`crysister/rtl9617c-immortalwrt`](https://github.com/crysister/rtl9617c-immortalwrt) 的 `master` 分支（每次构建实时记录 commit SHA）
- 四个变体矩阵并行，各出一份固件：`tianyi_tyfza1_2p5g` / `tianyi_tyfza1_4ge` / `tianyi_tyfza1_2p5g_asic` / `tianyi_tyfza1_4ge_asic`

## 产物（每个变体一份）

| 文件 | 用途 |
|---|---|
| `*-squashfs-sysupgrade.itb` | 正式固件；恢复页 / 内存版内 `sysupgrade -T` 预检后刷入 |
| `*-initramfs-recovery.itb` | 内存引导 / 救砖镜像，U-Boot 恢复页或 TFTP `bootm` 引导 |
| `SHA256SUMS-<profile>.txt` | 对应变体的全产物校验和 |

固件内置上游 9617c 原生组件：**PON 控制套件、PE 双核协处理器、QoS v2、IPTV v2、状态页温度挂件、FTTR OLT、FXS 电话口**（按硬件能力由机型 `DEVICE_PACKAGES` 并入），LuCI 中文界面、硬件流卸载、frpc / zerotier / UPnP。
首版**未集成**代理内核（PassWall / OpenClash / sing-box 等）与反代工具 Lucky；需要时在 workflow 的组件开关或本仓库 `configs/tyfza1.config` 追加。

## 用法

1. 仓库 Actions → **Build TYFZA1 ImmortalWrt** → Run workflow（手动触发会强制编译，不管上游有没有变化）
2. 四个变体同时并行编译，全部成功后汇总到同一个 Release；只有一个开关 `publish_release`（默认 true）
3. 首次编译约 60~90 分钟（建工具链 / ccache），后续靠 ccache 明显提速
4. 产物在 Release 与 Actions Artifacts（保留 30 天）

命令行同等操作：

```bash
gh workflow run build.yml -f publish_release=true
```

### 自动跟随上游

workflow 开启定时任务，每 **1 小时**检查一次 `crysister/rtl9617c-immortalwrt@master` HEAD：

- 把上游最新 commit 与**最新 Release tag 里的上游短 SHA** 对比；
- 已包含该 commit → 只跑 check，不编译；
- 有未编译的新提交 → 自动编译并发 Release。

### 变体与红线

TYFZA1 四个变体（2.5G/4GE × FPGA/ASIC）**严禁混刷**；光口仅支持 10G-EPON（非对称）/ XG-PON，不支持传统 GPON。刷机流程、变体识别、分区备份与救砖见 [`docs/FLASH-TYFZA1.md`](docs/FLASH-TYFZA1.md)。

## 仓库结构

```
.github/workflows/build.yml   # 云编译流水线：跟随上游 → 铺配置 → defconfig 断言 → 编译 → Release
configs/tyfza1.config        # 本地追加/覆盖项（基础公共包沿用上游 taurus.config）
docs/FLASH-TYFZA1.md         # 刷机、变体识别、分区备份与救砖指南
```

## 版本记录

### v1.0.0

- 建立仓库：覆盖层模式 clone 上游 `crysister/rtl9617c-immortalwrt@master`
- workflow：四变体矩阵并行编译（2.5G/4GE × FPGA/ASIC），各锁定自己的 profile，最后独立 release  job 汇总四份产物发同一 Release
- 流水线：上游 HEAD 定时比对 → diy-part1（FTTR/FXS feeds 注入）→ feeds 安装 → 本地 config → 机型锁定 → defconfig 硬断言 → 下载 → 编译 → 每变体 `.itb` + `SHA256SUMS-<profile>.txt` → 汇总 Release
- 构建依赖：LLVM/Clang（Taroko MIPS PE 固件）、Rust 预编译工具链 + `aarch64-unknown-linux-musl` target（PON OMCI / openwrt-fttr）
- `configs/tyfza1.config`：追加 openssh-sftp-server、luci-app-ttyd；其余沿用上游 `taurus.config`
- `docs/FLASH-TYFZA1.md`：免拆迁移、factory 生成、U-Boot 恢复页刷机与救砖流程

## 免责

仅限自有设备。刷机涉及引导层写入，一条红线写错就是不可逆事故。本仓库不含任何厂商闭源组件，与天邑、天翼、中国电信及 Realtek 无关联。
