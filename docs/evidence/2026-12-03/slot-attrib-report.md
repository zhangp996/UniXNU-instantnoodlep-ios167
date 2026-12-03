# Mu-slot-attrib.img — 加速器连接槽位取证（SLOT 探针）

任务板：`task-4`（A：槽位占用取证——谁占着加速器连接槽）
基线：`in2020-out/Mu-migration20h392.img`，sha256 `57de644bf6ed40724139c80a1734e72802f4e82a2cdddc8b2f0cecd25156221c`
产物：`in2020-out/Mu-slot-attrib.img`，sha256 `c00ad5ef3599e8aa508fc28c2759800cc5e32534f71a06b08a57a14a9aea889d`，216559616 字节
可直接 `fastboot boot in2020-out/Mu-slot-attrib.img`（未 flash、未 reset、未启动设备）

## 0. 一句话

上机后看 UART 的 `GPU66 SLOTS` 一行：`s0=<name>/<pid> s1=… s2=- s3=kernel/<pid>` 直接列出 4 个槽位**此刻**被谁（进程名/pid）占着，`free=` 是空槽数；
`opens>closes`、`SLOTP … live>0`、以及 `SLOTASSIGN`/`CLOSE` 行（都带 `pid` 和 `conn` 号）配对，就能指出**是哪个进程开着连接既不关也不放**；
`leaks>0` 或 `CLOSE … freed=0 via=free` 直接标记“连接对象被释放但槽位没还”的泄漏；
`SLOTFAIL … slot=4 st=e00002db busy=…` 则是那次“4 个槽位全占 → `kIOReturnNoSpace`”的拒绝现场（`busy` 位图 = 拒绝瞬间各槽的占用）。

## 1. 改了什么（唯一源码改动，只读诊断）

源：`/root/work/UniXNU/kits/a650-reference/Adreno650/NativeAdrenoPublish.cpp`（构建时由本目录的
`NativeAdrenoPublish.cpp` 覆盖；基线版本 = `u2/audit-fixes/gpu/post-open/overlay/NativeAdrenoPublish.cpp`）。

| 文件 | sha256 |
|---|---|
| 基线（overlay） | `b9b7c96e2ea32338b6992412e9e92f674603b7987fdd9dd90fb92bf42c963e0a` |
| 本轮（`u2/slot-attrib/NativeAdrenoPublish.cpp`） | `d91850cf6b8b2de710d166bdffde71fe65db542837ae6a817e38d3960a71d3cf` |

改动 = +193 / −4 行（完整 diff：本目录 `patch.diff`），只加诊断字段与打印：

| 位置（本轮文件行号） | 内容 |
|---|---|
| 178-250 | `SLOT` 探针数据：每槽一个 `SlotProbeOwner{seq,pid,kernel,name}`（seq 0=空 / 1=写者在内 / 2=稳定），三类**有界**失败环 `SlotProbeFail[3][4]`，每进程表 `SlotProbeProc[6]` 与总量计数；写者全部在既有 `g.lock` 内（mount/clientClose 本来持锁），读者用 seq 双读，**不加锁、不睡、不分配** |
| 285 | 连接对象加 `pid_`（mount 时的属主 pid）与 `conn_`（每个连接一个递增号，用于 SLOTASSIGN↔CLOSE 配对） |
| 365-385 | mount 进入时算 `want`（0=渲染服务器窗口 / 3=内核自检 / 0xff=任意）；`opened!=success` 时除既有 `mount_fail` 计数外，再记一条失败环并带 `pid/name/want/实际 slot/错误码/busy 位图/conn` |
| 401-417 | `SLOTASSIGN` 行尾追加 `pid=%u conn=%u`；随后 `slotProbeTake()` 镜像该槽属主、`slotProbeOpens++`、进程行 `opens++ live++` |
| 419 | `scoped!=success`（窗口 scope 失败类）同样进失败环 |
| 442-446 | 失败行**在锁外**打印：`SLOTFAIL kind=… name=… pid=… want=… slot=… st=… busy=… conn=…` |
| 487-502 | `clientClose` 成功释放后 `slotProbeRelease()` + `closes++`，并在锁外打印 `CLOSE …`（`st`/`freed`） |
| 508-516 | `free()` 时若 `live_` 仍为真（teardown 失败/从未关闭）→ `slotProbeLeaks++` 并打印 `CLOSE … freed=0 via=free` |
| 1007-1051 | `native_adreno_print_clients()`（前缀由板子传入 `GPU66`）增加 `SLOTS` 表行、`SLOTF` 失败环行、`SLOTP` 每进程行 |

关键代码（可见于 `patch.diff`）：

```cpp
IOLog("SLOTASSIGN name=%.16s kernel=%u slot=%u va=%llx+%llx pid=%u conn=%u\n", ...);
```
```cpp
IOLog("SLOTFAIL kind=%u name=%.16s pid=%u want=%u slot=%u st=%x busy=%x conn=%u\n", ...);
```
```cpp
IOLog("CLOSE name=%.16s pid=%u cp=%u slot=%u kernel=%u conn=%u st=%x freed=%u via=clos\n", ...);
IOLog("CLOSE name=%.16s pid=%u cp=%u slot=%u kernel=%u conn=%u st=%x freed=0 via=free\n", ...);
```
```cpp
IOLog("%s SLOTS s0=%.31s s1=%.31s s2=%.31s s3=%.31s free=%u opens=%u closes=%u fails=%u "
      "noslot=%u openfail=%u scopefail=%u leaks=%u conns=%u\n", ...);
IOLog("%s SLOTF k=%u i=%u kind=%u name=%.16s pid=%u want=%u slot=%u st=%x busy=%x conn=%u\n", ...);
IOLog("%s SLOTP i=%u name=%.16s pid=%u opens=%u closes=%u live=%u slot=%u\n", ...);
```

契约逐条对照：

* **不改返回值/既有字段**：新增的只有 `slotProbe*` 静态数据与四个连接对象成员；`native_adreno_mount_fail[]`、
  `g.opened/g.closed`、所有 `return` 表达式与基线逐字相同（见 `patch.diff`）。
* **不加锁竞争**：写者都在 mount/clientClose **已有的** `g.lock` 临界区内（原代码本来就在锁内写 `g.slots`），
  探针只多写定长字段；`SLOTASSIGN` 的扩展字段在原行原地加，不改变锁的持有时长量级。
  `SLOTFAIL`/`CLOSE` 的 `IOLog` 都放在 `IOLockUnlock` **之后**，与锁无关。
* **不睡眠、不分配**：无 `IOSleep`、无 `new`/`IOMalloc`；`SLOTS` 行的槽位文本用自写的十进制拼装
  （`slotProbeToken`），不使用 `snprintf`，快照最多 4×32 字节栈缓冲。
* **无新增竞态**：槽位镜像/失败环用 seq 协议（写者 seq=1→字段→seq=2/0，release 发布；读者 seq 双读，
  不一致就打印 `?` 或跳过该行）；计数器用 `__atomic_*`。宁可少打一行，不打印撕裂行。
* **内存**：静态数据 ≈ 4×28 + 3×4×44 + 6×36 + 若干 u32 ≈ 0.9 KiB，无堆分配。

## 2. 构建（可复现）

```bash
# 一次性：私有构建树（33 GiB 副本；共享的 /root/work/gop-bl2/output 全程只读）
mkdir -p /root/work/slotattr && cp -a /root/work/gop-bl2/output /root/work/slotattr/output

# 构建 + 打包（脚本自己 exec unshare -m，把本目录的源 bind-mount 到 kits 上）
wsl.exe -d Ubuntu-22.04 -- bash -lc \
  '/mnt/c/Users/132/.copilot/repos/u2/slot-attrib/build.sh'
```

* 挂载集合与基线镜像口径一致（`u2/known-good-ipados/migration20h392/build.sh`）：`gop-bl2/{integration,abi,device,drivers,scripts,kits}`
  + `audit-fixes/gpu/post-open/bisect-backlight/NativeLegacyDisplay.cpp` + `gpu-accept/overlay/NativeGOPresenter.cpp` +
  `migration20h392/LegacyDisplayProbe.cpp` + `gpu-accept/overlay/BootProcessProbe.c`，唯一差别是
  `kits/a650-reference/Adreno650/NativeAdrenoPublish.cpp` = 本目录的版本。
* **pristine 源**：kit 源码从挂载的 `kits/` 树直接编译（`scripts/build-native-legacy-display-20h392.py` →
  `u2/build-sm8250-a650-20h392.py` 的 `compile_source()` 每次都重编，不做 mtime 跳过），因此
  `a650-NativeAdrenoPublish.o` 一定是本轮源码（验证：该 .o 时间戳 10:26 / 内含 `SLOTS s0=`，见 §3.4）。
* 另 `touch` 了 `tree/.cache/xnu-work/{osfmk/ipc/mach_msg.c,bsd/kern/sys_ulock.c}`，强制这两个文件按 staged
  pristine 源重编 —— 这就是把基线里遗留的 `_ulock_diag_task`（ls-lock 探针的 stale `sys_ulock.o`）清掉的一步。
* 环境与参数与基线相同：`UNIXNU_UEFI=/root/work/mu XNU_BOOT_PROGRESS=1 XNU_OWNER_UNION_SYSTEMOS=1 A650_ACCELERATOR=1
  XNU_RAM_WATCHDOG=1 KERNEL_CONFIGS_FOR_FILTER=DEVELOPMENT`、`EXTRA_CFLAGS='-UCONFIG_ZLEAKS -UPROC_REF_DEBUG -UIOMATCHDEBUG -UIOALLOCDEBUG'`
  （照抄上一轮 recipe，逐字见 `build.sh`）。
* **隔离证据**（`check-isolation.sh`）：共享的
  `/root/work/UniXNU/kits/a650-reference/Adreno650/NativeAdrenoPublish.cpp` 仍是 11-30 12:34、未被改；
  `/root/work/gop-bl2/output` 在构建窗口内**零文件被写**；共享 `out/` 下只有 unixnu CLI 自己写的状态文件
  `out/state.json`（工具行为，不是构建产物）；全部构建输出落在 `/root/work/slotattr/output`。

日志尾部（全文：`kernel-slot.log` / `payload.log` / `pack.log`）：

```
mounted over [/root/work/UniXNU/drivers/GopFramebuffer/NativeGOPresenter.cpp]
mounted over upstream [/root/work/surface-work/gop-upstream/NativeGOPresenter.cpp]
== source in the build
d91850cf6b8b2de710d166bdffde71fe65db542837ae6a817e38d3960a71d3cf  .../u2/slot-attrib/NativeAdrenoPublish.cpp
SLOTASSIGN rows in kit source: 2
SLOT probe markers in kit source: 35
VKABI rows in kit source (must be 0): 0
== kernel build start 2026-12-03T02:25:19Z
== kernel build done 2026-12-03T02:26:56Z
== kernel identity (slot) ==
1740efb532858433de83ca0ecf5965cd99ebfb97c00e4ae8ee7acc5cbffa53d1  /root/work/slotattr/output/kernel/kernel.macho
SLOTS marker strings in kernel: 1
VKABI marker strings in kernel (must be 0): 0
presenter marker strings: 10
stale ulock diagnostic symbol in kernel (must be 0): 0
```

`kernel-slot.log` 尾部（内核链接/prelink 段）：

```
== kernel: archive-20-build-ram-watchdog-20h392
+ python3 .../tree/scripts/build-ram-watchdog-20h392.py
+ bash .../tree/scripts/build-xnu-4k-baseline.sh
== kernel: prelink
== ipsw: local /mnt/c/Users/132/Downloads/iPhone10,3,iPhone10,6_16.7.16_20H392_Restore.ipsw
+ python3 .../tree/scripts/emit-prelink-ios16.py --kernel .../mach.development.bcm2837.unstripped.noctf --prelinked ...
== kernel: .../kernel/kernel.macho sha256 1740efb532858433de83ca0ecf5965cd99ebfb97c00e4ae8ee7acc5cbffa53d1
== payload: .../payload/payload.img (192 MiB)
FINAL_KERNEL_ARGS_CHARS 595
boot-ui-trace True log False fb-gpu True
```

## 3. 验证（全部离线、只读）

### 3.1 内核哈希（旧 → 新）

| 名称 | kernel.macho sha256 | 说明 |
|---|---|---|
| baseline | `17c28853f87db857a3b336c2577f96a9b56af8b6c5fe58683cf88d89cb23de67` | 基线镜像的内核（哈希在其 `kernel.log`，基线镜像 payload 内 `kernel.macho` = `a224bd78…`） |
| control | `f169da1fadae62e1834fbf93d703b352128c28fd412aa57ed787899416640443` | 上一轮同树、基线 kit 源重编（无探针，`u2/vkabi-probe/kernel-control.macho`） |
| **slot** | `1740efb532858433de83ca0ecf5965cd99ebfb97c00e4ae8ee7acc5cbffa53d1` | control + 本轮 SLOT 探针，**比 control 大 4096 字节（一页）** |
| slot 封印后 | `eeef69596c6dc817e0096e2d07570febbc6e08e2eec4bfc22c346739166daa64` | 镜像 payload 里 `Payloads/kernel.macho` |

### 3.2 kernel 符号差异归因（详见 `attribution.json`）

* **vs control（同树、无探针）**：符号名集合只差 12 vs 2 —— 新增 10 个 `slotProbe` 全局/函数
  （`__ZN12_GLOBAL__N_1{13slotProbeConn,13slotProbeFail,13slotProbeProc,14slotProbeFails,14slotProbeLeaks,
  14slotProbeOpens,14slotProbeOwner,15slotProbeCloses,16slotProbeProcRow,18slotProbeFailCount}E`），
  另两个 `kalloc_type_view_NNN` 只是**同一静态对象因源码行号变化而改名**（`_411/_372` → `_557/_518`）。
  没有其它增删。
* **地址增量**：53,968 个同名符号只有 **15 种**地址增量：`0` 有 44,317 个；`+0x4000` 4,672；`+0x1a` 3,067；
  **`+0xbb0`(=2992，恰为 `__text` 增长) 1,068**；`-0x200` 514；`+0x408` 254；`+0x1000` 40；其余 ≤21。
  这是“整块重定位”的指纹，不是函数被改写。
* **字符串**：`__TEXT,__cstring` 1065465 → 1066003（+538），多重集差异恰为**新增 7 条探针格式串**、
  **删掉旧的 `SLOTASSIGN …` 一条**；另有一条 33/34 字节的数字串在 baseline↔control 之间也不同（构建期生成数据，与本探针无关）。
* **段级**：`__PRELINK_TEXT` / `__PLK_TEXT_EXEC` / `__PRELINK_DATA` / `__KLDDATA` / `__LINKINFO`
  与 control **逐字节相同** ⇒ 树里没有第二处源码改动；`__TEXT_EXEC,__text` 8730904 → 8733896（+2992，探针代码）；
  `__TEXT,__copyio_vectors` 的 36 个指针**全部**只差同一个 `-0x1a`（指向搬走的代码）。
  第一个 `__TEXT_EXEC` 差异在 +0x570，是 `b/bl` 位移（A=`94214f40` B=`94215230`，同一 opcode），即被调用者搬了家。
* **vs baseline**：除上述探针新增外，只在 baseline 出现的符号是 `_ulock_diag_task` 与两个随该目标文件大小改名的
  链接器包装（`___startup_EARLY_BOOT_entry_ulock_initialize_{282→274}`、`___startup_LOCKS_entry_lck_grp_startup_init_{101→93}`）。
  即：**本内核不带上一轮发现的 stale `sys_ulock.o` 遗留**，与 control 一样干净；归因见 `u2/vkabi-probe/REPORT.md` §3.2。

### 3.3 镜像/几何/payload 其余文件

`pack.py` 的断言 + `verify.py`（baseline vs 本镜像，独立复算）：

| 项 | 结果 |
|---|---|
| boot.img 几何 | kernel `0x400070` / payload `0xc000000` / dtb `0xa84717` / page 4096 / header v2 / 总长 216559616 —— **完全一致** |
| BootShim/UEFI 字节 | 相同 `8dc9420a…a7d98c45` |
| DTB 字节 | 相同 `0575e440…91e60552` |
| payload 文件集 | 相同（7 个条目 + IN2020） |
| `Payloads/scratch-data.img`（8 GiB 种子） | **相同** `5644b851066d73fd5733ad8f36e6904967477ab6734564a7706d744d0d83af3d`（种子未变） |
| `unixnu.toml`（承载 args） | **相同** `7f6545320c0a486827ad81f4206f3d849b13c1ef0ee699a7922a2e8bc5dcaf41`；args **595 字节**（<608），`data-persist=2`，无 `data-reset`/`diag=1`/`log=1`，**没有新增 boot arg** |
| `Payloads/kernel.macho.trustcache` | 相同 `8fbd458d…cfa50858` |
| `Payloads/kernel.macho.gpuaddon` | 相同 `e2c23eea…84c6d8e7`（未动 AdrenoMetal） |
| `Payloads/kernel.macho` | 变（预期）：`a224bd78…` → `eeef6959…` |
| `Payloads/kernel.macho.crypto-hmac.json` | 变（`kernel.macho` 的封印封装，预期） |
| `Payloads/kernel.macho.adt` | 变（预期：内含每次构建都不同的 256 字节 boot seed，baseline 与 control 亦不同） |

不覆盖已有文件：`pack.py` 在 `Mu-slot-attrib.img` 已存在时直接报错退出（本轮未重跑，故镜像只生成过一次）。

### 3.4 marker 可 grep（封印后的内核里计数）

```
$ python3 check-kernel.py in2020-out/Mu-slot-attrib.img:EFI/UniXNU/Payloads/kernel.macho \
      'SLOTS s0=' SLOTFAIL 'via=free' CLOSE SLOTASSIGN _ulock_diag_task VKABI 'NGPX:'
SLOTS s0=        1
SLOTFAIL         1
via=free         1
CLOSE           22   (包含无关字符串；专用格式串 'CLOSE name=%.16s pid=%u cp=%u' = 2，见 manifest)
SLOTASSIGN       1
_ulock_diag_task 0
VKABI            0
NGPX:           10
```
构建用的 `a650-NativeAdrenoPublish.o`（私有树，时间戳 10:26）内 `SLOTS s0=` = 1、`VKABI` = 0。

## 4. 上机后应该看到什么，以及怎么判读

触发方式与既有诊断相同：`NativeLegacyDisplay.cpp:gpuObserveBreakpointsOnce()` 在**看到 backboardd 第一次 open 之后**
的 2 s / 15 s / 60 s / 120 s 各打一次快照（`GPU66 POSTOPEN snapshot=N`），每次快照里都会出现下面的行。所有行都只出现在
UART（`GPU66` 前缀来自板子，`SLOTASSIGN`/`SLOTFAIL`/`CLOSE` 是驱动自己打的、无前缀）。

### 4.1 正常的一轮（从开机到报 `PUB no device`）

```
SLOTASSIGN name=kernel_task      kernel=1 slot=3 va=75552000+aaa9000 pid=0  conn=1
CLOSE name=kernel_task pid=0  cp=0  slot=3 kernel=1 conn=1 st=0 freed=1 via=clos
SLOTASSIGN name=backboardd       kernel=0 slot=0 va=20000000+40000000 pid=31 conn=2
SLOTASSIGN name=mediaserverd     kernel=0 slot=1 va=60000000+aaa9000 pid=50 conn=3
SLOTASSIGN name=PosterBoard      kernel=0 slot=2 va=6aaa9000+aaa9000 pid=74 conn=4
SLOTASSIGN name=iconservicesagent kernel=0 slot=3 va=75552000+aaa9000 pid=88 conn=5
SLOTFAIL kind=1 name=backboardd  pid=31 want=0 slot=4 st=e00002db busy=f conn=9
```

（上面是“每个进程各占一个槽”的正常样子；最后一行是本次要找的拒绝 —— Turnip 在建 Vulkan 设备时
在 backboardd 里再开一条连接，四个槽都满，于是 `IOServiceOpen` 拿到 `kIOReturnNoSpace`。）

### 4.2 快照里的槽位表

```
GPU66 SLOTS s0=backboardd/31 s1=mediaserverd/50 s2=PosterBoard/74 s3=iconservicesagent/88 free=0 opens=9 closes=5 fails=2 noslot=2 openfail=0 scopefail=0 leaks=0 conns=9
GPU66 SLOTF k=0 i=0 kind=1 name=backboardd pid=31 want=0 slot=4 st=e00002db busy=f conn=9
GPU66 SLOTF k=0 i=1 kind=1 name=backboardd pid=31 want=0 slot=4 st=e00002db busy=f conn=8
GPU66 SLOTP i=0 name=kernel_task pid=0  opens=1 closes=1 live=0 slot=ffffffff
GPU66 SLOTP i=1 name=backboardd  pid=31 opens=6 closes=4 live=2 slot=0
GPU66 SLOTP i=2 name=mediaserverd pid=50 opens=2 closes=2 live=0 slot=ffffffff
GPU66 SLOTP i=3 name=PosterBoard  pid=74 opens=1 closes=0 live=1 slot=2
```

这就是“4 个槽位分别被谁占着”的直接答案：`s0..s3` 的 `名字/pid`；`free=0` 说没有空槽；
`busy=f`（=bit0..bit3，四槽全满）说拒绝瞬间四个用户槽都被占着；若内核自检连接同时活着，这一位还会带上
`bit4`（如 `busy=1f`）。`slot=4` 表示 `NativeAdrenoMaxClients`（=没有槽可分），`st=e00002db` 是 `kIOReturnNoSpace`。

### 4.3 字段读法

| 行 | 字段 | 含义 |
|---|---|---|
| `SLOTASSIGN` | `pid` / `conn` | 挂载成功的**属主 pid** 与**连接号**（每连接唯一，用于和 `CLOSE` 配对）；`kernel=1` 是内核自检连接 |
| `SLOTFAIL` | `kind` | 1 = 没有空闲槽（`slot=4`，即全部 4 个都被占）；2 = 核心 `open()` 失败（`slot` 是它抢到的槽）；3 = 窗口 scope 失败 |
| | `want` | 该连接**期望**的槽：0=渲染服务器窗口、3=内核自检、255=任意空槽 |
| | `slot` | **实际**拿到的槽；`4` = 没有（`NativeAdrenoMaxClients`） |
| | `st` | IOReturn：`e00002db`=NoSpace、`e00002c2`=BadArgument 等 |
| | `busy` | 拒绝**那一刻**的占用位图：bit0..3 = `g.slots[]`，bit4 = 内核自检连接（它占 slot3 但不置 `g.slots[3]`） |
| `CLOSE` | `pid` / `cp` | 连接**属主** pid（mount 时记录）/ 执行 close 的上下文 pid（两者不同 ⇒ 是别的任务在替它收尾/回收） |
| | `st` / `freed` | teardown 结果；`freed=0` = **槽位没还回去** |
| | `via` | `clos` = clientClose；`free` = 连接对象被释放时槽位仍未归还（真泄漏） |
| `SLOTS` | `sN=名字/pid` | 当前占着槽 N 的进程；`-` = 空；`?` = 快照正好撞上写者（下次快照会正常，属正常竞态，不要当结论） |
| | `free` | 空槽数 |
| | `opens`/`closes` | 自引导以来**成功挂载**数 / **成功归还**数（全量计数）；两者之差就是“开而未关”的连接数 |
| | `fails` | 拒绝总数（= `noslot`+`openfail`+`scopefail`） |
| | `leaks` | `free()` 时仍持有槽位的连接数（=真泄漏） |
| | `conns` | 建过的连接号总数（最大 `conn`） |
| `SLOTF` | `k`/`i` | 第 k 类（0/1/2）失败环里的第 i 槽（每类保留最近 4 条，有界，不会被别的类冲掉） |
| `SLOTP` | `opens`/`closes`/`live` | 该进程名（首次出现的 pid）累计开/关/仍在持有的连接数；`live>0` 就是“它现在占着槽” |
| | `slot` | 它当前持有的槽（`ffffffff` = 不持有） |

### 4.4 判读规则（一句话各自成立）

1. **“4 个槽位被谁占着”** → 看 `GPU66 SLOTS` 的 `s0..s3`；配合 `SLOTP … live>0` 可区分“同一进程多连接”与“四个进程各一条”。
2. **“有没有开而未关的泄漏”** → `opens > closes` 的差值、`SLOTP live` 之和、以及 `leaks` 三者互相印证：
   * `opens-closes == Σlive` 且 `leaks=0`：这些连接**还活着**（是否算泄漏看“进程还在不在/是否该关”），不是驱动丢的；
   * `leaks>0` 或出现 `CLOSE … freed=0 via=free`：**驱动侧泄漏**（对象释放了但槽位没还），`slot=`/`pid=` 指名是谁；
   * `live` 之和 < `opens-closes` 或 `free` 与实际不符：说明有连接既没关也没被释放（进程还持着），`SLOTASSIGN` 行能按 `conn` 找到它。
3. **“为什么枚举 -3”** → 找 `SLOTFAIL kind=1 … slot=4 st=e00002db busy=…`：`busy` 的那几位就是当时占槽的进程，
   再回 `SLOTP`/`SLOTS` 用 pid 对名字。如果**没有** `kind=1` 行而枚举仍 -3，则槽位不是原因（回到 ABI/预检那条线）。
4. **内核自检不算用户泄漏** → `kernel=1` 或 `s3=kernel/0`；它正常应当 `CLOSE … kernel=1 freed=1`。
5. `?` 只表示快照与写入撞车；看下一次快照（2/15/60/120 s 共 4 次）即可，不要用 `?` 下结论。

## 5. 未解决 / 风险

1. **本轮没有启动设备**（按约定由 lead 做），所以 §4 的行是静态推导的格式与示例；真实 UART 需上机确认。
   `SLOTS` 行最长约 180 字符（4 槽 + 计数），与既有 `ACCELWHO2` 行（~220 字符）同量级。
2. **内核哈希与 baseline 不同（已归因，不是配置差异）**：baseline 里残留的 ls-lock 只读探针被清掉（§3.2），
   本镜像比 baseline 更干净；若上机行为与 517/519 有差异，先怀疑这处遗留差异，而不是新加的 SLOT 探针。
3. **`.adt` 每次都变**（内含随机 boot seed），这是该构建流程的常态（baseline 与 control 亦不同），不影响参数。
4. **槽位镜像只覆盖“已挂载”的连接**：`want`/失败环/`busy` 位图是拒绝瞬间的快照；如果 QCOM 丢行，
   以快照里的 `SLOTS`/`SLOTF`（各打 4 次）为准，它们来自环而不是逐次打印。
5. **有界表的上限**：每进程表只有 6 行（`SlotProbeProcRows`），失败环每类 4 行。超过 6 个不同进程名时，
   第 7 个及以后的进程**只在总量计数/失败环里出现**，`SLOTP` 不再为它建行 —— 这是“有界、定长”的取舍，
   不是计数丢失（`SLOTS` 的 `opens/closes` 与 `SLOTP` 的求和可能因此不等，判读时先看 `SLOTS` 的总量）。
   `SLOTP.slot` 在“同名进程同时持有多条连接”时显示最近一次挂载拿到的槽。
6. **内核自检连接占 slot3 却不置 `g.slots[3]`**（基线就如此）：若它一直不关，用户进程理论上还能再拿 slot3。
   本探针不改这个行为，只把它显性化（`busy` bit4 与 `s3` 的区别、`kernel=1` 的 SLOTASSIGN/CLOSE）。如果上机出现
   `s3` 显示用户进程而同时 kernel 连接仍活着，那就是这个历史问题被实证，应另开任务处理。
7. `native_adreno_client_log` 里既有的 `opens/closes` 与新加的 `SLOTP` 是两套独立计数（互不替代）；
   两者不一致本身也是线索（前者受 `clientRecord()` 8 行上限影响）。

## 6. 文件清单（本目录）

| 文件 | 作用 |
|---|---|
| `NativeAdrenoPublish.cpp` | 打了 SLOT 探针的 kit 源（唯一源码改动），sha256 `d91850cf…` |
| `patch.diff` | 相对基线 overlay 源的完整 diff（+193/−4） |
| `build.sh` | 隔离命名空间里的 kernel 构建 + payload + 打包（`KEEP=1` 可只重跑 payload） |
| `build-payload.py` | payload 构建（= `gpu-accept/build-payload-trace2.py`，同参数，595 字节 args） |
| `pack.py` | 从 baseline boot.img + 新 payload 生成 `Mu-slot-attrib.img` 与 `manifest.json`（存在即报错，不覆盖） |
| `manifest.json` | 全部哈希/几何/文件级对照（base/输出/kernel baseline·control·slot/种子/args/marker/几何） |
| `attribution.json` | kernel 符号/字符串/段级差异归因 |
| `kernel-slot.log` / `kernel-slot.sha256` / `kernel-slot.macho` | 本轮内核、哈希与构建日志 |
| `payload.log` / `pack.log` | payload / 打包日志 |
| `verify.py` | 只读：两镜像几何/payload 逐文件对照 |
| `check-kernel.py` | 只读：内核（或镜像内封印内核）marker 计数 |
| `symbols.py` | 只读：两内核符号名集合差异 |
| `symbol-bodies.py` | 只读：按符号地址比较函数体（找“搬运”与“改写”） |
| `kernel-attrib.py` | 只读：地址增量直方图 + cstring 多重集差 + 指针表位移 |
| `text-attrib.py`, `text-align.py`, `diff-segments.py` | 只读：段级/指令级差异与插入对齐分析（辅助，报告数字来自前几个） |
| `check-compile.py` | 用 `u2/build-sm8250-a650-20h392.py` 的**同一 compile_source recipe** 单编本文件（语法/`-Werror` 自检） |
| `check-object.sh`, `check-inputs.sh` | 只读：确认 kit 对象确由本轮源码生成 / 构建输入齐备 |
| `attribution.py` | 生成 `attribution.json` |
