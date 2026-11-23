# Android root hardware inventory — 2026-11-23

Device: OnePlus 8 Pro IN2020, Android 13 build `IN2020_13.1.0.185(CN01)`.
ADB root was verified with `/debug_ramdisk/su -c id`. Commands below were read-only.
The hardware serial value was read for investigation but is intentionally omitted and
must not be used as `UNIXNU_UNIQUE_CHIP_ID`.

## Identity and CPU

| Input | Observation |
| --- | --- |
| `ro.product.model` / `ro.product.device` | `IN2020` / `OnePlus8Pro` |
| `ro.board.platform` | `kona` |
| `/sys/devices/soc0/soc_id` | `356` (`0x164`) |
| `/sys/devices/soc0/machine` / `revision` | `SM8250` / `2.1` |
| `/proc/device-tree/model` | `Qualcomm Technologies, Inc. kona MTP 19811` |
| `/proc/device-tree/qcom,msm-id` | cells `0x164`, `0x00020001` |
| `/proc/device-tree/qcom,board-id` | cells `0x00010008`, `0` |
| CPU topology | `cpu@0` through `cpu@700`; Linux present and online are both `0-7` |

The value in `/sys/devices/soc0/serial_number` is a hardware serial, not the software
identity seed required by the ADT generator. The official generator uses a stable,
nonzero u64 seed with `chip-id` to derive `IOPlatformUUID`; create it on the host and
preserve it in ignored local build configuration. A new nonzero 64-bit seed was generated
with the host cryptographic RNG and stored in the private session artifact
`files/platform-seed.local.toml`; its raw value is intentionally not recorded in this
repository.

## DRAM and reserved memory

`/proc/meminfo` reports `MemTotal: 7,708,100 kB`. The live FDT memory `reg` property,
decoded as address/size pairs, is:

| Base | Size |
| --- | --- |
| `0x0000000080000000` | `0x000000003bb00000` |
| `0x00000000c0000000` | `0x00000000c0000000` |
| `0x0000000180000000` | `0x0000000100000000` |

These banks have a 69 MiB gap at `0xbbb00000-0xbfffffff`. The device DTS currently
declares one `0x80000000+0x200000000` span because UniXNU's ADT generator currently
requires exactly one contiguous memory range and checks `payload.dram_size` against it.
`/proc/iomem` shows `0x100000000-0x1ffffffff` as one System RAM range, without a nested
reservation. The board therefore requests a 4 GiB contiguous DarwinBoot window via
`owned_memory_size = "0x100000000"`. DarwinBoot passes its chosen `PhysicalBase` and
`MemorySize` to XNU in `boot_args`; the ADT's `dram-base`/`dram-size` is not that owned
window. This avoids needing the multi-range exclusion property for the proposed window,
but the real EFI memory map may reserve part of it and has not yet been observed.
The selected xnu-8796 series does not include the matching multi-range exclusion patch;
do not use that mode without a matching XNU reader.

Live `/proc/device-tree/reserved-memory/*/reg` ranges:

| Node | Base + size |
| --- | --- |
| `cdsp_secure_heap@94100000` | `0x94100000+0x04600000` |
| `cont_splash_region@9c000000` | `0x9c000000+0x02300000` |
| `dfps_data_region@9e300000` | `0x9e300000+0x00100000` |
| `disp_rdump_region@9c000000` | `0x9c000000+0x00080000` |
| `hyp_region@80000000` | `0x80000000+0x00600000` |
| `kboot_uboot_logmem@0x9FE00000` | `0x9fe00000+0x00200000` |
| `pil_adsp_region@91b00000` | `0x91b00000+0x02500000` |
| `pil_camera_region@8dc00000` | `0x8dc00000+0x00500000` |
| `pil_cdsp_region@8f200000` | `0x8f200000+0x01400000` |
| `pil_cvp_region@8ed00000` | `0x8ed00000+0x00500000` |
| `pil_gpu_region@8e21a000` | `0x8e21a000+0x00002000` |
| `pil_ipa_fw_region@8e200000` | `0x8e200000+0x00010000` |
| `pil_ipa_gsi_region@8e210000` | `0x8e210000+0x0000a000` |
| `pil_npu_region@8e300000` | `0x8e300000+0x00500000` |
| `pil_slpi_region@90600000` | `0x90600000+0x01500000` |
| `pil_spss_region@94000000` | `0x94000000+0x00100000` |
| `pil_video_region@8e800000` | `0x8e800000+0x00500000` |
| `pil_wlan_fw_region@8e100000` | `0x8e100000+0x00100000` |
| `ramoops@0xB0000000` | `0xb0000000+0x00400000` |
| `removed_region@80b00000` | `0x80b00000+0x0cd00000` |
| `reserved-memory@80860000` | `0x80860000+0x00020000` |
| `smem_region@80900000` | `0x80900000+0x00200000` |
| `xbl_aop_region@80700000` | `0x80700000+0x00160000` |

## UFS, PHY, and SMMU

| Node/input | Observation |
| --- | --- |
| `ufshc@1d84000` compatible | `qcom,ufshc` |
| UFS controller / ICE | `0x1d84000/0x3000`; `0x1d90000/0x8000` |
| UFS interrupt | SPI `0x109` (265), flags `0x4` |
| UFS `iommus` property | Absent in live FDT |
| `ufsphy_mem@1d87000` | compatible `qcom,ufs-phy-qmp-v4`; `0x1d87000/0xe00` |
| `apps-smmu@15000000` | `0x15000000/0x100000`; TCU `0x15182000/0x20` |

These values corroborate the existing stock-DT inventory. Controller access, DMA
ownership, command completion, known-block reads, and XNU memory handoff remain
unverified on this UniXNU build.

## Read-only commands

```sh
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.board.platform
adb shell cat /sys/devices/soc0/soc_id
adb shell cat /sys/devices/soc0/machine
adb shell cat /sys/devices/soc0/revision
adb shell cat /sys/devices/system/cpu/present
adb shell cat /sys/devices/system/cpu/online
adb shell su -c cat /proc/device-tree/model
adb shell su -c od -An -tx1 /proc/device-tree/memory/reg
adb shell su -c cat /proc/iomem
adb shell su -c ls /proc/device-tree/reserved-memory
```
