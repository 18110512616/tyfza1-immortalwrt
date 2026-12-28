# TYFZA1 刷机与救砖指南（RTL9617C Taurus）

> 本文硬件参数、分区偏移、变体识别与刷机流程核验自：
> - [`crysister/rtl9617c-immortalwrt`](https://github.com/crysister/rtl9617c-immortalwrt)（`rtl9617c-tianyi-tyfza1-2p5g*.dts`）
> - [`lyq1996/rtl9617c-migration-tools`](https://github.com/lyq1996/rtl9617c-migration-tools)
> - [`lyq1996/rtl9617c-factory`](https://github.com/lyq1996/rtl9617c-factory)
> - [`lyq1996/rtl9617c-uboot`](https://github.com/lyq1996/rtl9617c-uboot)
> - [`Heroicus/FerroOS`  TYFZA1 指南](https://github.com/Heroicus/FerroOS/blob/main/docs/boards/tyfza1.md)
>
> 本仓库产出的是 **FerroOS（zero-LuCI，原生 ferro-web 界面）** 固件，FIT 镜像格式与恢复流程和上述指南一致。

## 1. 先确认自己的硬件变体（选错不可互刷）

TYFZA1 硬件有 **2.5G / 4GE** × **Pango FPGA / UMM1001M ASIC** 四个变体；本仓库矩阵当前只编 FerroOS 官方覆盖的两个 2.5G 变体：

| profile | 网口 | 光下联 | 说明 |
| --- | --- | --- | --- |
| `tianyi_tyfza1_2p5g` | 1×2.5G + 3×GE | Pango Cane FPGA | 默认，含 unsquashfs 提取 FPGA 比特流 |
| `tianyi_tyfza1_2p5g_asic` | 1×2.5G + 3×GE | UMM1001M ASIC | 无 FPGA 比特流 |

> 4GE 变体（`tianyi_tyfza1_4ge` / `tianyi_tyfza1_4ge_asic`）上游 FerroOS board-profile 尚未定义，暂不编译；拿到 4GE 设备先不要用本仓库固件。

> **本机已确认带 1×2.5G 口（排除 4GE 版）**；剩余待确认的是 FPGA 还是 ASIC（见下）。

- **FPGA / ASIC 识别**：U-Boot 启动时由 `GPIO113:111` 电阻跳线读数区分，`110`（0x6，仅 GPIO111 拉低）= ASIC 版，其余 = FPGA 版。
- **ASIC 与 FPGA 网口灯序相反**，`GPIO_006/007` 在 ASIC 上作 `LED_USB1/0`；混刷会灯序错乱、FTTR 异常。
- 进系统后核对：`cat /tmp/sysinfo/board_name`，必须与镜像 profile 的 `SUPPORTED_DEVICES` 一致（如 `tianyi,tyfza1-2p5g`）再 `sysupgrade`。

## 2. 刷机前必查：原厂固件批次与引导基线

| 批次 | 免拆迁移 | 说明 |
| --- | :---: | --- |
| V1.0.4 / V1.0.5 | ✅ | migration-tools 允许上传与本机 `mtd0` BL2/BL31 逐字节一致的开放 U-Boot |
| V1.0.3 | ❌ | 旧 BL31（v1.5, Built Feb 22 2023）被工具拒绝，须先升原厂含新 BL2/BL31 的完整 boot 镜像 |

> 铭牌生产日期不能用来判定批次，以后台显示的固件版本号为准。

### SPI-NAND 256 MiB 标准分区表

| 分区 | 标签 | 起始偏移 | 大小 | 说明 |
| --- | --- | ---: | ---: | --- |
| mtd0 | `boot` | `0x000000` | 2 MiB | 双 FIP 槽：Slot 0 `0x040000..0x0fffff`、Slot 1 `0x100000..0x1bffff` |
| — | 预留间隙 | `0x200000` | 512 KiB | 未分配 |
| mtd1 | `env` | `0x280000` | 256 KiB | 主 U-Boot 环境变量 |
| mtd2 | `env2` | `0x2c0000` | 256 KiB | 冗余环境变量 |
| mtd3 | `static_conf` | `0x300000` | 256 KiB | 原厂静态配置 |
| mtd4 | `ubi_device` | `0x340000` | 245.75 MiB | fit（固件）+ factory（8 MiB 身份/校准）+ rootfs_data |

## 3. 免拆机刷机流程

核心路径：**原厂开 Shell → `:3333` 备份并写开放 U-Boot → 电脑端生成 8 MiB factory → 1GE 口进 `192.168.0.1` 恢复页刷 factory + 固件 .itb**。

### 步骤 1：备份原厂分区并刷开放 U-Boot

1. 原厂后台开启 Telnet / SSH，从 [migration-tools Release](https://github.com/lyq1996/rtl9617c-migration-tools/releases) 下载静态二进制上传到 `/tmp` 运行：
   ```sh
   chmod +x /tmp/rtl9617c-migration-tools
   /tmp/rtl9617c-migration-tools
   ```
2. 浏览器打开 `http://<光猫原厂IP>:3333/`，工具按本机 `mtd0` 的 BL2/BL31/BL33 摘要识别批次（V1.0.4 / V1.0.5）。
3. **先下载并妥善保存全部原厂分区备份**（至少 `mtd0(boot)`、`mtd1(env)`、`mtd2(env2)`、`mtd3(static_conf)`、`mtd4(ubi_device)`）——回退原厂和重制 factory 全靠它。
4. 从 [rtl9617c-uboot Release](https://github.com/lyq1996/rtl9617c-uboot/releases) 下载对应批次 `tianyi-tyfza1-v1.0.4 / v1.0.5` 的 `*.boot.bin`，在 `:3333` 页面上传刷入。工具先校验 BL2/BL31 与本机逐字节一致，先刷备用 Slot 1 再刷主 Slot 0 并回读核验，不触碰 `env`/`env2`/`ubi_device`。

### 步骤 2：电脑端组装 8 MiB factory.bin

用 [rtl9617c-factory](https://github.com/lyq1996/rtl9617c-factory) 从备份的 `mtd4-ubi_device.bin` 提取本机 MAC、PON SN、Wi-Fi 校准、上行 BOSA 校准、下行 FTTR OLT 校准及 FPGA 比特流/密钥（仅 FPGA 版）：

```sh
# FPGA 版
rtl9617c-factory build --model tianyi-tyfza1-2p5g \
  --device mtd4-ubi_device.bin -o tyfza1-factory.bin
# ASIC 版
rtl9617c-factory build --model tianyi-tyfza1-2p5g-asic \
  --device mtd4-ubi_device.bin -o tyfza1-asic-factory.bin
# 核对字段摘要
rtl9617c-factory dump --model tianyi-tyfza1-2p5g --device mtd4-ubi_device.bin
```

- factory 固定 **8 MiB（0x800000）**；ASIC 版不写 FPGA 密钥与比特流（保持 0xFF）。
- factory 只提取产线身份与光/射频校准，**不含**宽带账号、LOID/PLOAM 密码、默认 Wi-Fi 密码。

### 步骤 3：U-Boot 恢复页刷入固件

> **必须插 1GE 网口（LAN2/LAN3/LAN4）**。开放 U-Boot 未包含稳定的外置 RTL8221B 2.5G PHY 驱动，插 2.5G LAN1 进不了恢复页。

1. 电脑网线接 1GE 口，断电后按住 Reset 键（GPIO 8）不放再上电，等前面板流水灯循环后松手。
2. 电脑网卡自动获取 IP（U-Boot 内置 DHCP），或手设 `192.168.0.2/24`，浏览器打开 `http://192.168.0.1/`（标题「RTL9617C 恢复模式」）。
3. 按页面指引依次：
   1. **分区备份**：建议先整片 256 MiB 完整备份留底；
   2. **环境变量**：恢复默认；
   3. **UBI 管理**：重建 UBI（整区擦除 `ubi_device`，创建空的 8 MiB factory 静态卷）；
   4. **身份与校准**：上传步骤 2 的 8 MiB factory 镜像；
   5. **固件升级**：上传与主板变体完全一致的 `*-squashfs-sysupgrade.itb`；
   6. **启动与重启**：启动系统（首次启动自动创建 `rootfs_data` 动态 UBIFS 卷）。

尺寸红线：`.itb` 必须 **< 48 MiB**，未压缩内核 `Image` 必须 **< 16 MiB**。

### 步骤 4：首次进入

- 管理地址 `http://192.168.1.1/`（FerroOS 原生 ferro-web 界面，**不是 LuCI**）。
- 核对板型：`cat /proc/device-tree/compatible`，期望 `tianyi,tyfza1-2p5g`（或对应变体）。
- 日常升级：用正式 `*-squashfs-sysupgrade.itb`，先 `sysupgrade -T <image.itb>` 预检；`*-recovery.itb` 仅用于内存启动救砖。

## 4. 救砖与回退原厂

- **U-Boot Web Failsafe（最常用）**：`mtd0` U-Boot 完好时，网线插 1GE 口，按住 Reset 上电至流水灯，访问 `http://192.168.0.1/` 重刷 `.itb`。
- **一键回退原厂**：恢复页 → 闪存管理，写回备份的 `env`/`env2`/`ubi_device`，或整片恢复 256 MiB NAND 备份。
- **极端救砖（串口 TTL BL2 XModem）**：仅当 `mtd0` FIP 损坏。串口 `115200 8N1`，上电瞬间持续发 `?????` 进 BL2 菜单，依次 `M` → `F`，XModem 上传对应 `<board>.fip.bin` 写 `fip0` 槽；自动重启进恢复页后再用「更新 U-Boot」补齐双 FIP 槽。

## 5. 红线

- 光口硬限制：仅 **10G-EPON（非对称）/ XG-PON**，**不支持传统 GPON**；GPON 线路应选 TYFCA1（RTL9607DM）。
- 严禁 FPGA/ASIC、2.5G/4GE 变体混刷。
- 擦写 `parameter tags` / `wlan` / `usercfg` 等身份校准分区 = 光与无线校准丢失；刷机前必须备份全分区。
