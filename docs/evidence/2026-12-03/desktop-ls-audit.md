# IN2020 / 20H392：LS 社区对照与 Boot515 参数、方法复核

只读审计。依据是设备端 launchd 实际参数（livecap515-owner-window.log:1013）、同次启动运行记录、构建输入、固定版官方移植指南、上游设备页和社区原作者定版材料。搜索包含 gSessionLock、LSContextInitCommon、LSCopyServerStore、CCSModuleRepository、LS seeding、container metadata；中英文页/派生仓同一实验不重复计数。不是所有设备或所有历史提交的穷尽搜索。

## 命中
- E5 / UMS9621 / 21H461：同名锁实测，不是仅有 logo。原文 https://github.com/Enceka/UniXNU-e5/blob/4643951c8de27ee0a8f4291db4acdca7a46186b7/docs/display-ls-owner-r227.md 第27–33行。R275/R279 JSON 已一并保存。R279 明确区分建库完成、UIApplication、交换完成、可见 UI 四级。不能照搬其锁地址、结构偏移、线程角色或时间阈值。
- raphael / SM8150 / 21H461： https://github.com/UniXNU/UniXNU/blob/20c1f118f31a526bc5ee1c85a1c4b7fb4e210f43/docs/devices/raphael-guowenye.md#L573-L574 同一项目多轮从 LS 等容器签名更新，推进到容器元数据和插件注册；不证明 IN2020 同因。
- alioth/munch 两个索引引用相同退出记录；lsd SIGSEGV 是另一个签名，不能当两个不同锁竞争实测。

## 同机型桌面阳性对照：桌面 boot-gpudiag8.img
桌面原件与 u2/known-good-ipados/boot-gpudiag8.img 复核 SHA256 均为 e4ea9fa35813ed8b94ed6e15af4ad370562e8e928790de36ae3222c0271e125b；由用户确认可进 iPadOS 17 桌面，不是社区 R1 镜像 493568fd… 的同一份二进制，也不是本轮重新上机。提取的 reference-boot.toml:13 配置 setup-skip=1、log=1、data-persist=2、sheng-data-fua=1 与显示/GPU 参数组合。两份初始种子的文件路径清单均无名称命中 LaunchServices/lsdidentifiers/csstore/MobileInstallation；这是名称筛查，不等于排除持久 Data 中的 LS 库。参考机成功那轮没有对应的 Data header、建库完成时刻、lsd 栈或锁 owner 记录，冷启动还是复用此前建好的库未知。此对照证明同机型存在通往桌面的配置；不证明某个参数能解除 20H392 的锁等待。

## 已核错误与差异
1. Boot515 的日志记录 header 3、保留旧持久区、Data runs from the seed（LF359）。mode=2 是许可写窗口，不是已挂上持久 overlay。log=1 开关和 log-reserve 位置配置不能画等号；503/505 都有 header 3，APFS 不能用条数证明窗口移动。不要 reset、刷盘或删库。
2. Boot515 LF500/503/511/512：chronod job 返回30，override写报告0，汇总0。LegacyDisplayProbe.cpp:1186ff,1296–1344 会截断写单服务 overrides，汇总不含上述错误，不能作为服务配置验收。重跑亦非纯只读；同机既有配置不应被写模板替代。只观察 focus 与强制运行是不同变量。
3. 先前 21H461 migration 模板是实错；MIG16 exact=1 已回读改正，不能消除当轮锁等待，不能推出跨启动持久。主观认定设置已完成也不能代替运行时用户态读取。
4. 20H392 donor / Darwin23 内核适配不是同版原生 ABI；实际 syscalls 及 shared-cache 地址需分别绑定。官方 driver-development.md:78–81、records.md:70 要求按 profile 及设备证据分级。
5. 515 实参有 boot-ui-trace=1,boot-progress=2，无 log=1、log-reserve、boot-ui-focus3、boot-ui-follow。缺 focus3 限制 lsd 的深栈覆盖，不等于 lsd 没有启动。官方 log-capture.md:147–150 为参考平台范例。fb-gpu=1 + observe-only 是诊断组合，不是 GPU 呈现验收；不要为 LS 实验同时切换这些开关。
6. Boot515 的触发为精确 PID/地址且单次 try；失败计数、事件数和冻结状态只在成功导出路径打印。分进程序号、无事件时间/跨任务消息关联键，不能拼成请求回复。旧 e5、msgcount、r0 wN、串口断流都不能证明服务死锁。官方展示的诊断页已经可用，应先增加持续可见性，而非增加未验证的启动参数。

建议：不更换 iOS 目标、seed 或存储布局；先审计/停止无条件覆盖，区分冷/暖资格；按固定间隔观测 lsd 的 Info.plist/签名/MCM/插件注册进度与 owner 栈，配对成功发送、接收及回复；未观察到推进 ≠ 死锁。