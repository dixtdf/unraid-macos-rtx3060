# 6. 验收与常见问题

每次修改 EFI、XML、驱动、BAR 或身份后分别验证，不要把“能看到桌面”当作全部完成。初装结论在 [1.1.0 实测记录](../results/observed-2026-10-09.json)，历史升级复测在 [1.9.0 实测记录](../results/observed-2026-10-11-1.9.0.json)和 [1.10.0 实测记录](../results/observed-2026-10-11-1.10.0.json)。本轮 [1.13.0 实测](../results/observed-2026-10-11-1.13.0.json)与[仅回退驱动至 1.9.0 实测](../results/observed-2026-10-11-rollback-1.9.0.json)独立记录，最终完整冷备 / 冷启动通过；不能把旧通过结果照抄为新一轮结论。过程见[第 11 章](11-driver-upgrade-1.13.0.md)，执行和交接见[通用升级流程](12-driver-upgrade-runbook.md)。

## 基础检查

```bash
bash scripts/macos/verify-system.sh
```

应看到 macOS 15.8.1 / 24H32、16GiB、10 核 / 20 线程、RTX 3060 12GB / Metal 3、1 个 AppleSMC、客户机 VNC 监听。网卡检查 `en0` 与 `IOBuiltin=Yes`。若输出有多个接口，逐个对应名称，不要只看第一条 `IOBuiltin`。System Profiler 输出也可能包含显示器序列号，公开前再检查，不直接上传完整原始日志。

## 原生 Metal 与视频像素验收

把本仓库复制到 macOS，在已安装 Apple Command Line Tools 的情况下：

```bash
bash scripts/macos/run-native-tests.sh
```

首次缺少 clang 时可通过 `xcode-select --install` 完成安装；脚本不会自动下载工具。结果写入被忽略的 `local/native-tests/`。

`metal-acceptance.m` 枚举设备并选择 NVIDIA，验证缓冲区复制、运行时编译的 256 元素计算及 64×64 渲染像素。本次三项均通过。它没有测完整 Metal 一致性、大规模分配、游戏 / Blender / 浏览器 / 长时间稳定性。

`video-acceptance.m` 使用强制硬件或强制软件的 VideoToolbox 编码，再分别要求硬件 / 软件解码，与原始彩色 YUV 帧比较平均绝对误差（MAE）。**进程退出 0 只表示生成了报告，不表示所有编码路径通过。** 必须同时检查 API 状态、实际硬件标记、输出帧数和像素误差。

| 1.1.0 / 1.9.0 输入路径 | 解码路径 | 对应版本结论 |
| --- | --- | --- |
| H.264 硬件编码 | 硬件解码 | 短片段像素验收通过 |
| H.264 软件编码 | 硬件解码 | 通过 |
| HEVC 硬件编码 | 硬件 / 软件解码 | **失败**：API 成功但 MAE 约 120–125，画面错误 |
| HEVC 软件编码 | 硬件 / 软件解码 | 通过；硬件解码 MAE Y≈0.144、UV≈0.082 |

1.1.0 初装记录为 1280×720、30fps、3 帧；1.9.0 升级复测使用同分辨率与帧率，每条路径 30 帧。当前测试源码也使用 30 帧。这些短片段不代表 4K、HDR、低延迟、长片段、所有 profile 或所有软件已验证。HEVC 硬件编码不能列为“支持成功”。1.1.0 还观察到 H.264 码率控制参数被接受但驱动使用固定 QP 23；1.9.0 没有复测码率调节。

另一个兼容问题：强制硬件的 `VTCopySupportedPropertyDictionaryForEncoder` 返回 `-12908`，虽然创建会话后的属性字典能查询。这会影响依赖前置能力探测的第三方程序。

1.10.0 和本轮 1.13.0 在 RTX 3060 上的 H.264 / HEVC 强制硬编码创建均返回 `-12908`，属于不可用；没有生成硬编输出，不能写成像素失败。各轮 Apple 软件 H.264 → NVIDIA 硬解 30 帧通过，Y MAE≈0.075306、UV≈0.035875；软件 HEVC → 硬解通过，Y≈0.144259、UV≈0.082181。软件回退历史见 [1.10.0 升级](10-driver-upgrade-1.10.0.md)，本轮状态见 [1.13.0 记录](11-driver-upgrade-1.13.0.md)。

1.10.0 和本轮 1.13.0 分别运行 `tests/native/opencl-acceptance.c` 两项正确性探针：1009 元素向量计算、17×64 局部内存与 barrier 归约均为零错误。编译命令见升级章节；未运行完整 OpenCL 基准。

1.13.0 的 GlideBeam 生产自测自动选中 Apple 软件 H.264，1920×1080、30 帧，像素及帧回调检查通过；真实 30 秒动画传输实际显示 819 帧，Windows GPU 解码，末次采样 FPS 29.767。这个实测与生产硬编可用是不同结论。Mac 编码、Windows 解码在客户端信息面板分列显示；网络 RTT、首帧时间、CPU wall 解码 / 提交 / Present 时间不等于端到端操作延迟。本轮没有注入输入，也没有完成 VNC 桌面内容验收。

## 本轮回退 1.9.0 后的取舍

1.9.0 仅驱动回退后，53 项包内 manifest、42 项已安装 Library payload 和准确版本 marker 均通过，四 kext 与 SMC 服务正常；Metal 三项通过。OpenCL 可枚举设备，但设置向量内核参数时返回 **-49**，向量和归约都没有执行，因此 0 mismatch 不能作为通过。

HEVC 硬编 API 成功但像素严重失败：NVIDIA 硬解 Y MAE 125.5148 / UV MAE 127.7078，Apple 软件解码也失败。Apple 软件 H.264 → NVIDIA 硬解 Y MAE 11.3773 / UV MAE 5.4507，仅在旧通用测试 `<12` 阈值内，不能据它宣布完全正确或所有 H.264 输入兼容。

GlideBeam 生产路径单独通过：实际 NVENC H.264，1920×1080 可见高度 / 1088 编码高度布局处理，30 帧颜色、移动标记、强制 IDR 与回调所有权检查通过；Windows 30 秒实际显示 1374 帧，GPU 解码、后段采样 FPS 56.514。该路径优先于简单编码器枚举判断：初始列表没列出 NVENC，但强制硬编实际创建成功，硬件标志为真。本轮没有修改通用测试阈值，也没有将局部通过改写成全功能验证。

## 排障顺序

| 现象 | 先检查 | 已验证的处理 / 边界 |
| --- | --- | --- |
| 总是进入 Recovery | XML 附加磁盘、OpenCore picker | 安装完成后移除 Recovery 盘，保留 EFI 和系统盘 |
| `EB.MM.AKMR` / `EB.M.BAPr2 Err(0xE)` | 实际引导 config | `ProvideCustomSlide=true`；不要盲目指定 slide=0 |
| PCI 识别但显卡没有加速 | boot-args、SIP 数据、IONDRVSupport、kext / KC、Metal 注册 | 按驱动章节逐项验证，不仅看 PCI 名称 |
| 启动慢、分配失败 | 宿主机 BAR1、MMIO、GPU 是否已被占用 | 实测 8GiB BAR1 有效；调整必须发生在 VM 启动前 |
| Unraid VNC 黑屏 | 显卡是否已接管 | 改用客户机 VNC；确认物理显示器与输出 |
| PiKVM 只在 macOS 接管显卡后有画面 | 采集端 HDMI 信号、VFIO PCI ROM 签名、显卡的 UEFI ROM | [第 21 章](21-pikvm-boot-display.md)记录从同一张卡提取 ROM 后的实测 |
| 客户机 VNC 不通 | IP、5900 listener、共享授权、DSM / 地址格式 | 先网络后认证；不要同时改驱动与远控客户端 |
| 关机后 QEMU 不退出 | AppleSMC IOService 数量、panic 日志 | 保留 QEMU SMC，加入 `-vsmccomp`，重新验证 |
| CPU 显示 Unknown / 16 核 | ES 型号、sysctl 实际核数、QEMU APIC 信息 | 实际 10 / 20；目前名称未修复，无需加入失败的伪装 |
| 鼠标键盘消失 | XHCI ports、USB 控制器 / 输入设备 | 保持实测 `ports=4`，不要改为 15 |
| ROM / UUID 文本看似不同 | Vendor GUID、字节序、XNU UUID 派生 | 私下与本地配置核对，不重新随机生成身份 |
| Apple ID 验证失败 / 未知错误 | 实际身份、内建 en0、时间 / 网络、Anisette / DeviceCheck 日志与 VMM 检测 | [第 13 章](13-apple-id-troubleshooting.md)记录本机的可选修补与用户登录成功；不把错误码当唯一根因 |
| Apple ID 修补后 guest-ping 失败 | AppleQEMUGuestAgent 日志、hv_vmm_present 的值、已有代理连接基线 | 本机确认 sysctl 名称交换使内置代理退出；正常关机 / 重启另测，不声称所有 VM 工具仍可用 |

排障前保留原配置和日志。公开 Issue 时仅分享版本、设备 ID、脱敏错误片段和测试结论，不包含账号、密码、序列号、MLB、UUID、ROM、MAC、私网地址或完整 XML。
