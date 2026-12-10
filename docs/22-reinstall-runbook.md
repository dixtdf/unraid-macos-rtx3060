# PiKVM 与 macOS 直通环境重装手册

这套环境有两个相互独立的恢复点。RTX 3060 的 GOP ROM 决定虚拟机固件阶段能不能把画面送到 HDMI。One-KVM 的 C792 桥接决定 HDMI 掉线或分辨率切换时远程会话是否继续收到固定格式的视频帧。重装时两处都要恢复。

## PiKVM 重装

1. 在 Raspberry Pi OS 64 位系统启用 C792 使用的 TC358743 CSI overlay。当前验证配置是 `dtoverlay=tc358743,media-controller=0`。重启后执行 `v4l2-ctl --list-devices`，确认列出 `unicam-image`。
2. 安装与当前内核匹配的 `v4l2loopback-dkms`，确认 `modinfo v4l2loopback` 成功。设备需要使用 `/dev/video42`、`video_nr=42`、`exclusive_caps=1` 和 `card_label=C792-NV12`。
3. 从 [One-KVM C792 Release](https://github.com/dixtdf/One-KVM/releases/tag/c792-bridge-v1.0) 下载 `one-kvm_0.2.8+custom.3.platform.4_arm64.deb`、`one-kvm-c792-bridge_1.0_arm64.deb` 和 `SHA256SUMS`。
4. 先核对 SHA-256，再安装桥接和主程序。

```sh
sha256sum --check SHA256SUMS
sudo apt install ./one-kvm-c792-bridge_1.0_arm64.deb
sudo systemctl daemon-reload
sudo systemctl enable --now one-kvm-c792-continuity.service
sudo apt install './one-kvm_0.2.8+custom.3.platform.4_arm64.deb'
```

5. 在 One-KVM 设置中选 `/dev/video42`，像素格式选 `NV12`。

```sh
systemctl is-active one-kvm one-kvm-c792-continuity.service
journalctl -u one-kvm-c792-continuity -b --no-pager
```

包内默认 EDID 的首选模式是 720p60，并声明 1080p50。当前硬件已经验证过的 EDID 可以私下放到 `/etc/one-kvm/c792-edid.hex`，启动时会优先使用它。不要把本机采集的 EDID、One-KVM 数据库、RustDesk 身份或密码提交到仓库。

## Unraid 与 macOS 来宾重装

从私有备份恢复与这张显卡匹配的 PCI ROM、完整 VM XML、OpenCore EFI 和 OVMF NVRAM。XML 中的 ROM 路径必须指向本机保存的 ROM，PCI 地址要与当前 RTX 3060 一致。不要刷写显卡固件。先在临时 VM 定义上验证 PiKVM 能看到固件和 OpenCore，再切换到日常定义。

本次验证的 RTX 3060 识别信息是 PCI `10de:2504`、子系统 `10de:1536`。原始 PROM SHA-256 是 `607754cd7a77f9f0b8b34f6ea360fb15b3e0ff8825c3452f1f5cb272ed2d2f9e`，供 libvirt 使用的 PCI ROM SHA-256 是 `60e9fa241e480c865fa60c8d069018af0d1288f3d5551d9404f01cfd77ab0791`。部署前逐字节核对这两个摘要和备份来源。

## 验收顺序

先观察 C792 输入时序，再观察远程视频会话。启动 macOS 时，期望顺序是固件画面、OpenCore、白苹果和桌面。若 HDMI 尚未恢复，远程会话应显示 `NO SIGNAL` 占位，而不是要求重新连接。HDMI 恢复后应回到实时画面，桥接进程的 MainPID 不应变化。

本次环境已经用同一 WebRTC 会话跨越 HDMI 掉线和 macOS 显示接管。RustDesk 与 WebRTC 共用编码源，RustDesk 客户端仍需在目标环境用已认证会话单独验收。

