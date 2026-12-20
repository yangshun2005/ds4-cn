# 模型与视觉

[README](../README.md) | [快速开始](../README.md#start-here)

DwarfStar 不是通用的 GGUF 运行器。请使用下方的下载目标：其他 GGUF 可能包含不支持的张量布局、元数据或量化组合。运行 `./download_model.sh --help` 查看文件名和所有可用目标。

主模型下载会更新 `ds4flash.gguf`。编码器、草稿模型、打包的 FP8 权重和拆分 PRO 分片不会。传入 `-m FILE` 可避免依赖上次下载的模型。

部分下载需要 Hugging Face CLI；脚本会在需要时打印安装说明。公开权重无需认证；存在缓存的 Hugging Face token 或 `HF_TOKEN` 时会使用。

## DeepSeek V4

| 目标 | 用途 |
| --- | --- |
| `ds4f-q2` | Flash 0731，约 81 GiB；96/128 GB 系统的起点 |
| `ds4f-q2-q4` | 大部分为 Q2，最后六个路由专家层为 Q4；需要更多内存 |
| `ds4f-q4` | Flash 0731 Q4；大内存或分布式系统 |
| `ds4f-mxfp4` | 原生 MXFP4 路由专家；大内存或分布式系统 |
| `pro-q2-imatrix` | PRO 0813；512 GB 常驻目标，或 SSD 流式加载 |
| `pro-q4-split` | 两个 PRO Q4 分片，用于流水线执行 |

```sh
./download_model.sh ds4f-q2
./ds4
```

Flash Q2 配方把大部分压缩用在路由专家上：IQ2_XXS gate/up 和 Q2_K down。其他组件使用更高精度，包括 Q8 投影、共享专家和输出，以及 F16/F32 张量。它们并非全部是未改动的源权重。imatrix 用于指导路由量化。

MXFP4 配方保留 DeepSeek 发布的 MXFP4 路由专家，不重新量化。Metal 和 CUDA 支持它。Blackwell 对批量专家计算使用原生 FP4 矩阵指令和 FP4 激活；CUDA 解码和其他 CUDA 架构使用 Q8 激活。ROCm 也有常驻 MXFP4 路径，包括对单主机放不下的模型进行流水线执行。

要自行构建权重而非下载，请参见 [GGUF 工具](../gguf-tools/README.md)。

## DeepSeek V4.1 Flash

V4.1 Flash 的文本和视觉推理在 Metal 上可用。CUDA 支持单台 Spark 上 Q2 SSD 流式加载的文本推理，或两台 Spark 上常驻分片的文本推理。ROCm 支持单主机 SSD 流式文本推理。它需要自己的 GGUF、tokenizer 和推理图；V4 Flash 权重和 DSpark 支持文件不能与它互换。

| 目标 | 文件大小 | 主权重 |
| --- | ---: | ---: |
| `ds41f-q2` | 341 GiB | 152 GiB |
| `ds41f-q4` | 483 GiB | 294 GiB |
| `ds41f-mxfp4` | 467 GiB | 278 GiB |

Q2 和 Q4 使用经 imatrix 校准的路由专家；MXFP4 使用 OCP MXFP4 路由专家，并搭配更高精度的注意力、共享专家和输出权重。三者都包含 189 GiB 的 Engram 表。所有模式下 Engram 行都按需直接从文件读取，从不作为常驻表加载。请将 GGUF 放在快速本地 SSD 上。

在一台 128 GB Mac 上使用 SSD 流式加载。保持专家缓存预算为自动：

```sh
./download_model.sh ds41f-q2
./ds4 -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf \
  --ssd-streaming --ctx 32768
```

`ds4-agent` 或 `ds4-server` 使用相同模型和内存选项。在 DGX Spark 上添加 `--cuda`；参见 [Spark 指南](DGX_SPARK.md#deepseek-v41-flash)。`--think-level 25` 显式设置推理强度；范围为 1 到 100，0 禁用思考。`/think 25` 可在 CLI 或原生 agent 中修改。`--think` 选择 75，`--think-max` 选择 100。

对于两台 128 GB Mac 或 Spark，按 [TP/RDMA 设置](DISTRIBUTED.md)操作，在两个 rank 上都用 `-m` 传入此 GGUF，并省略 `--ssd-streaming`。每个 rank 持有约 81 GiB 主权重，外加上下文和运行时缓冲区。两台机器都需要磁盘上有完整 GGUF。256 GB 或更大的 Mac 可以改为常驻全部主权重；完整常驻已在 512 GB 的 M3 Ultra 上测试。

Q4 在较小 Mac 上需要 SSD 流式加载，或在 512 GB Mac 上完整常驻。它无法以常驻 TP 方式放入两台 128 GB Mac。用 `./download_model.sh ds41f-q4` 下载，并选择 `gguf/DeepSeek-V4.1-Flash-Q4.gguf`。下载分两部分；脚本会自动合并并校验。合并期间需额外预留 37 GiB 空闲磁盘空间。重新运行命令可恢复中断的下载或合并。

MXFP4 使用同一脚本。

```sh
./download_model.sh ds41f-mxfp4
```

该目标下载全部九个标准 GGUF 分片，校验每个分片的大小和 SHA-256，并合并为 `gguf/DeepSeek-V4.1-Flash-1214-MXFP4-experts.gguf`。DwarfStar 的 V4.1 加载器需要这个带页对齐 Engram 表的单一文件；脚本会恢复原始 16 KiB 对齐，并在更新 `ds4flash.gguf` 前校验原始整文件校验和。分片文件会保留，因此分片加合并输出需约 **935 GiB**。下载前会检查空闲空间。重新运行同一命令可恢复下载或中断的合并；若校验失败，现有文件和之前的默认模型会保留。Q2 和 MXFP4 使用 1214 检查点。Q4 未变。

大型 SSD 预填充以宽批次逐层处理。Metal 将计算与下一层的读取重叠；CUDA 将专家暂存到有界设备缓存。短追加仍使用专家缓存。常驻和 TP 推理也会自动批处理持续预填充。

并发服务请参见[会话批处理](SERVER.md#multiple-sessions)。每个槽位需要自己的上下文内存；先以 `--ctx 4096` 开始，再同时增加上下文和槽位数量。CUDA Q2 SSD 模式最多批处理八行解码；CUDA 网络 TP 目前按顺序服务会话。[DSpark](SPECULATIVE_DECODING.md#deepseek-v41-flash-dspark) 使用单独的 V4.1 支持 GGUF，目前要求单主机。V4.1 未实现流水线执行；视觉需要 Metal。

标量、批处理和张量并行执行在数值上并不完全相同。Q4 批处理预填充在官方短续写测试中显示小幅概率分数损失，整体 top-token 一致性不变。详情和其余差异见 [QA 结果](../QA_BEFORE_RELEASES.md#17-deepseek-v41-flash)。

在 Metal 上处理图像时，按语言 GGUF 文件名中的日期选择编码器。同一版本的 Q2 和 MXFP4 使用相同的 0.90 GiB 编码器。若已有语言 GGUF，只需下载编码器。

| 语言 GGUF | 下载命令 | 通过 `--vision` 传入的文件 |
| --- | --- | --- |
| 1214 Q2 或 MXFP4 | `./download_model.sh ds41f-vision` | `gguf/DeepSeek-V4.1-Flash-1214-Vision.gguf` |
| 1017 Q2 或 MXFP4 | `./download_model.sh ds41f-vision-1017` | `gguf/DeepSeek-V4.1-Flash-1017-Vision.gguf` |
| 原始版本，包括 Q4 | `./download_model.sh ds41f-vision-original` | `gguf/DeepSeek-V4.1-Flash-Vision.gguf` |

例如，使用当前 Q2 下载时运行

```sh
./download_model.sh ds41f-vision
./ds4-agent -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf \
  --ssd-streaming --vision gguf/DeepSeek-V4.1-Flash-1214-Vision.gguf
```

视觉支持 SSD 流式加载、完整常驻和双 Mac TP。两个 TP rank 都要传入编码器。在 `ds4` 中使用 `/read image.png`，在 `ds4-agent` 中使用 `view_image`，或使用[服务器图像 API](SERVER.md#images)。V4 Flash 视觉编码器不能用于 V4.1。从 safetensors 构建 GGUF 见[转换](../gguf-tools/README.md#convert-deepseek-v41-flash)。

## Qwen3.8 Flash Next

`./download_model.sh qwen38-q2` 下载一个 **137.10 GiB** 的 GGUF：41.73 GiB 主/MTP 权重，以及 95.37 GiB 保留在磁盘上的原始 BF16 n-gram。其 gate/up 专家使用 IQ2_XXS；down 专家使用 Q2_K，权重文件中 640 个逻辑输入填充到 768。它取代了更大的 MXFP4-down IQ2 版本。对于 64 GB Mac，从 8K 上下文和 1,024 token 预填充块开始；运行时分配会叠加到主权重上，但 n-gram 表不会被映射或预加载。请将 GGUF 放在快速本地 SSD 上。更大的 `qwen38-q4k` 目标磁盘占用 165.11 GiB，常驻权重 69.74 GiB，不含运行时缓冲区。该模型在 Metal 和单 GPU CUDA 上运行，包括 DGX Spark。脚本将 `ds4flash.gguf` 链接到合并后的 GGUF：

```sh
./ds4 --ctx 8192 --prefill-chunk 1024
```

添加 `--mtp` 启用推测；无需第二个文件。内存、转换、视觉和采样细节见 [Qwen 设置](QWEN38_FLASH_NEXT.md)。

视觉使用单独的编码器。`./download_model.sh qwen38-vision` 从 [ggml-org/Qwen3.8-Flash-Next-GGUF](https://huggingface.co/ggml-org/Qwen3.8-Flash-Next-GGUF) 下载 llama.cpp 的 Q8_0 mmproj；运行时通过 `--vision` 传入。

## Qwen4-35B-A3B

| 下载 | 文件大小 | 路由专家 |
| --- | ---: | --- |
| `./download_model.sh qwen4-35b-q4k` | 61.70 GiB | Q4_K |
| `./download_model.sh qwen4-35b-bf16` | 105.91 GiB | BF16（未量化） |

任选其一，然后运行 `./ds4`。两个文件都包含视觉编码器、MTP 层和 38.15 GiB 的 n-gram 表。DwarfStar 默认从磁盘读取该表。内存使用和质量检查见 [Qwen4 指南](QWEN4_35B.md)。

## GLM 5.3 Flash

| 目标 | 约文件大小 | 用途 |
| --- | ---: | --- |
| `glm53-q2` | 90 GiB | 一台 128 GB Mac 或 DGX Spark；也支持 ROCm |
| `glm53-q4` | 178 GiB | 更大 Mac、两台 128 GB Mac，或 SSD 流式加载 |
| `glm53-fp8` | 305 GiB | 仅打包的原生权重；未实现推理 |

```sh
./download_model.sh glm53-q2
./ds4 -m gguf/GLM-5.3-Flash-Q2.gguf --ctx 32768
```

GLM 5.3 Flash 具有循环 KDA 层、稀疏 DSA 注意力、超连接和内置 MTP 块。Q2 文件使用 imatrix 指导的 IQ2_XXS gate/up 和 Q2_K down 专家。Q4 是更高精度的替代方案。

Q2 接近 128 GB 机器的内存预算，其他工作负载和上下文大小都会影响结果。按主机的 [Metal](METAL.md)、[Spark](DGX_SPARK.md) 或 [Strix Halo](STRIX_HALO.md) 起始配置操作。

普通解码为默认。用 `--mtp` 启用内嵌草稿块：

```sh
./ds4-agent -m gguf/GLM-5.3-Flash-Q2.gguf --mtp --ctx 50000
```

无需第二个模型文件。在默认机会模式与精确采样之间选择前，请参见[采样行为](SPECULATIVE_DECODING.md)。

## 完整 GLM 5.3 和 GLM 5.2

完整 GLM 5.3 Q2 约 197 GiB。使用足够大的机器或流式加载：

```sh
./download_model.sh glm53-full-q2
./ds4 --ssd-streaming
```

GLM 5.2 下载为 `glm-antirez-iq2xxs`、`glm-antirez-q2`、`glm-antirez-q4` 和 11 分片的 `glm-unsloth-q4`。它们比 GLM 5.3 Flash 大得多；先选内存容量，再选量化。

GLM 在 Metal、CUDA 和 ROCm 上运行。路由路径包括 IQ2_XXS、Q2_K 和 Q4_K，经测试的 GGUF 还支持其他混合布局。双 Mac 所有权感知 TP 接受 IQ2_XXS、Q2_K 和 Q4_K gate/up 布局；这不意味着每个 Q4 模型都能放入两台 128 GB 机器。请使用经测试的构建产物，而非任意组合受支持的张量类型。

GLM 使用图选择的预填充块，不接受 `--prefill-chunk` 或外部 `--mtp-model`。目前要求 `--power 100`。方向引导支持 GLM 5.3，不支持 GLM 5.2。

## Mistral 5

两个 NemoChonk 预览版是 [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)（95B，7B 激活）和 [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)（422B，24B 激活）。两者在 Metal、CUDA 和 ROCm 上使用相同代码。agent 和 HTTP 服务器使用 Mistral 的原生工具语法。

如果有 128 GB，我会从 Nano 开始，专家保持 Mistral 发布的 MXFP4 格式。在 64 GB Mac 上，仅将 down 投影转换为 Q2_K 可节省近 9 GiB。这对模型的影响小得出奇。同时量化 up 投影则完全是另一回事。见[测量结果](MISTRAL5.md)。

运行 `./download_model.sh mistral5` 可查看选项而不下载任何内容。例如，在 64 GB Mac 上我会运行

```sh
./download_model.sh mistral5-nano-balanced
./ds4 --ctx 8192
```

从 [Nano](https://huggingface.co/antirez/mistral-5-nano-gguf) 或 [Flash](https://huggingface.co/antirez/mistral-5-flash-gguf) 中选择一个 GGUF。全部七个都包含 Q8_0 稠密投影、MTP 和模型的 BF16 图像编码器。即使 `best` 也对稠密权重使用 Q8_0。它保留 Mistral 原始 MXFP4 中的两个路由专家矩阵。

| 下载目标 | 大小 | 专家 up | 专家 down |
| --- | ---: | --- | --- |
| `mistral5-nano-best` | 54.49 GiB | MXFP4 | MXFP4 |
| `mistral5-nano-balanced` | 45.66 GiB | MXFP4 | Q2_K |
| `mistral5-nano-compact` | 36.82 GiB | Q2_K | Q2_K |
| `mistral5-nano-smallest` | 33.76 GiB | IQ2_XXS | Q2_K |
| `mistral5-flash-best` | 226.32 GiB | MXFP4 | MXFP4 |
| `mistral5-flash-balanced` | 147.41 GiB | Q2_K | Q2_K |
| `mistral5-flash-smallest` | 133.75 GiB | IQ2_XXS | Q2_K |

为上下文和工作缓冲区预留额外空间。即使最小的 Flash 在单台 128 GB 机器上也需要 SSD 流式加载。我会从 `mistral5-flash-balanced` 开始。它比 `best` 节省 79 GiB。若想让更多专家留在 RAM 中，`smallest` 再节省 14 GiB。

在 Nano 上我会先试 `--mtp`。预测器在同一文件中。在[短代码测试](MISTRAL5.md#generating-text-with-nano)中，M5 Max 上约 83 tokens/s，DGX Spark 上 43，Strix Halo 上 40。帮助大小取决于生成内容。

### 转换权重

先为你的机器构建 DwarfStar。转换 Nano 时，在项目目录中安装 Hugging Face CLI 后运行：

```sh
name=NemoChonk-N
```