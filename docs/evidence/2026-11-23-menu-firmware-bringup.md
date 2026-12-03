# IN2020 menu firmware bring-up — 2026-11-23

Scope: the UEFI firmware layer (`uefi-<device>` in the UniXNU driver guide), not
the XNU kernel driver port. All values come from this unit's own stock firmware.

## Inputs

| Input | Path / value |
| --- | --- |
| Stock XBL | factory unpack `xbl_ddr5.elf`, 4,008,600 B |
| Stock UEFI FV | LOAD segment at 0x9FC00000, 3 MiB, FFS3 |
| Inner driver FV | 7,430,144 B, LZMA GUID 1D301FE9-BE79-4353-91C2-D23BC959AE0C |
| Vendor config | `uefiplat.cfg`, FILE FREEFORM DDE58710-41CD-4306-DBFB-3FA90BB1D2DD, 8,935 B |
| Stock boot DTB | 11,028,247 B, sha256 0575e440…60552 (v2 dtb field at 0x1F00000) |
| Mu-Silicium | cc64daf0, worktree branch zhangp996-in2020-uefi-menu-adaptation |

## Commands

```sh
python3 build_uefi.py -d instantnoodlep -r DEBUG -c
fastboot boot Mu-instantnoodlep.img
```

Outputs: `Build/instantnoodlepPkg/DEBUG_CLANGPDB/FV/SILICIUM_UEFI.fd` (4 MiB,
FD base 0x9E400000), `Mu-instantnoodlep.img` (15,237,120 B).

## Results (device observation)

| Build | Composition | Last confirmed stage |
| --- | --- | --- |
| pure Mu/EDK2 | 23 source modules + UiApp, no vendor driver | Project Silicium splash, BDS reached, "Failed to Find an Operating System!", power-off |
| pure + UFS/Sdcc | + UFSDxe, SdccDxe | same no-OS screen; UFS not enumerated |
| 47 vendor drivers | mixed | ASSERT at source ResetSystemRuntimeDxe (Not Found) |
| + platform services | Clock/SPMI/PMIC/RPMh/… | ASSERT at ULogDxe (Not Found) |
| 19 minimal chain, no ULog | UFS path | ASSERT at NpaDxe / DALModEm.c:115 (Not Found) |
| 60 vendor drivers | full set | ASSERT at TzDxe (Device Error) |
| + uefiplat.cfg FFS | config present | still ASSERT (not yet retested after the IN2020 ConfigurationMapLib rewrite) |

Extracted assets: 91 IN2020 DXE drivers in `Binaries/instantnoodlep`, IN2020
`MemoryMapLib` (vendor [MemoryMap] rows, FD 0x9E400000/4 MiB, heap
0x98900000/51 MiB, stack 0x9F700000/256 KiB), IN2020 `ConfigurationMapLib`
(32 values from uefiplat.cfg [ConfigParameters]).

## Unresolved inputs

1. Vendor DAL/NPA initialisation fails with EFI_NOT_FOUND although uefiplat.cfg
   is now carried in the FV; the retest with the IN2020 ConfigurationMapLib is
   pending.
2. No boot option exists, so BDS does not enter a menu.
3. TrustZone (TzDxe) returns EFI_DEVICE_ERROR under this firmware.
4. The stock UEFI FD slot test (0x9FC00000/3 MiB) was not completed.

## Next measurement

Rebuild and boot the uefiplat.cfg + IN2020 ConfigurationMapLib image, capture the
last driver line, then either fix the remaining vendor driver or fall back to a
storage-independent boot option.
