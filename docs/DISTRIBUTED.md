# 跨机器推理

[README](../README.md)

有两种模式：

| 模式 | 拆分方式 | 主要用途 |
| --- | --- | --- |
| 张量并行 | 将路由专家和逐层工作拆分到两台 Mac 或两台 Spark | 常驻推理，降低每块 GPU 的每 token 工作量 |
| 流水线并行 | 将完整的层区间拆分到多台机器 | 容纳更大模型，并重叠长预填充 |

这些模式与[跨 CUDA 卡的张量并行](CUDA_MULTI_GPU.md)相互独立。
网络协议没有认证或加密。请使用可信机器和可信网络；每个对等节点运行同一提交。模型路径和构建产物必须一致。更改版本时，需同时更新所有 TP 对等节点。

## 两台 Mac 之间的张量并行

这是 50/50 拆分，且恰好只有一个 worker。不要传 `--layers`。
路由专家会被分片；注意力分区取决于模型。两块 GPU 处理同一个 token 并交换部分结果。这可以降低生成延迟，但收益取决于模型、链路和对比设置。

两台 128 GB Mac 适用于 V4 Flash Q4/MXFP4 或 GLM 5.3 Flash Q4。
GLM 5.2 IQ2_XXS 是另一个经过测试的容量配置。V4.1 Flash Q2 也可在两台 128 GB Mac 上运行。在每台机器上下载 `ds41f-q2`，并在两边传入相同的 `-m` 路径。1214 文件与内存预算见[下文](#deepseek-v41-flash-1214)。
更大的量化版本即使张量布局受支持，也可能需要更大的机器。

### 链路设置

使用 Thunderbolt 线缆。RDMA 需要活动的 verbs 设备和 IPv4 映射的 GID；仅 ping 通并不能证明这一点。

```sh
rdma_ctl status
ibv_devinfo -v
```

地址必须位于已连接的成员接口上，而不仅是 Thunderbolt 桥接接口。例如，确认哪些接口处于活动状态后：

```sh
# Machine A, example member interface en1.
sudo ifconfig en1 inet 10.99.0.2/30 alias
# Machine B, example member interface en6.
sudo ifconfig en6 inet 10.99.0.1/30 alias
```

对于在空闲 128 GB Mac 上测试的大分片，该设置提高了两台机器每次启动的 GPU 有线内存上限：

```sh
sudo sysctl iogpu.wired_limit_mb=120000
```

这仅适用于该内存配置。它授予更大的 GPU 预算，并不会增加 RAM。提高本机上限前，请检查模型、上下文和系统余量。

### 启动配对

在两台机器上下载相同模型。以 GLM 5.3 Flash Q4 为例：

```sh
./download_model.sh glm53-q4
```

先启动 worker；协调器加载期间它会重试：

```sh
# Machine B.
./ds4 --tensor-parallel --role worker \
  --coordinator 10.99.0.2 9911 --transport rdma --ctx 8192

# Machine A.
./ds4 --tensor-parallel --role coordinator \
  --listen 10.99.0.2 9911 --transport rdma --ctx 8192
```

verbs 设备和 GID 会自动选择。若有歧义，请根据 `ibv_devinfo` 指定 `--rdma-device` 和 `--rdma-gid-index`。RDMA 不可用时，两个对等节点都使用 `--transport tcp`。不要用 `curl` 或 `nc` 探测等待中的协调器：它可能将该连接视为 worker 握手。

请在终端或受管会话中保持 worker 运行，并保留双方日志。不要仅因重试成功，就把反复出现的握手或 RDMA 超时视为 QA 通过。

协调器可以是 `ds4`、`ds4-agent`、`ds4-server` 或 `ds4-bench`；worker 运行 `ds4`。对于支持视觉的模型，两边都传入相同的 `--vision FILE` 以支持图像输入。
对于 GLM MTP，两边都启用 `--mtp`。对于 DeepSeek DSpark，两边都需要匹配的支持模型和 DSpark 选项。这包括 V4.1。

TP 磁盘缓存恢复目前会在两个 rank 上重建完全相同的已保存 token 前缀，而不是只恢复协调器。恢复时预计会有预填充。
参见[推测解码](SPECULATIVE_DECODING.md)和[服务](SERVER.md)。

## 两台 Spark 之间的张量并行

V4 Flash 0731 Q2/MXFP4 和 V4.1 Flash Q2 文本推理支持每个 rank 一块 GPU，专家按 50/50 拆分。每台 Spark 持有约 45 GiB 的 Flash 0731 Q2 权重、77 GiB 的 Flash MXFP4 权重，或 81 GiB 的 V4.1 权重，另加上下文和运行时缓冲区。V4.1 Engram 表保留在磁盘上。不要添加 `--ssd-streaming` 或 `--cuda-tensor-parallel`：它们选择不同的内存/执行模式。

在两台机器上用 `make cuda-spark` 构建同一提交，并在两边下载 `ds41f-q2`。RDMA 需要构建时的 libibverbs 开发头文件、其运行时库，以及活动的 RoCEv2 链路。检查 `ibv_devinfo -v`，并使用直连端口的地址，而非管理网络。

例如，协调器位于直连链路的 `172.31.250.1`：

```sh
# Worker.
./ds4 --cuda -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf --ctx 32768 \
  --tensor-parallel --role worker --coordinator 172.31.250.1 9911 \
  --transport rdma

# Coordinator.
./ds4 --cuda -m gguf/DeepSeek-V4.1-Flash-1214-IQ2_XXS-Q2_K-imatrix.gguf --ctx 32768 \
  --tensor-parallel --role coordinator --listen 172.31.250.1 9911 \
  --transport rdma
```

链路地址会选择匹配的 verbs 设备和 GID。若选择有歧义，请使用 `--rdma-device` 和 `--rdma-gid-index`。两个对等节点也可使用 `--transport tcp`。

对于 Flash 0731，在两台主机上下载 `ds4f-q2` 或 `ds4f-mxfp4`，并在相同命令中使用其 GGUF 路径。对于 DSpark，两边都下载 `ds4f-dspark`，并在两条命令中都添加 `--dspark --mtp-model PATH`。通过 RDMA 使用 MXFP4 时，两块 GPU 还会分担 drafter 工作。除支持模型和上下文外，每个 rank 还需约 2.5 GiB 额外内存。如果 worker 没有 drafter，或配置无法使用该拆分，则草稿生成留在协调器上。
速度取决于提示词。

协调器可以是 `ds4-agent`、`ds4-server` 或 `ds4-bench`。两边需匹配上下文大小及任何 `--prefill-chunk` 覆盖值。对于 V4.1，五个或更多就绪会话使用原生批量解码；更小的组按顺序运行。
在服务器上使用 `--batched-session 8`，并为全部八个上下文预留内存。
Flash 0731 网络会话目前按顺序运行，不支持原生批处理。
CUDA 网络 TP 不支持视觉或其他模型/量化布局。

## DeepSeek V4.1 Flash 1214

在每台机器上运行 `./download_model.sh ds41f-q2`。使用上面的 Spark 命令，并将地址替换为直连链路上协调器的地址。对于两台 Mac，两边都将 `--cuda` 替换为 `--metal`。

IQ2 文件在每块磁盘上占用 341 GiB。每块 GPU 常驻 80.56 GiB 权重，包括其一半的路由专家。32K 上下文时，每块 GPU 还需预留约 8 GiB。两个 Engram 表在文件中另占 189 GiB。DwarfStar 只从磁盘读取所需行。保持 `--ssd-streaming` 关闭。

在 1024 token 故事提示词后接 192 个贪婪 token 的测试中，我们测得两台 M5 Max Mac 通过 Thunderbolt RDMA 达到 52 tokens/s，两台 DGX Spark 通过 RoCE 达到 24 tokens/s。使用 V4.1 DSpark 文件时，相同提示词下分别为 46 和 22 tokens/s。先尝试普通解码。如果有[匹配的 drafter](SPECULATIVE_DECODING.md)，向两个进程传入 `--dspark --mtp-model FILE`，在你自己的提示词上尝试。

## 流水线并行

每个进程只映射分配给它的层，并保留该部分的 KV 状态。层区间为闭区间。`N:output` 包含最后一层和输出头。激活值通过 TCP 从一个阶段传到下一个阶段。

对于两台机器上的 Flash Q4，两边都下载 `ds4f-q4`，然后启动各自一侧。将示例地址替换为协调器可达的地址：

```sh
# Machine A.
./ds4 --role coordinator --layers 0:19 --listen 10.99.0.2 9911

# Machine B.
./ds4 --role worker --layers 20:output --coordinator 10.99.0.2 9911
```

通常将输出头交给最后一个 worker。有多个 worker 时，选择覆盖整个模型且互不重叠的区间。worker 向协调器注册其区间；中间 worker 将激活值直接转发到下一阶段。

长预填充块可以同时占用不同阶段。单个生成流无法利用这种重叠：每个 token 必须先完成整条路径，才能采样下一个 token。流水线模式主要用于容量和长预填充吞吐量，不保证解码加速。

### 完整 PRO Q4

对于两台 512 GB Mac Studio，使用拆分产物：

```sh
# Machine A.
./download_model.sh pro-q4-layers00-30
./ds4 -m gguf/DeepSeek-V4-Pro-Q4K-Layers00-30.gguf \
  --role coordinator --layers 0:30 --listen 10.99.0.2 9911

# Machine B.
./download_model.sh pro-q4-layers31-output
./ds4 -m gguf/DeepSeek-V4-Pro-Q4K-Layers-31-output.gguf \
  --role worker --layers 31:output --coordinator 10.99.0.2 9911
```

这些下载不会更改 `ds4flash.gguf`。启动开销较大，因为每一侧都必须将其模型分片常驻内存。

### 调优与恢复

先保持默认块大小。`--dist-prefill-window N` 控制同时在途的块数；`--dist-prefill-chunk N` 覆盖由会话推导的块大小。`--debug` 显示路由和逐跳耗时。

激活值默认使用 32 位传输。`--dist-activation-bits 16` 将载荷减半；`8` 更激进。这些只改变传输线上的数值精度，不改变权重或 KV 存储。更改后请验证输出。

worker 断开会使路由失效。在途工作可能失败；后续请求需要完整路由才能继续，协调器可以重放已保存的 token 前缀以重建 worker 状态。流水线快照将所有层分片序列化为一个载荷，并在加载时重新分发。

协议细节参见 [ds4_distributed.c](../ds4_distributed.c) 和 [ds4_tp.c](../ds4_tp.c)。