# 贡献指南

DwarfStar4 的改动应针对其可能实际影响的故障模式进行测试。项目有两条回归测试线：正确性和速度。请在 PR 或提交说明中附上你运行的命令、机器/后端、模型量化版本以及任何值得注意的失败。

在未确认结果代码仍然正确且快速之前，不要提交影响一个或多个推理后端的 PR。唯一可接受的速度回退是修复重要正确性 bug 且必须付出一定速度代价的情况。

## 正确性回归测试

先构建默认后端：

```sh
make clean
make
```

C 测试运行器是 `ds4_test`。不带参数运行等同于 `--all`：

```sh
make test
```

常用的更窄范围检查：

```sh
./ds4_test --server
./ds4_test --logprob-vectors
./ds4_test --long-context
./ds4_test --tool-call-quality
./ds4_test --metal-kernels
```

各自覆盖的内容：

- `--server`：请求解析、聊天渲染、流式传输、工具调用解析、思考控制、KV 磁盘缓存记录及其他服务端逻辑。这是检查 API 和提示词渲染改动的最佳快速检查。
- `--logprob-vectors`：将本地 token 字节和 top-logprob 切片与官方 DeepSeek V4 Flash 续写向量对比。可捕获分词器、模板、注意力和 logits 回归。
- `--long-context`：运行来自 `tests/long_context_story_prompt.txt` 的长上下文故事事实召回回归。模型必须从长散文提示词中检索出拼写的人名-数字对应关系，并返回测试可解析的 `Name=number` 行。
- `--tool-call-quality`：在快速路径和精确路径下测试 DSML 工具调用输出的实际模型行为。
- `--metal-kernels`：独立的 Metal 内核数值检查。

运行器默认使用 `ds4flash.gguf`。需要时覆盖路径：

```sh
DS4_TEST_MODEL=/path/to/model.gguf ./ds4_test --logprob-vectors
DS4_TEST_VECTOR_FILE=/path/to/official.vec ./ds4_test --logprob-vectors
DS4_TEST_LONG_PROMPT=/path/to/prompt.txt ./ds4_test --long-context
```

针对 CUDA 特定改动，请在 CUDA 机器上测试：

```sh
make
make cuda-regression
```

对于 CPU 可移植性，至少验证 CPU 目标仍可构建：

```sh
make cpu
```

CPU 后端是参考/调试路径，不是生产性能目标。注意：在 Metal 上执行 CPU 路径可能因 macOS 内核 bug 导致系统崩溃。

## 量化改动的质量检查

对于 GGUF 或量化工作，使用 `gguf-tools/quality-testing` 中的官方续写评分器。该测试逐 token 比较本地 GGUF 对官方 DeepSeek V4 Flash 续写分配的概率。

构建评分器：

```sh
make -C gguf-tools quality-score
```

然后用同一清单对旧版和新版 GGUF 评分并比较：

```sh
gguf-tools/quality-testing/score_official OLD.gguf \
  gguf-tools/quality-testing/data/manifest.tsv /tmp/old.tsv 4096

gguf-tools/quality-testing/score_official NEW.gguf \
  gguf-tools/quality-testing/data/manifest.tsv /tmp/new.tsv 4096

python3 gguf-tools/quality-testing/compare_scores.py /tmp/old.tsv /tmp/new.tsv
```

`avg_nll` 越低越好。收集或刷新官方续写的方法见 `gguf-tools/quality-testing/README.md`。

## 速度回归测试

使用 `ds4-bench` 测试吞吐量回归。它报告上下文前沿处的瞬时预填充和生成速度，而非整轮平均值。预填充是增量的：每行只测量自上一个前沿以来新处理的后缀。

默认线性扫描：

```sh
./ds4-bench \
  -m ds4flash.gguf \
  --prompt-file speed-bench/promessi_sposi.txt \
  --ctx-start 2048 \
  --ctx-max 65536 \
  --step-incr 2048 \
  --gen-tokens 128 \
  --csv /tmp/ds4-speed.csv
```

比较两个提交时，使用相同的机器、后端、模型文件、上下文扫描、电源/热状态和后台负载。对于后端工作，至少运行一次前后 CSV，并比较 `prefill_tps` 和 `gen_tps`。生成采用贪心策略并跳过 EOS，因此每个前沿生成的 token 数相同。

为 CSV 生成图表：

```sh
python3 speed-bench/plot_speed.py /tmp/ds4-speed.csv --title "Machine t/s"
```

## 报告会话 bug

调试失败的生成时，保留跟踪记录：

```sh
./ds4-server --trace /tmp/ds4-trace.txt ...
```