# DeepSeek V4 Flash 测试向量

这些向量采集自官方 DeepSeek V4 Flash API，使用 `deepseek-v4-flash`、贪心解码、禁用思考，以及 `top_logprobs=20`。托管 API 不暴露完整 logits，因此这些文件只保存 API 提供的最佳 logprob 切片。

Flash 检查点在此测试中不可互换。每个检查点有独立目录：

- `flash-0731/`：当前 7 月 31 日检查点，也是 `ds4_test` 的默认值。
- `flash-pre-0731/`：历史向量和本地黄金基准，来自 7 月 31 日之前服务的检查点。

名称包含 `0731` 的 GGUF 必须使用 `flash-0731`。较早的无日期 GGUF 使用 `flash-pre-0731`。检查点与测试夹具不匹配属于无效测试，而非模型质量结果。

文件：

- `flash-CHECKPOINT/prompts/*.txt`：精确的用户提示词。
- `flash-CHECKPOINT/official/*.official.json`：官方 API 续写结果和 top-logprobs。
- `flash-CHECKPOINT/official.vec`：由官方 JSON 生成的紧凑 C 测试夹具。
- `flash-CHECKPOINT/local-golden.vec`：从匹配 GGUF 采集的本地 top-k/logit 夹具。它能捕获严重的后端漂移——这种漂移可能保持相同的贪心 token，却破坏 logits 分布。

重新生成官方向量：

```sh
DEEPSEEK_API_KEY=... ./tests/test-vectors/fetch_official_vectors.py \
  --checkpoint 0731
```

检查点标签为必填项。默认情况下，抓取脚本创建 `tests/test-vectors/flash-CHECKPOINT`；未来的 API 检查点必须放入新目录，不得替换现有夹具。分配标签前先确认 API 正在服务的检查点。不带 `--only` 运行抓取脚本还会重新生成 `official.vec`。

C 运行器默认使用 0731 的官方和本地黄金夹具：

```sh
./ds4_test --logprob-vectors
./ds4_test --local-golden-vectors
```

历史检查点仍可显式使用：

```sh
DS4_TEST_MODEL=/path/to/pre-0731.gguf \
DS4_TEST_VECTOR_FILE=tests/test-vectors/flash-pre-0731/official.vec \
  ./ds4_test --logprob-vectors

DS4_TEST_MODEL=/path/to/pre-0731.gguf \
DS4_TEST_LOCAL_GOLDEN_FILE=tests/test-vectors/flash-pre-0731/local-golden.vec \
  ./ds4_test --local-golden-vectors
```

GLM 5.2 OpenRouter 向量保存在单独目录：

```sh
OPENROUTER_API_KEY=... ./tests/test-vectors/fetch_openrouter_glm_vectors.py

DS4_TEST_MODEL=models/GLM-5.2-UD-Q4_K_XL.gguf \
DS4_TEST_VECTOR_FILE=tests/test-vectors/glm-openrouter/official.vec \
  ./ds4_test --logprob-vectors
```

同一抓取脚本还会为 `gguf-tools/quality-testing/score_official` 写入 `tests/test-vectors/glm-openrouter/manifest.tsv`。默认路由到 OpenRouter `parasail/fp8`，并启用严格参数匹配，以确保夹具中包含 top-logprob 切片。

Issue #384 的 Metal SSD 流式缓存压力复现是官方向量检查的专项变体。它强制使用 16GiB 路由专家缓存，仅运行 `short_code_completion` 用例——当层批解码在命令缓冲区完成前复用专家缓存缓冲区时，该用例会暴露错误的 logits：

```sh
DS4_TEST_MODEL=gguf/DeepSeek-V4-Flash-0731-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix.gguf \
  ./ds4_test --metal-ssd-streaming-cache-pressure
```

运行器以普通非质量路径打开，禁用加速器专用快速路径，并为这一严格官方向量检查固定 `DS4_METAL_PREFILL_CHUNK=2048`。

`official.vec` 刻意设计为易于从 C 解析：每个用例指向一个提示词文件，每个期望 token 按字节十六进制编码。官方 JSON 文件保留在目录树中，以便对照 API 响应审计紧凑夹具。

手动检查本地 top-logprob 转储：

```sh
./ds4 --metal --nothink -sys "" --temp 0 -n 4 --ctx 16384 \
  --prompt-file tests/test-vectors/flash-0731/prompts/long_code_audit.txt \
  --dump-logprobs /tmp/long_code_audit.ds4.json \
  --logprobs-top-k 20
```