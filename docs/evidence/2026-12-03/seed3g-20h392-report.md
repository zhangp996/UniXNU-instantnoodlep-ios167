> Archived copy of u2/seed3g-20h392/REPORT.md (2026-12-03); the platform seed in the build command is redacted.

# 3 GiB 种子接入 20H392 — 构建报告

任务：`task-5`（3 GiB 种子接入 20H392，重编 kernel/payload）。基线镜像
`in2020-out/Mu-migration20h392.img`（sha256 `57de644b…`）的构建输入不变，
只把 payload 的 Data 种子换成 CI 交付的 `u2/seed3g-ci/data-3g-skipsetup.dbr`
（sha256 `b2a42e8a…`，3 GiB，Data 卷 `4B55ED11-DBF6-42C7-94C8-10DB8D04D65A`）。

**本轮未 flash、未 reset、未启动设备、未改密钥、未改任何源码/探针。**

---

## 1. 交付物

| 项 | 值 |
|---|---|
| 镜像 | `in2020-out/Mu-seed3g-20h392.img` （本轮新建，未覆盖任何已有文件） |
| 镜像 sha256 | `972d16de15f1a035d43f28d86ee279fe1e6ffdb6ce9ca6acee3e3e08c24b1df1` |
| 镜像长度 | 216,559,616 B（与基线相同） |
| `Payloads/kernel.macho` 基线 | `a224bd78961ca7c3fc03f3c3517f180f45faee3f2a3f14d398f143d540929a6e`（57,729,024 B） |
| `Payloads/kernel.macho` 新 | `d08dfa18bb03e5ad9b6fd088ff43cec6dd12b61bdf98dfb561120bbd1180431b`（57,729,024 B） |
| payload 区 sha256 | 基线 `ea037a9e…` → 新 `a2e8aa78aba0e69811d84596692264d3bcf9ff287fd58b752b809c62cd3a5a36`（均 201,326,592 B） |
| 报告/manifest | `u2/seed3g-20h392/REPORT.md`、`u2/seed3g-20h392/manifest.json`（由 `pack.py` 写出）、`verify.json`（`verify.py` 独立复验） |
| 可复现脚本 | `u2/seed3g-20h392/{build.sh, set-data-uuid.py, build-payload.py, pack.py, verify.py}` |
| 构建出的内核副本 | `u2/seed3g-20h392/kernel-seed3g.macho` + `kernel-seed3g.sha256` |
| 日志 | `kernel.log`、`payload.log`、`pack.log`、`data-uuid.log`、`config.sha256`、`stale-sources.sha256`、`state-before.txt`、`state-after.txt` |

内核 UUID 验证（镜像内 `Payloads/kernel.macho`，非构建树）：

```text
$ grep -ac '4B55ED11-DBF6-42C7-94C8-10DB8D04D65A' kernel.macho      → 1
$ grep -ac 'CBDB1ED7-3342-4815-B901-3A2BCE7BF6D2' kernel.macho      → 0（必须为 0，满足）
```

---

## 2. 必做验证逐条结果

| # | 验收项（task-5） | 结果 | 证据 |
|---|---|---|---|
| 1 | 镜像内 kernel.macho 含 `4B55ED11-…`，不含 `CBDB1ED7-…` | **PASS**（1 次 / 0 次） | `verify.json:kernel_macho`、`manifest.json:kernel_uuid_strings` |
| 2 | 种子复制到新路径并校验 sha256 | **PASS** `/root/work/seed/data-3g-skipsetup.dbr` = `b2a42e8a…`（1,536,144 B），`/root/work/seed` 里原有文件均未动 | 本文 §4.5 |
| 3 | payload 内 `scratch-data.img` sha256 = `b2a42e8a…`，DBRDISK1 逻辑 3,221,225,472，7 extents | **PASS** | `verify.json:scratch_data_img` |
| 4 | `args` 与基线逐字节相同（595 B） | **PASS** 0 字节差异；`unixnu.toml` 整文件也逐字节相同（956 B，sha `7f654532…`） | `args-diff.txt`、`verify.json:unixnu_toml` |
| 5 | 镜像几何与基线一致 | **PASS** `kernel_size=0x400070`、`ramdisk_size=0xc000000`、page 4096、header v2、`header_size=1660`、`dtb_size=11028247 @0x1f00000`、总长 216,559,616 | `manifest.json:geometry` |
| 6 | boot header / kernel 区 / dtb 区 / 非 payload 区与基线一致 | **PASS（唯一例外见 §4.4）**：kernel 区、dtb 区、header 各字段逐字节相同；payload 区以外差异字节 = 0（不含 header 的 20 字节 content id） | `verify.json:bytes_outside_payload_differing = 0` |
| 7 | 无源码树被修改 | **PASS**：构建开始/结束的源树状态摘要相同（`8ea2e2dc…`）；本轮会话开始后无任何工作区源文件 mtime 变化 | `state-before.txt` / `state-after.txt`、§4.6 |
| 8 | 不覆盖 `/root/work/seed` 已有文件、不覆盖 `in2020-out` 已有镜像、不在共享 `gop-bl2/output` 写 | **PASS** | §4.5 |
| 9 | 不 flash / 不 reset / 不启动设备 / 不改密钥 | **PASS**（本会话只跑构建与离线校验，设备侧操作由 lead 执行） | — |

---

## 3. 构建输入与做法

基线镜像的输入集（`u2/known-good-ipados/migration20h392/build.sh`，与 `u2/slot-attrib/build.sh`
一致）在**私有 mount 命名空间**里原样复用，只有输出重定向到私有目录：

```text
mount --bind /root/work/seed3gbuild/output  → UniXNU/out/instantnoodlep/ios-16.7.16-20H392/instantnoodlep
mount --bind gop-bl2/{integration,abi,device,drivers,scripts,kits} → surface-work/*, /root/work/{device,UniXNU/*}
bind 覆盖：NativeLegacyDisplay.cpp、NativeAdrenoPublish.cpp、LegacyDisplayProbe.cpp、
          BootProcessProbe.c、GopFramebuffer/*Presenter*.cpp（含 gop-upstream 副本）
环境：UNIXNU_UEFI=/root/work/mu XNU_BOOT_PROGRESS=1 XNU_OWNER_UNION_SYSTEMOS=1 A650_ACCELERATOR=1
      XNU_RAM_WATCHDOG=1 KERNEL_CONFIGS_FOR_FILTER=DEVELOPMENT
      EXTRA_CFLAGS='-UCONFIG_ZLEAKS -UPROC_REF_DEBUG -UIOMATCHDEBUG -UIOALLOCDEBUG'
内核：  ./unixnu build kernel -D /root/work/device --ipsw …20H392_Restore.ipsw
payload：./unixnu build payload --gpu-addon ci-trust-artifacts/gpuaddon.bin \
           --owner-trust-cache /root/work/owner-trust-plus.bundle -D /root/work/device \
           --uefi /root/work/mu --ipsw … --kernel-arg=…×34 \
           --data-ramdisk /root/work/seed/data-3g-skipsetup.dbr --unique-chip-id <redacted-platform-seed>
镜像：  /root/work/mu/Resources/Scripts/mkbootimg.py（kernel 区与 dtb 区直接取基线字节，
        payload 用本次构建出的 payload.img）
```

私有输出树：`/root/work/seed3gbuild/output`（`cp -a` 自 `/root/work/gop-bl2/output`，33 GiB）。
共享的 `gop-bl2/output`、`gop-bl2` 的其它目录都没有被写（见 §4.5）。

镜像组装的正确性已单独证明：把**基线自己的** kernel 区 + payload + dtb 喂给同一份
`mkbootimg.py`（同参数），输出与基线镜像**逐字节相同**（sha256 `57de644b…`）。所以本镜像是
"基线镜像 + 仅替换 payload 区 + 由 content 决定的 header id 重新计算"。

---

## 4. 偏离与发现（逐条）

### 4.1 UniXNU 的"种子→Data UUID 自动绑定"对这颗 3 GiB 种子会直接失败（关键发现）

官方 payload 文档的机制是：kernel 构建时把种子的 Data 卷 UUID 写进
`CONFIG_XNU_OWNER_DATA_VOLUME_UUID`。实现见 `unixnu/scripts/unixnu/runtime.py`：

```python
def seed_uuid(tree, path):
    ...
    for block in extents:  # 所有 APSB 卷超级块
        identities.add(volume_uuid)
    if len(identities) != 1:
        raise Error(f'{path}: require a packed APFS seed with exactly one volume UUID')
```

CI 的 3 GiB 种子在 APFS 层是正常的多检查点历史，但**同时遗留了上一代卷超级块**：

```text
xid  2  3F333DD8-3486-49A6-9AFA-90473166A6A0  'Data'   ← 上一代（陈旧）
xid  3  3F333DD8-3486-49A6-9AFA-90473166A6A0  'Data'   ← 上一代（陈旧）
xid  5..13  4B55ED11-DBF6-42C7-94C8-10DB8D04D65A  'Data'  ← 当前卷（6 个超级块）
```

因此 `seed_uuid()` 得到 2 个 UUID → 抛错；实测：

```text
$ ./unixnu build kernel --data-ramdisk /root/work/seed/data-3g-skipsetup.dbr …
Error: /root/work/seed/data-3g-skipsetup.dbr: require a packed APFS seed with exactly one volume UUID
```

（8 GiB 种子只有一个 UUID，所以基线 recipe 一直能用。）

**处理**：种子是交付物（sha256 必须保持 `b2a42e8a…`），不允许改写；于是按 `bind_seed()` 会写的
**同一行、同一格式**，把当前卷 UUID 写进构建配置：

```text
CONFIG_XNU_OWNER_DATA_VOLUME_UUID="CBDB1ED7-…"  →  CONFIG_XNU_OWNER_DATA_VOLUME_UUID="4B55ED11-DBF6-42C7-94C8-10DB8D04D65A"
```

（`set-data-uuid.py`；写的是私有输出树里的 `.config`，内容差异只有这一行，见 `config.sha256`、
`data-uuid.log`。）因为这一步在构建前就完成了，内核构建命令里**不再传** `--data-ramdisk`
（内核构建里 `--data-ramdisk` 的唯一作用就是触发这次绑定；传了反而会因为上面的检查直接失败）。
payload 构建照常带 `--data-ramdisk /root/work/seed/data-3g-skipsetup.dbr`（payload 步骤不做该检查）。

结论：内核编译输入等价于"如果 `seed_uuid()` 接受这颗种子，`--data-ramdisk <3 GiB 种子>` 会得到的
输入"；`4B55ED11` 的验证结果证明绑定确实生效。**§2 第 1 条要求的"字符串确实变了"，是通过这次
显式绑定实现的，而不是自动扫描成功。**

### 4.2 继承的构建缓存里带着上一轮实验对象，已在本轮重编译掉

`/root/work/gop-bl2/output` 的 XNU 对象缓存来自 12-02 20:02 那一轮，其中
`osfmk/ipc/mach_msg.c`、`bsd/kern/sys_ulock.c` 的对象是**更早的轮次把探针源码 bind 覆盖之后**编出来的：
基线镜像自己的内核里还留着 ls-lock 实验的 `_ulock_diag_task` / `LSUL` 行；缓存里现在的对象是
ls-owner-window 实验的 `LSWIN` 行。

处理方式与 `u2/slot-attrib/build.sh` 相同：**touch 私有树里这两个 staged 源文件**（内容未改，
`stale-sources.sha256` 有原始 sha），只让编译器用树里的干净源码重编这两个对象。
本轮 XNU 共重编 26 个对象（共 1728 个），含 `mach_msg.o`、`sys_ulock.o`，然后重链。

结果：本镜像的内核**不含**任何旧轮次探针（`LSWIN`/`LSUL`/`_ulock_diag_task`/`VKABI`/`SLOTS` 全为 0），
`NGPX:` 与基线一致（10 次）。

### 4.3 kernel.macho 与基线的差异（除种子 UUID 之外没有实质差异）

与基线内核（`a224bd78`）逐字符串集合比较：

```text
仅新内核有： ___startup_LOCKS_entry_lck_grp_startup_init_93   （重链后的 startup wrapper 编号平移）
仅基线有：   LSUL begin task=%p
             _ulock_diag_task                                  （§4.2 的陈旧对象）
```

更直接的佐证：与 `u2/vkabi-probe/kernel-control.macho`（`f169da1f`，**同一棵树、同一套 kit 输入、
无任何探针、8 GiB 种子**，12-02 构建）比较，长度相同（57,729,024 B），全文件只有 **66 字节、10 段**不同：

| 偏移 | 字节数 | 内容 |
|---|---|---|
| `0x15e0..0x15f0` | 16 | Mach-O `LC_UUID`（内容派生，必然变） |
| `0xeed76..0xeed9a` | 28 | UUID 字符串 `CBDB1ED7-3342-4815-B901-3A2BCE7BF6D2` → `4B55ED11-DBF6-42C7-94C8-10DB8D04D65A`（36 字节区间里 8 个 `-` 相同） |
| `0x370d24d..0x370d263` | 22 | 内嵌的内容摘要（随内核内容变） |

即：新内核 = control 内核 + 种子 Data UUID + 两个内容派生摘要；没有代码/探针层面的其它变化。

### 4.4 唯一一处 payload 区之外的字节差异：boot header 的 content id

AOSP `mkbootimg` 把 kernel+ramdisk+dtb 的摘要写进 header 的 `id[0]`（偏移 `0x240..0x254`，20 字节）。
payload 变了，这个 id 就必然变：

```text
基线 9024b283cb3a479ff016d1d8dca14a8f80686cc8
新   bbf56548db7c69bd5a039ffcdda78a9e2fce84e4
```

它与基线不同是**语义正确**的（这也是前两张镜像 `Mu-vkabi-probe.img` / `Mu-slot-attrib.img` 的既有做法，
它们的 id 分别是 `778e2bf8…` / `c93ea394…`）。除此之外 payload 区外**没有任何字节不同**：
kernel 区（BootShim/UEFI，`0x1000..0x402000`）、dtb 区（`0xC402000..`）、header 其余字段全部逐字节相同。
（`verify.json:bytes_outside_payload_differing = 0`，id 单列。）

### 4.5 覆盖/写入范围

* `/root/work/seed/data-3g-skipsetup.dbr`：**新文件**（路径原先不存在），sha256 已校验；
  `data.dbr`(11-25)、`data-skipsetup.dbr`(11-30)、`data-8g-*.dbr`、`data-grow.dbr` 等原有文件的
  大小/时间戳均未变。
* `in2020-out/Mu-seed3g-20h392.img`：**新文件**（写前存在即硬报错）；`Mu-migration20h392.img`
  (12-02 19:28) 与其余镜像未被触碰。
* 共享构建树：`/root/work/gop-bl2/output` 内**没有任何 12-03 之后修改的文件**（输出全部落在
  `/root/work/seed3gbuild/output`）。构建系统按其常规行为写了这些**生成物**（均为 gitignore 的
  `build/` 目录或状态文件，非源码、且不是 `gop-bl2/output`）：
  `gop-bl2/device/build/native-legacy-display-20h392/OriginalLegacyFramebufferABI.h`（生成头）、
  `gop-bl2/abi/build-candidate-report.json`（生成报告）、`UniXNU/out/state.json`（构建状态），
  以及 `gop-bl2/device/.git/index`（`git status` 的 stat 刷新，git 元数据）。
* 私有输出树 `/root/work/seed3gbuild/output`（33 GiB，`cp -a` 副本）承载全部构建产物。

### 4.6 源码树

本轮**没有修改任何源码**：构建开始与结束的"git status + diff 摘要"完全相同
（`state-before.txt` = `state-after.txt` = `8ea2e2dc…`）；会话开始（03:05Z）之后，`UniXNU`、
`device`、`mu`、`gop-bl2/{drivers,scripts,kits,integration,abi}`、`surface-work` 下都没有任何工作区
源文件 mtime 变化。`device` 仓库里原有的 257 个已修改文件是本轮之前就存在的，未被触碰。
所以没有需要回滚的内容。

---

## 5. payload 内部逐文件对比（基线 → 本镜像）

| 文件 | 基线 | 新 | 变化 |
|---|---|---|---|
| `unixnu.toml` | `7f654532…` | `7f654532…` | **不变**（args 595 B 同一字节） |
| `Payloads/kernel.macho` | `a224bd78…` | `d08dfa18…` | 种子 UUID 绑定 + §4.2 陈旧对象重编 |
| `Payloads/kernel.macho.adt` | `e67831d8…` | `88ed52bf…` | 仅 `chosen/random-seed` 属性（255 字节，`0x18c..0x28c`）——每次构建重新随机，与种子无关 |
| `Payloads/kernel.macho.crypto-hmac.json` | `500345a7…` | `1c291ef7…` | 记录 `kernel_sha256`/`hmac_sha256`/`code_bytes`（8,731,000 → 8,730,904），随内核变 |
| `Payloads/kernel.macho.trustcache` | `8fbd458d…` | `8fbd458d…` | **不变** |
| `Payloads/kernel.macho.gpuaddon` | `e2c23eea…` | `e2c23eea…` | **不变** |
| `Payloads/scratch-data.img` | `5644b851…`（8 GiB，1,257,632 B） | `b2a42e8a…`（3 GiB，1,536,144 B） | **换种子**（本轮目标） |

ADT 的 `random-seed` 每次构建都会变，是"构建自动带出、与种子无关"的唯一额外差异（前两张镜像同样有）。

---

## 6. 复现

```bash
# 1) 私有输出树（一次）
cp -a /root/work/gop-bl2/output /root/work/seed3gbuild/output
# 2) 3 GiB 种子（一次）
cp /root/work/seed/threeg-46884807100/data-seed-3g/data-3g-skipsetup.dbr \
   /root/work/seed/data-3g-skipsetup.dbr     # sha256 b2a42e8a…
# 3) 构建（私有 mount 命名空间 + 私有输出；kernel → payload → 镜像 + 全部断言）
wsl.exe -d Ubuntu-22.04 -- bash -lc '/mnt/c/Users/132/.copilot/repos/u2/seed3g-20h392/build.sh'
# 4) 独立复验（只读两张镜像，不需要构建树）
python3 /mnt/c/Users/132/.copilot/repos/u2/seed3g-20h392/verify.py
```

`KEEP=1` 可只重做 payload+镜像；`--data-ramdisk` 的处置见 §4.1。

---

## 7. 给 lead 的两个说明

1. **"换种子自动改 UUID" 在这颗种子上不成立**（§4.1）：`seed_uuid()` 要求种子只有一个 APFS 卷 UUID，
   而 CI 交付的 3 GiB 种子带着上一代卷超级块（`3F333DD8…`）→ 标准 `--data-ramdisk` 路径直接报错。
   本镜像用"写入 bind_seed 本来会写的那一行"的方式完成绑定，`4B55ED11` 的验证结果见 §1。若 CI 侧能
   在生成种子时清掉陈旧卷超级块，后续轮次就能回到完全自动的路径（不改种子也能跑的替代办法只有改
   `runtime.py`，属于源码改动，本轮禁止）。
2. **`args` 里没有 `data-reset`，含义是"续用持久化存储"**（`data-persist=2`，595 B 与基线一致）。
   新种子是新卷 UUID，`CONFIG_XNU_OWNER_DATA_VOLUME_UUID` 已改成 `4B55ED11…`；上机时若这台的
   NAND 上仍是 8 GiB 种子的旧卷，是否需要在**首次**引导临时加 `data-reset=1` 让存储窗口换成新种子，
   属于 lead 的上机决策，本轮按任务要求没有加。

