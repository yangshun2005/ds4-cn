# 测试与开发

[README](../README.md)

提出推理相关改动前，请先阅读 [CONTRIBUTING.md](../CONTRIBUTING.md)。
[发布前 QA 指南](../QA_BEFORE_RELEASES.md) 定义了硬件矩阵、与检查点匹配的质量测试、长上下文智能体任务和速度检查。
该指南还记录了哪些检查未完成。冒烟测试不等于完整 QA。

## 针对性检查

不依赖模型的检查包括：

```sh
make ds4_test ds4_agent_test test-session-state
./ds4_test --server
./ds4_agent_test
```

在 Metal 上，无需加载完整 GGUF 即可运行小型 GPU 张量测试：

```sh
make tests/test_session_state_gpu tests/test_glm53_kda tests/test_mxfp4_metal
./tests/test_session_state_gpu
./tests/test_glm53_kda
./tests/test_mxfp4_metal
```

`make test` 还包含依赖模型的测试。运行前请选对 GGUF 并确认其能装下；多 GPU QA 时不要误将大模型加载到单个设备上。ROCm 使用 `make test-rocm`。

官方向量测试必须使用与 GGUF 同一检查点的续写结果。Flash 0731 与 Vision Experimental 的测试夹具不可互换。
参见[测试向量](../tests/test-vectors/README.md)和[质量评分](../gguf-tools/quality-testing/README.md)。

## 排查输出

```sh
./ds4 --dump-tokens -p "..."
./ds4 --dump-logprobs /tmp/out.json --logprobs-top-k 20 --temp 0 -p "..."
./ds4 --dump-logits /tmp/logits.json --nothink --prompt-file prompt.txt
./ds4-server --trace /tmp/ds4-trace.txt
```

Token 转储可在不推理的情况下发现模板差异。Logits 和续写结果有助于区分采样变化与计算图错误。服务端追踪记录包含缓存和工具解析器的决策。追踪内容含真实对话时请勿公开。

## 工具与源码参考

- [GGUF 转换与量化](../gguf-tools/README.md)
- [Imatrix 收集](../gguf-tools/imatrix/README.md)与[校准语料](../gguf-tools/imatrix/dataset/README.md)
- [引导向量](../dir-steering/README.md)
- [基准测试脚本与图表](../speed-bench/README.md)
- [评测数据与许可证](../EVAL_DATA.md)
- [会话载荷实现](../ds4.c)与[缓存头定义](../ds4_kvstore.h)
- [流水线协议](../ds4_distributed.c)与 [TP 协议](../ds4_tp.c)

改动状态处理时，除全新提示外，还需覆盖回退/重放、保存/加载、图像和多会话。改动分布式逻辑时，需测试两个 rank 及故障场景；本地命令解析器测试不等于物理 TP QA。