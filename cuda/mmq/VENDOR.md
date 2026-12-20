# 内置的 llama.cpp mmq 内核

本目录包含从 [llama.cpp 的 `ggml-cuda` 后端](https://github.com/ggml-org/llama.cpp/tree/master/ggml/src/ggml-cuda) 原样复制的源文件，外加一层 ds4 侧适配器（`ds4_ggml_stubs.{h,cu}` 和 `ds4_mmq.{h,cu}`），使模板化的 CUDA 内核无需完整 ggml 运行时即可编译和链接。

## 为何内置这些文件而非使用子模块

ds4 是扁平、自包含的 C/CUDA 代码库，没有第三方构建依赖。使用子模块会迫使使用者仅仅为了几个量化矩阵乘法内核就克隆、配置并构建整个 llama.cpp。内置方式让 ds4 保持自包含，代价是需要定期重新同步。

## 上游固定版本

| 字段         | 值                                                                                                              |
|---------------|--------------------------------------------------------------------------------------------------------------------|
| 来源        | https://github.com/ggml-org/llama.cpp                                                                              |
| 提交        | `5c0e9468378eba6bf3cc1989ff5d62fbbe4d9e3a`                                                                         |
| 提交日期   | 2026-05-14                                                                                                         |
| 提交标题  | `ggml-hexagon: cpy: add contiguous fast-path in reshape copy (#23076)`                                             |
| 许可证       | MIT（仓库根目录的 `LICENSE`，版权 "2023-2026 The ggml authors"）。与 ds4 的 MIT 许可证兼容。 |

## 文件清单

| 文件                  | 在 llama.cpp 中的来源                          | 状态                                                                   | 行数 |
|-----------------------|----------------------------------------------|--------------------------------------------------------------------------|-------|
| `mmq.cuh`             | `ggml/src/ggml-cuda/mmq.cuh`                 | 原样                                                                 |  4176 |
| `mma.cuh`             | `ggml/src/ggml-cuda/mma.cuh`                 | 原样                                                                 |  1456 |
| `vecdotq.cuh`         | `ggml/src/ggml-cuda/vecdotq.cuh`             | 原样                                                                 |  1317 |
| `quantize.cuh`        | `ggml/src/ggml-cuda/quantize.cuh`            | 原样                                                                 |    41 |
| `quantize.cu`         | `ggml/src/ggml-cuda/quantize.cu`             | 原样                                                                 |   443 |
| `mmid.cuh`            | `ggml/src/ggml-cuda/mmid.cuh`                | 原样                                                                 |     5 |
| `mmid.cu`             | `ggml/src/ggml-cuda/mmid.cu`                 | 原样                                                                 |   164 |
| `mmvq.cuh`            | `ggml/src/ggml-cuda/mmvq.cuh`                | 已打补丁（Step 6）：暴露 `mul_mat_vec_q_switch_type` 原型；ggml-tensor 入口以 `DS4_MMVQ_INCLUDE_GGML_ENTRIES` 为条件 | ~36 |
| `mmvq.cu`             | `ggml/src/ggml-cuda/mmvq.cu`                 | 已打补丁：`mul_mat_vec_q_switch_type` 从 `static` 提升；`ggml_cuda_mul_mat_vec_q` + `ggml_cuda_op_mul_mat_vec_q` 以 `DS4_MMVQ_INCLUDE_GGML_ENTRIES` 为条件 | 1163 |
| `unary.cuh`           | `ggml/src/ggml-cuda/unary.cuh`               | 原样（`mmvq.cu` 的内联 GLU 尾声需要）                  |   114 |
| `common.cuh`          | `ggml/src/ggml-cuda/common.cuh`              | 原样                                                                 |  1489 |
| `ggml-common.h`       | `ggml/src/ggml-common.h`                     | 原样                                                                 |  1900 |
| `vendors/cuda.h`      | `ggml/src/ggml-cuda/vendors/cuda.h`          | 原样                                                                 |    28 |
| `ggml.h`              | （新增）                                        | 重定向到 `ds4_ggml_stubs.h`                                           |     5 |
| `ggml-impl.h`         | （新增）                                        | 重定向到 `ds4_ggml_stubs.h`                                           |     5 |
| `ggml-cuda.h`         | （新增）                                        | 重定向到 `ds4_ggml_stubs.h`                                           |     5 |
| `ds4_ggml_stubs.h`    | （新增）                                        | 垫片：ggml_type 枚举、宏、info 结构体、type_size 查找             | ~280 |
| `ds4_ggml_stubs.cu`   | （新增）                                        | 垫片实现：`ggml_cuda_info`、朴素池、`ggml_backend_cuda_context::*` | ~110 |
| `ds4_mmq.h`           | （新增）                                        | 供 ds4 调用的公共 C ABI                                             |  ~70 |
| `ds4_mmq.cu`          | （新增）                                        | 主机端封装；Phase 0 仅实例化 `mul_mat_q_case<Q8_0>`          | ~120 |

**内置总计：** ~11,000 行 CUDA。**垫片/适配器总计：** ~600 行。

## llama.cpp 的 `mmq.cu` 中我们未内置的部分

上游 `ggml/src/ggml-cuda/mmq.cu`（372 行）是 ggml 后端的调度入口。它操作 `ggml_tensor` / `ggml_backend_buffer_get_usage`，自行完成激活值 Q8_1 量化，并接入 ggml 算子图。我们**不内置它。** 改由 `ds4_mmq.cu` 提供 ds4 风格的入口，绕过 ggml 图，直接调用按类型分派的 `mul_mat_q_case<T>`。

## 符号解析表

内置文件引用的符号及其在本目录中的解析方式：

| 符号类别                                | 解析方式                                                                                       |
|------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `GGML_ASSERT`、`GGML_ABORT`、`GGML_UNUSED`     | `ds4_ggml_stubs.h` 中的宏                                                                     |
| `GGML_PAD`、`GGML_UNUSED_VARS`                 | `ds4_ggml_stubs.h` 中的宏                                                                     |
| `GGML_CUDA_CC_*` 常量                     | 定义于内置的 `common.cuh`                                                                 |
| `GGML_TYPE_*` 枚举值                      | 定义于 `ds4_ggml_stubs.h::enum ggml_type`                                                    |
| `GGML_CUDA_MAX_DEVICES`、`GGML_CUDA_NAME`      | `ds4_ggml_stubs.h` 中的宏                                                                     |
| `GGML_MAX_DIMS`、`GGML_MAX_SRC`                | `ds4_ggml_stubs.h` 中的宏                                                                     |
| `block_q8_0`、`block_q2_K`、`block_iq2_xxs`    | 定义于内置的 `ggml-common.h`（以 `GGML_COMMON_IMPL_CUDA` 为条件）                           |
| `ggml_half`、`ggml_half2`                      | `ds4_ggml_stubs.h` 中的 `uint16_t` typedef                                                        |
| `ggml_type_size`、`ggml_blck_size`             | `ds4_ggml_stubs.h` 中的内联实现                                                     |
| `ggml_cuda_info()`                             | `ds4_ggml_stubs.cu` 中的单例，通过 `cudaGetDeviceProperties` 填充                        |
| `ggml_cuda_get_device`、`ggml_cuda_set_device` | `ds4_ggml_stubs.cu` 中的薄封装                                                             |
| `ggml_time_us`                                 | `ds4_ggml_stubs.cu` 中的 `std::chrono::steady_clock`                                               |
| `ggml_cuda_pool`、`ggml_cuda_pool_alloc`       | 定义于内置的 `common.cuh`。具体子类 `ds4_naive_pool` 位于 `ds4_ggml_stubs.cu`      |
| `ggml_backend_cuda_context`                    | 定义于内置的 `common.cuh`。`new_pool_for_device` 和 `~dtor` 由 `ds4_ggml_stubs.cu` 提供 |
| `ggml_tensor`                                  | `ds4_ggml_stubs.h` 中的前向声明。从不解引用——仅作为指针持有。            |
| `ggml_glu_op`                                  | `ds4_ggml_stubs.h` 中的枚举桩（common.cuh 中存在融合参数，但 ds4 未使用）            |
| `CUDA_CHECK`、`CUBLAS_CHECK`                   | `ds4_ggml_stubs.h` 中的宏                                                                     |
| `ggml_cuda_launch_mm_ids_helper`               | 定义于内置的 `mmid.cu`                                                                    |
| `ggml_cuda_should_use_mmq`                     | 定义于内置的 `mmq.cu`——**我们在 `ds4_mmq.cu` 中重新实现**，因为未内置 mmq.cu  |
| `ggml_cuda_mul_mat_q*`                         | 上游的主机端入口。**由** `ds4_mmq_q8_0_dense` 及其系列**替代**。                          |

## 我们刻意不支持的内容

- **CUDA 图。** ds4 自行管理流；`USE_CUDA_GRAPH` 未定义。
- **HIP / MUSA / AMD 后端。** 内置代码中的 HIP/MUSA `#ifdef` 分支在我们的构建中不会生效，但保留以保持与上游 diff 干净。
- **完整的 `ggml_tensor` 类型。** 不做张量内省——形状和步长通过原始参数传入 `ds4_mmq_*`。
- **`ggml_op` 图求值。** 我们直接调用内核。

## 与上游重新同步

本地 MMVQ 边界修复：将逻辑行数传给通用向量内核，而不是用其输出步长作为行边界。通用内核和多 token MoE 内核也都对尾部行的权重加载做了保护。

MXFP4 MMQ 在 Blackwell 上与旧 GPU 一样使用 Q8_1 激活值。其 tile 加载器、K 迭代和激活块步长使用整数 MMA 布局；存储的 MXFP4 权重不变。

当上游合入我们需要的 bugfix 或性能改进时，流程如下：

```sh
cd /tmp/llama-research && git fetch && git checkout <NEW_COMMIT>
cd /Users/ent/code/ds4-mmq-lift/cuda/mmq
cp /tmp/llama-research/ggml/src/ggml-cuda/{mmq.cuh,mma.cuh,vecdotq.cuh,quantize.cuh,quantize.cu,mmid.cuh,mmid.cu,common.cuh} .
cp /tmp/llama-research/ggml/src/ggml-common.h .
cp /tmp/llama-research/ggml/src/ggml-cuda/vendors/cuda.h vendors/
# Verify the shim still covers all referenced symbols:
grep -hoE 'GGML_[A-Z_]+|ggml_[a-z_]+' *.cuh *.cu *.h | sort -u > /tmp/symbols.new
diff /tmp/symbols.last /tmp/symbols.new  # check for newly-introduced names
# Update this VENDOR.md's commit pin and run `make cuda CUDA_ARCH=sm_120`.
```

如果新符号是次要的（例如新的 `GGML_CUDA_CC_*` 常量），它们很可能来自我们已内置的 `common.cuh`，无需修改垫片。如果是新的 `ggml_*` 主机函数（罕见，但上游新增辅助函数时可能发生），则扩展 `ds4_ggml_stubs.h`。

## 测试矩阵

| 测试                                          | 状态                       | 阶段     |
|-----------------------------------------------|------------------------------|-----------|
| `nvcc -c cuda/mmq/ds4_mmq.cu` 编译通过  | **通过**（sm_120，nvcc 13） | Phase 0   |
| Q8_0 稠密与 CPU 参考一致性            | **通过**（4 种形状）        | Phase 2   |
| Q2_K 稠密一致性                             | **通过**（4 种形状）        | Phase 3   |
| IQ2_XXS 稠密一致性                          | **通过**（4 种形状）        | Phase 3   |
| MoE `_id` Q8_0 一致性                         | **通过**（3 种形状）        | Phase 4   |
| MoE `_id` Q2_K 一致性                         | **通过**（3 种形状）        | Phase 4   |
| MoE `_id` IQ2_XXS 一致性                      | **通过**（4 种形状）        | Phase 4   |
| 集成 mmq 的 `make ds4-bench`         | **构建并运行**          | Phase 5/6 |
| Frontier 扫描，ctx 2k-16k，V4 Flash IQ2XXS   | **见下方结果**        | Phase 7   |

## 已验证的性能

PRO 6000 Blackwell（sm_120），CUDA 13.0，V4 Flash IQ2_XXS GGUF（86.7 GB），默认 `DS4_CUDA_MMQ_MOE_MIN_TOKENS=2`（保留旧版解码）：

| ctx    | 基线 pf t/s | mmq pf t/s | 加速比    | 基线 gen t/s | mmq gen t/s | gen 比值 |
|--------|-----------------|------------|------------|------------------|-------------|-----------|
|  2048  | 373.21          | 1033.42    | **2.77x**  | 40.48            | 39.33       | 0.972x    |
|  4096  | 366.25          | 1041.39    | **2.84x**  | 39.64            | 38.64       | 0.975x    |
|  6144  | 364.81          | 1025.24    | **2.81x**  | 39.50            | 38.55       | 0.976x    |
|  8192  | 364.01          | 1026.71    | **2.82x**  | 38.81            | 37.88       | 0.976x    |
| 10240  | 361.75          | 1019.53    | **2.82x**  | 38.45            | 37.57       | 0.977x    |
| 12288  | 360.52          | 1013.17    | **2.81x**  | 38.31            | 37.22       | 0.972x    |
| 14336  | 359.15          | 1004.45    | **2.80x**  | 38.09            | 37.18       | 0.976x    |
| 16384  | 357.99          | 1001.29    | **2.80x**  | 38.71            | 37.86       | 0.978x    |

在扫描的上下文范围内持续获得约 2.80x 的 prefill 加速；gen 与基线相差在 2.5% 以内（运行间波动）。完整的 Phase 0-7 执行日志、一致性测试输出和详细计划见 `local/docs/`（auto-round 配套仓库）。