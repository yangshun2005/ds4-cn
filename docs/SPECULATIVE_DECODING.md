# 推测解码

[README](../README.md)

推测解码用较小的草稿块提出未来 token，再由主模型校验。被接受的前缀在一次校验中推进多个 token 的生成。它不会加速预填充。

该功能需主动启用。收益取决于提示词、模型、后端和上下文长度；接受率低时反而更慢。请实测你的工作负载，不要假定草稿模型总能带来收益。

## DeepSeek Flash：DSpark

DSpark 是独立的支持 GGUF，不是独立语言模型。它最多提出五个未来 token。其检查点必须与主模型匹配：

| 主检查点 | 下载 | 支持文件 |
| --- | --- | --- |
| Flash 0731 | `ds4f-dspark` | `gguf/DeepSeek-V4-Flash-DSpark-support-0731.gguf` |
| Flash Vision Experimental | `ds4f-vision-dspark` | `gguf/DeepSeek-V4-Flash-Vision-Exp-DSpark-support.gguf` |

对于 0731 Q2 模型：

```sh
./download_model.sh ds4f-q2
./download_model.sh ds4f-dspark
./ds4 --dspark --mtp-model gguf/DeepSeek-V4-Flash-DSpark-support-0731.gguf
```

Vision Experimental 请替换为对应的主模型和支持文件。不要混用两个检查点。PRO 不支持 DSpark。
相同参数也适用于 `ds4-agent` 和非批处理的 `ds4-server` 请求。

支持文件增加约 5.6 GiB 权重及运行时状态。主模型必须常驻；外部 DSpark 不支持 SSD 流式加载。
该次运行中 DSpark 会取代旧版单阶段 MTP 草稿器；两者不叠加。

常驻 M5 路径会批处理受支持的校验器专家行，包括双 Mac TP。
在 DGX Spark 上，常驻 Flash 0731 Q2 和双 Spark MXFP4 也会用更长草稿批处理种子，并使用小批量 Q8 和专家内核。无需额外参数。
单 Spark Q2 使用 0.4 的置信度剪枝阈值。双 Spark Flash 0731 Q2 和 MXFP4 关闭置信度剪枝，并在两个节点都加载支持文件时通过 RDMA 拆分草稿器。`--dspark-confidence` 可覆盖阈值。精确采样保持默认阈值 0.8。
调度器可在草稿无收益时退避。默认选择快速路径；正常使用无需诊断环境变量。
已记录的对比见 [QA 指南](../QA_BEFORE_RELEASES.md)。

对于已测试的 Strix Halo 编码配置，使用 `--dspark --dspark-confidence 0.7`，保持默认五 token 草稿上限和调度器。客户端采样为温度 `1.0`、`top_p=0.95`、`min_p=0`、`top_k=0`；高推理模式也在编码和工具调用请求上验证过。这使用下文所述的机会式采样；这些测量不代表精确模式吞吐量。`--mtp-draft` 控制旧版自回归 MTP，不控制 DSpark 草稿宽度。

## DeepSeek V4.1 Flash：DSpark

V4.1 有独立的 8.04 GiB 支持 GGUF。它保留原生 MXFP4 专家，并使用与 V4 Flash 不同的草稿图。不要互换文件。
构建方法见 [转换](../gguf-tools/README.md#convert-v41-dspark)。

```sh
./ds4 -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf \
  --ssd-streaming --dspark \
  --mtp-model gguf/DeepSeek-V4.1-Flash-DSpark.gguf
```

相同选项适用于 `ds4-agent` 和 `ds4-server`。Metal、CUDA 和 ROCm 支持单主机执行，目标权重可常驻或使用 SSD 流式加载。草稿器保持常驻，因此需另留 8 GiB。
双主机张量并行支持 Metal 和 CUDA：在协调器和 worker 上都添加相同的 `--dspark --mtp-model FILE` 选项。每个节点都保持草稿器常驻；目标模型及其校验跨两块 GPU 运行。

最多同时校验五个草稿。适用下述采样选择；`--mtp-exact-sampling` 对 V4.1 使用采样提议和完整的接受/纠正规则。恢复的会话会用 128 个普通 token 预热草稿窗口，再恢复推测。请在你的提示词上实测速度：接受率和 SSD 缓存大小都很关键。V4.1 DSpark 仍可能比普通解码慢，TP 模式下也是如此。

## GLM：内置 MTP

GLM 的草稿块已包含在主 GGUF 中：

```sh
./ds4 -m gguf/GLM-5.3-Flash-Q2.gguf --mtp
```

`--mtp-timing` 也会启用它，并打印接受率和计时计数器。
当前 GLM 周期最多提交两个 token。无需外部支持文件，普通解码仍是默认方式。

## Qwen4-35B-A3B

主 GGUF 已包含预测器。在 Metal、CUDA 或 ROCm 上添加 `--mtp` 即可使用。

```sh
./ds4 -m gguf/Qwen4-35B-A3B-Q4_K-Routed-BF16.gguf --mtp
```

Qwen4-35B 在非零温度下自动使用精确采样。预测器通常只查看前 98,304 个词表条目，每次草稿节省约 600 MB 内存流量。主模型仍考虑所有 token。[Qwen4 指南](QWEN4_35B.md#generation-with-mtp) 说明它如何适应文本以及如何测量差异。

## Qwen3.8：内置 MTP

两个 Qwen3.8 下载都在主 GGUF 中包含 MTP 和原生 BF16 n-gram。

```sh
./download_model.sh qwen38-q4k
./ds4 --mtp
```

省略 `--mtp` 时，普通解码使用同一文件。非零温度下添加 `--mtp-exact-sampling` 以保持目标采样分布。Metal 和 CUDA 设置见 [Qwen 设置](QWEN38_FLASH_NEXT.md)。

对于使用 Metal SSD 流式加载的 Q2 模型：

```sh
./ds4 --metal -m gguf/Qwen3.8-Flash-Next-Q2.gguf \
  --ssd-streaming --ctx 4096 --prefill-chunk 128 \
  --mtp-timing --temp 0 --nothink -n 100 \
  -p "narrami la storia di roma"
```

`--mtp-timing` 启用 MTP，并报告校验周期和首草稿接受率。请与去掉该选项的同一命令对比生成吞吐量：接受的提议太少时，推测解码可能浪费时间，尤其是从 SSD 加载预测器专家时。

Qwen 的[官方模型配置](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/config.json)包含一个 MTP 层，没有专用 token 嵌入。同一层可重复调用以提出多个 token；MTP 层数不是草稿长度。[官方博客](https://www.alibabacloud.com/blog/qwen3-8-flash-next-a-new-architecture-towardsultimate-cost-efficiency_603501)描述了多步训练该模块并在其中使用 QSA。这些权重已包含在 GGUF 中，无需单独草稿模型。

使用 SSD 流式加载时，提示词预填充默认根据主干隐藏状态和下一个提示词 token 准备预测器的 K/V 与索引器缓存。它跳过预测器的注意力输出、MoE 和词表头，因此该准备过程不会从 SSD 流式加载预测器专家。最终隐藏行会保留到实际下一个 token 确定。快照恢复和推测回滚也会保留该行。对该模型每行开销 40 KiB，含三个校验器快照最多 160 KiB。Qwen 载荷版本 3 存储已初始化前缀和保留行。版本 2 检查点和普通检查点直接恢复目标状态。启用 MTP 但没有保存的预测器尾部时，引擎会先重放一次已保存 token 再继续。权重常驻时，预填充跳过历史预测器投影，并将这些缓存行初始化为零。MTP 和目标校验保持启用。准备完整历史可提高长生成的草稿接受率。使用 `DS4_QWEN4_MTP_PREFILL=on` 也可为常驻权重启用。[Qwen MTP 设置](QWEN38_FLASH_NEXT.md)

该周期默认提前草拟一个 token，并在近期首草稿接受率完美时启用**第二个链式草稿**（基于预测器自身流额外执行一次 nextn 层步骤，在 3 行校验中验证），在连续拒绝第二草稿后停用。
`DS4_QWEN4_MTP_DEPTH=2` 或 `=3` 固定深度；`0`（默认）为自适应策略。

## 采样与可复现性

温度为零时，被接受的草稿必须与目标的贪心续写一致。非零温度下，默认模式为机会式：普通 token 使用请求的采样设置，但匹配的贪心草稿会被直接接受。提议后缀不匹配时恢复采样。这刻意比普通采样更具确定性。

使用 `--mtp-exact-sampling` 保持普通目标采样分布。贪心提议按其目标概率接受；采样提议使用目标与草稿的概率比。拒绝时从剩余目标概率质量中采样。

当校验块跨越工具采样模式边界时（例如服务器解码期间进入工具调用语法），服务器会回退到块起点并重新评估边界 token，使下一次采样使用新模式。精确采样下，该回退恢复校验前的循环状态快照，而不是重置图，因此长保留上下文不会在每个边界重放。

被接受的 token 保留批处理校验器产生的状态。浮点归约顺序可能与单 token 解码不同，因此长贪心续写不必逐字节一致。与普通仅目标路径对比 DeepSeek 时，使用 `--quality` 或 `--dspark-strict`；它们禁用推测接受路径。它们不保证在不同硬件或执行配置下输出完全一致。

会话批处理服务使用普通目标解码，不会将 DSpark/MTP 与会话批处理结合。见[服务](SERVER.md#multiple-sessions)。