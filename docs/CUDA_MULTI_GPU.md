# NVIDIA CUDA GPU

[README](../README.md) | [入门指南](../README.md#start-here)

**支持 Ada Lovelace，包括 48 GB 的 L40S 显卡。** 这是一个重要用例：其他推理实现需要更新 GPU 的模型，只要 DwarfStar 支持其 GGUF 布局，仍可在此运行。Flash 内核不依赖 Blackwell 的原生 FP4 指令；Ada 使用相应的 CUDA 路径。支持仍取决于具体模型，并不保证能运行任意 GGUF。

## 构建

安装 NVIDIA 驱动和 CUDA 工具包，包括 `nvcc` 和 cuBLAS。使用本机 GPU 架构，或显式选择 Ada：

```sh
make cuda-generic
# For an Ada build:
make cuda CUDA_ARCH=sm_89
```

GB10 机器请改用 [DGX Spark](DGX_SPARK.md) 目标。

## 常规层放置

不使用张量并行时，DwarfStar 将完整层放到选定的 GPU 上。`--gpu-vram auto` 使用报告的可用显存，并为计算图和上下文预留空间。显式预算为逗号分隔的 GiB 值，每台设备一个。

```sh
./download_model.sh ds4f-q2
./ds4 --cuda --gpu-devices 0,1,2,3 --gpu-vram auto --ctx 32768
```

这也是 GLM 的多 GPU 放置模式。若布局需要不受支持的 CPU 执行，启动会拒绝；必要时减少上下文或选择更小的模型。

## Flash 张量并行

`--cuda-tensor-parallel` 将 GPU 配对，并在每对内部划分路由专家工作。每对还负责连续的层范围。这是进程内配置，不是网络 `--role coordinator` / `--role worker` 模式。

设备顺序很重要。先列出所有承载层的 GPU，再列出其配对设备。对于物理配对 `(0,1)`、`(2,3)`、`(4,5)`、`(6,7)`，使用：

```text
0,2,4,6,1,3,5,7
```

用 `nvidia-smi topo -m` 检查机器拓扑；不要假设此顺序在其他服务器上也能给出最佳配对。每对中每块 GPU 存储一半路由专家。稠密注意力、路由器和共享专家在配对内复制；输出头按词表分片。

对于已测试的八卡 L40S 配置：

```sh
./download_model.sh ds4f-q4
./ds4-agent --cuda --cuda-tensor-parallel \
  --gpu-devices 0,2,4,6,1,3,5,7 --gpu-vram auto --ctx 100000
```

Q4 具有原生分组路由内核，适合多用户吞吐量。Q2 需要更少内存，但不受支持的分组形状会使用较慢但正确的回退路径。四张 48 GB 显卡配 Q2、八张配 Q4 是已测试配置。仅设备数为偶数并不保证内存足够。

## 服务多个用户

```sh
./ds4-server --cuda --cuda-tensor-parallel \
  --gpu-devices 0,2,4,6,1,3,5,7 --gpu-vram auto \
  --ctx 100000 --batched-session 16 --host 0.0.0.0
```

受支持的八卡 L40S Flash 配置在 16 个解码行下已达到约 126 总生成 token/s。这是总吞吐量，不是单个用户的速度。记录的条件和回归要求见 [QA 指南](../QA_BEFORE_RELEASES.md)。

CUDA TP 默认使用 2048 token 的预填充块。16 会话、100k 上下文配置请保持该默认值；更大的块需要更多临时内存。若所有 KV 状态无法容纳，减少会话数或上下文。

仓库的[服务器启动脚本](../run-nvidia-tp-server.sh)是 L40S 部署的示例，不是可移植的默认配置：它使用特定主机的模型和缓存路径，并默认使用 MXFP4。上述命令无需启动脚本或环境调优。磁盘缓存和 API 访问见[服务](SERVER.md)。