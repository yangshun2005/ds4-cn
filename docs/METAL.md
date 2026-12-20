# Apple Silicon 上的 Metal

[README](../README.md) | [入门指南](../README.md#start-here)

## 构建与运行

如需要，安装 Apple 命令行开发者工具：

```sh
xcode-select --install
```

在仓库根目录执行：

```sh
make
./download_model.sh ds4f-q2
./ds4
```

同一构建同时支持 M3 和 M5 Mac。硬件专属快速路径会自动选择，无需设置环境变量启用。对比性能时，请让其他占用 GPU 和内存的应用保持空闲。

## 选择模型

| 内存 | 起点 |
| --- | --- |
| 64 GB | Flash Q2，配合 `--ssd-streaming` |
| 96 GB | Flash Q2；为上下文和其他应用留出空间 |
| 128 GB | Flash Q2，或 GLM 5.3 Flash Q2（初始上下文适中） |
| 256 GB | Flash Q4/MXFP4 或 GLM 5.3 Flash Q4 |
| 512 GB | 更大的模型，包括 PRO Q2 |

此处 Flash 指 DeepSeek V4 Flash。V4.1 Flash 的内存需求不同，参见其[模型指南](MODELS.md#deepseek-v41-flash)。

这些只是起点，不保证任意上下文或会话数都能容纳。GLM 5.3 Flash Q2 在运行时分配前约为 90 GiB。加载为常驻模型前，请停止其他占用大量内存的工作负载。

```sh
./download_model.sh glm53-q2
./ds4 -m gguf/GLM-5.3-Flash-Q2.gguf --ctx 32768
```

对于大于内存的模型，从自动缓存大小开始：

```sh
./ds4 --ssd-streaming
```

增大专家缓存前，请先阅读 [SSD 流式加载](SSD_STREAMING.md)。不要为了启动超大的常驻模型而绕过内存保护。

## 两台 Mac

两台 128 GB Mac 可按 50/50 拆分路由专家，将更大的模型完全常驻运行。Thunderbolt RDMA 是低延迟选项；也支持 TCP。请遵循[张量并行设置](DISTRIBUTED.md#tensor-parallelism-between-two-macs)。超过两台机器时，使用[流水线并行](DISTRIBUTED.md#pipeline-parallelism)。

## 后续步骤

- [视觉与 GLM 模型](MODELS.md)
- [DSpark 与 GLM MTP](SPECULATIVE_DECODING.md)
- [批量服务](SERVER.md#multiple-sessions)
- [基准测试](PERFORMANCE.md)

对于 DeepSeek V4 Flash 和 PRO，`--power 70` 以吞吐量换取更低的持续 GPU 负载。V4.1 和 GLM 目前需要 `--power 100`。