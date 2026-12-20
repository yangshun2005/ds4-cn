# Mistral 5 转换说明

转换和运行 [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) 与 [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) 的命令见 [模型](MODELS.md#mistral-5)。本文的测量结果适用于 2026 年 12 月的预览检查点。

## 哪些位更重要

专家有两个矩阵。第一个矩阵把小输入投影到更大的维度。然后模型对正激活值求平方，再投影回低维。第一次乘法中的误差会在第二次乘法看到之前被放大。

在 Redis 样本的前 256 个 token 上，Nano 使用 Mistral 的 MXFP4 专家时对数困惑度为 0.636。把 up 换成 IQ2_XXS、down 换成 Q2_K 后为 1.643。只把 **down** 矩阵恢复为 MXFP4 几乎没帮助（1.610）。只恢复 **up** 矩阵则回到 0.701。这就是我们加入 `mxfp4-q2_k` 的原因。

如果两个矩阵都必须量化，还有另一种补救办法。第一个矩阵的输入高度相关。几个权重朝同一方向舍入，即使每个权重误差都很小，点积误差也可能很大。转换时我们测量输入的四个最强方向，并惩罚沿这些方向的误差。对 IQ2_XXS 调整每组 32 个权重的缩放系数。对 Q2_K 调整各个两位编码。两个文件仍使用普通 GGUF 格式。推理时不运行任何额外内容。

## 校准两位文件

先转换 MXFP4 文件。把几千个 token 的典型输入放进 `sample.txt`。用于测试结果的文本要单独保留。本例在单台 DGX Spark 上使用 Flash。对 Nano 修改 `name`，如果权重放得下就去掉两个 SSD 选项。只有 Python 转换器的校准步骤需要 NumPy。

```sh
name=NemoChonk-Flash-422B-A24B-Preview
mkdir -p "calibration/$name"
DS4_M5_CALIBRATE_DIR="calibration/$name" ./ds4 --cuda \
    --ssd-streaming --ssd-streaming-cache-experts 4096 \
    -m "gguf/$name-Q8_0-MXFP4.gguf" --ctx 8192 --prefill-chunk 2048 \
    --raw --prompt-file sample.txt -n 1

python3 gguf-tools/mistral5_convert.py --src "$name" --quant q8_0 \
    --expert-quant q2_k --calibration-dir "calibration/$name" \
    --out "gguf/$name-Q8_0-Q2_K.gguf"
```

最小的文件用 `--expert-quant iq2_xxs`，输出命名为 `$name-Q8_0-IQ2_XXS-Q2_K.gguf`。两者可以复用同一批轨迹。新的预填充会覆盖之前的轨迹。这些是原始激活值，每个路由块一个 `.act` 文件。请妥善保管，用完后删除。MTP 预测器在普通预填充时不运行，因此其矩阵使用请求的格式，不做此校正。

## 带视觉的文件

下面实验中的大小指语言 GGUF，包含 MTP。[发布文件](MODELS.md#mistral-5)还包含原始 BF16 编码器，Nano 增加 3.11 GiB，Flash 增加 3.16 GiB。从检查点转换时传 `--embed-vision` 以生成此布局。

编码器从最后一个语言张量之后的 64 KiB 边界开始。它有独立的 GGUF 目录。这样语言权重和校准后的专家可以逐字节保留，编码器单独映射。两个编码器投影到不同宽度：Nano 为 3,072，Flash 为 5,632。

## 质量检查

数值为每 token 的平均负对数概率，单位 nats（对数困惑度）。越低越好。基线使用原始打包专家和 Q8_0 稠密投影。每个模型内只改变专家方案。校准使用 7,521 个 token 的文档和 C 代码，与下面两段代码摘录不重叠。

| Nano | GiB | Redis | Agent 代码 | Mistral 续写 | 仅答案 |
| --- | ---: | ---: | ---: | ---: | ---: |
| MXFP4 | 51.38 | 0.3983 | 0.7992 | 0.3744 | 0.1542 |
| MXFP4 up，Q2_K down | 42.54 | 0.4342 | 0.8065 | 0.3883 | 0.1678 |
| Q2_K | 33.71 | 0.8116 | 0.8590 | 0.5900 | 0.2407 |
| Q2_K 校准后 | 33.71 | 0.5714 | 0.8268 | 0.4472 | 0.2060 |
| IQ2_XXS up，Q2_K down | 30.65 | 0.8680 | 0.9138 | 0.7551 | 0.3252 |
| 同上，校准后 | 30.65 | 0.6058 | 0.8307 | 0.4672 | 0.2076 |

| Flash | GiB | Redis | Agent 代码 | Mistral 续写 | 仅答案 |
| --- | ---: | ---: | ---: | ---: | ---: |
| MXFP4 | 223.16 | 0.1935 | 0.7310 | 0.3246 | 0.0578 |
| Q2_K 校准后 | 144.24 | 0.3179 | 0.7517 | 0.3691 | 0.0614 |
| IQ2_XXS up，Q2_K down | 130.58 | 0.5362 | 0.8556 | 0.5059 | 0.1262 |
| 同上，校准后 | 130.58 | 0.3480 | 0.7561 | 0.3751 | 0.0692 |

我们在 DGX Spark 上对相同的目标 token 评分。代码样本从 32 个 token 的上下文开始，Redis 留下 2,016 个目标，`ds4_agent.c` 留下 867 个。要复现，在 DwarfStar 检出目录中运行以下命令，`REDIS` 指向包含该提交的 Redis 检出目录。

```sh
model=gguf/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf
git -C "$REDIS" show 6a5fee67583480de1fec323649f43fd000001b49:src/t_zset.c |
    dd bs=1 skip=30612 count=6986 >redis.txt
git show 94b1ca84:ds4_agent.c | dd bs=1 skip=379202 count=3426 >agent.txt
./ds4 --cuda --ctx 4096 -m "$model" --perplexity-file redis.txt
./ds4 --cuda --ctx 4096 -m "$model" --perplexity-file agent.txt
```

Nano 使用 `--perplexity-file`。Flash 用 4,096 专家的 SSD 缓存，在批量预填充中为所有行评分。两条路径可能略有差异，因为 GPU 对批量和单 token 使用不同的矩阵内核。请在同一张表内比较方案。

我们还通过 OpenRouter 以低推理强度向 Mistral 请求每个模型九次续写，包括代码、翻译、算术以及一个 1,828 token 提示中的查找。我们用每个文件在本地重放相同的续写。完整续写包含推理、分隔符和 EOS（Nano 844 个目标，Flash 759 个）。最后一列只取可见答案（157 和 140 个目标）。该端点拒绝提供对数概率，因此这些数值衡量的是提供方文本在本地模型下的概率。少量答案不足以对模型排名。

## 提示处理

旧代码有个奇怪的性质。即使请求一百万个 token 的上下文，短提示也会每次只读 64 个 token。注意力索引需要一个临时矩阵，行数为批量中的 token 数，列数为上下文中的位置数。现在我们每次填充该矩阵的几行。每个查询仍可查看整个前缀。选择的键数量与之前相同。

默认情况下，模型在内存中时每次处理最多 2,048 个 token，SSD 流式时为 4,096。可用 `--prefill-chunk` 修改。在单 GPU 上，如果默认分配失败，我们会尝试更小的批量。上下文和专家缓存保持不变。显式指定批量大小会禁用此重试。

大批量对 SSD 特别有用。读入一个专家后，可以供批量中所有需要它的 token 使用。我们还尽量把每层最繁忙的专家留在内存中供下一批使用。在 Linux 上，把上一组复制到 GPU 的同时最多读取 32 个缺失专家。在 Mac 上直接读入 GPU 缓冲区。

以下是 Nano 在 MXFP4 专家驻留内存时的变化。我们在三台 128 GB 机器上使用相同的 Redis 源文件、GGUF 和 131,072 token 的上下文分配。每格给出预填充改动前后的每秒 token 数。旧版本为提交 `7b66cc36`。两个版本都使用各自的默认值。这些是单次运行，因此小差异（尤其是前几个 token）可能是计时噪声。

| 读取 token 数 | M5 Max，Metal | DGX Spark，CUDA | Strix Halo，ROCm |
| ---: | ---: | ---: | ---: |
| 32 | 165 → 215 | 85 → 91 | 81 → 99 |
| 64 | 187 → 265 | 132 → 142 | 83 → 103 |
| 128 | 213 → 344 | 198 → 221 | 91 → 118 |
| 256 | 234 → 446 | 285 → 334 | 99 → 152 |
| 512 | 252 → 583 | 393 → 491 | 105 → 195 |
| 1,024 | 261 → 751 | 494 → 698 | 110 → 244 |
| 2,048 | 263 → 909 | 561 → 932 | 111 → 288 |
| 4,096 | 262 → 1,026 | 560 → 1,130 | 107 → 317 |
| 8,192 | 259 → 1,103 | 542 → 1,258 | 100 → 332 |
| 16,384 | 256 → 1,122 | 503 → 1,327 | 91 → 339 |
| 32,768 | 249 → 1,109 | 434 → 1,337 | 78 → 340 |
| 65,536 | 237 → 1,070 | 338 → 1,278 | 60 → 337 |

我们从 32 个 token 开始，每步前缀翻倍，并保持会话存活。表中给出**从开始**到各点的平均速率，不含模型加载。计算方法是累加各步的时间。`ds4-bench` 每行打印的速率只针对新增 token。单个 2,048 token 的提示通常比用七个短步骤达到 2,048 更快。

```sh
rev=ad0a9df77a2ccf3fdf309dcdd1b54cf350fcbe3c
git -C "$REDIS" show "$rev":src/t_zset.c "$rev":src/db.c "$rev":src/dict.c \
    "$rev":src/networking.c "$rev":src/rdb.c "$rev":src/aof.c "$rev":src/server.c >code.txt
./ds4-bench --metal -m gguf/NemoChonk-Nano-95B-A7B-Preview-Q8_0-MXFP4.gguf \
    --prompt-file code.txt --ctx-start 32 --step-mul 2 --ctx-max 65536 \
    --ctx-alloc 131072 --gen-tokens 0
```

Agent 的常见场景是在长对话中追加一条小的工具回复。我们还一次性从 8,192 个 token 开始，然后追加 128 个 token 八次。初始提示和追加分别计时。要复现，在上面的命令中设置 `--ctx-start 8192` 和 `--ctx-max 9216`，并把 `--step-mul 2` 换成 `--step-incr 128`。

| Nano MXFP4 | M5 Max | DGX Spark | Strix Halo |
| --- | ---: | ---: | ---: |
| 初始 8,192 token | 260 → 1,187 | 557 → 1,399 | 101 → 353 |
| 每次 128 token | 242 → 610 | 401 → 637 | 85 → 212 |

我们也试了更长的提示。分配一百万个 token 的上下文并从 32K 提示开始，M5 Max 在 524,288 个 token 上平均 777 token/s，Spark 在 262,144 个 token 上平均 966 token/s。在 Strix Halo 上我们把表中的运行延续到 131,071 个 token，平均 328 token/s。比较 GPU 时请用第一张表在相同提示长度下对比。

在 Spark 上我们还测量了针对较小 Nano 文件（MXFP4 up、Q2_K down）的最后一项优化。保留打包的 MXFP4 乘法并按专家分组 Q2_K 乘积，使 16,384 个 token 的平均速度从 296 提升到 853 token/s。下面使用的相同 3,727 个目标上，对数困惑度从 0.51256 变为 0.51151。

### Flash 的 SSD 流式

第一次比较早于[预读和直接 I/O 改动](#ssd-streaming-on-nano-and-flash)。

这是校准后的 IQ2_XXS up、Q2_K down 文件。每次运行从空专家缓存开始，分配 32K 上下文，并从 256 个 token 起前缀翻倍。输入为 Redis 和 agent 代码。每台机器缓存 11,983 个专家（72 GiB）。速率包含到指定长度为止的所有步骤。

| 后端 | 256 token | 1,024 token | 2,048 token | 4,096 token |
| --- | ---: | ---: | ---: | ---: |
| Metal | 31.7 → 40.1 | 58.7 → 99.4 | 68.9 → 146.5 | 73.5 → 190.1 |
| CUDA | 8.8 → 12.7 | 16.5 → 31.3 | 20.4 → 48.5 | 21.7 → 67.8 |
| ROCm | 9.0 → 20.8 | 11.7 → 40.7 | 12.3 → 50.2 | 12.4 → 55.4 |

在我们的 Strix Halo 上，4,096 token 的批量无法与 72 GiB 缓存共存。DwarfStar 用更小的批量重试，最终用了 1,024。下一次测试我们给它 10,240 个槽位（61.5 GiB），使其能使用与其他机器相同的 4,096 token 批量。

我们从 4,096 个 token 开始，然后追加 Nano 所用的 Redis 源码 4,096 和 8,192 个 token。在全部 16,384 个 token 上，M5 Max 得到 259 token/s，Spark 127，Strix Halo 69。三台机器在三个停点都选了相同的下一个 token。

在 Spark 上我们还试了校准后的 Q2_K 文件，10,699 个槽位。在从 256 到 4,096 token 的相同测试中，速度从 19.7 提升到 56.1 token/s。从 4,096 token 开始时得到 69 token/s。在同一会话中再追加 4,096 得到 128 token/s。读取全部 16,384 个 token 约需 156 秒。这就是为什么冷缓存下的短提示无法预测读取大文件需要多久。

对于 223 GiB 的 MXFP4 文件，我们用 6,608 个槽位试了两个连续的 2,048 token 批量。全部 4,096 个 token 的平均速度从 9.7 提升到 41.1 token/s。

### 答案变了吗？

我们改变了批量大小和 GPU 累加数字的顺序。这可能会改变 logits。我们在 Nano 上对相同的 3,727 个目标 token 评分，包括上面九次提供方续写和两段代码样本。这些是批量对数困惑度，单位 nats/token。越低越好。

| Nano MXFP4 | 之前 | 之后 |
| --- | ---: | ---: |
| Metal | 0.48699 | 0.48683 |
| CUDA | 0.48742 | 0.48565 |
| ROCm | 0.48430 | 0.48468 |

Nano 表中全部 36 个检查点的最可能下一个 token 一致。在 Mac 上我们还读取了同一源码的 65,536 个 token，然后逐个为接下来的 2,048 个评分。对数困惑度从 0.05299 变为 0.05292。

对 Flash，我们在三个 GPU 上检查了两段代码样本和一次 224 token 的提供方续写。我们还在 Mac 上用 IQ2、在 Spark 上用 Q2_K 重放了另外八次续写。每行在两个构建上比较完全相同的目标。ROCm 评分运行使用 10,240 个槽位，为一批 logits 腾出空间。

| Flash | 目标数 | 之前 | 之后 |
| --- | ---: | ---: | ---: |
| Metal，IQ2_XXS up 和 Q2_K down | 3,642 | 0.44983 | 0.45050 |
| CUDA，IQ2_XX