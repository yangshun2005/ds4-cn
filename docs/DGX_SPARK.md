# DGX Spark

[README](../README.md) | [入门指南](../README.md#start-here)

使用该机器的 NVIDIA 驱动和 CUDA 开发工具包；构建需要 `nvcc` 和 cuBLAS。构建前先确认 `nvidia-smi` 能看到 GPU。

## 构建与运行

```sh
make cuda-spark
./download_model.sh ds4f-q2
./ds4 --cuda
```

构建目标为 GB10（`sm_121a`），并启用 Blackwell 专用内核。单台 Spark 上不要使用 `--cuda-tensor-parallel`。加载模型前先停止其他推理服务，避免争抢内存。完成后恢复你停止的服务。

## DeepSeek V4.1 Flash

单台 128 GB Spark 上，Q2 需要 SSD 流式加载：

```sh
./download_model.sh ds41f-q2
./ds4 --cuda -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf \
  --ssd-streaming --ctx 32768
```

文件为 341 GiB，其中 189 GiB 是仅存于磁盘的 Engram 表。请将其放在快速的本地 SSD 上。专家缓存自动确定大小；为其他程序和上下文留出内存。`ds4-agent` 和 `ds4-server` 使用相同选项。

两台 Spark 也可以各保留一半专家，使用[网络张量并行](DISTRIBUTED.md#tensor-parallelism-between-two-sparks)。两台都需要在本地 SSD 上保存完整的 GGUF。V4.1 [DSpark](SPECULATIVE_DECODING.md#deepseek-v41-flash-dspark) 在单台 Spark 上配合 SSD 流式加载可用，或在两台 Spark 上配合张量并行可用。先从普通解码开始，它在我们的 [1214 测试](DISTRIBUTED.md#deepseek-v41-flash-1214)中更快。V4.1 视觉需要 Metal。[模型指南](MODELS.md#deepseek-v41-flash)介绍了思考级别和单独的 Metal 配置。

2026 年 9 月 13-14 日，Q2 SSD 配合自动缓存大小：一次 3,241 token 的 `/read README.md` 预填充达到 93-96 t/s，此前为 49-54 t/s，分配上下文为 32K。无需额外参数。另一次 64 GiB 缓存预算、64K 分配上下文的运行中，32K 初始预填充达到 384 t/s，3.2K 追加达到 88 t/s。这些是 SSD 流式加载的 V4.1 结果，不是常驻 V4 Flash 的数据；速度取决于提示长度和专家缓存。自动缓存的 256 token 回复测试解码慢约 5%，但预填充加回复从约 87 秒降至 59 秒。测试条件和更长上下文的测量见 [QA 记录](../QA_BEFORE_RELEASES.md#cuda-ssd-streaming)。

2026 年 10 月 2 日，两台 Spark 通过直连 RoCE 链路，Q2 单会话测得 **21.8 t/s**：1K 提示、64K 分配上下文、2,048 个教师强制解码 token，未启用推测解码。

| 工作 | 速度 |
| --- | ---: |
| 全新 32K 预填充 | 411 t/s |
| 32K 后追加 8K | 314 t/s |

两次运行均使用 64K 分配上下文，每个前沿 512 个解码 token；这些更长上下文下的解码约为 18 t/s。Engram 表保留在磁盘上。

解码批处理从五个就绪会话开始；更小的组按顺序执行。早先的八会话参考约为 **28 聚合 t/s**，不是每客户端速度。工作负载和内存限制见[网络 TP QA 记录](../QA_BEFORE_RELEASES.md#cuda-network-tensor-parallelism)。

## 两台 Spark 上的 Flash 0731

[网络张量并行](DISTRIBUTED.md#tensor-parallelism-between-two-sparks)也支持 Flash 0731 Q2 和 MXFP4，包括配合相应支持文件的 DSpark。每台主机保存约 45 GiB 的 Q2 权重或 77 GiB 的 MXFP4 权重，外加上下文和运行时缓冲区。MXFP4 需在两台主机上下载 `ds4f-mxfp4`。

2026 年 10 月 2 日，Q2，直连 200 Gb/s RoCE，64K 分配上下文：105 token 的英文散文提示解码 512 token 达到 **26.0 t/s**，未启用推测解码。全新 32K 预填充达到 **618 t/s**；追加 8K 达到 **610 t/s**。这些更长前沿下的普通解码约为 19 t/s。这些是单次测量，不是发布中位数。

2026 年 10 月 4 日，匹配 0731 DSpark 支持，默认推测设置，温度为零，64K 分配上下文，生成 512 token。两种格式都在两个 rank 上通过 RDMA 使用草稿模型。以下为每种情况两次运行的中位数（MXFP4 散文为四次），包含首个 token 或块。基准测试进程运行在性能核上（`taskset -c 5-9,15-19`）：

| 权重 | 提示 | DSpark |
| --- | --- | ---: |
| Q2 | 英文散文，105 token | 44.0 t/s |
| Q2 | C 哈希表，31 token | 83.3 t/s |
| MXFP4 | 英文散文，105 token | 41.7 t/s |
| MXFP4 | C 哈希表，31 token | 75.6 t/s |

单台 Spark 上，相同的 Q2 散文和编码提示配合 DSpark 达到 23.4 和 44.0 t/s。这些是特定工作负载的测量，不是承诺的加速；草稿接受率低时仍可能更慢。启用 DSpark 后，上述测量设置自动生效；推测解码本身仍需手动开启。

## Qwen3.8 Flash Next

Q2 和 Q4 都能装入单台 Spark。构建后：

```sh
./download_model.sh qwen38-q2
./ds4 --mtp --ctx 32768
```

Q2 常驻 41.73 GiB 权重；Q4 常驻 69.74 GiB。两个 GGUF 还包含 95.37 GiB 的 BF16 n-gram，直接从 SSD 读取。为上下文和运行时缓冲区留出空间。视觉、原生 agent、服务器 API 和文本会话检查点在 CUDA 上可用；见 [Qwen 设置](QWEN38_FLASH_NEXT.md)。

2026 年 9 月 15 日，单台 Spark 上的 Q2：16K 预填充达到 250 t/s，扩展到 30K 达到 243 t/s，普通解码保持在约 17.3 t/s。这些是单次运行，预填充块为 8,192 token，解码 32 token。另一次 256 token 散文运行测得普通解码 17.1 t/s，MTP 为 19.9 t/s，温度为零，分配上下文 8K。推测解码需手动开启；收益取决于提示。

## GLM 5.3 Flash

Q2 是单台 Spark 的常驻目标：

```sh
./download_model.sh glm53-q2
./ds4 --cuda -m gguf/GLM-5.3-Flash-Q2.gguf --ctx 16384
```

Q4 无法常驻。GLM 的 Spark 间张量并行尚未实现；两台 Mac 的 RDMA 说明不适用于 CUDA 上的 GLM。

## Mistral 5 Nano

Mistral 5 Nano（95B / 7B 激活，`Q8_0` 稠密 + 原生 `MXFP4` 路由专家，51.38 GiB）可完全常驻单台 DGX Spark，同时容纳 3.11 GiB 的 BF16 Pixtral 视觉编码器：

```sh
make cuda-spark
make -C gguf-tools quants-shared
python3 gguf-tools/mistral5_convert.py \
  --src /path/to/NemoChonk-Nano-95B-A7B-Preview \
  --out gguf/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
  --quant q8_0 --expert-quant mxfp4
python3 gguf-tools/mistral5_convert.py \
  --src /path/to/NemoChonk-Nano-95B-A7B-Preview \
  --vision-out gguf/NemoChonk-Nano-95B-A7B-Preview-Vision-BF16.gguf

./ds4 --cuda --mtp -m gguf/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
  --vision gguf/NemoChonk-Nano-95B-A7B-Preview-Vision-BF16.gguf --ctx 8192
```

`ds4-server` 或 `ds4-agent` 使用相同参数；与其他工作负载共享 UMA 时也支持 `--ssd-streaming`（1,024 槽专家缓存时计划约 8.5 GiB）。在单台 GB10 Spark 上测得（常驻，4K-8K 上下文，温度 0）：

| 模式 | 工作负载 | 速度 |
| --- | --- | ---: |
| 普通解码 | 短散文，4K 上下文 | 34.0 t/s |
| `--mtp` | 短散文，4K 上下文（64.9% 接受率） | 41.2 t/s |
| `--mtp` | C 编码，4K 上下文（92.3% 接受率） | 47.8 t/s |
| `--mtp` | 3.7K 提示 DSA 召回（71.2% 接受率） | 387.6 t/s 预填充 / 30.9 t/s 解码 |

## Mistral 5 Flash

即使是校准后的 IQ2 文件也需要 130.58 GiB。单台 Spark 上使用 `--ssd-streaming`。[模型指南](MODELS.md#mistral-5)提供了可用示例，[转换说明](MISTRAL5.md)比较了两位量化方案与 Mistral 原始 MXFP4 专家。

## 视觉与推测解码

DeepSeek Vision Experimental 需要匹配的文本模型和编码器：

```sh
./download_model.sh ds4f-vision-q2
./ds4 --cuda --vision gguf/DeepSeek-V4-Flash-Vision-Encoder.gguf
```

在 CLI 中使用 `/read image.png`。GLM 视觉在此后端也可用；见[模型与视觉](MODELS.md#vision)。

Flash 0731 的 [DSpark](SPECULATIVE_DECODING.md) 使用单独的 0731 支持文件。Vision Experimental 使用不同的草稿模型。GLM 使用内置 MTP 块配合 `--mtp`。默认均未启用。

## 配合 DSpark 的 Flash Q2

2026 年 9 月 6 日，完全常驻的 Flash 0731：256 token、4K 分配上下文、512 token 预填充块，三次运行的中位生成速度。

| 提示 | 温度 | 普通解码 | DSpark |
| --- | ---: | ---: | ---: |
| C 哈希表 | 0 | 19.72 t/s | 31.41 t/s |
| C 哈希表 | 1 | 19.53 t/s | 29.98 t/s |
| 不可预测的散文 | 1 | 19.53 t/s | 18.81 t/s |

更长的编码运行达到约 33 t/s。草稿接受率低时 DSpark 仍可能更慢。温度 1 使用默认的机会策略；这些不是精确采样结果。DSpark 不加速预填充。

下载 `ds4f-q2` 和 `ds4f-dspark` 后，复现贪心编码用例：

```sh
./ds4 --cuda -m ds4flash.gguf \
  --dspark --mtp-model gguf/DeepSeek-V4-Flash-DSpark-support-0731.gguf \
  --ctx 4096 --prefill-chunk 512 --nothink --temp 0 --seed 12345 -n 256 \
  -p 'Write a complete C hash table implementation with string keys, insert, find, delete, and a test main. Output only C code.'
```

温度 1 的行使用 `--temp 1 --top-p 0.95 --min-p 0.05`。[QA 记录](../QA_BEFORE_RELEASES.md#16-speed-regression)包含先前实现、延续上下文检查和质量对比。

## 更大模型与服务

CUDA 也有用于更大权重的 [SSD 流式加载](SSD_STREAMING.md)路径。内存适配和速度取决于模型布局；常规使用从 Q2 开始。

V4.1 Q2 SSD 服务最多将八个解码行一起批处理。八会话测试达到 11.0 聚合 t/s，顺序执行为 8.4；这是总吞吐量，不是每客户端速度。其他单 Spark 模型路径保留现有调度。见[服务](SERVER.md)和已记录的[基准测试](PERFORMANCE.md)。