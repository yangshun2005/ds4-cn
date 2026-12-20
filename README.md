

> **[中文化] ds4**
>
> 此项目是 [antirez/ds4](https://github.com/antirez/ds4) 的中文翻译版本。
> - 原项目 Stars: 24960
> - 主语言: C
> - 许可证: MIT
> - 翻译日期: 2026-12-20
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

DwarfStar（仓库名 `ds4`）是一个用 C 写的本地大语言模型推理引擎，目标是在普通人能买得起的消费级硬件（Mac、DGX Spark、Strix Halo 等）上运行少数几个特定的大模型，如 DeepSeek V4 Flash / V4.1 Flash、Mistral 5 Nano/Flash、GLM 5.2/5.3、Qwen4-35B-A3B 等。它不是一个通用的 GGUF 运行器，代码刻意保持窄范围，只支持项目自己产出的 GGUF 文件。项目还包含 HTTP 服务器、编码 agent、KV 缓存、SSD 流式加载、多卡张量并行/流水线并行等组件，并附带 GGUF、imatrix、质量与速度评测工具。作者明确说明软件目前处于 beta 阶段、变化很快。

### 快速上手（最短路径）

1. 克隆仓库：
   ```sh
   git clone https://github.com/antirez/ds4.git
   cd ds4
   ```
2. 按平台选择构建命令（原文表格）：
   - Apple Silicon 上的 Metal：`make`（详见 `docs/METAL.md`）
   - DGX Spark：`make cuda-spark`（详见 `docs/DGX_SPARK.md`）
   - Strix Halo / Framework Desktop：`make strix-halo`（详见 `docs/STRIX_HALO.md`）
   - 一张或多张 CUDA 卡（含 Ada/L40S）：`make cuda-generic`（详见 `docs/CUDA_MULTI_GPU.md`）
3. 在 96 GB 或 128 GB 机器上首次运行，下载 DeepSeek V4 Flash Q2：
   ```sh
   ./download_model.sh ds4f-q2
   ```
   下载文件放在 `gguf/` 目录；中断后重复执行同一命令可续传。
4. 下载完成后如何启动推理/服务：**原文未提供明确命令，请参考下方 README 正文**（材料中 README 在 "See [other models](docs/" 处截断，未包含启动命令）。

### 环境要求

- **操作系统**：材料中出现的构建分支为 macOS（Darwin）与 Linux（Makefile 按 `uname -s` 区分）；Windows 未提及。
- **硬件**：
  - Metal（主要目标）：64 GB 内存的 Mac 可跑 Qwen Flash next，96 GB 及以上可跑 DeepSeek 和 GLM；内存更小的机器可用 SSD 流式加载；128 GB 系统跑完整 GLM 5.x（非 Flash）也需要 SSD 流式加载。
  - NVIDIA CUDA：主要目标是 DGX Spark；也支持其他后端不支持的多 GPU 系统（例如在 Ada Lovelace 卡上跑 DeepSeek V4 Flash）。
  - ROCm：Strix Halo 系统（如 Framework Desktop）。
- **依赖/版本**：材料未列出具体依赖版本；Makefile 中可见 `cc`、`nvcc`（默认查找 `/usr/local/cuda/bin/nvcc` 或 PATH 中的 nvcc）、`-lm -pthread`，macOS 上链接 Foundation 与 Metal 框架。各平台的前置依赖、内存规划与硬件配置见对应 `docs/` 平台指南。
- **网络提示**：材料未提及镜像源或加速下载；模型通过 `./download_model.sh` 下载，若下载缓慢，原文未说明可用的镜像方案。

### 常见坑与注意事项

- **只能用项目自己的 GGUF 文件**：原文明确说这不是通用 GGUF 运行器，必须使用项目产出的 GGUF 文件。
- **内存要留余量**：下载模型时需为上下文和运行时缓冲区预留内存，不能把内存全给模型。
- **模型支持是"机会主义"的**：项目只跟随适合本地机器尺寸的最佳开放权重，出现更好的替代模型时可能移除旧模型支持。
- **软件处于 beta、变化很快**：虽每次发布前会跑大规模 QA，但仍可能出现不稳定和回归。
- **AI 开发声明**：作者公开说明软件在 AI 编码代理的强辅助下开发；如果介意 AI 开发的代码，原文建议不要使用本项目。

---



---

<p align="center">
  <img src="logo.svg" alt="DwarfStar logo" width="220">
</p>

**DwarfStar** 旨在成为在消费级硬件（即人们真正能拥有的硬件）上运行少数优秀大语言模型的最佳方式。为实现这一目标，我们正在构建一个小型原生推理引擎，优先针对 **DeepSeek V4 Flash**（包括实验性视觉模型）、**DeepSeek V4.1 Flash**（Metal，以及 CUDA 上的文本推理）、**[Mistral 5 Nano 和 Flash](docs/MODELS.md#mistral-5)**（Metal、CUDA 和 ROCm 上的文本与视觉）进行优化，此外还支持 **GLM 5.2 和 5.3**、**GLM 5.3 Flash**、**DeepSeek V4 PRO** 以及 **Qwen3.8 Flash Next**（Strix Halo 上的 Metal、CUDA 和 ROCm）。如果你想要一个响应迅速的小型模型，我们还支持 **Qwen4-35B-A3B**，在 Metal、CUDA 和 ROCm 上处理文本和图像。代码是自包含的，且刻意保持窄范围，不是通用的 GGUF 运行器：你必须使用本项目生成的 GGUF 文件，这些文件是项目本身的一部分。

我们以集成方式测试：模型加载、提示渲染、工具调用、KV 状态、HTTP 服务器和编码代理一起构建和测试。仓库还包含用于 GGUF、imatrix、质量和速度的工具与数据。

## 支持的硬件

* **Metal**，主要目标平台，适用于 64 GB（用于 Qwen Flash next）和 96 GB 及以上（用于 DeepSeek 和 GLM）的 Mac。较小的机器可以使用 SSD 流式加载。在 128GB 系统上运行超大模型（如完整版 GLM 5.x，非 Flash）也需要 SSD 流式加载。
* **NVIDIA CUDA**，DGX Spark 是我们的主要目标。DwarfStar 还支持其他后端不支持的多 GPU 系统，例如它可以在 Ada Lovelace 显卡上运行 DeepSeek v4 Flash。
* **ROCm**，适用于 Strix Halo 系统，如 Framework Desktop。

没有 **llama.cpp 和 GGML**，这个项目就不会存在，请务必阅读致谢部分，衷心感谢 Georgi Gerganov 及所有其他贡献者。

**模型支持是有意采取机会主义的**。项目跟随适合有用本地机器规模的最佳开放权重，尤其是 128 GB 笔记本和 256/512 GB 工作站。当有更好的替代品出现时，模型可能会被移除。

# 那么，我能用这个软件做什么？

* 你可以在消费级硬件上运行非常强大的模型，例如 MacBook、DGX Spark 或 Strix Halo。即使内存不足，通过 SSD 流式加载，你也能以不错的速度运行。
* 你可以将多张 CUDA 卡用作多用户 LLM 服务器。支持 Ada Lovelace，包括 L40S：较新的模型可以在这里运行，即使它们的其他推理实现需要更新的 GPU。我们的八卡 L40S Flash 配置在 16 个会话下达到了约 126 t/s 的总生成速度。
* 使用两台通过 RDMA 连接的 128 GB Mac，你可以通过张量并行运行 4-bit DeepSeek Flash 或 GLM 5.3 Flash。更大的 GLM 5.2 量化版本需要更大的机器，如 Mac Studio。
* 你还可以使用流水线并行将多个系统连接起来，汇总它们的 RAM 以运行更大的模型。

## 动机

* 强大的开放权重模型现在可以装进高端个人机器。
* DeepSeek V4 Flash 和 PRO、GLM 5.2 能容忍激进的路由专家量化。
* 压缩的 KV 缓存和快速的本地 SSD 使长上下文变得实用。
* 为少数模型专门构建推理系统的想法。

# AI 完整披露

* 本软件是在 **AI 编码代理的强力协助**下开发的，由人类主导思路、测试和调试。我们公开说明这一点，因为它影响了项目的构建方式。如果你不满意 AI 开发的代码，这个软件不适合你。下面的致谢同样重要：没有 `llama.cpp` 和 GGML（主要由手工编写），这个项目就不会存在。

## 致谢 llama.cpp 和 GGML

`ds4.c` 不链接 GGML，但它的**存在归功于 llama.cpp 项目开辟的道路，以及在那里开发的内核、量化格式、GGUF 生态和来之不易的工程知识**。
我们感谢并受惠于 [`llama.cpp`](https://github.com/ggml-org/llama.cpp) 及其贡献者。他们的实现、内核、测试和设计选择在构建这条 DeepSeek V4 专用推理路径时是必不可少的参考。部分源码级内容在 MIT 许可证下被保留或改编：GGUF 量化布局和表、CPU 量化/点积逻辑以及某些内核。因此，也因为我们真心感激，我们在 `LICENSE` 文件中保留了 GGML 作者的版权声明。

## 状态

软件目前变化非常快。请视为 beta 质量。每次发布前都会执行大规模 QA 运行，但不稳定和回归肯定仍有可能发生。

# 如何使用这个项目？

我（Salvatore）认为，AI 改变了项目发布和使用的方式。今天的主要区别是：

1. 借助 AI，用户可以以低投入、低成本，甚至缺乏任务领域深度知识的情况下，对软件进行重大修改。例如，拥有特定硬件配置的 DwarfStar 用户可以要求编码代理改进本软件在该硬件配置上的推理速度，要求模型在不影响正确性的前提下达到最大预填充和生成速度，并要求进行深度 QA 检查。
2. 同样，由于"1"，软件可能以与以前不同的方式发布。它必须更像是最大用例的工作模板，而不是试图覆盖所有可能的配置。如果 DwarfStar 展示了几个张量并行执行的良好实现，代码将作为在特定条件下、针对新模型等实现相同功能的轨道。

因此，虽然本项目试图对特色模型和最常见硬件配置可用，但我请求你，如果你能使用编码代理，考虑将编码代理作为发现项目、进行修改、创建个性化配置的接口。这样你很可能做到比我们发布的更多，某些未文档化或未实现但你需要的功能，可能非常容易实现。

## 从这里开始

```sh
git clone https://github.com/antirez/ds4.git
cd ds4
```

选择你的构建。平台指南涵盖前置条件、内存 sizing 和硬件特定配置：

| 平台指南 | 构建 |
| --- | --- |
| [Apple Silicon 上的 Metal](docs/METAL.md) | `make` |
| [DGX Spark](docs/DGX_SPARK.md) | `make cuda-spark` |
| [Strix Halo / Framework Desktop](docs/STRIX_HALO.md) | `make strix-halo` |
| [一张或多张 CUDA 卡，包括 Ada/L40S](docs/CUDA_MULTI_GPU.md) | `make cuda-generic` |

在 96 或 128 GB 机器上首次运行，下载 DeepSeek V4 Flash Q2：

```sh
./download_model.sh ds4f-q2
```

下载内容放在 `gguf/`。重复命令可恢复中断的下载。
为上下文和运行时缓冲区以及模型留出内存。
参见[其他模型](docs/MODELS.md)，或在较小的 Mac 上使用 [SSD 流式加载](docs/SSD_STREAMING.md)。

## 日常使用

构建完成并下载模型后：

```sh
./ds4
./ds4 -p "Explain Redis streams in one paragraph."
./ds4-agent
./ds4-server --ctx 32768
```

默认模型是 `ds4flash.gguf`，这是由主模型下载更新的链接。
传递 `-m FILE` 可显式选择。命令通常从仓库根目录运行；在其他位置启动时使用 `--chdir /path/to/ds4`。

服务器默认监听 `http://127.0.0.1:8000`；参见[服务](docs/SERVER.md)了解 API 访问和多会话。

交互式 CLI 保持多轮对话。使用 `/help`、`/read FILE`、`/ctx N` 和 `/quit`。Ctrl+C 中断生成并返回提示符。
运行每个二进制文件时加 `--help` 查看完整选项。

### 原生编码代理

`ds4-agent` 直接运行推理，无需单独的 HTTP 服务器。它将 token 历史和实时模型状态保持在一起，显示预填充进度，并使用模型的原生工具格式。DeepSeek 和 GLM 有各自的模板。

使用 `/hints on` 偶尔获得关于工作背后编程选择的简短解释，`/hints off` 停止。更改在下一个对话边界生效，无需重建缓存上下文。新会话和恢复的会话默认关闭提示。

代理可以使用普通 shell 命令查找较早的交流。例如，`grep -nF 'build failed' "$DS4_CHAT_LOG"` 即使在上下文压缩后也能找到原始行。文件位于 `~/.ds4/chatlogs/` 下，记录你消息和代理回复的每一行，带有轮次编号和说话者。工具条目给出名称、路径（如有）和结果。私有推理和工具输出被省略。

每个新聊天有自己的文件。恢复保存的会话时，新日志以该保存之前的历史开始。对于旧版本保存的会话，代理只能恢复仍在保存上下文中的消息。日志在退出后保留在磁盘上，默认仅你的用户可读。

会话存储在 `~/.ds4/kvcache`：

| 命令 | 操作 |
| --- | --- |
| `/save` | 保存当前会话 |
| `/list` | 列出已保存的会话 |
| `/switch <sha>` | 恢复会话 |
| `/del <sha>` | 删除已保存的会话 |
| `/strip <sha>` | 保留文本和标题，移除大型 KV 载荷 |

兼容的本地 KV 快照避免重建提示。剥离的会话和网络 TP 恢复需要预填充。包含图像的会话尚不能保存。保存的对话和跟踪可能包含私人信息。

对于 Pi、OpenCode、Codex CLI 或 Claude Code，请改用 `ds4-server` 并遵循[客户端设置指南](docs/CLIENTS.md)。

### 模型、图像和推测

[模型和视觉](docs/MODELS.md)列出了支持的下载和内存需求。DeepSeek Vision Experimental 使用与 Flash 0731 不同的检查点；GLM 5.3 Flash 和 Qwen3.8 Flash Next 通过单独的编码器为同一文本模型添加视觉能力。

DeepSeek V4.1 Flash 文本和视觉在 Metal 上运行；文本也在 DGX Spark 上运行。Q2 在一台 128 GB Mac 或 Spark 上通过 SSD 流式加载运行，或通过 RDMA 常驻在两台 Mac 或两台 Spark 上。Q4 需要 SSD 流式加载或 512 GB Mac。Engram 表在所有模式下都保留在磁盘上，因此请使用快速的本地 SSD。参见[模型指南](docs/MODELS.md#deepseek-v41-flash)了解下载和设置。

将匹配的编码器作为 `--vision FILE` 传入后，在 CLI 中使用 `/read image.png`，或在原生代理中使用 `view_image`。

对于 [Mistral 5](docs/MODELS.md#mistral-5)，运行 `./download_model.sh mistral5` 在下载任何内容之前比较文件。在 128 GB 机器上，我会从 `./download_model.sh mistral5-nano-best` 开始。在 64 GB Mac 上，我会使用 `mistral5-nano-balanced`。两者都内置图像编码器。

Qwen3.8 的较小 Q2 发布版有 **41.73 GiB** 的主/MTP 权重，使用 imatrix IQ2_XXS 门/上专家和填充的 Q2_K 下投影。它是 64 GB Mac 的起始选项。
GGUF 还包含 95.37 GiB 的原始 BF16 n-gram，直接从磁盘读取而非加载到 RAM。请将其放在快速 SSD 上。从 8K 上下文开始：

```sh
./download_model.sh qwen38-q2
./ds4 --ctx 8192 --prefill-chunk 1024
```

下载获取一个 137.10 GiB 文件并更新 `ds4flash.gguf`。
添加 `--mtp` 启用推测解码。更大的 `qwen38-q4k` 目标也可用。使用 `./download_model.sh qwen38-vision` 下载可选视觉编码器，并通过 `--vision` 传入。
参见 [Qwen 设置](docs/QWEN38_FLASH_NEXT.md)了解详情。

在 **Qwen4-35B-A3B** 的 Q4 版本中，只有路由专家被量化。
n-gram 表占 62 GiB GGUF 中的 38 GiB，但你可以将其留在 SSD 上。这就是我们在开发所用的三台机器上运行 Q4 的方式。我们给它输入 *I promessi sposi* 的前 8,192 个 token，让它再写 96 个。我们使用贪婪解码和热磁盘缓存。速度单位为 tokens/s。

| 机器 | 读取提示 | 生成 | 使用 `--mtp` 生成 |
| --- | ---: | ---: | ---: |
| M5 Max（40 GPU 核心，Metal） | 1,832 | 69.2 | 79.3 |
| DGX Spark（CUDA） | 2,300 | 35.7 | 40.5 |
| Gorgon Halo（Radeon 8065S，ROCm） | 1,445 | 25.5 | 30.1 |

```sh
./download_model.sh qwen4-35b-q4k
./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf
```

`--mtp` 的帮助程度取决于文本。当我们尝试 1,024 个 token 的 Redis C 代码时，Mac 从 71 提升到 105 tokens/s，Spark 从 36 到 50，Gorgon 从 26 到 38。

如果你想将路由专家也保持在 BF16，下载未量化模型（105.91 GiB）。你仍然可以将 n-gram 留在 SSD 上。

```sh
./download_model.sh qwen4-35b-bf16
./ds4 -m gguf/Qwen4-35B-A3B-BF16.gguf
```

两个文件都包含 Qwen 的 BF16 视觉编码器。获得提示后，尝试 `/read image.png`。如果你已经下载了纯文本版本，再次运行相同的下载命令。它会检查文件并只下载额外的 861 MiB。

参见 [Qwen4 指南](docs/QWEN4_35B.md)了解内存需求、更多基准测试和两个模型的比较。

推测解码是选择性启用的。GLM 和 Qwen 使用 `--mtp`。V4 Flash DSpark 需要匹配的支持 GGUF。Qwen4-35B 自动使用精确采样。
参见[推测解码](docs/SPECULATIVE_DECODING.md)了解设置以及何时对其他模型使用 `--mtp-exact-sampling`。

### 输出和功耗

思考默认启用。使用 `--nothink` 或 `/nothink` 获得直接回答，使用 `--think` 或 `/think` 重新启用。
对于 V4.1，`ds4` 和 `ds4-agent` 还接受 `--think-level 25` 或 `/think 25`：1 到 100 设置推理强度，0 禁用思考。`--think` 选择 75，`--think-max` 选择 100。
在对话中更改级别会重建其缓存前缀。
正常采样默认值为 temperature 1、top-p 1 和 min-p 0.05；`--temp 0` 选择贪婪输出。

对于 DeepSeek V4，`--power N` 以吞吐量换取更低的持续 GPU 负载。默认值为 100。V4.1 和 GLM 目前需要 `--power 100`。

你可以使用 `--dir-steering-file FILE` 引导 DeepSeek V4 Flash、V4.1 Flash、GLM 5.3 Flash 和 Qwen3.8 Flash Next。在 CLI 和本地代理中，`/steer F` 更改后续 token 的强度，无需重建 KV 缓存。CLI 还可以自动减弱。例如，`--dir-steering-fade 32` 在每个回复的前 32 个 token 内将 FFN 引导降至零。[引导指南](dir-steering/README.md)包含一个 [V4.1 Flash 1214 向量和示例](dir-steering/README.md#deepseek-v41-flash)，用于直接回复和思考模式。

`--prefix-file FILE` 在实时对话之前预加载完整的 `USER:` / `ASSISTANT:` 对。轮次标记必须从行首开始，角色必须交替，最后一轮必须是 `ASSISTANT:`。要仅提供每个回复的前几个词，尝试 `./ds4 --nothink --inject "Once upon a time" -p "Tell me a story."`
启用思考时，`--inject` 启动推理。

### 困惑度

一段代码对模型来说有多令人惊讶？你可以在 DwarfStar 本身上尝试，并比较同一模型的两种量化。

```sh
./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf --perplexity-file ds4.c -n 1000
```

DwarfStar 读取前 32 个 token 作为上下文。然后，对于接下来的 1,000 个 token 中的每一个，它测量模型对文件中实际下一个 token 给出的概率。文本按原样使用，没有任何聊天格式。`avg_nll` 是每 token 的 log 困惑度（nats），`ppl` 是其指数。越低表示模型认为文本越可预测。
两次运行使用相同的文件、分词器和评分 token 数。
前缀和你评分的 token 必须适合 `--ctx`。

## 能力评估

`ds4-eval` 针对真实 GGUF 运行嵌入式能力回归测试。
这些是 DwarfStar 集成检查，不是官方排行榜分数。

```sh
./ds4-eval -m ds4flash.gguf --trace /tmp/ds4-eval.txt
./ds4-eval -m ds4flash.gguf --suite hard-smoke
./ds4-eval -m ds4flash.gguf --
```