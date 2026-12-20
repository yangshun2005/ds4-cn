# 性能与基准测试

[README](../README.md)

比较相同的检查点、量化、上下文和采样设置。
记录提交，以及权重是常驻、流式还是分布式。
保持其他 GPU 工作负载空闲，并按交替顺序重复：一次有利的运行不是速度结果。

## 上下文扫描

`ds4-bench` 在连续的上下文边界上测量预填充和生成：

```sh
./ds4-bench -m ds4flash.gguf \
  --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 --ctx-max 65536 --step-incr 2048 --gen-tokens 128
```

每个预填充数值测量新增加的区间。生成使用固定的贪心、非 EOS 探针。基准测试通常在每次探针后恢复内存快照；网络 TP/流水线运行以及超出其内存限制的快照改用前缀重放。不要将重放时间解释为持续预填充速度。

使用 `--step-mul F` 实现指数级上下文间隔。输出为 CSV，包含预填充吞吐量、生成吞吐量以及可用时的快照大小。
提示词是 [speed-bench](../speed-bench/README.md) 中清理过的公有领域 *I Promessi Sposi* 文本。

预填充默认值因配置而异：普通 DeepSeek 使用 4096 token 分块，CUDA TP 使用 2048，长 PRO 提示词可能使用 8192。GLM 自行选择分块并拒绝 `--prefill-chunk`。严格的 DeepSeek API 向量测试固定为 2048；不要将该设置推广到所有基准测试。

## 已记录的 Flash Q2 基线

这些现有扫描使用 2048 token 间隔，每个边界生成 128 个 token。它们是已记录的基线，不是对每个后续提交的测量。完整数据：[M5 Max](../speed-bench/m5_max.csv) 和 [DGX Spark](../speed-bench/gb10.csv)。

| 机器 | 上下文 | 预填充 | 生成 |
| --- | ---: | ---: | ---: |
| M5 Max, 128 GB | 2048 | 790.18 t/s | 39.35 t/s |
| M5 Max, 128 GB | 16384 | 572.53 t/s | 36.14 t/s |
| M5 Max, 128 GB | 32768 | 557.04 t/s | 34.36 t/s |
| M5 Max, 128 GB | 65536 | 398.50 t/s | 27.64 t/s |
| DGX Spark, 128 GB | 2048 | 825.76 t/s | 18.05 t/s |
| DGX Spark, 128 GB | 16384 | 872.44 t/s | 15.10 t/s |
| DGX Spark, 128 GB | 32768 | 855.94 t/s | 14.43 t/s |
| DGX Spark, 128 GB | 65536 | 822.98 t/s | 13.84 t/s |

![M5 Max Flash Q2 吞吐量](../speed-bench/m5_max_ts.svg)

M3 Ultra 上的历史 PRO Q2 测量保留在此图表中：

![M3 Ultra 上的 PRO Q2](../speed-bench/pro_model_m3_ultra_ts.svg)

## 接下来比较什么

- 对于 SSD 流式传输，记录有效缓存，并区分冷启动和热缓存。
- 对于多会话，同时报告单个延迟和聚合吞吐量。有序回退不是原生批处理。
- 对于 DSpark/MTP，也要比较普通解码。更快的草稿路径在不可预测的提示词上仍可能比普通解码更慢。
- 对于 TP，保持量化和提示词相同；比较两台机器上的常驻 Q4 与一台机器上的流式 Q4，既测量容量收益也测量并行性。

最近的专项 TP 和 DSpark 比较（包括其局限性）位于 [QA_BEFORE_RELEASES.md](../QA_BEFORE_RELEASES.md)。使用其中的速度回归流程，而不是在主 README 中累积一次性计时。