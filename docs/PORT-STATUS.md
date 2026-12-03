# 移植状态 — iOS 16.7.16 (20H392) / OnePlus 8 Pro IN2020

> 记录时间 2026-11-20。按官方文档 https://unixnu.com/zh/porting/ 的八个步骤推进，当前完成到第 4 步
> （解析并检查构建配置），第 5～7 步被四个硬门槛挡住。本文只记录实测事实与命令，不引用其他分支的产物。
>
> **2026-12-03 更新**：第 1～9 节是 11-20～11-23 的历史快照，已被后续真机进展覆盖。当前状态以
> [docs/PROGRESS-2026-12-03.md](PROGRESS-2026-12-03.md) 与第 10 节为准：内核已能启动、UFS
> 根卷/Data 已挂载、launchd/SpringBoard 进程已在运行，但尚未进入可见桌面。

## 1. 设备实测（fastboot）

| 项 | 值 | 来源 |
| --- | --- | --- |
| 序列号 | `fa8620b3` | `fastboot devices` |
| product / variant | `kona` / `SM8 UFS` | `fastboot getvar all` |
| 解锁 / 当前槽 | `unlocked:yes` / `a`，b 槽 unbootable | 同上 |
| 分区特征 | `op1`(0x12C00000)、`op2`(0x10000000)、`super`(0x380000000)、`userdata` f2fs | 同上 |
| 机型 | OnePlus 8 Pro（IN2020）：国内包 `IN2020domestic_11_13.1.0.185CN01` 与之匹配 | 本地原厂包 |

硬件参数取自原厂 `boot.img`/`dtbo.img`（`inputs/boot`、`inputs/dtbo`、`inputs/dts`）：
boot 头 v2（kernel 0x8000 / ramdisk 0x01000000 / tags 0x100，页 4096）；dtbo 19 个 overlay，
其中 5 个带 `s6sy791` 触控（变体 19065/19811/19805/20809…），面板为 1440×3168 DSC 命令屏。

## 2. 已完成的适配层

| 文件 | 内容 |
| --- | --- |
| `board.toml` | board/soc_source/kit/os_profile；组件 8 个；defconfig、DTS、firmware、bootimg、payload、package |
| `feeds.toml` + `local.toml` | SoC 固定到 `3481a8b`，本地用同级 `UniXNU-sm8250-common` 检出 |
| `configs/instantnoodlep_defconfig` | 首启配置：DT 平台 + ArmCpu + prelinked crypto；UFS/GPU 关闭并写明原因 |
| `dts/instantnoodlep.dts` | 包含 `sm8250.dtsi`；DRAM 0x80000000 + 8 GiB；UFS/PHY 显式 disabled |
| `patches/xnu/series` | 空，注释说明设备层暂无补丁 |
| `porting.toml` | 13 个区域，`porting-record.py check` 通过 |
| `profiles/os/ios-16.7.16-20H392/` | 本机实测常量（见下） |

### OS profile 实测（本机从 IPSW 直接测量）

| 项 | 值 | 方法 |
| --- | --- | --- |
| 镜像 | `iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw`（6,171,035,648 B） | 本地文件 |
| 身份 | 16.7.16 / 20H392 / `d221ap` / ApBoardID 0x0E / ApChipID 0x8015 | BuildManifest.plist |
| kernelcache 成员 sha256 | `2d6a13d040aaf87c…` | zip 成员 |
| arm64 切片 sha256 / 大小 | `2ec297bac95bcba0…` / 50,937,856 B | IMG4→IM4P(krnl)→LZFSE→fat 切片 |
| 内核版本串 | `xnu-8796.142.1.703.8~1/RELEASE_ARM64_T8015`，Darwin 22.6.0 | 同上 |
| 源码基线 | `xnu-8796.141.3` = `1b191cb5…` | GitHub API 解引用 tag |
| prelink roots | 31 个 kext 全部在切片中命中 | 逐标识串检索 |
| StaticTrustCache | `63e01c03b31e1532…` | zip 成员 |

## 3. 四个硬门槛（按优先级）

1. **xnu-8796 补丁系列**：`profiles/arch/arm64/patches/xnu/series` 的 56 个补丁全部针对
   `xnu-10063`（iPadOS 17）。对 8796 直接 `git apply` 会在第一批 hunk 失败。需要逐条回植，
   产出本 profile 的 `patches/xnu/series`。
2. **kona UFS 存储组件**：`components.toml` 只有 `ShengUfs`（SM8750 范围），
   `UniXNU-sm8250-common` 的 `kits/` 为空。没有存储驱动 → 根卷/Data 卷无法挂载 → launchd 起不来。
   必须先写 kona UFS 组件（参照 UFS 指南），否则只能停在 RamBlock 首启。
3. **Mu-Silicium 固件包**：上游没有 `uefi-instantnoodlep`。`board.toml [firmware]` 的
   dsc/fd 路径是待建占位；固件需要 display/UFS/USB 的 UEFI 驱动，否则连菜单都进不去。
4. **构建主机**：内核步骤官方只支持 macOS/Linux（Windows 无法执行）。Data 种子需要 macOS
   `hdiutil`。可选路径：Linux 主机 + `scripts/linux/setup-toolchain.py`，或 fork 后跑
   `.github/workflows/package.yml` 的 macOS runner。

## 4. 复现命令

```sh
cd UniXNU
./unixnu defconfig instantnoodlep_defconfig -D ../UniXNU-instantnoodlep
./unixnu status --json -D ../UniXNU-instantnoodlep     # 已通过
./unixnu tree -D ../UniXNU-instantnoodlep              # 需要先 fetch 源码
python3 scripts/porting-record.py check --device ../UniXNU-instantnoodlep   # 13 areas
```

## 5. 仍待测量

- `[root] os_volume_uuid`：20H392 的 OS 盘是 UDIF 容器，需先走 chunk 还原再读 APFS
  `nx_superblock` 的卷 UUID（当前 `REQUIRED_OS_VOLUME_UUID`）。
- `[kernel.prelink] early_security_init`：需要在本 kernelcache 里测未滑动 AMFI 地址；
  未测前 emit_prelink 跳过该钩子。
- DRAM：2026-11-23 Android root 已确认 8 GiB 地址 span 和三段 live FDT bank；4 GiB DarwinBoot 窗口请求与 EFI 实际分配地址仍待临时启动验证（见第 9 节）。
- `[ipsw.sha256]` 里两个 `.dmg` 与 DeviceTree 成员的 pin。

## 6. 2026-11-20 第二段：D → C

**D（Linux 构建主机）**
- WSL Ubuntu 22.04：`scripts/linux/setup-toolchain.py` 安装完成（host LLVM 14 + cctools ld64 + iig，
  lzfse 在 `/opt/unixnu-linux/bin`）；`python3.12` 已装（unixnu 要求 ≥3.11）。
- `unixnu fetch` 完成，源码固定写入 `unixnu.lock`；输出树在 `/root/uxout`（ext4，避免 DrvFs 拖慢编译）。
- `unixnu tree` 组装成功：`/root/uxout/instantnoodlep/ios-16.7.16-20H392/instantnoodlep/tree`。
- 内核构建已在 Linux 主机上发起，预计停在 8796 补丁应用（见门槛 1）。

**C（固件）**
- 结论：没有可直接用的 IN2020 Mu-Silicium 底座。
  - `kebab`（8T，SM8250）按你的判断弃用，且它的内存图和 FD 窗口与本板不同。
  - 社区 `musabcel/edk2-instantnoodlep`（F11）确实按 IN2020 命名，但：FDF 写 `0xD0000000/0x200000`，
    而 Mu-Silicium kona 窗口是 `0x9FC00000/0x300000`；帧缓冲写 1080x2400（8 Pro 实为 1440x3168）；
    自带的 `instantnoodlep.dtb` 是 `kona MTP dvt/mp 19811` 参考树，不是 OnePlus 树。
- 已建 `src/uefi-instantnoodlep`（overlay 结构 + DSC + Resources 配置 + sync 脚本 + FACTS 文档），
  三个未知量列在 `docs/FACTS.md`：FD 载入窗口、面板时序/DSC、固件 DTB。

**已完成（2026-11-23）**：手机恢复 Android 并取得 ADB root；已采集 live `/proc/device-tree`、
`/proc/iomem`、SoC/UFS/CPU 与 reserved-memory 证据，见第 9 节及
`docs/evidence/2026-11-23-android-root-inventory.md`。固件内 EFI ConventionalMemory 的真实窗口仍未采集；
4 GiB 配置只是首启请求，不能视为已验证。

## 7. 2026-11-20 第三段：原厂固件包 + C 落地

**从 `D:\新建文件夹` 取数据（只拿不参考）**：拿到本机验证过的固件包与原厂设备树，C 的三个未知量全部解出：
- **FD 窗口 = 0x9F000000**（固件 config + MemoryMapLib 一致；`uefi_sec.mbn` 亦引用此址）。
  XBL 自身的 0xD0000000 是 DDR 区，正是社区 F11 误用的地址——弃用 F11/kebab 有据。
- **面板 = 1440×3168 @60/120Hz**（DSC FB PCD + 固件 DTB `panel-width 0x5a0 / height 0xc60`）。
- **固件 DTB = 真机 OnePlus 19805 树**（939,951 B，sha256 `f7fa0c06…`），非 F11 的参考 MTP 树。
- 完整 reserved-memory 与原厂 base DT 一致；94 个 IN2020 专用 XBL DXE 驱动已取用。
- 唯一构建期核对：验证 boot-menu 的 FD 二进制是 4 MiB，源 config/内存图是 3 MiB 自洽布局
  （栈 0x9F3F0000 与 3 MiB 不重叠）。先按 3 MiB 编，FV 放不下再升 4 MiB 并把栈移到 ≥0x9F400000。

**从原厂包 `..._解包` 取用**（inputs/stock）：abl.elf、xbl_ddr5/xbl_config、uefi_sec.mbn、devcfg.mbn、
gpt_main0.bin、splash.img、BTFM.bin。GPT 给出 **userdata first_lba 4133800**（末分区自动扩展），
结合 fastboot 尺寸 0x1928453000 算得 last_lba 30513146，已填入 board.toml [userdata]。
super.img（8 GiB）含 vendor 的 a650/s6sy791/UFS 固件，留待存储/GPU/输入适配时 lpunpack 提取。

**C 进展**：overlay 已合并进 Mu-Silicium 底座（/root/mu-silicium），board.toml [firmware]
packages/submodules/patches 补全（MuPatches 4 个，AsmMacroLib 已上游化），[bootimg.image] 对齐
验证值（base 0 / page 4096 / tags 0x100）。固件构建已发起（初始化 Mu 子模块中）。

## 8. 2026-11-23 当前设备状态

- 设备现已进入 Android 13（`IN2020_13.1.0.185(CN01)`），ADB root 已通过 `/debug_ramdisk/su` 验证。
- UniXNU 的 `unique_chip_id` 是生成 `IOPlatformUUID` 的非零 u64 **软件身份种子**，不是 SoC serial 或 fastboot serial；应在主机生成并在忽略的本地构建配置中稳定保存。详见官方 [设备树指南](https://unixnu.com/zh/porting/device-tree) 和 UniXNU `docs/devices/nuwa.md`。
- 本次从 `/sys/devices/soc0/serial_number` 读取的硬件 serial 不作为 seed，也不写入仓库；此前记录的 fastboot slot 状态只作为历史快照。
- 实测明细见 `docs/evidence/2026-11-23-android-root-inventory.md`。新的非零 64 位软件身份 seed 已生成并保存在会话私有文件 `files/platform-seed.local.toml`，未写入设备仓库；构建前应复制到忽略的 `unixnu.local.toml` 并长期复用。板级现在请求 4 GiB 连续 DarwinBoot 窗口，首个临时启动必须核对 EFI 的实际 `PhysicalBase/MemorySize` 后再继续。
- 菜单镜像：用户已删除此前验证过的镜像和旧 UEFI 源码，手机保持 Android，本轮未重启或 fastboot。官方 Mu-Silicium 基座已重建工作树；stock boot DTB 已恢复，但最终 4 MiB stack 与 EFI Free/Reserved descriptors 尚需从原厂 XBL/UEFI 输入和实测数据推导。当前 WSL 启动仍报 VHDX sharing violation，且 Windows 缺 Python/clang/make；证据和构建环境就绪前不生成/启动候选镜像。
- stock boot DTB 已从原厂 `boot.img` 提取并核验：11,028,247 B，文件偏移 `0x02C78000`，SHA-256 `0575e440d24fb55cbb4d6bf0099fe923e9bfddec528c4655e38f5d8691e60552`；仅保存在 Mu-Silicium 工作树的忽略路径。它不是 939,951 B 的 UEFI FDT；后者和此前的精确 IN2020 Free/Reserved descriptors、最终 stack 仍未找回。详见 `docs/evidence/2026-11-23-stock-boot-dtb.md`。

## 9. 2026-11-23 Android root 实测

- 设备识别：IN2020 / OnePlus8Pro，SoC `kona` / SM8250，SoC ID 356（0x164），revision 2.1；QCOM FDT board tuple 为 `0x10008/0`。Android FDT 根 model 为 `Qualcomm Technologies, Inc. kona MTP 19811`。
- CPU：`cpu@0` 至 `cpu@700` 共 8 核，Linux `present` 和 `online` 均为 `0-7`。
- 内存：`MemTotal=7,708,100 kB`。live FDT 的三段 DRAM 为 `0x80000000+0x3bb00000`、`0xc0000000+0xc0000000`、`0x180000000+0x100000000`，中间有 69 MiB 空洞。ADT 仍按生成器要求描述 8 GiB 地址 span；XNU 的受管物理范围由 DarwinBoot `boot_args` 给出。板级现在请求 4 GiB 连续窗口 `owned_memory_size=0x100000000`，依据 Android 将 `0x100000000-0x1ffffffff` 标为连续 System RAM。实际 EFI ConventionalMemory 尚未观测，首个临时启动必须确认分配地址和大小；8796 多段 exclusion 路径未启用。
- UFS：live FDT 兼容项为 `qcom,ufshc`，寄存器 `0x1d84000/0x3000`、ICE `0x1d90000/0x8000`，SPI `0x109`；PHY `qcom,ufs-phy-qmp-v4` 位于 `0x1d87000/0xe00`；apps-SMMU 为 `0x15000000/0x100000`，TCU `0x15182000/0x20`。UFS 节点没有 `iommus` 属性，和已有 stock DT 记录相符。
- 厂商 reserved-memory 的实时 `reg` 列表与命令记录在上述证据文件中；首次 DarwinBoot/XNU 内存交接和实际 UFS DMA/块读仍未验证。

## 10. 2026-12-03 当前状态（摘要）

完整说明与证据索引见 [docs/PROGRESS-2026-12-03.md](PROGRESS-2026-12-03.md)。

| 层 | 状态 | 备注 |
| --- | --- | --- |
| 固件 | 可用 | BootShim + Mu，FD 0x9E400000 / 4 MiB，header v2，stock DTB 0x1f00000 |
| 内核 | 可启动 | 实际产物为 Darwin 23.6.0 / XNU 10063.141.1（混合体，非仓库锁定的 8796） |
| 存储 | 8 GiB 到 SpringBoard；3 GiB 未定 | OS `DADD93F8-…`、SystemCryptex `96096B28-…`、Data `4B55ED11-…` 挂载；3 GiB adopt 在 Data 挂载后约 2 分钟丢 CDC 端口、回 fastboot（见证据归档） |
| 显示 | 部分 | legacy CPU blit 出 Apple logo；单帧、无 present/retire，console 会覆盖 |
| 输入 | 未通 | s6sy791 初始化正常，但 0 个手指坐标 |
| GPU | 未通（槽位已解） | 五槽布局消除 NoSpace（slot4 成功给 backboardd）；`IOAcceleratorFamily2` 未加载（`0xdc00800a`），Metal 仍无设备 |
| 桌面 | 未达 | launchd early boot 完成、SpringBoard 进程在，但无可见 UI；LS/lsd 待持续观测 |

当前主要缺口：`IOAcceleratorFamily2`/`IOAccelerator` 类缺失、LaunchServices/lsd、显示 present/retire、触摸事件读取，
以及实际构建树（225 个未提交文件）仍未入库。`porting.toml` 已在 `5ffe473` 中按本节校正
（cpu/memory 保持 planned；firmware/storage/packaging 按实测更新），本表为摘要，细节以记录为准。
