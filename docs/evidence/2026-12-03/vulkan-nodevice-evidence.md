# Vulkan 设备建不起来：证据与下一步（2026-12-02）

目标：桌面前最后一关是“GPU 设备拿不到”。本文件只记录今天实测到的、可复现的证据，
以及 `-3`（`VK_ERROR_INITIALIZATION_FAILED`）在源码里的精确候选点；不含未经观测的归因。

## 1. 今天四轮启动（都是这颗 8 GiB 种子）

| 启动 | 镜像 | 配置 | 存储窗 | 帧 | GPU |
|---|---|---|---|---|---|
| 516 | `Mu-dataadopt.img` | `data-reset=1` 一次性归顺 | Fresh：xid 8→28/48/68，flush 5–6 ms | 0 | offers=0 |
| 517 | `Mu-migration20h392.img` | 原样 | Resumed：`checkpoint search: largest xid 165` | 1（V276 presented=1, 21 ms） | offers=0 |
| 518 | `Mu-ls-owner-window.img` | LS 探针 | Resumed：xid 211 | 0 | offers=0 |
| 519 | `Mu-nodiag.img` | `boot-progress=0`（诊断页关） | Resumed：xid 272 | 1（V276 presented=1, 21.4 ms） | offers=0 |

结论：**诊断页不是拦住桌面的原因**（关掉后失败方式不变）；存储只读问题已被归顺消除
（0 次 `device is not ready`，xid 逐轮递增）。

517/519 都只有**一帧**被接受并呈现，之后 `GOP20: VS heartbeat … sends=0`、`GPUHO offers=0`。

## 2. 用户态报错（UART，经 GPU kit 转发）

```
GPU66 PLUGIN report="" report2="PUB no device: device: Vulkan(VkResultCode(-3))" grants=9 inflight=0 forced_unmaps=0
```

- 文本来源：`NativeAdrenoMetalPlugin.mm:620`（`PUB no device: %.40s`，取自 `nmb_last_error()`）；
  `nmb_last_error()` 由 `NativeMetalBridge.rs:94` 写入 = `format!("device: {e:?}")`，
  `e` 是 metal2vulkan 的 `Error::Vulkan(vk::Result)` ⇒ **是某个 Vulkan 调用返回了 -3**。
- 插件在报这句之前已经通过 Turnip 库路径检查（否则会报 `no-turnip`），即 Turnip 库存在且可读。


## 2.5 打开加速器其实被放行（519 的 OPENLOG/MTH 行，新增）

```
GPU66 OPENLOG i=0   name=backboardd type=1     macf=1 res=3758097122 attach=1 foreign=1
GPU66 OPENLOG i=1-7 name=backboardd type=4147  macf=1 res=3758097122 attach=1 foreign=0
GPU66 ACCELWHO opens=9 busy=1 bad=0 closes=5 ... grants=9 attempts=11
GPU66 TUN probes=8 tunnels=2366 last_method=6 last_status=0
GPU66 MTH q=8/0 bo=62/0 map=158/0 sub=795/0 wait=622/0 st=461/0 qc=0/0 di=8/0
```

- `res=3758097122 = 0xE00002C2` 是**平台沙箱 resolver 的拒绝**（kIOReturnBadArgument），
  但驱动按 `a650-opentypes-derived/NativeAdrenoPublish.cpp:779-782` 给连接打
  `NativeSandboxGrant=true` 并 `mount()` 成功（`grants=9`）。
- `TUN probes=8 tunnels=2366 last_status=0`、`MTH bo=62 map=158 sub=795` ⇒ Turnip 与 Darwin KMD
  的 ABI 真的在跑：连接、BO、映射、提交都发生过。
- 因此 `Vulkan(VkResultCode(-3))` **不是** `IOServiceOpen`/selector/Query 三条 KMD 路径（§4 前三行）
  造成的，而是发生在 ABI 工作之后的 Vulkan 设备创建阶段（`vkCreateInstance`/物理设备/`vkCreateDevice`
  或 translator 侧）。要指名它需要 Turnip 自己的错误文本 —— 它只进 syslog 与 Data 上的
  `mesa-*.log`，不上 UART。

## 2.6 diag=1 那次（520）没有产出

`Mu-vkdiag.img`（追加 ` diag=1`，595→602 B）捕获 113 KB / 1599 行，只走到 `GPU62 ADDON`，
没有 `GPU65/GPU66 POSTOPEN` 段，结尾是既有的 data-abort panic 排空（`QCOM PANIC END`）。
即：**这次没跑到 backboardd 的 GPU 段**，`diag=1` 的信息没有出现在窗口内，结论为空。

## 3. 内核侧同期观测（同一份 519 日志）

```
GPU66 DI chip=06050002 gmem=120000 base=0 trap=1fffffffff000 va=75552000+aaa9000 bank=16 swz=6 macro=1 ubwc=4 flags=1
GPU66 TUN probes=8 tunnels=2366 last_method=6 last_status=0        ← 选择器探测 8 次、真实 ABI 方法 2366 次、最近一次成功
GPU66 SELE sel=2 in=0 out=536 st=e00002c2 entries=2383             ← 另一条路径（IOGPU bootstrap）的 selector2 采样
GPU66 ACCELWHO opens=9 busy=1 bad=0 closes=5 fo=0 ft=0 nr=2 pr=31 calls=2374 last=6/0 attempts=11 mount=1/e00002db/4/1
GPU66 ACCELWHO2 readers=kernel_task|backboardd|backboardd name_reader=backboardd openers=backboardd|backboardd|backboardd starters=||
GPU66 ASKER i=0 name=mediaserverd reads=1 / i=1 name=backboardd reads=1
```

- `TUN probes=8 tunnels=2366 last_status=0`：Turnip↔内核 ABI（`dw_call` 隧道）在工作；
  注释也说明“tunnels>0 且 last_status 非零才指向隧道里死掉的 ABI 调用”，这里是 0，**不指向隧道**。
- `starter[]` 的定义是“发送插件 marker 1（`initWithAcceleratorPort:` 已启动）的进程”，这里是空，
  但用户态确实报出了 `PUB no device`；两者是否属于同一路径，尚需确认（见 §5 的验证点）。

## 4. `-3` 在源码里的精确候选点

`patches/mesa/turnip-darwin-kmd.patch`（pinned）里 `VK_ERROR_INITIALIZATION_FAILED` 只有四处：

| 位置 | 条件 | 现场指纹 |
|---|---|---|
| `dw_open_connection` L469 | `IOServiceOpen(IOAcceleratorES, 0x4147)` 失败 | 打不开连接，TUN 计数不会增长 |
| 同上 L476 | `dw_probe_selector()` 找不到被放行的 selector（256 次探测） | `TUN probes` 停在很小的数、`tunnels` 不增长 |
| 同上 L487 | `NativeAdrenoMethodQuery`/`GetDeviceInfo` 失败（ABI 版本不符也算） | 连接开、探测过，但 Query/GetDeviceInfo 返回非 0 |
| `darwin_device_init` L1671 | `pthread_mutex_init` 失败 | 现场几乎不会出现 |

上游 mesa `tu_device_create` 还有其它 `-3` 返回点；因此**不能**仅凭 `-3` 断定是 KMD 四处之一。

## 5. 下一步实验（已就绪，等设备进 fastboot）

`in2020-out/Mu-vkdiag.img`（sha256 `9c388d99609514f97c8650436727a3ff33729c19066cb883a7c0f69fd4e45ae4`）：
与 519 同一镜像、同一颗 8 GiB 种子，只在 xnu args 末尾追加 ` diag=1`（595→602 字节，仍 <608）。

依据：`NativeAdrenoMetalPlugin.mm:367` 的 `diag=1` 会设置 `SHENG_DIAG=1`，打开前端帧轨迹、
Turnip 的 pass 戳与提交环、runtime 的 stage ring，以及 render server 的状态/telemetry 行；
这些文本经 GPU kit 转发到内核日志（`PUB no device` 走的就是这条路），因此在 UART 上可见。

要看的三件事：
1. `report2` 之后是否出现更细的阶段行（plugin 的 `problem`/`problemN` 分片、frontend 阶段码 68xx）；
2. `TUN probes/tunnels/last_method/last_status` 是否在报错时刻变化（区分“隧道失败”与“隧道之后失败”）；
3. `ACCELWHO2 starters` 是否变为非空（确认 `initWithAcceleratorPort:` 是否真的执行过）。

若 `diag=1` 仍只有一行 40 字符的 `PUB no device`，下一步才是**内核侧只读探针**（在既有
`NativeAdrenoPublish.cpp` 里记录每次 `NativeAdrenoMethodQuery`/`GetDeviceInfo` 的 pid/type/返回码），
需要一次内核重编；那属于要用户批准的范围。

## 6. 边界

- 本轮没有 flash、没有 reset、没有改密钥；`data-reset=1` 只在 516 那次一次性、经用户同意执行。
- 517–519 都是同一颗 8 GiB 种子的 `Resumed` 启动，写的是存储窗的 overlay，不是新的 reset。
- 未读 userdata 原始尾部；`header 3` 归属旧种子的判断仍是推断（AUDIT.md §4）。

## 7. 两路探针上机结果（521 ABI 探针 / 522 Vulkan 预检）

```
# 521（Mu-vkabi-probe.img，73932c60…）
GPU66 VKABI calls=2088 fail=2 ring=16 b0=0000206d b1=00000000
VKABI F i=2018 name=backboardd pid=56 k=0 sel=0 m=5 in=3112 out=8   st=e00002c2
VKABI F i=2088 name=?         pid=56 k=0 sel=2 m=2 in=0   out=536 st=e00002c2
VKABI last i=2087 … sel=0 m=6 in=24 out=0 st=0
TUN probes=8 tunnels=2071 last_method=6 last_status=0
MTH bo=62 map=158 sub=636 di=8
ACCELWHO opens=9 busy=1 ... mount=1/e00002db/4/1

# 522（Mu-vkpreflight.img，16f13caf…）
GPU66 PLUGIN report="vk1 inst=0 enum=-3 phys=0 qfi=x qf=x dev=x s=enum"
ACCELWHO opens=9 busy=2 ... mount=1/e00002db/4/2
```

判读：

1. **Query(1)/GetDeviceInfo(15) 没有失败**；两处 `e00002c2` 分别是（a）一次 3112 字节的 Submit，
   （b）系统 IOGPU bootstrap 的 `selector 2 + 536 输出`（分发表里 selector 2 是 BoAlloc，
   0 入/536 出必然 BadArgument，本来就不由本驱动服务）。→ ABI 打开路径成功。
2. 预检给出决定性一步：`inst=0` 成功、**`enum=-3`、`phys=0`** ⇒ 失败在**物理设备枚举**，
   不在 `vkCreateDevice`。
3. 内核侧同一时刻的 `mount=1/e00002db/4/2` 按 `NativeAdrenoPublish.cpp:273-274` 解码：
   `mount_fail[0]=1` = “没有空闲槽位”（`slot == NativeAdrenoMaxClients`，由 `[2]=4` 知上限 4），
   `mount_fail[1]=0xe00002db` = `kIOReturnNoSpace`；`[3]=2` 是累计次数（521 那次是 1）。
   即：**枚举要开连接时 4 个客户端槽位全被占用**，`IOServiceOpen` 返回 NoSpace，
   Turnip `dw_open_connection` 把它变成 `VK_ERROR_INITIALIZATION_FAILED` → 枚举 -3 → “no device”。

槽位占用见 `SLOTASSIGN`：`kernel_task slot=3`、`mediaserverd slot=1`（两次）；
backboardd 的成功挂载行在本窗口内没出现（`opens=9` 说明确有成功挂载，行可能被 QCOM 丢弃）。

结论（事实＋一步推断）：`-3` 的直接原因是**加速器连接槽位耗尽**，不是 Vulkan 参数错误；
下一步要么查谁占着槽位（挂载/释放按 pid 记录），要么让枚举不再需要独占槽位 / 提高 `NativeAdrenoMaxClients`。
