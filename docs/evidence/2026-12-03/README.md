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
- `seed3g-20h392-report.md`：3 GiB seed 的接入与逐文件复验报告。种子 UUID 绑定是
  通过显式改 `.config` 完成的（APFS 种子残留上一代卷超级块）。
- `slot-attrib-report.md`：SLOT 探针的字段定义、判读规则和构建复现说明。
- `vulkan-nodevice-evidence.md`：Vk `-3` → 物理设备枚举 → 4 个 KMD 客户端槽耗尽的证据链。
- `desktop-ls-audit.md`：LaunchServices/lsd 审计与同机 iPadOS 17 桌面阳性对照。

## 边界

- 这些是 UART/USB 串口与离线分析的原始输出，保留原格式（包括厂商字符串和本机路径）。
- 平台种子只出现在 seed3g 报告的命令行里，已脱敏；日志和其余报告未发现种子、序列号或
  凭据。任何后续复制都应保持同样的脱敏规则。
- 归档不代表这些镜像或结论可复现：构建树（`/root/work/device` 的 225 个未提交文件）、
  镜像和 IPSW 仍不在仓库内。
