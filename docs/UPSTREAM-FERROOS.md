# FerroOS 上游口径与构建说明

> 记录时间：2026-12-28；上游快照 `Heroicus/FerroOS@da471006d8182ce138e131cb606081bc7bd59996`。
> 上游更新后以仓库内实际 raw 文件为准，本文仅作核对备忘。

## 1. FerroOS 是什么

- FerroOS 本身仍是 OpenWrt 派生树（`Makefile` / `Config.in` / `feeds.conf.default` / `target/linux`），但**严格 zero-LuCI**：控制面为纯 Rust `zte-core`（zte-rs），原生前端 `ferro-web`（Node 22 零依赖构建），另有 `ferro-ipsec-gw` IPsec 网关。
- 官方 Release **不提供 TYFZA1 预编译包**：Release 资产只有 G100-17N3 / 17N6 的 `.bin/.itb/.manifest`；TYFZA1 / PT1500 在 SUPPORTED_DEVICES 标 🧪 尝鲜版，必须自行用其 CI 源码编译。

## 2. Taurus 构建脚本

路径：`tools/multi-board/build-taurus.sh`（本仓库 workflow 直接调用，不自行复刻内核树准备流程）。

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `--upstream` | `crysister` / `openonu` | 内核/目标树；`crysister` → `crysister/rtl9617c-immortalwrt`（Linux 6.18，target `taurus`）；`openonu` → `OpenONU/OpenONU`（Linux 7.4，target `rtl9617c`） |
| `--profile` | `tianyi_tyfza1_2p5g` / `tianyi_tyfza1_2p5g_asic` / `tianyi_tyfza1_4ge` / `tianyi_tyfza1_4ge_asic` | 板型 profile；脚本白名单接受全部四个，但 board-profile 只定义前两个 2.5G |
| `--defconfig` | 本仓库 `configs/ferroos-tyfza1-*.defconfig` | 复制为 `.config` 后 `make defconfig`；不传则用脚本内置最小 ferroos 配置 |
| `--workdir` | runner 临时目录 | 克隆的上游树在 `<workdir>/<upstream>-src`，产物在 `<src>/bin/targets/<TARGET_NAME>/generic` |
| `--with-fttr` | 开关 | TYFZA1 带 FTTR OLT，必须加；`--no-wfo` 仅用于有线-only PT1500 |

脚本内部固定动作：

1. 克隆上游树，`feeds.conf` 追加 `src-git rtl9617c crysister/rtl9617c-packages` 与 `src-link ferroos <FerroOS 仓库根>/package/zte`；
2. `feeds update -a`、`feeds install -a -p rtl9617c`、`feeds install -p ferroos zte-core ferro-web ferro-ipsec-gw`；
3. 套用 defconfig → `make defconfig`；
4. **zero-LuCI 守卫**：`.config` 中 grep 到 `^CONFIG_PACKAGE_luci(-|=)` 直接退出失败；
5. 编译后校验 `.itb < 48 MiB`、未压缩 `Image < 16 MiB`。

## 3. 构建依赖

- apt：OpenWrt/LLVM/Clang 全套（clang、lld、llvm-objcopy 用于 Taroko MIPS PE 固件）；
- Rust：`dtolnay/rust-toolchain@stable` + target `aarch64-unknown-linux-musl`（zte-core / openwrt-fttr 等 Rust 组件）；
- Node 22：编译前先跑 `package/zte/ferro-web/scripts/build.mjs` 生成前端资源；
- **不需要 Go**（Go 1.24.6 在其 CI 仅 family=zte 时安装，taurus 不装）。

## 4. 变体差异（FPGA vs ASIC）

| 项 | FPGA `tianyi_tyfza1_2p5g` | ASIC `tianyi_tyfza1_2p5g_asic` |
| --- | --- | --- |
| PON 协处理器 | Pango Cane FPGA | UMM1001M ASIC |
| 比特流提取 | 需要 `squashfs-tools-unsquashfs`（从 factory SquashFS 提取 `top.bin`） | 不需要，该包注释关闭 |
| 身份/校准 | factory 含 FPGA 比特流与密钥 | factory 不写 FPGA 密钥/比特流（0xFF） |
| 网口灯序 | 标准 | 与 FPGA 相反，`GPIO_006/007` 作 `LED_USB1/0` |
| `kmod-tyfza1-cane-fpga` / `openwrt-fttr` | 保留 | 保留（属 FTTR_COMMON） |

## 5. 原生透明代理（mihomo / sing-box / xray-core）

- 后端 `ferro-apid` 的 `app_store/proxy.rs` 内置三个透明代理引擎，前端 `ferro-web` 在 `proxy_sec` 分类列出，**对所有 target 不做板型门控**。
- 引擎默认路径：

| 引擎 | 配置 | 二进制 | 进程名 | WebUI 端口 | TPROXY 端口 |
| --- | --- | --- | --- | ---: | ---: |
| sing-box | `/etc/sing-box/config.json` | `/usr/bin/sing-box`（或 `/usr/sbin`） | `sing-box` | 9090 | 7895 |
| xray-core | `/etc/xray/config.json` | `/usr/bin/xray`（`/usr/sbin`、`xray-core`） | `xray` | 0 | 12345 |
| mihomo | `/etc/mihomo/config.yaml` | `/usr/bin/mihomo`（或 `/usr/sbin`） | `mihomo` | 9090 | 7893 |

- 订阅元数据：`/etc/ferro/proxy-<app>.json`；init 脚本由后端生成（如 `/etc/init.d/mihomo`）。
- **内核二进制不进固件**：网页端在线下载 `MetaCubeX/mihomo` arm64 发行版（按 ELF 头校验、大小上限），或分片上传（单包上限 80 MiB）；后端不内置 OpenWrt feed 的 mihomo 包。
- TPROXY nftables 规则由后端渲染到 `table inet ferro_tproxy`，需要 `kmod-nft-tproxy`（依赖自动带入 `kmod-nf-tproxy`、`kmod-nf-conntrack`）与 `kmod-nft-socket`；fake-ip 默认 `198.18.0.0/15`。
- **PassWall 不可用**：`luci-app-passwall` 强依赖 LuCI 基础栈，zero-LuCI 守卫在编译期拒绝；ferro-web 与 PassWall 控制面不互通。

## 6. 已知差异与待办

- **4GE 未覆盖**：crysister 上游 DTS 有 4GE 变体，但 FerroOS `configs/boards/tyfza1/board-profile.json` 未定义；本仓库矩阵暂不编，等上游补齐后加 defconfig 与矩阵项。
- **真机变体未识别**：需设备上电进后台看 `board_name` / U-Boot strap 读数，确认是 2.5G 还是 4GE、FPGA 还是 ASIC；铭牌照片看不出。
- **批次基线**：免拆迁移支持 V1.0.4 / V1.0.5；V1.0.3 旧 BL31（v1.5, Built Feb 22 2023）被 migration-tools 拒绝，须先升原厂新 boot 镜像。批次以后台版本号为准，不看生产日期。
- **回退 crysister-LuCI 轨道**：本仓库旧的 LuCI 轨道文件已被替换；若要恢复，上游事实（profile 符号、产物路径、feeds、diy 脚本）需重新核对 `crysister/rtl9617c-immortalwrt` raw 文件，勿凭旧记录假设。
