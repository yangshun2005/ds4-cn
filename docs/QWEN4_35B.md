# Qwen4-35B-A3B

Qwen4-35B-A3B 沿用现有的 Qwen GPU 计算图，包含 40 个主干层、1 个 MTP 层，以及从 256 个专家中选出的 8 个专家。BF16 n-gram 表占用 38.15 GiB。默认情况下，引擎只从 GGUF 中读取所需的行。添加 `--ngrams-in-ram` 可在启动时将整张表读入主机内存。两种模式使用相同的 BF16 行解码器。

## 下载与运行

从 [Hugging Face 上的两个 GGUF](https://huggingface.co/antirez/qwen4-35b-a3b-gguf) 中选择一个。
每个文件都包含 MTP 层和 Qwen 的 BF16 视觉编码器。
最后一列的数值包含编码器。

| 文件 | 下载大小 | 不含 n-gram 表的权重 |
| --- | ---: | ---: |
| `Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf` | 61.70 GiB | 23.56 GiB |
| `Qwen4-35B-A3B-BF16.gguf` | 105.91 GiB | 67.76 GiB |

对于路由专家为 Q4_K 的较小模型，运行

```sh
./download_model.sh qwen4-35b-q4k
./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf -p 'Explain why the sky is blue.'
```

对于路由专家为 BF16 的未量化模型，运行

```sh
./download_model.sh qwen4-35b-bf16
./ds4 -m gguf/Qwen4-35B-A3B-BF16.gguf -p 'Explain why the sky is blue.'
```

脚本会校验文件，并将 `ds4flash.gguf` 指向该文件。如果两个文件都有，按上面的方式用 `-m` 选择其中一个。在 `./ds4` 命令中添加 `--mtp` 可启用推测解码。

估算内存时，需将上下文缓冲区和运行时分配计入映射权重。默认磁盘模式让操作系统缓存常用的 n-gram 行。`--ngrams-in-ram` 会额外分配 38.15 GiB，并在处理第一个提示前将其读入。

如果你已有三段式 BF16 GGUF，且 n-gram 表位于最后一个分片，请保持各分片在一起，并将 `00001-of-00003.gguf` 文件传给 `-m`。服务器会公布 `qwen4-35b-a3b`、`qwen4-35b-a3b-chat` 和 `qwen4-35b-a3b-reasoner`。

## 图像

用任一文件启动 `./ds4`，在提示符处输入 `/read image.png`。
也可以在 `ds4-agent` 中使用 `view_image`，或向
[`ds4-server`](SERVER.md#images) 发送图像。在 Metal、CUDA 和 ROCm 上，编码器会在启动时加载，即使在 Metal 上从 SSD 流式读取专家时也是如此。
如果提供 `--vision FILE`，DwarfStar 会改用该编码器。

文件名与最初的纯文本版本相同。
重新构建 DwarfStar 并再次运行下载命令即可升级。
脚本使用 Python 3 和 curl 检查现有文件，只获取额外的 861 MiB。它不会改动共享文件，因此如果 GGUF 本身是符号链接或有硬链接，请先制作私有副本。
旧版本构建仍只能看到文本模型。

## 采样

DwarfStar 使用 [Qwen4 模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B#best-practices)中的设置。无需手动设置采样器即可切换模式。

| 模式 | Temperature | Top-p | Top-k | Min-p | Presence penalty |
| --- | ---: | ---: | ---: | ---: | ---: |
| 思考 | 1.0 | 0.95 | 20 | 0 | 0 |
| 非思考 | 0.7 | 0.8 | 20 | 0 | 1.5 |

Presence penalty 会在某个 token 出现在当前回复中后，从其分数中减去 1.5。每条回复都会重新开始，包括工具结果之后的下一条回复。两种模式都使用中性的重复惩罚（1.0）。显式采样选项优先。若要在任一模式下进行普通贪心解码，传入 `--temp 0 --presence-penalty 0`。

## 构建权重

使用 Qwen 官方的 BF16 safetensors 及其 `tokenizer-compat` 目录。转换脚本使用 llama.cpp 的布局变换。语言 GGUF 中的最后一个张量是原始 n-gram 表，按 16 KiB 页对齐。完整的视觉 GGUF 紧随其后位于同一文件中。将两个张量目录分开，可让 `llama-imatrix` 原样加载语言模型。

Q4 打包器会校准路由门控、上投影和下投影，并从 BF16 转换结果中逐字节复制其他所有张量。对于没有校准观测的专家，打包器使用每个输入列中权重平方和。[Qwen 检查点](https://huggingface.co/Qwen/Qwen4-35B-A3B/tree/849378c8db0d4537b7c6731738147378729d8920) · [llama.cpp 修订版](https://github.com/ggml-org/llama.cpp/tree/a274a3948fa5c917d54a3f28fe8af74bca513688)

在 DwarfStar 检出目录中，安装好 llama.cpp 转换器依赖，并让 `LLAMA_CPP` 和 `LLAMA_BUILD` 分别指向其源码目录和构建目录，然后运行以下命令。重要性收集器在 GPU 上运行主干层和推测层，并将 n-gram 表保留在 CPU 上。

```sh
hf download Qwen/Qwen4-35B-A3B --revision 849378c8db0d4537b7c6731738147378729d8920 --local-dir Qwen4-35B-A3B
python gguf-tools/qwen4_35b_bf16.py --checkpoint Qwen4-35B-A3B --llama-cpp "$LLAMA_CPP" --output Qwen4-35B-A3B-BF16.gguf
python gguf-tools/imatrix/render_qwen4_35b.py --checkpoint Qwen4-35B-A3B > calibration.txt
"$LLAMA_BUILD/bin/llama-imatrix" -m Qwen4-35B-A3B-BF16.gguf -f calibration.txt -ngl 99 -ot 'per_layer_token_embd.weight=CPU' -c 512 -b 512 -ub 256 --nextn --parse-special --chunks -1 --no-ppl -o importance.gguf
python gguf-tools/qwen4_35b_quantize.py --input Qwen4-35B-A3B-BF16.gguf --imatrix importance.gguf --library "$LLAMA_BUILD/bin/libggml-base.so" --source-revision 849378c8db0d4537b7c6731738147378729d8920 --down q4_k --threads 16 --output gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf
```

在 macOS 上，将 `--library` 指向 `libggml-base.dylib`。`--down mxfp4` 选择可选的 MXFP4 下投影格式。

## 量化与验证

Q4 构建包含 41 层中的 123 个 Q4_K 张量。校准使用了 424 个 512 token 窗口中的 217,088 个 token，包括 MTP 层。它记录了 31,488 个专家投影中 31,458 个的激活统计。其余 30 个使用权重能量回退。其余 789 个语言张量中的全部 46,764,858,880 载荷字节均与 BF16 GGUF 比较，完全一致。

两个文件中的 334 个视觉张量完全相同。我们在 M5 Max、DGX Spark 和 Gorgon Halo 上，用原始 Qwen 编码器比较了七个 PNG 和 JPEG 文件的图像嵌入。任意图像 token 的最低余弦相似度为 0.99991。在每台机器上，添加编码器后，两个模型在 256 token 的 C 代码样本上测得的文本对数困惑度均未变化。

对于下投影，Q4_K 在来自三层的 12 个原始 BF16 专家上给出 7.1–7.4% 的相对 L2 权重误差。MXFP4 在相同权重上给出 11.6–11.9%。在最终 GGUF 中，每个投影采样 492 行的相对 L2 误差中位数为：门控 7.37%、上投影 7.34%、下投影 7.32%。

两个 GGUF 中的词表与 Qwen 的分词器在全部 248,320 个解码 ID、1,495 个编码字符串和 32 个渲染的聊天历史上均一致。用例包括推理、工具以及消息内容中的角色标记字符串。

留出困惑度使用相同的 llama.cpp 构建在两个 GGUF 上测量，每个语料使用八个 512 token 窗口。越低越好。这些是小样本。

| 语料 | BF16 | 路由 Q4_K |
| --- | ---: | ---: |
| 来自 *I promessi sposi* 的意大利语散文 | 22.0588 | 21.6487 |
| 来自 `ds4_server.c` 的 C 源码 | 1.5604 | 1.5767 |

九个教师强制用例涵盖算术、代码、意大利语、中文、推理和标识符检索，提示长度分别为 276、4,736 和 15,136 token。使用相同的 llama.cpp 实现，Q4_K 和 BF16 在 45 个位置中的 42 个选择了相同的最高 token。从 BF16 到 Q4_K 的平均 KL 散度为 0.0794 nats。原生测试还比较了每个位置的全部 248,320 个 logits，包括两个模型选择不同 token 的预测。

在 Metal、CUDA 和 ROCm 上，BF16 和 Q4_K 在三种长度下都检索到了完整的六 token 标识符。每个原生后端在 BF16 中与 llama.cpp 在 45 个最高选择中的 42 个一致，在 Q4_K 中为 43 个。在 Q4_K 的 n-gram 于磁盘和 RAM 之间切换时，每个后端上所有测试位置的 logits 均逐位相同。

我们还在同一仓库中对编码代理进行了四次连续请求测试，每次回复后都进行独立检查。[编码代理 QA 结果](QWEN4_AGENT_QA.md)

## 测量吞吐量

我们使用 *I promessi sposi* 的开头作为提示，长度从 128 到 16,384 token，并要求 Q4 模型以贪心解码再生成 96 个 token。最后两列显示 8,192 token 提示后的生成速度。所有速度单位均为 token/秒。

| 机器 | Prefill 128 | Prefill 512 | Prefill 2,048 | Prefill 8,192 | Prefill 16,384 | 生成 | 使用 `--mtp` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| M5 Max | 915 | 1,647 | 1,906 | 1,832 | 1,780 | 69.2 | 79.3 |
| DGX Spark | 983 | 1,879 | 2,330 | 2,300 | 2,233 | 35.7 | 40.5 |
| Gorgon Halo | 630 | 1,177 | 1,428 | 1,445 | 1,374 | 25.5 | 30.1 |

我们保持模型加载，并为每次运行启动新会话。路由专家在内存中，n-gram 在磁盘上，操作系统页缓存已预热。Prefill 在关闭 MTP 并使用默认块大小的情况下测量。表中给出 128 和 512 token 时三次运行的中位数，以及每个更长长度两次运行的中位数。

可以像这样在不使用 MTP 的情况下尝试 8,192 token 测试。

```sh
./ds4-bench -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf \
    --prompt-file speed-bench/promessi_sposi.txt --ctx-start 8192 --ctx-max 8192 --gen-tokens 96
```

这会启动新进程。第一个提示可能较慢，尤其是操作系统需要从磁盘读取 n-gram 时。在 Spark 上的一次早期测试中，将 n-gram 从页缓存中逐出使 prefill 降至 1,122 token/s。立即重复则达到 1,624。

### 使用 MTP 生成

预测器通常对前 98,304 个词表条目评分。这每次猜测可节省约 600 MB 的权重读取。如果最后 32 个 token 中有两个超出该范围，则回退到完整词表。聊天分隔符不计入。

主模型会针对全部 248,320 个 token 检查每个提议。使用温度采样时，只有当它本来会采样该 token 时才接受猜测。错误猜测会保留下一步的抽样。

用贪心解码尝试此提示，观察预测器猜对的频率。

```sh
./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf \
    --ctx 1024 --nothink --mtp --temp 0 --presence-penalty 0 --mtp-timing -n 96 \
    -p 'In three paragraphs, explain why a B-tree reduces the number of disk reads. Include a numerical example.'
```

普通运行请同时省略 `--mtp` 和 `--mtp-timing`。要让预测器对整个词表评分，设置 `DS4_QWEN4_MTP_DRAFT_ROWS=0`。正值会固定行数。

我们使用非思考默认设置尝试了 12 个提示，然后在禁用 top-k 的情况下重复了四个。使用相同种子时，普通解码和 MTP 在每台机器上生成相同的 1,248 个 token。接近的情况仍可能走向另一边。在较长的 ROCm 运行中，一个小的舍入差异改变了哪个专家排在第八，最终改变了下一个词。
[推测生成 QA](QWEN4_AGENT_QA.md#optional-speculative-generation)

### 早期测量

在早期构建中，M5 Max 使用 `--prefill-chunk 4096` 在 8,192 token 时达到 1,789 token/s。在我们测试的全部 45 个位置上，最高 token 与默认块大小一致。两个最长提示上的部分分数略有不同。同时启用路由专家流式读取（`--ssd-streaming --ssd-streaming-cache-experts 4GB`）时，256 token 提示的 prefill 为 510 token/s，生成 40 个 token 的解码速度为 39.9 token/s。

在 Spark 上，CUDA 图重放与普通执行在交错会话、批量解码、会话重建和强制捕获失败的测试中，对全部 48 个全词表预测均一致。在 Gorgon 上，固定版本的 llama.cpp 参考实现使用相同的 Q4 权重和 8,192 token 散文提示，prefill 为 1,073 token/s，解码为 26.3 token/s。

### 硬件比较

对于一个普通 token，活跃主干和输出投影约占 5.25 GB 权重。词表投影占 1.02 GB。每层选出的八个专家在整个主干中占 0.57 GB。在 8,192 token 时，读写循环状态增加约 0.13 GB，每个所需键和值读取一次增加约 0.17 GB。由此得到每 token 约 5.54 GB 的工作估算。片上缓存可减少 DRAM 流量，而重复读取、临时缓冲区和额外遍历会增加流量。

| 后端 | 峰值内存带宽 | 实测 1 GiB 顺序 GPU 读取 | 峰值带宽下的解码估算 | 实测读取速率下的解码估算 |
| --- | ---: | ---: | ---: | ---: |
| M5 Max | 614 GB/s | 556 GB/s | 111 token/s | 100 token/s |
| DGX Spark | 273 GB/s | 240 GB/s | 49 token/s | 43 token/s |
| Gorgon Halo | 273 GB/s | 251 GB/s | 49 token/s | 45 token/s |

估算值将带宽除以建模流量。顺序读取测量值是 12 次 GPU 计时遍历的中位数。访问模式很重要。例如，Metal 时间戳显示 BF16 词表投影约 1.72 ms，相当于约 590 GB/s。在起始构建上的短上下文 Spark 跟踪测得，30.82 ms 解码间隔中有 27.38 ms 的 GPU 内核。CUDA 图重放现在将每个符合条件的循环层归为一次启动。[Apple 规格](https://www.apple.com/macbook-pro/liquid-retina-xdr-display/specs/) · [NVIDIA 规格](https://docs.nvidia.com/dgx/dgx-spark/hardware.html) · [AMD 规格](https://developer.amd.com/playbooks/user-guide/)

Prefill 将一次权重读取复用于多个提示 token。在注意力分数计算和循环更新之前，主干投影每个提示 token 约需 56.3 亿次有效浮点运算。一个 BF16 权重、FP32 激活的投影，具有 2,048 个输入通道、8,192 个输出通道和 2,048 个 token，在 Metal 上持续约 13 TFLOP/s，在 Spark 上为 31，在 Gorgon 上为 7.6。完整模型还会运行