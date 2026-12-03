# 2026-12-03 显示 / GPU / 输入 / UFS 官方指南审计与 P0 配置修复

审计依据：

- [显示与亮度](https://unixnu.com/zh/porting/display)
- [GPU 与 Metal](https://unixnu.com/zh/porting/gpu)
- [触控、按键与键盘](https://unixnu.com/zh/porting/input)
- [UFS 存储](https://unixnu.com/zh/porting/ufs)

结论：**UFS 的结构基本按指南落地；display / GPU / input 不在指南支持的参考路径上，且实际在跑的代码主要位于仓库外。** 本轮完成的是仓库配置层修复：把真机启动参数、显示归档、固件输入和记录对齐；显示合同、背光服务、S6SY791 驱动/DTS、A650 后端和 UFS 持久化/性能仍是 P0 代码或数据工作。

## 1. 已完成的 P0 仓库配置修复

| 文件 | 修复 |
| --- | --- |
| `board.toml` | `[payload] kernel_args` 从 3 个（`-v serial=3 native-ufs-root=1`）改为真机实际使用的 **36 个 / 595 B** 参数，覆盖 UFS、legacy display、backlight、GPU addon、touch HID、vroot 和诊断开关。 |
| `board.toml` | `[kernel] archives` 补上 `"component:GopFramebuffer"`。此前 `[components]` 选中了 `GopFramebuffer`，但归档列表没有它，clean build 实际不会链接该组件。 |
| `proprietary-files.txt` | 把 “Still to extract … (unmeasured)” 注释改为显式 `REQUIRED_` 输入：`a650_zap.elf`、`a650_sqe.fw`、`a650_gmu.bin`、`s6sy791.fw`、`ufs_phy.bin`、`ice.bin`，来源 `super.img:vendor_a`；SHA-256 仍为 `REQUIRED_SHA256`。 |
| `porting.toml` | 在 configuration / display / gpu / input / storage / packaging / diagnostics / firmware 八个区域补充本轮 findings/limits，明确“仓库已配置什么、哪些仍是外部实验”。 |
| `docs/AUDIT-2026-12-03-display-gpu-input-ufs.md` | 本审计记录。 |

验证：

- `unixnu status --json` 能解析更新后的 board，patch order 包含 `patches/xnu/20h392-io-object-get-class-null.patch`；
- `porting-record.py check` 13 个区域通过，`--base bdb9d60` 通过；
- `board.toml` 的参数长度 595 B，低于 payload 的 1000 B 预算。

## 2. 仍是 P0、本轮未修的部分

### Display

- 工作镜像是外部 `NativeLegacyDisplay20h392` overlay：固定 20H392 request/IOSurface 偏移 + CPU memcpy，单帧、无 present/retire，console 仍写 framebuffer。
- 指南要求 `NativeGOPWire` / `NGPPresent` / `NGPSwap.sequence` / `NGPComplete`，并在 swap 完成前保留 source/IOSurface；当前实现没有这条合同。
- 背光服务未发布：日志为 `GPU66 BISECT board-backlight publication disabled`；`AppleARMBacklight` 不在 `[components]`，也不在 `[kernel] archives`。
- GOP 模式 1080x2376 / rowBytes 4320 与面板 1440x3168 不一致；面板 timing 尚未写进 `dts/instantnoodlep.dts`。

### GPU

- 指南目标是 **Adreno740 / A740**；本板是 **A650**。指南明确其他代际需要实现对应内核后端和编译器支持。
- 实际 A650 后端在外部 `kits/a650-reference`，不是 catalog 组件；`[components]` / `[kernel] archives` 无 GPU 项。
- A650 固件 ZAP/SQE/GMU 仍只有 `REQUIRED_SHA256`，未从 `super.img:vendor_a` 提取和测量。
- 5 槽/1 GiB/170 MiB 窗口布局是本地实验；Metal 发现仍失败（`PUB no device`）。
- iOS 16.7.16 的 addon target 不在 GPU 指南的 iOS 17/27 路径内；LLM-Docs / 双 PR 流程也未做。

补充：GPU addon CI `47049866936`（`gpu-mtldevice-probe`，插件 `PROBE _MTLDevice` 日志）已成功（34m10s），artifact 仍未合并 trust、重打 payload 和上机验证。

### Input

- 指南的参考路径是 Novatek + `QcomGeniSpi`(SPI) + `ShengHidInput`；本板是 **S6SY791 over I2C**，外部 `Sm8250TouchS6sy791` 驱动，仓库内没有 input/HID 组件或归档。
- 原始 live FDT 节点是 `s6sy791_19811@48`，父节点 **`i2c@a94000`**（不是早期笔记里的 i2c-2/0x884000），`sec-s6sy791`，reset gpio38，irq gpio39，17x38，1440x3168。
- `sm8250.dtsi` 没有该 QUP 父节点，因此本轮没有把节点硬塞进 `dts/instantnoodlep.dts`；需要先补 QUPv3 父节点/clock/pinctrl。
- 触摸能初始化，但 `0 finger positions` / `event could not be read`，HID 只发布 report 3，没有坐标；`s6sy791.fw` 仍是 `REQUIRED_`。

### UFS

- 结构对齐：`ShengUfs`/`NativeUfs`、`component:ShengUfs` 归档、`&ufs`/`&ufsphy`、Kona 常量、20H392 存储 ABI 审计。
- 未闭合：重启持久化、与 Linux `ufshcd-qcom` 的性能对比、`native-ufs-wait=1`/`native-ufs-spin-us` 性能路径。
- 已刷镜像的 `SHNGROOT` 是 **v2、4 窗口**（OS/SystemOS + OS.vroot/SystemOS.vroot），属于 verified-root 设备扩展，文档的 userdata 布局仍是 v1；需要在记录/上游文档中注明。

## 3. 这与“仓库完整性”的关系

`board.toml` 现在携带真机 args 和 `GopFramebuffer` 归档，`proprietary-files.txt` 也把固件列为必需输入，但以下内容仍在仓库外：

- `NativeLegacyDisplay20h392.cpp`、`NativeGOPresenter` 的 legacy overlay；
- `Sm8250TouchS6sy791.cpp`、`HIDTOUCH`；
- `kits/a650-reference` 与 Metal/Turnip addon；
- 平台 seed 和 vendor 固件本体（按设计不提交）。

因此干净的 `scripts/package.sh` 构建仍**不能**完整复现当前工作镜像；这是已知的 P0 仓库边界，已写入 `porting.toml` 的 display / gpu / input / packaging limits，而不是继续用 u2 脚本充当仓库。

## 4. P0 进展 2026-12-03 15:13

- **背光已重新发布**：`u2/gpu-probe/build.sh` 从 `bisect-backlight/NativeLegacyDisplay.cpp` 切到完整 `overlay/NativeLegacyDisplay.cpp`；两者只差一行（`native_legacy_backlight_publish()` vs `GPU66 BISECT ...`）。
- 新镜像 `Mu-gpu-probe-backlight.img`（kernel `fe96cc76`，image `A8110F9F`）启动：`BACKLIGHT: service started level=399 min=0 max=4095 conformance=1 control=1`、`BACKLIGHT: publish parent=IOResources init=1 attach=1 start=1`，无 `GPU66 BISECT`；SpringBoard 与 `Early boot complete` 正常，XNU 仍是 null-check 内核。
- `GOP20: VS heartbeat ... sends=0 head=0`：显示后端没有被提交帧；剩余桌面卡点是 GPU/Metal（`PUB no device`），不是背光/swap。
- GPU addon CI `47049866936` 成功（34m10s），插件 `PROBE _MTLDevice` 产物已生成，尚未合并 trust / 重打 / 上机。
