# addon 线：插件为什么没进 backboardd

依据：`scripts/make-gpu-addon.py`、`bsd/kern/kern_exec.c`（tree）、`drivers/AdrenoMetal/NativeAdrenoMetalPlugin.mm`、
`drivers/Sm8250A650/Sm8250AliothMetal.cpp`、`kits/a650-reference/Adreno650/NativeAdrenoPublish.cpp`、REF §3.2。
**[F]** 事实（file:line / 二进制清单），**[I]** 推断。

## 1. addon 的 10 个文件与落地路径

[F] 打包（`make-gpu-addon.py`）：prefix 默认 `addons`（`:64-66`，"addons/ on iPadOS, below /private/var/ngpu"），
文件表在 `:94-117`。当前 `ci-trust-artifacts/gpuaddon.bin` 的 10 个成员：

| # | 归档内路径 | 目标路径（iPadOS） |
|---|---|---|
| 1 | `addons/NativeAdrenoMetal.bundle/Info.plist` | `/System/Library/Extensions/NativeAdrenoMetal.bundle/Info.plist` |
| 2 | `addons/NativeAdrenoMetal.bundle/NativeAdrenoMetal` | 同上目录（插件可执行） |
| 3 | `addons/NativeAdrenoMetal.bundle/_CodeSignature/CodeResources` | 同上 |
| 4 | `addons/NativeAdrenoMetal.bundle/gpu-build.json` | 同上 |
| 5 | `addons/NativeAdrenoMetal.bundle/libvulkan_freedreno.dylib` | 同上（Turnip） |
| 6 | `addons/NativeAdrenoMetal.publish` | `/System/Library/Extensions/NativeAdrenoMetal.publish` |
| 7 | `bin/adrenoprobed` | `/private/var/ngpu/bin/adrenoprobed`（安装根下） |
| 8 | `daemons/com.apple.bluetoothd.plist` | `/System/Library/LaunchDaemons/…` |
| 9 | `daemons/com.apple.iomfb_fdr_loader.plist` | 同上 |
| 10 | `daemons/org.blu-sharky.adrenoprobed.plist` | 同上 |

[F] 解包与挂载（`bsd/kern/kern_exec.c`）：
- `:7657` 仅 boot arg `gpu-addon=1` 时执行；payload 的 `/chosen/memory-map/GpuAddon`（`:7270` 注释）。
- `native_gpu_addon_install()` 把文件写到 **`/private/var/ngpu/…`**（`:7270-7275`，缺目录自动创建）。
- `native_gpu_addon_mount(… "/private/var/ngpu/addons" → "/System/Library/Extensions" …)`（`:7660-7662`），
  探针为 `/System/Library/Extensions/AGXMetalA10.bundle` 与目标 `…/NativeAdrenoMetal.bundle/Info.plist`。
- `native_gpu_addon_mount(… "/private/var/ngpu/daemons" → "/System/Library/LaunchDaemons" …)`（`:7663-7665`）。

[I] 所以"addon 落地"= `/private/var/ngpu/addons` 有文件 **且** `/System/Library/Extensions/NativeAdrenoMetal.bundle/Info.plist` 可读。

## 2. 注入 backboardd 的机制：不是 DYLD，也不是 launchd 注入 dylib

[F] 是 Metal 的**原生插件发现链**：`IOAcceleratorES → MetalPluginName → NSBundle → principal class →
initWithAcceleratorPort:`（`NativeAdrenoMetalPlugin.mm:2` 源码注释）。
[F] `MetalPluginName="NativeAdrenoMetal"`、`MetalPluginClassName="NativeAdrenoMetalDevice"` 由 accelerator 发布
（`Sm8250AliothMetal.cpp:107-108`）；bundle 经上表 union mount 出现在 `/System/Library/Extensions`。
[F] 插件用 `dladdr` 定位自身 bundle 旁的标记文件（`NativeAdrenoMetalPlugin.mm:66-79`），因此它信任 union 视图。
[F] 信任/签名：addon 需 owner trust cache（打包参数 `--owner-trust-cache`，文档 `gpu.txt:81`）；
AMFI 校验由该 trust cache 承担，**没有任何 DYLD/launchd 注入开关**可绕过（也不建议）。

## 3. 可验证步骤（5 条，从外到内）

1. **addon 是否落地**：看启动行 `GPU62 ADDON files=… written=… same=… failed=…`（`kern_exec.c` 计数器注释
   `:7274-7275`）。`files=10` 且 `failed=0` ⇒ 落 `/private/var/ngpu` 成功。
2. **union mount 是否生效**：设备上读 `/System/Library/Extensions/NativeAdrenoMetal.bundle/Info.plist`
   （能读 = mount 点建好）；或看 `GPU62` 的 stage/status 字段。
3. **有没有进程发现 accelerator**：`GPU63 ACCELWHO2 readers=… name_reader=…` 与 `GPU63 ACCELWHO … nr=…`。
   `name_reader=` 空 = **没有任何进程读取 `MetalPluginName`** ⇒ 发现链没跑。
4. **插件是否运行**：`TEXT name=<proc> text="…"` / `GPU63 PLUGIN` 行（插件在进程里打印）；
   以及 `OPENLOG … type=4147`（插件会以 0x4147 打开）。当前两者皆无。
5. **`_MTLDevice` 真实尺寸（536 硬门输入）**：用户态才可读——在 `bin/adrenoprobed`
   （`drivers/AdrenoMetal/NativeAdrenoProbeDaemon.cpp`）里加一行：
   `syslog(LOG_ERR, "PROBE _MTLDevice=%zu", class_getInstanceSize(objc_getClass("_MTLDevice")));`
   验收：日志出现 `PROBE _MTLDevice=<n>`；`n!=536` 即 536 门必挂（`NativeBridgeMetalFrontend.mm:5349`）。

## 4. 结论：当前一定不满足的前置

[F] backboardd 对 accelerator 只有 **1 次 `type 0x1`** 打开，0 BO/submit；`name_reader=` 空。
[F] 我们的驱动对 type 1 的处理是 **handoff-only**：
`NativeAdrenoPublish.cpp:730-734`（`if(type==NativeAdrenoHandoffOpenType || (type&0xffffu)==1u){connection->setHandoffOnly();…}`），
`:735-736` 注释写明 "The original IOGPU library opens the accelerator with type 1 (and an API value in the upper bits)
for an IOGPUDeviceUserClient, **which this driver is not**; refuse it cleanly."
[I] 因此：**Metal 走的是 IOGPU 的 type-1 用户客户端去取 accelerator port，而我们的 type-1 不实现
IOGPUDeviceUserClient（无 API property、无 port）**，Metal 拿不到 port → 不会去读 `MetalPluginName` →
bundle 永不加载。这正是 `name_reader=` 空 + 无 0x4147 open 的原因。
[F] 与 `IOAcceleratorFamily2` 无关：插件路径消费的是预链接的 `IOAcceleratorES`（REF §3.2 第 1 项），
family2 缺失（`0xdc00800a`）不阻断插件发现；它只影响 `IOAccelerator` 基类（我们用不到）。

## 下一步唯一动作

先做第 5 条：在 `adrenoprobed` 打印 `_MTLDevice` 尺寸（一行）。它决定"536 门是否必然失败"；
只有它为 536 时，才值得回头补 type-1 的 IOGPU port/API-property 路径；否则补内核也白补。
