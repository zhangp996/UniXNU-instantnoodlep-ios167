# 3 GiB seed 首次上机失败 — 2026-12-03 11:49

## 输入

| 项 | 值 |
| --- | --- |
| 镜像 | `in2020-out/Mu-seed3g-adopt.img`（216,559,616 B，构建于 11:34:45） |
| 镜像 sha256 | `26bc1a0825bf69031c006a1754b80ee48c311092a1e36c83470c7c8b6ccb29bc` |
| 种子 | 3 GiB，Data 卷 `4B55ED11-DBF6-42C7-94C8-10DB8D04D65A`（`b2a42e8a…`） |
| 串口日志 | `livecap527-seed3g-adopt.log`（24,005 B，sha256 `0f6c1d20…`） |
| 采集器输出 | `seed3g-adopt-capture.out`（17,829 B，sha256 `aeabd58b…`） |
| 引导方式 | `fastboot boot`，非 flash/reset；采集器 420 s |

该镜像是 11:34 生成的临时变体，没有独立 manifest；镜像哈希和串口输出是它的身份依据。

## 实测序列

1. UFS 初始化；OS `DADD93F8-…` 挂载，SystemCryptex `96096B28-…` 挂载；
2. `NativeUfs: OS volume DADD93F8-… ready`；
3. Data `4B55ED11-…` 挂载（`disk1s1 mounting volume Data`，3 GiB，block count 786432）；
4. 到此日志结束，**没有** launchd cache loader、没有 `Early boot complete`，也没有 panic 行；
5. 11:51:38（开机后约 2 分 10 秒）串口 CDC 消失，采集器连续报
   `Cannot configure port`；设备回到 fastboot。

## 判读

- **事实**：这次 3 GiB 启动在 Data 挂载后没有用户态输出，约 2 分钟后 CDC 端口消失、设备回到 fastboot。
- **对照**：同一天的 8 GiB 运行（`livecap523-slot.log`、`livecap524-legacy.log`）能到
  launchd/backboardd/SpringBoard；因此硬件、UFS 和基本启动链本身仍然可用，失败与
  3 GiB seed/adopt 镜像相关。但 12-03 12:25 的 8 GiB 基线（`livecap528-8g-baseline.log`）
  也在约 179–201 s 丢 CDC 端口——**端口消失本身不是 3 GiB 特有**；3 GiB 的差别是它在
  端口消失前没有进入用户态。
- **推断（未证实）**：3 GiB seed 残留上一代 APFS 卷超级块、构建时手写
  `CONFIG_XNU_OWNER_DATA_VOLUME_UUID` 的路径，可能在 Data 挂载后的用户态初始化里触发
  重置/挂起；没有 panic 文本，无法区分「内核 reset」与「用户态挂起后看门狗复位」。
- **不能据此认定**：不能把这次失败归因到某个具体驱动或某个单一参数；需要干净的
  单卷 UUID 种子或带 `ram-system-watchdog=0` 的对照启动来分隔原因。

## 下一步

1. 桌面工作继续用 8 GiB seed（已到 SpringBoard），3 GiB seed 暂不作为基线；
2. 修 UniXNU 的 seed 生成路径：让 `seed_uuid()` 只取最新检查点，或在 grow 后清理陈旧
   卷超级块；交付前在 CI 断言种子只有一个卷 UUID；
3. 换干净种子后重跑一次，并用更长采集（含 watchdog 开关）确认是否进入 launchd。
