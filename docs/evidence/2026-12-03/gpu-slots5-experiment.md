# A650 五槽变体 — 2026-12-03 12:25

## 输入

| 项 | 值 |
| --- | --- |
| 镜像 | `in2020-out/Mu-gpu-slots5.img`（216,559,616 B，12:25:33） |
| 镜像 sha256 | `9323d0b96fe0e72fccddb1967ec5207a32eb5ba7b85b1bb0bba0b708075d8d20` |
| 内核 | `kernel-slot.macho` sha256 `1a08148c…`（slot 探针 + 五槽布局） |
| 基线 | `in2020-out/Mu-migration20h392.img`（8 GiB seed，`57de644b…`） |
| 串口日志 | `livecap530-gpu-slots5.log`（153,270 B，sha256 `9a2718a9…`） |
| 采集器输出 | `gpu-slots5-capture.out`（5,800 B，sha256 `aec6a7a1…`） |
| manifest | `gpu-slots5-manifest.json`（sha256 `974e8375…`） |

构建输入与基线完全相同（595 B args、8 GiB seed、trust cache、GPU addon、firmware），
唯一功能差异在 A650 kit 的 `NativeAdrenoPublish.cpp`：

- `NativeAdrenoMaxClients` 4 → 5；
- slot0 从 1 GiB 缩到其测量峰值 934 MiB（`0x3A700000`）；
- 新增第五窗口 89 MiB（`0x5A700000+0x05900000`，止于 `0x60000000`）；
- 保留 SLOT 只读探针行。

## 实测

1. **五槽分配成功**：
   `SLOTASSIGN name=backboardd ... slot=4 va=5a700000+5900000 pid=56 conn=10`
   （以及 conn=11）；内核自检也可用 slot4。没有出现 `SLOTFAIL`/`e00002db`（NoSpace）。
   也就是说，原来的“4 槽占满 → 枚举开连接失败”不再发生。
2. **失败前移到 Metal 注册**：
   ```
   Can't load kext com.apple.iokit.IOAcceleratorFamily2 - requests to user space are disabled.
   GPU61 METAL family2 loaded=0 load=0xdc00800a IOAccelerator=0
   GPU59 METAL accelerator=0xfffffff3335a1980 inPlane=1 plugin=NativeAdrenoMetal registered=0
   GPU60 METAL early register rc=e00002d5
   ```
   这次日志里**没有** `PUB no device: Vulkan(-3)`；插件没有走到 Vulkan 枚举，先卡在
   `IOAccelerator` 类/`IOAcceleratorFamily2` 的缺失上。`e00002d5` 是 `kIOReturnBusy`，
   与既有 notes 中“mode12 已注册后再调一次”的正常结果一致，不是新的错误。
3. **用户态/显示**：launchd、SpringBoard、lsd 仍运行，GOP `V276 presented=1` 出现 2 帧；
   `CommCenter` 反复崩溃（`Too many corpses being created`）；179 s 时 BootProgress 打印
   `LIVE: DEADLINE EXCEEDED`，约 201 s 后 CDC 端口消失。OS 页面标题仍是
   “no automatic reboot”，所以这次仍不能仅凭串口断定是 reset。

## 结论

- 五槽布局确实解决了加速器连接槽耗尽；slot0 缩到 934 MiB 没有让 backboardd 的
  render server 挂载失败（它成功拿到 `0x20000000+0x3a700000`）。
- 但 `IOAcceleratorFamily2` **不是**插件路径的 blocker。补充检查：OS raw、SystemOS
  cryptex raw 和 donor kernelcache 中该 bundle id 都是 **0 次**；`addon-line/REPORT.md`
  的 [F] 结论是插件消费预链接的 `IOAcceleratorES`，family2 只影响未使用的
  `IOAccelerator` 基类，不阻断插件发现。
- 真正的 discovery 门是 **IOGPU type-1 user client**：Metal 通过 type-1 打开取
  accelerator port；我们的 type-1 是 handoff-only（`NativeAdrenoPublish.cpp:730+`），
  不实现 `IOGPUDeviceUserClient`/API property/port，所以 Metal 拿不到 port，也不会去
  读 `MetalPluginName`，插件 bundle 不会被发现。
- 五槽布局保留为后续对比基线；它不是桌面修复本身。

## 下一步

1. 先在 `NativeAdrenoProbeDaemon.cpp`（`adrenoprobed`）打印
   `class_getInstanceSize(objc_getClass("_MTLDevice"))`，确认 536 门是否必然失败；
2. 若 `_MTLDevice == 536`，再实现 type-1 的 IOGPU port/API-property 路径；否则补内核也白补；
3. 保持 8 GiB seed、595 B args 和五槽布局不变，每次只动一条路线。
