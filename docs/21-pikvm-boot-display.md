# 21. PiKVM 看不到 macOS 启动画面的排查

2026-12-10，参考环境为 Unraid、OVMF/OpenCore、macOS 26.7.1、NullMoth 3.3、32 GiB 来宾内存及 RTX 3060 12 GB（GA106，PCI `10de:2504`，子系统 `10de:1536`）。验证目标是通过 PiKVM 的物理 HDMI 输入观察 macOS 启动过程。

## 判断黑屏发生在哪一段

- 对照启动时，QEMU 的临时虚拟屏幕能显示 macOS 详细启动日志。与此同时，PiKVM 的 C792、TC358743 报告 `TMDS signal detected: no`、`Stable sync signal: no`。约 72 秒后物理 HDMI 恢复，C792 锁定 1080p50，One-KVM 桥接以约 30 fps 输出，并实测采到非黑帧。
- Unraid 将 RTX 3060 标为 `boot_vga=1`。VFIO 读取 PCI ROM 时预期 `0xaa55`，实际返回 `0xc417`。关机后用标准 sysfs ROM 接口读取仍返回 I/O 错误。这个签名错误与固件阶段缺少 HDMI 输出相符。
- 同一轮测到 NVIDIA 的 GSP 初始化约 4 秒；另有独立的 `kvm run failed Bad address` 偶发挂起，不能用启动黑屏推断它的原因。保留宿主日志和来宾启动时间分别定位。

## 从本卡取得 ROM，单次启动验证

1. 备份原 VM 定义。正常停止来宾，确认 QEMU 已退出且显卡仍绑定 VFIO。核对 PCI 与子系统 ID。显卡仍被来宾使用时不要读写其 MMIO。
2. 常规 ROM 接口失败后，本机按 Nouveau 的 PROM 读取实现，临时让 PCI 设备保持运行时唤醒，开启该功能的内存映射，切到物理 PROM 读取窗口。读取后立即恢复影子寄存器、PCI 命令位和电源策略。首次读取全 `ff` 时立即退出；在设备保持唤醒后，连续两次读取 1 MiB 的结果逐字节一致。整个过程未写入显卡 ROM。[Nouveau PROM 实现](https://raw.githubusercontent.com/torvalds/linux/master/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowrom.c)
3. 在主机上检查 `55 aa` 签名、`PCIR` 边界、厂商与设备 ID、映像长度和结束位，以及 x86-64 EFI 引导服务驱动。取两段 PCI 映像共 157,696 字节，前段为传统映像，后段为 EFI 映像。只为 RTX 3060 显示功能的 libvirt PCI `hostdev` 指定本机导出的 ROM，不调整 HDMI 音频功能、OpenCore 或来宾驱动。[libvirt PCI ROM 配置](https://libvirt.org/formatdomain.html#host-device-assignment)
4. 启动后在 PiKVM 侧同时看输入时序、桥接帧和真实画面。用原 VM XML 恢复定义即可撤回 ROM 绑定，下一次启动生效。ROM、完整 XML、NVRAM 与原始截图留在本地。

两次一致的原始 PROM SHA-256 为 `607754cd7a77f9f0b8b34f6ea360fb15b3e0ff8825c3452f1f5cb272ed2d2f9e`，供参考机审核的 PCI ROM SHA-256 为 `60e9fa241e480c865fa60c8d069018af0d1288f3d5551d9404f01cfd77ab0791`。这些摘要只用于识别本次输入和候选输出。

## 实测结果

指定本卡 ROM 后，QEMU 就绪约 1 秒，PiKVM 即锁定 1920×1080。其后直接从 C792 桥接设备采到 macOS 详细启动日志。该帧来自物理 HDMI，试验配置未添加虚拟显卡。

首轮保留 OpenCore 的 `-v`，来宾启动时间较长。后续用复制的 EFI 磁盘和 OVMF NVRAM 做第二次启动，只从 OpenCore 的 `boot-args` 移除 `-v`。解析 plist 后对比确认其余字段一致，官方 `ocvalidate` 1.0.5 检查通过。两次启动的耗时差异不足以单独证明是 `-v` 引起延迟。

| 第二轮时间（本地时间） | 观察结果 |
| --- | --- |
| 17:46:00 | QEMU 报告已启动，直通卡使用本卡 ROM |
| 17:46:14 | 直接从 PiKVM 捕获到苹果标志和进度条 |
| 17:47:09 | SSH 登录成功，macOS 看到 32 GiB |
| 17:47:43 前后 | PiKVM 显示桌面，物理输入为 1080p50。macOS 报告 RTX 3060 在线，启用 Metal 4，四项核心 NVIDIA 扩展均为 3.3 |

第二轮通过后，保留这轮的 ROM、EFI 副本和 NVRAM 副本作为持久定义。原 EFI、NVRAM 与原 XML 成对保留。Qwen4 模型盘在当前运行实例以只读 USB 重新挂载。没有虚拟显卡、宿主重启或显卡固件刷写。

回滚时先正常停止来宾，确认进入 `shut off`，用 `virsh define` 加载本次保存的原 XML，再启动。原 XML 同时恢复原 EFI 和 NVRAM 文件路径，撤回外置 ROM。恢复后可按需重新挂载只读模型盘。

## 复测首帧与连续连接

前一轮的 14 秒是捕获到苹果标志的时间，不能用来确定第一帧。复测时，在 EFI 与 NVRAM 的临时副本上只把 OpenCanopy 的等待时间从 2 秒改成 35 秒，保留本卡 ROM。EFI 副本通过官方 ocvalidate 1.0.5。测试完恢复日常启动定义。

| 时间（本地时间） | 同一 WebRTC 会话收到的内容 |
| --- | --- |
| 18:06:54 | HDMI 断开，显示 `NO SIGNAL` |
| 18:07:20 | 第一张实测的恢复画面显示 QEMU 来宾的 OVMF 启动画面，带 Unraid 标志 |
| 18:07:28 | OpenCore 选盘菜单 |
| 18:08:02 | macOS 白苹果 |
| 18:08:49 | 显示接管时短暂回到占位，随后恢复 |
| 18:10:23 | macOS 桌面 |

C792 桥接在 18:07:17 报告 HDMI 已恢复。250 秒内同一个 WebRTC 接收器解码 7,463 帧，连接全程保持，最大帧到达间隔约 157 毫秒。两次信号中断前后，桥接和 One-KVM 的进程均未重启。该复测证明这组 RTX 3060 ROM 与 OVMF 配置可以在 macOS 接管前输出画面。

日常的 2 秒选盘配置也做了一次冷启动对照。QEMU 于 18:11:34 就绪，C792 桥接在 18:11:35 恢复 HDMI，18:11:39 的第一张 WebRTC 恢复帧同样是带 Unraid 标志的 OVMF 启动画面。延长菜单等待时间有助于看清 OpenCore 选盘内容。2 秒配置的 WebRTC 会话在 200 秒内解码 5,985 帧，最大帧到达间隔 140 毫秒，期间跨过关机掉信号及 macOS 接管时的短暂掉信号。

One-KVM 的 C792 桥接提供固定 1080p30 NV12 帧源，物理输入不可用时继续输出占位，恢复时只重开采集端。WebRTC 和 RustDesk 订阅同一个编码管线。本轮验收覆盖 WebRTC 客户端，尚未用已认证的 RustDesk 客户端验证重连行为。

## 重装时恢复

- **树莓派或 PiKVM 重装。** 启用 C792／TC358743 CSI overlay，确认系统能看到 `unicam-image`，并安装与当前 Pi 内核匹配的 v4l2loopback。安装 One-KVM 主程序及独立的 C792 ARM64 DEB，启用 `one-kvm-c792-continuity.service`，选择 `/dev/video42` 和 NV12。需要沿用 RustDesk 身份、原视频设置或自定义 EDID 时，从私有备份恢复。参见 [C792 1.0 安装包](https://github.com/dixtdf/One-KVM/releases/tag/c792-bridge-v1.0)。
- **Unraid 或 macOS 来宾重装。** 从私有备份恢复这张 RTX 3060 的 GOP ROM、VM XML、OpenCore EFI 与 OVMF NVRAM，核对 XML 的 ROM 路径和显卡 PCI 地址。GOP ROM 让固件阶段能输出 HDMI，C792 包让已有远程会话在信号切换期间继续收到帧。两处分别恢复。
