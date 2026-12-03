# 2026-12-03 真机证据归档

本目录是 2026-12-03 12:03 从本机工作目录复制进仓库的原始证据与报告，用于让
[docs/PROGRESS-2026-12-03.md](../../PROGRESS-2026-12-03.md) 的结论可以被直接复核。
它们**不是**构建记录：构建树、镜像和平台种子仍在仓库外。

## 来源与哈希

复制自本机工作目录（`C:\Users\132\.copilot\repos\`），未做内容修改；唯一的例外是
`seed3g-20h392-report.md` 的平台种子已替换为 `<redacted-platform-seed>`。

| 归档文件 | 原路径 | 字节 | 原文件 SHA-256 |
| --- | --- | --- | --- |
| `livecap523-slot.log` | `livecap523-slot.log` | 161,952 | `3bb8821c4b782bf75d827f30a652a88574eb7acfbe39a248eceb5802bb2c3f48` |
| `livecap524-legacy.log` | `livecap524-legacy.log` | 147,068 | `465ce05f40a346bab4c3d4b1760457559068c014cdedfcdad5521d77cf6e5deb` |
| `livecap525-seed3g.log` | `livecap525-seed3g.log` | 22,591 | `f93ab523c79c5cb468cb5d6b6a8115b1873e3af29d8e4a2f32f4935a961531c7` |
| `livecap526-seed3g-plain.log` | `livecap526-seed3g-plain.log` | 25,106 | `79451d9fff6bcdace033d21d870c684a15144b8cec4ca9b7ced504d9b989d94b` |
| `livecap527-seed3g-adopt.log` | `livecap527-seed3g-adopt.log` | 24,005 | `0f6c1d2010c2a989b5e278db5a2d21ab4551e9ff99c96cfbadffe2d4092e91fc` |
| `seed3g-adopt-capture.out` | `u2/seed-adopt/capture.out` | 17,829 | `aeabd58b61a70cd4ccde61bdc4184d1b5dce6748793655230ccc731d005e8c2a` |
| `seed3g-adopt-failure.md` | 本目录新写（非复制） | — | — |
| `livecap528-8g-baseline.log` | `livecap528-8g-baseline.log` | 152,988 | `ce87dccdc0605c5af2ffbf469cdeb9ef234187ced0179ab7c388d94f01959e08` |
| `8g-baseline-capture.out` | `u2/baseline-8g/capture.out` | 6,083 | `8a285675705653041c2f9c326c30fdf69649b0a97db9e4adf95cfdb871f03dc8` |
| `livecap530-gpu-slots5.log` | `livecap530-gpu-slots5.log` | 153,270 | `9a2718a90380905719cc288870aa0be7d7d8f07a7db40613aa15626203dd0c3d` |
| `gpu-slots5-capture.out` | `u2/gpu-slots5/capture/capture.out` | 5,800 | `aec6a7a1cea0c320628d7e48346930a3951fdd3949e5bc5e4325f0d349edf878` |
| `gpu-slots5-manifest.json` | `u2/gpu-slots5/manifest.json` | 5,278 | `974e837541b68f48a28ca8407d2d708ae8f80ffc90dbb3e30f36e4500fe8aa62` |
| `gpu-slots5-experiment.md` | 本目录新写（非复制） | — | — |
| `gpu-slots5.patch` | 相对 `u2/slot-attrib/NativeAdrenoPublish.cpp` 的 diff | 1,436 | `12a3b8aa267ffc195ba7c405cbd9e15f1e0f482c57439808f39c4fa276eade3c` |
| `addon-line-report.md` | `/root/work/addon-line/REPORT.md` | 5,820 | `9b1241609d93bac0b94f59dc8af44a2f7dd867d95d33706b71b9e735b60c562f` |
| `seed3g-20h392-report.md` | `u2/seed3g-20h392/REPORT.md` | 15,694（原件） | `baa8e13d2702929fed69ea64f4bda2d5363f215aacbad1dcd3b21a17f3cf32b3` |
| `slot-attrib-report.md` | `u2/slot-attrib/REPORT.md` | 23,874 | `a5acdc19ea7b4175f8386037d1dc0ebec6776dfe76d3a4098f8672efa7d8eaa3` |
| `vulkan-nodevice-evidence.md` | `u2/vulkan-nodevice/EVIDENCE.md` | 9,550 | `45c20f2213bd3500af8c2a2f1d333d1c112a1377327640b66a2766636bce88e2` |
| `desktop-ls-audit.md` | `u2/desktop-start-audit/community-ls/AUDIT.md` | 4,333 | `a9a785d225b29f185be6cd214d67d3b7d9cd78fc3bbb1851c0700463dfc3305c` |

## 各文件说明

- `livecap523-slot.log`：加载 SLOT 探针的镜像启动日志。含 launchd / backboardd /
  SpringBoard / runningboardd / lsd 进程行、`GPU66 SLOTS`（backboardd 3 条 +
  mediaserverd 1 条，`free=0`）以及 `s6sy791` 初始化（1440×3168、17 TX、0 个手指坐标）。
- `livecap524-legacy.log`：legacy takeover 实验。含 launchd `Early boot complete`、
  一次内核 data abort（`pc 0xfffffff00746542c`）以及后续继续运行的 AKS 计数。
- `livecap525-seed3g.log`、`livecap526-seed3g-plain.log`：3 GiB seed 启动。含
  `NativeUfs` 发布 OS/SystemOS、`DADD93F8-…` / `96096B28-…` 挂载和 Data
  `4B55ED11-…` 的挂载；捕获窗口在 Data 挂载处结束，未覆盖到后续用户态日志。
- `livecap527-seed3g-adopt.log`、`seed3g-adopt-capture.out`：3 GiB adopt 镜像
  （`26bc1a08…`）的失败启动。Data 挂载后约 2 分 10 秒 CDC 端口消失，设备回到 fastboot；
  判读见 `seed3g-adopt-failure.md`。
- `livecap528-8g-baseline.log`、`8g-baseline-capture.out`：8 GiB 基线
  （`Mu-migration20h392.img`）的启动。到 launchd/SpringBoard、出 2–4 帧，GPU 仍报
  `PUB no device`（4 槽占满）；179 s 时 BootProgress 打印 DEADLINE EXCEEDED，随后 CDC 端口消失。
- `livecap530-gpu-slots5.log`、`gpu-slots5-capture.out`、`gpu-slots5-manifest.json`：
  A650 五槽布局实验（slot0 934 MiB + 89 MiB 第五窗口）。第五槽分配成功，失败前移到
  `IOAcceleratorFamily2` 未加载；判读见 `gpu-slots5-experiment.md`，源码差异见 `gpu-slots5.patch`。
- `seed3g-20h392-report.md`：3 GiB seed 的接入与逐文件复验报告。种子 UUID 绑定是
  通过显式改 `.config` 完成的（APFS 种子残留上一代卷超级块）。
- `slot-attrib-report.md`：SLOT 探针的字段定义、判读规则和构建复现说明。
- `vulkan-nodevice-evidence.md`：Vk `-3` → 物理设备枚举 → 4 个 KMD 客户端槽耗尽的证据链。
- `desktop-ls-audit.md`：LaunchServices/lsd 审计与同机 iPadOS 17 桌面阳性对照。

- `addon-line-report.md`：GPU addon 插件路径分析。结论 [F]：插件消费预链接的
  `IOAcceleratorES`，`IOAcceleratorFamily2` 不阻断发现；真正的门是 IOGPU type-1
  user client/accelerator port，下一步做 `_MTLDevice` 尺寸探针。

## 边界

- 这些是 UART/USB 串口与离线分析的原始输出，保留原格式（包括厂商字符串和本机路径）。
- 平台种子只出现在 seed3g 报告的命令行里，已脱敏；日志和其余报告未发现种子、序列号或
  凭据。任何后续复制都应保持同样的脱敏规则。
- 归档不代表这些镜像或结论可复现：构建树（`/root/work/device` 的 225 个未提交文件）、
  镜像和 IPSW 仍不在仓库内。
