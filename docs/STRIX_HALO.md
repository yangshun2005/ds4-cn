# AMD Strix Halo

[README](../README.md) | [入门指南](../README.md#start-here)

参考系统为 128 GB 的 Strix Halo，配备 Radeon 8060S（`gfx1151`），例如 Framework Desktop。ROCm 构建使用标准二进制名称，并默认选择 ROCm 后端。

## 前置条件

容器环境请参见维护中的 [ROCm toolbox](https://github.com/kyuz0/strix-halo-ds4-toolbox/blob/main/toolboxes/Dockerfile.rocm-10.0)。也可通过 [AI Toolbox Cockpit](https://github.com/kyuz0/ai-toolbox-cockpit) 管理。

原生 Ubuntu 构建需要 HIP、hipBLAS、hipBLASLt、rocBLAS、rocWMMA 和 hipCUB 开发文件。Ubuntu 26.04 环境使用了以下包：

```sh
sudo apt-get update
sudo apt-get install -y hipcc rocminfo rocm-smi \
  libamdhip64-dev libhipblas-dev libhipblaslt-dev librocblas-dev \
  librocwmma-dev libhipcub-dev
sudo usermod -aG render,video "$USER"
```

更改用户组后需注销并重新登录。DwarfStar 运行前，`rocminfo` 必须报告 `gfx1151`，且能打开 `/dev/kfd`。

部分打包的 rocWMMA 头文件缺少 `rocwmma/internal/`。若在此处编译失败，请安装与 ROCm 安装版本匹配的完整头文件，或使用容器。不要混用头文件版本作为通用变通方案。

## GPU 可见内存

检查 `rocminfo` 报告的内存池。部分 128 GB 配置仅向 GPU 暴露约 62 GB，不足以容纳常驻 Flash Q2 加运行时缓冲区。固件和内核的 GTT/TTM 设置控制此限制。

原生参考环境使用了以下内存参数：

```text
amdgpu.gttsize=126976 ttm.pages_limit=32505856 ttm.page_pool_size=32505856
```

这些参数是特定系统的起点，不是 DwarfStar 的分配预算。修改前请保留现有启动选项并查阅内核设置。即使 GPU 能寻址大部分内存，也要为操作系统保留可用 RAM。不要仅为照搬其他主机的配置而禁用 IOMMU；这会改变设备隔离。

## 构建并运行 Flash

```sh
make strix-halo
./download_model.sh ds4f-q2
./ds4 --rocm
```

`make rocm` 是别名。首次运行请使用当前的 0731 Q2 下载；更大的混合模型和 Q4 模型内存需求显著更高。Flash 的 ROCm 常驻路径和流水线路径不应与 GLM 的 SSD 流式路径混淆。

## DeepSeek V4.1 Flash

在 128 GB 机器上使用 Q2 加 SSD 流式：

```sh
./download_model.sh ds41f-q2
./ds4 --rocm -m gguf/DeepSeek-V4.1-Flash-Q2.gguf \
  --ssd-streaming --ctx 4096
```

341 GiB 的 GGUF 包含仅存于磁盘的 Engram 表。请将其放在快速本地 SSD 上，并从自动缓存大小开始。配套的 [V4.1 DSpark](SPECULATIVE_DECODING.md#deepseek-v41-flash-dspark) 支持文件是可选的。ROCm 不支持 V4.1 视觉和网络 TP。此后端尚未调优大预填充，可能较慢。

## GLM 5.3 Flash

参考 Q2 环境使用 SSD 流式，为其图和 KV 状态留出空间。从自动缓存大小和小上下文开始：

```sh
./download_model.sh glm53-q2
./ds4 --rocm -m gguf/GLM-5.3-Flash-Q2.gguf \
  --ssd-streaming --ctx 4096
```

GLM 5.2 也支持 ROCm 流式。全模型 GLM 5.2 推理需要它；分布式层切片可以常驻。调整缓存预算前请参阅 [SSD 流式](SSD_STREAMING.md)。

GLM 5.3 Flash 和 DeepSeek Flash Vision Experimental 均支持在 ROCm 上处理图像。按[模型与视觉](MODELS.md#vision)所述，用 `--vision FILE` 添加匹配的编码器。

无模型的路由内核检查请使用 `make test-mxfp4-rocm`。全模型验证见[测试](TESTING.md)。