# macOS 虚拟机本地编程模型对照

2026-12-11，在 Intel macOS 26.7.1 来宾、32 GiB 内存和直通 RTX 3060 12 GB 上实测。所有推理使用现有 llama.cpp b13132 的 NVK Vulkan 构建。此次优先选 **Qwen4-35B-A3B GSQ-RCO IQ2_S** 做日常编程，保留原 Q4_K_M 启动器做对照。

## 本机实测

| 模型 | CPU 专家层 | 全部断言通过的题目 | 通过断言 | 预填充 tok/s | 生成 tok/s | 请求耗时中位数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen4 Q4_K_M | 22 | 5/7 | 32/35 | 13.77 | 12.40 | 18.38 秒 |
| Qwen4 GSQ-RCO IQ2_S | 8 | 6/7 | 33/35 | 37.29 | 20.82 | 17.26 秒 |
| Qwen4 GSQ-RCO IQ3_XXS | 10 | 5/7 | 30/35 | 40.99 | 20.02 | 17.10 秒 |
| Qwen3.8-27B UD-IQ3_XXS | 0，稠密模型 | 5/7 | 27/35 | 29.10 | 9.06 | 31.51 秒 |

七道题覆盖区间合并、分片、补丁操作、退避、事件去重、安装回滚和依赖检查。先用七份参考实现验证 35 项断言，再让各模型用同一提示词和输出预算独立作答。任务正确需要该题的全部断言通过。预填充和生成速度均以总 token 数除以该阶段总耗时，请求耗时包含预填充与生成。推理为单路，四组均完成七个请求，测试期间各自前后的交换区使用量相同。

IQ2_S 独立解出 Q4_K_M 没完全通过的区间合并和去重，安装回滚只过 2/4，Q4_K_M 在该题全过。IQ3_XXS 的区间合并触及 512 token 上限，回滚题没通过。Qwen3.8-27B 的退避题在 512 token 时尚未完成。最初评分器误拦了合法的 `set.add` 和 `list.reverse`，放行这两个方法后，对全部原始答案按同一规则重评，表内采用重评结果。

另用 IQ2_S 配置 8192 上下文，送入 1714 个提示 tokens 并连续生成 192 tokens。预填充为 89.06 tok/s，生成为 19.48 tok/s，输入无截断。该次只检查较长输入的吞吐与运行情况。七题的准确率仍限于小样本，尚未覆盖大型仓库和多轮工具调用。

## 复测配置与模型来源

统一参数为 `--device Vulkan0 -ngl all -fit off --no-repack --load-mode mmap -t 6 -tb 6 -c 2048 -b 128 -ub 32 -fa auto -np 1`。逐模型设 `--n-cpu-moe` 为表内数值，未启用 MTP 或 DFlash2。温度 0，种子 1234，上限 512 tokens，关闭 thinking，逐题提交且不复用提示缓存。Q4_K_M 使用原模型盘的三分片。两个 GSQ-RCO 使用同一 Q8_0 n-gram 词表，各自以正确的第二分片文件名链接到词表。Mac 下载优先用 ModelScope，下载后对照固定 Hugging Face 版本的 SHA-256。评分器、启动参数和原始 JSONL 保存在来宾的 `~/.local/share/qwen4-gsq-bench/`。

- [Qwen4 GSQ-RCO 固定版本与分片](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/tree/5ad37d0645bfce69cab202c1077fad1243e25bed) · [ModelScope 镜像](https://www.modelscope.cn/models/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF/files)
- [Qwen3.8-27B 量化固定版本](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/tree/4af51b3542f775b0a8e4b310bfb3f17e01c306c9)

在本机运行 `bash ~/.local/share/qwen4-gsq-bench/run.sh IQ2_S` 可复跑这一组。原 `~/.local/bin/qwen4-3060` 仍指向 Q4_K_M，直接调用即可复用原配置。正式比较采用服务端收到的 token 计时，与此前 CLI 的单条测速口径不同。

## Qwen3.8 的上游成绩

Qwen 官方对照图中，Qwen4-35B-A3B 的 DeepSWE 1.1 为 61.8，Qwen3.8-Flash-Next 为 58.7，Qwen3.8-27B 为 42.2。Flash-Next 在 FrontierCode-AA 2.0 得 27.1，Qwen4 为 16.1。Flash-Next 是 125B MoE，另外还有 51B n-gram 嵌入与 4B MTP，公开 GSQ-RCO 的 IQ2_XS 文件合计约 68 GB。本机只测试了 27B 量化。 [Qwen4 官方对照图](https://qianwen-res.oss-cn-beijing.aliyuncs.com/qwen4-35ba3b/score.png) · [Flash-Next 模型卡](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) · [公开量化大小](https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF)

## IQ2_S 推测解码复测

使用本章前三道编程题测试内置 MTP，生成速度仍按三个请求的总 token 数和总解码时间计算。

| 配置 | 生成 tok/s | 断言通过 |
| --- | ---: | ---: |
| 8 层 CPU 专家，普通解码 | 20.64 | 15/15 |
| 4 层 CPU 专家，普通解码 | 24.79 | 15/15 |
| 4 层 CPU 专家，MTP 深度 4 | 37.01 | 15/15 |

MTP 接受 548/736 个草稿 token，三道题的生成速度分别为 33.33、43.92 和 50.31 tok/s。三题中两题的输出文本和普通解码有差异，断言结果相同。独立的 `llama-bench tg128` 测试中，8、4、0 层 CPU 专家分别为 21.55、22.26 和 22.33 tok/s，每组两次。全部专家放 GPU 的短基准相对 4 层配置仅增加约 0.3%。

加速设置使用 `--n-cpu-moe 4 --spec-type draft-mtp --spec-draft-n-max 4`，由当前 GGUF 内置的 MTP 层生成草稿。原启动器可用于回退。MTP 结果限于当前 Vulkan 构建和三道题。 [Strata CUDA 对照](https://github.com/Niko1221/Strata/releases/tag/v0.2.29)

## Intel macOS RustingStrata 调优

在同一 macOS 来宾、NullMoth 3.4.1 和 RTX 3060 上，使用本机移植的 RustingStrata 1.8.2、同一 IQ2_S 主权重和 Q8_0 词表复测前三道题。全部成功组采用单路、温度 0、相同提示词和 512 token 输出上限。生成速度按三题总生成 tokens 除以生成耗时计算，请求时间从客户端统计，模型加载排除在外。

| 配置 | 生成 tok/s | 三题总耗时 | 断言 |
| --- | ---: | ---: | ---: |
| 原 RustingStrata MTP 4 | 45.62 | 23.11 秒 | 15/15 |
| MTP 4 加专家预取，三次 | 57.63 / 57.84 / 58.15 | 21.99 / 21.04 / 21.41 秒 | 各 15/15 |
| 同配置复用上一轮专家分布 | 57.19 | 16.43 秒 | 15/15 |
| MTP 4、256 分块、320 MiB 余量、专家预取 | 55.01 | 17.14 秒 | 15/15 |
| MTP 6 / MTP 8 | 39.73 / 40.76 | 21.89 / 21.20 秒 | 各 15/15 |

复跑最快配置设 `STRATA_MOE_PREFETCH=1 STRATA_VK_NO_COOP=1 STRATA_VK_NO_TQ=1`，使用 `--mtp 4 --ctx 2048 --chunk 128 --threads 6 --kv f16 --parallel 1 --vram-margin 512`。最好一轮的三题生成速度为 52.95、76.43 和 61.54 tok/s。条件渲染保持开启。FP16 协作矩阵试跑在预热触发 GPU 设备丢失，排除该配置。独立传输队列的一次成功试跑为 56.51 tok/s。这里的 15/15 只覆盖原来的区间合并、分片和补丁操作。

构建源为 `441c65b1843118e764216cf3af4af5eb82ee3f31`，本地补丁接受驱动保证的固定 32 宽度 subgroup。脚本和 JSONL 原始结果保存在 Mac 的 `~/.local/share/rustingstrata-macos/`，不改原启动配置。 [RustingStrata 1.8.2](https://github.com/RustingStudio/RustingStrata/tree/v1.8.2)

## 同一张 RTX 3060 的 Linux Docker 对照

临时把 RTX 3060 交给 Unraid，使用已经安装的 NVIDIA 580.196.07 驱动运行 Strata 0.2.29 CUDA 13（推理引擎 0.1.77）。使用同一 IQ2_S 主权重和 Q8_0 词表，打开 MTP，设置 2048 上下文和单路并发，沿用同一组三道题、温度和输出上限。容器镜像使用 amd64 摘要 `sha256:a6a07436053436eda13ee8b6905b149ba6e466eb68a8a3180ee4f3238198cb8e`。 [Strata 0.2.29](https://github.com/Niko1221/Strata/releases/tag/v0.2.29)

| 题目 | 生成 token | 解码耗时 | 生成 tok/s | 断言通过 |
| --- | ---: | ---: | ---: | ---: |
| 区间合并 | 451 | 3.518 秒 | 128.2 | 5/5 |
| 分片 | 146 | 0.925 秒 | 157.9 | 6/6 |
| 补丁操作 | 345 | 2.753 秒 | 125.3 | 4/4 |
| 合计 | 942 | 7.196 秒 | 130.91 | 15/15 |

三题累计处理 330 个输入 token，预填充为 403.42 tok/s，未命中提示缓存。生成速度约为 Mac 最快复测轮的 2.25 倍。Linux 数据来自一次测试，输出长度和提示缓存命中与 Mac 不同，速度差也包含两套推理引擎和后端的影响。测试结束后移除临时容器，将显卡重新绑定 `vfio-pci`，启动 Mac 并核实了 SSH、NullMoth 3.4.1 和只读模型盘。

## Linux Docker 的 256K 基准

同一台 Unraid 宿主、同一张 12 GB RTX 3060，Strata 继续使用 0.2.29、CUDA 引擎 0.1.77、IQ2_S 和 MTP。设置 262,144 上下文、int8 KV 和单路生成。依次复测区间合并、分片和补丁操作。短题无缓存的一轮为 126.93 tok/s，复跑有提示缓存时为 136.32 tok/s，复跑通过 15/15 项断言。

在冷缓存下送入 249,995 个输入 token，限制连续生成 256 token。预填充 1,674.3 tok/s，生成 73.7 tok/s，端到端耗时 153 秒。模型成功复述提示开头的校验码。该请求主要测量长输入下的吞吐和校验码召回。

### Basalt Ampere 分支

同一台 Unraid 和同一张 RTX 3060 使用 CUDA 13.0.2 将 Basalt 0.6.2 社区分支 `028626b45074ec0330590181c04ded4ed141d303` 编译成 Linux `sm_86` 构建。运行社区提供的 UD-Q4_K_M + MTP 包，模型仓库版本 `890c27e7dcb5e86f89834d975402dc44da2f47f7`，SHA-256 `81a64183b78259e459b0ac6042ecff1fe9efe27b7b079921a935c9176a648b71`。Basalt 使用 262,144 上下文、int8 KV、单路、MTP 深度 2、4096 预填充分块和 700 MiB 显存余量。包的显示名写作 Qwen3.8-Flash-Next，权重元数据和分片来源对应 Qwen4-35B-A3B。 [分支源码](https://github.com/ildargiv/basalt-3060-12gb/tree/028626b45074ec0330590181c04ded4ed141d303) · [模型包](https://huggingface.co/ildargiv/Qwen4-35B-A3B-Basalt-sm86-3060-12gb/tree/890c27e7dcb5e86f89834d975402dc44da2f47f7)

| 配置 | 区间合并 | 分片 | 补丁操作 | 三题生成 | 断言 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Basalt | 60.2 | 62.1 | 72.6 | 62.06 tok/s | 14/15 |
| Basalt `--mmap-experts` | 29.6 | 38.8 | 52.5 | 33.16 tok/s | 14/15 |
| Basalt `--kv-resident 20480` | 56.0 | 60.8 | 66.8 | 58.34 tok/s | 15/15 |

单题列单位为 tok/s。三题速度以总生成 token 除以总解码时长。基线和 `--mmap-experts` 均错在区间合并的同一项断言，近 250K 输入均被 KV 池拒绝（HTTP 500）。`--kv-resident 20480` 让较早的 KV 单元留在显存，其余放入主机内存。该配置在冷缓存下处理同样的 249,995 个输入 token，预填充为 1,747.3 tok/s，生成 256 token，速度为 39.1 tok/s，端到端耗时 149.7 秒，正确找回开头校验码。Strata 同一请求的生成速度为 73.7 tok/s。两套引擎使用不同量化权重，比较的是整套部署配置。

### Strata DFlash2

在同一台 Unraid 的 RTX 3060 12 GB 上，以独立 Docker 容器复测 Strata 0.2.29、CUDA 引擎 0.1.77。保留 GSQ-RCO IQ2_S、262,144 上下文、int8 KV、显存驻留 16,384 个 KV 位置和单路。草稿模型换成 RadixArk DFlash2，启用 Q4_0 权重和 Q4_0 selector，设请求草稿窗口为 6、置信阈值为 0.35、取样点为 block-input。加载同一模型的草稿词表，禁用 MTP 回退。引擎日志确认 DFlash2 已启用且未加载 MTP。 [Strata 版本说明](https://github.com/Niko1221/Strata/releases/tag/v0.2.29) · [DFlash2 权重版本](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2/tree/e2d573467f835d61d460885e34eb2b0fdd52f187)

| 配置 | 区间合并 | 分片 | 补丁操作 | 三题生成 | 断言 |
| --- | ---: | ---: | ---: | ---: | ---: |
| MTP | 128.2 | 157.9 | 125.3 | 130.91 tok/s | 15/15 |
| DFlash2 | 113.9 | 147.7 | 122.2 | 121.15 tok/s | 15/15 |

三题均无提示缓存，速度为总生成 token 除以总解码时长。表中的 MTP 分数取自保留逐题计时的一轮，与前面记录的 126.93 tok/s 来自不同轮。DFlash2 的短题生成速度比表内 MTP 低 7.5%。接近 256K 的同一冷缓存请求处理了 249,995 个输入 token，两个配置均生成 256 token，并找回开头的校验码。DFlash2 在第三行写出校验码，未遵循将校验码单独写在首行的指令。

| 配置 | 长输入预填充 | 长输入生成 | 端到端耗时 |
| --- | ---: | ---: | ---: |
| MTP | 1,674.3 tok/s | 73.7 tok/s | 153.0 秒 |
| DFlash2 | 1,662.1 tok/s | 38.3 tok/s | 157.3 秒 |

DFlash2 的草稿 token 接受率在三道短题合计为 78.2%，在长输入为 65.3%。长输入的解码速度比 MTP 低约 48%，整条请求耗时相差约 4.3 秒，因为近 250K 的预填充占用约 150 秒。以上正确性数据覆盖三道题及一条长输入的校验码召回。

### Betelgeuse 0.10.0

使用官方 Linux x86_64 CUDA 13（SM86）发布包和 Sagittarius-A MXFP4 草稿，先以同一份 GSQ-RCO IQ2_S 测试 262,144 上下文、BasinKV NVFP4。补上上游配置的 `--n-cpu-moe 25` 后，主模型和专家缓存可装入，初始化仍失败，报 `BEL_QSA_HOST_MIB requires a CUDA backend with tiled QSA support`。检查发布包的 CUDA 库确认其后端能力检查直接拒绝 I32 selector。v0.10.0 的 CUDA 源码仅在启用 CUB 且 `CUB_VERSION == 300304` 时编入该 selector。因此该发布包的 BasinKV 测试未产生有效请求。 [Betelgeuse 版本说明](https://github.com/Betelgeuse-AI/Betelgeuse/releases/tag/v0.10.0) · [CUDA selector 源码](https://github.com/Betelgeuse-AI/Betelgeuse/blob/v0.10.0/ggml/src/ggml-cuda/lightning-indexer.cu)

常规 Q4_0 KV 路径可以在同一发布包上运行。保留 262,144 上下文、IQ2_S、单路、25 层专家由 CPU 承担，并使用 Sagittarius-A 和批量校验。三题无缓存解码分别为 59.14、105.41、125.00 tok/s，合计 71.89 tok/s，15/15 项断言通过。同一份长输入仍是 249,995 个输入 token 和 256 个输出 token。预填充为 1,458.5 tok/s，生成为 17.45 tok/s，耗时 186.4 秒。回答在第一行写出校验码。

为验证 BasinKV，使用 Betelgeuse 提交 `c4a4d2fb0e77171046e83e90717ae90d179ae30a` 与 CCCL 3.3.4（提交 `413d2efd811ebb2ca0333a281d04a2de838ecad6`），在 CUDA 13.0.2 下只重编 SM86 的 `libggml-cuda`。输出库的 SHA-256 为 `3b430b99e4c7ba817fbb65989178cbb0b7b9359b7baae74b76ffe87a2fcf5105`。独立测试容器使用该库，宿主 NVIDIA 驱动和生产容器配置沿用原设置。日志确认 BasinKV 的 NVFP4 缓存启用并在主机内存保留 1,440 MiB 历史数据。短题三项分别为 67.22、87.64、58.50 tok/s，合计 67.65 tok/s，15/15 项断言通过。长输入处理 249,995 token 并生成 256 token，预填充为 877.8 tok/s，生成为 24.50 tok/s，耗时 295.5 秒。输出重复数字 `3`，未找回校验码。这与上游记录的 GSQ-RCO 在 BasinKV LONG 路径超过 32K 后可能退化一致。现有 `qwen4` 网关沿用 Strata MTP。 [Betelgeuse 模型兼容说明](https://github.com/Betelgeuse-AI/Betelgeuse/blob/v0.10.0/docs/models.md)

## Mac 与 Unraid 网络测速

macOS 来宾的 VMXNET3 网卡报告 1000baseT 全双工。用宿主机和来宾之间的 TCP 连接从内存发送 256 MiB，来宾到宿主机为 4113.3 Mbit/s，宿主机到来宾为 496.6 Mbit/s。这条连接在宿主机内部转发，可以超过物理网口协商速率。之前经过 Windows 中转的双段 SSH 文件传输约为 13–14 MB/s。直测确认来宾链路可突破 100 Mbit/s，尚未定位中转路径上的具体瓶颈。
