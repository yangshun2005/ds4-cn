# 发布前 QA

这是 DwarfStar 的发布门禁。在打标签或推送发布构建之前运行。目标不是穷尽证明每条代码路径，而是覆盖历史上出现过回归的路径：Metal 图推理、CUDA、ROCm、SSD 流式加载、分布式执行、磁盘 KV 缓存、服务器 API，以及 agent TUI/工具状态机。

保持本文件为流程性文档：命令、通过/失败标准、安全约束和可复现的参考测量值。每次运行的结果、失败的实验、重试和调查记录放到单独的 QA 报告中，不要写在这里。

不要同时运行多个大型模型进程。每次手动运行都要记录提交、硬件、GGUF 校验和、提示词、上下文大小和非默认标志。明确报告跳过的检查和未解决的失败。

首选发布测试主机：

- CUDA / DGX Spark：`antirez@dgxspark1` 和 `antirez@dgxspark2`。
  网络 TP 使用它们的直连 200 Gb/s RoCE 链路，不要用 VPN 或 WiFi。
- Metal / 分布式 Mac 测试：`mac-m5max-it` 和 `mac-m5max-us`。
- ROCm：antirez@strixhalo 上的 Strix Halo 系统（Framework Desktop）。

`192.168.60.250` 仅限获得许可后使用。未经询问 Salvatore 并获得针对该次 QA 的明确许可，绝不连接它做 QA、启停其服务器、在其上构建或运行测试/基准。之前的许可不延续到后续工作。

Mac 主机有 DNS 条目，通过互联网 VPN 访问。它们之间通过 WiFi 连接，也通过 Thunderbolt 5 点对点链路连接。TB5 路由在可用时是分布式推理的首选网络，但它可能不稳定，有时只有在 `ds4` 前台执行时才工作。优先使用这些机器做发布测试，尤其是分布式推理。需要时可在本机做本地回退测试；本机是 M3 Max，128 GB RAM。
Strix Halo 系统也可通过 VPN 访问，并在与 M5 Max 系统相同的局域网中有本地 WiFi 地址。CUDA 主机位于另一个远程局域网，通过本系统上激活的另一个 VPN 访问。

## 1. 仓库与构建健全性

- 从干净的工作树开始，仅保留有意的发布说明：
  `git status --short`。
- 获取 bundle、重写提交或重置远程测试树后，强制干净构建。不要信任增量 `make`：恢复的源文件 mtime 可能早于过期的可执行文件。运行远程 QA 前，记录被测二进制的提交，或验证它已从选定树重新构建。
- 构建常规本地目标：
  `make clean && make`。
- 仅作为编译检查构建纯 CPU 二进制：
  `make clean && make cpu`。
- 将编译器警告视为构建失败。保存每次发布和测试构建的完整输出，要求没有 `warning:` 或 NVCC `warning #` 行。尽可能修复源码；仅当测试故意编译部分翻译单元时，才使用窄范围的目标特定抑制。
- 在发布硬件上重复无警告构建门禁：
  Metal 上 `make clean && make`，
  DGX Spark 上 `make clean && make cuda-spark`，
  多 GPU CUDA 主机上 `make clean && make cuda-generic CUDA_HOME=/usr`（仅在获得 `192.168.60.250` 许可后），
  Strix Halo 上 `make clean && make strix-halo`。
- 提交前运行空白检查：
  `git diff --check`。
- 确认 `./ds4 --help`、`./ds4-server --help` 和 `./ds4-agent --help` 渲染正常，分区颜色可读，无换行错乱。

## 2. 核心回归测试

- 运行默认套件：
  `make test`。
- 修改可执行文件选项解析或多 GPU 放置后，显式运行 `tests/test_gpu_args_cli.sh`。无效值和设备/预算数量不匹配必须在全部四个二进制中到达共享 GPU 解析器；二进制声明了该标志却返回 `unknown option` 是发布阻断项。在 CUDA 上，还要用 `--gpu-vram auto` 和预期的 `--gpu-devices` 列表启动一次 `ds4-server`，并保留解析后的布局行。
- 任何 tokenizer、模板、KV、内核、量化或提示词渲染变更后，显式运行向量检查：
  `DS4_TEST_MODEL=/path/to/0731.gguf
  DS4_TEST_VECTOR_FILE=tests/test-vectors/flash-0731/official.vec
  ./ds4_test --logprob-vectors`
  以及
  `DS4_TEST_MODEL=/path/to/0731.gguf
  DS4_TEST_LOCAL_GOLDEN_FILE=tests/test-vectors/flash-0731/local-golden.vec
  ./ds4_test --local-golden-vectors`。
- HTTP、SSE、提示词渲染、缓存策略或工具调用重放变更后，运行服务器测试：
  `./ds4_test --server`。
- 运行 `./ds4-eval --self-test-extractors`。
- 在 Metal 上，命令缓冲区或拷贝变更后运行 `make test-metal-command-memory`。启用 API 验证时，重复的计算/拷贝/刷新批次必须保持输出，并在预热后保持 CPU 堆有界。该目标还检查行、会话、推测和大预填充 TP 门禁，使用有序回环交换；物理 RDMA 仍是单独测试。长模型运行不得每 token 累积临时驱动对象；仅固定 KV 和专家缓存预算不能排除这种增长。

### 关键输入与服务器回归通过

修改解析器、服务器生成、模型加载、分布式快照、缓存、DSpark 或 CUDA 构建规则后运行这些检查。在 QA 报告中保留条目编号，以便遗漏可见。

1. 在 ASan 下发送带有重复自有字符串或数组字段的畸形 OpenAI、Responses 和 Anthropic 请求。每个请求必须干净失败，后续有效请求仍须工作。同时运行 `./ds4_test --server`。
2. 通过 Responses 和 Anthropic 验证器重放至少 4,096 对 assistant/tool-result。验证必须保持线性时间，并保留与短重放相同的接受和拒绝历史。
3. 向分布式 worker 提供声明长度超过配置和协议限制的快照头。它必须在大型分配或载荷读取之前拒绝该头，且 RSS 不显著增长。
4. 在 ASan 和 UBSan 下通过加载器和 `gguf-tools/deepseek4-quantize` 运行畸形 safetensors 和 GGUF 夹具。截断文件、不可能维度和溢出张量大小必须被拒绝。
5. 使用检查点匹配的 DSpark drafter，对 400 和 800 个生成 token 比较温度零输出与无 drafter 运行。记录首个输出差异、接受数、直接提交、重放回退和解码速度。不要求字节一致：DSpark 提交批量验证器状态，其浮点运算顺序与单 token 解码不同。验证器错误、无效文本或实质性续写质量回归仍是发布阻断项。目标专用控制使用 `--dspark-strict`。
6. 在流式和非流式 OpenAI、Responses 和 Anthropic 请求中，分别在有工具和无工具情况下，测试未终止和重复关闭的推理。推理绝不能泄漏到答案内容中。
7. 在真实 Blackwell 硬件上，为 `sm_120` 或 `sm_120a` 以及 DGX Spark 的 `sm_121` 构建 CUDA 目标。确认生成的架构标志保留架构特定功能后缀，并运行 `make cuda-regression`。
8. 使用 CUDA 12.8 或更新版本构建，要求 CUDA 翻译单元无警告编译，包括 `FLT_MAX` 使用者。
9. 强制对话超过内存 KV 阈值，两次恢复同一磁盘检查点，确认两次成功加载后检查点文件仍存在。损坏的检查点仍必须被拒绝。
10. 使用匹配的 0731 目标和 drafter 文件运行 `make dspark-verify-depth`。严格捕获必须跳过没有压缩器的层，并比较每个捕获的压缩器层。用匹配的 Vision Exp 对重复。该测试还验证六 token 种子加草稿块，并恢复每个保留前缀，比较压缩器和索引缓存行数与普通解码。仅比较短输出可能漏掉过期前沿。
11. 向一个服务器会话发送同一长 GLM 5.2 提示词两次。第二个请求必须报告 `cache_source: memory-rewind`，在提示词边界前一个 token 处复用，并产生与全新会话相同的贪婪输出。
12. 运行 `./ds4_test --think-tool-recovery`，然后通过全部三个 HTTP API 重复。未关闭推理中的完整工具块必须被恢复一次，前面的散文必须保持为推理，且不得生成合成续写。
13. 在 ASan 下运行 `./ds4_agent_test`，使用声明长度超过剩余文件的 agent 缓存字符串。加载必须失败且不分配声明的大小，有效缓存仍须加载。
14. 在 UBSan 下运行服务器解析器测试，在期望整数 JSON 字段的位置传入 `NaN`、正无穷和负无穷。转换必须定义明确并被钳制，无 sanitizer 报告。

## 3. 官方续写质量门禁

在 tokenizer、模板、KV 缓存、注意力、MoE 路由、量化、logit 或模型图变更后，这些测试是发布阻断项。它们是对托管模型输出和 API top-logprob 切片的教师强制续写检查，因此不要用一次采样的聊天回答替代。

- 构建评分器：
  `make -C gguf-tools quality-score`。
- 评分器或夹具变更后运行 `make test-quality-api` 和 `python3 tests/test_glm_reference_render.py`。
- 每个 Flash GGUF 必须匹配从同一检查点捕获的夹具。当前发布检查点是 0731，使用 `tests/test-vectors/flash-0731/`；较早的无日期 GGUF 使用保留的 `tests/test-vectors/flash-pre-0731/` 夹具。绝不把跨检查点失败报告为质量回归。新检查点需要新的 `flash-CHECKPOINT/` 目录才能进行发布 QA；不要替换旧夹具。带检查点标签的 GGUF（如 `-0731`）必须使用相同标签的夹具。
- 运行跟踪的 DeepSeek V4 Flash 0731 冒烟向量：
  `DS4_TEST_MODEL=/path/to/0731.gguf
  DS4_TEST_VECTOR_FILE=tests/test-vectors/flash-0731/official.vec
  ./ds4_test --logprob-vectors`。
  这覆盖短提示词和长提示词注意力用例。运行器默认使用此夹具，但发布日志应保留显式路径。
- 对每个发布的 Flash GGUF 运行 100 用例 DeepSeek V4 Flash 夹具：
  `gguf-tools/quality-testing/score_official /path/to/deepseek-v4-flash.gguf gguf-tools/quality-testing/data/flash/manifest.tsv /tmp/flash.tsv 4096`。
  此清单也用于 0731 检查点。后续检查点需要单独命名的 100 用例夹具，不得用此夹具评分。
- 将原生 MXFP4 Flash GGUF 视为单独的发布产物。在声明支持的后端上，于 Metal、常驻 CUDA 和 CUDA SSD 流式加载上运行同一 100 用例夹具；将每个结果与 Metal 基线比较。对于常驻多 GPU CUDA，向评分器传递常规放置标志，例如 `--gpu-vram auto --gpu-devices 0,2,4,6,1,3,5,7 --cuda-tensor-parallel`。
- 对每个发布的 GLM GGUF 运行 100 用例 GLM 5.2 OpenRouter 夹具：
  `gguf-tools/quality-testing/score_official models/GLM-5.2-UD-Q4_K_XL.gguf gguf-tools/quality-testing/data/glm52-openrouter-100/manifest.tsv /tmp/glm52-q4.tsv 4096`。
  当前 Q4 XL 参考区间：首 token 匹配 `95/100`，API top-1 一致率约 `0.942`，API 对序一致率约 `0.880`。
- 对两个发布产物分别运行 100 用例 GLM 5.3 Flash 夹具：
  `gguf-tools/quality-testing/score_official /path/to/GLM-5.3-Flash-Q2.gguf gguf-tools/quality-testing/data/glm53-flash-openrouter-zai-fp8-100/manifest.tsv /tmp/glm53-q2.tsv 4096`
  然后用 `GLM-5.3-Flash-Q4_K.gguf` 重复。当前 Q2 参考为平均 NLL `0.458030488`、首 token 匹配 `89/100`、平均贪婪前缀 `7.37`；Q4 为 `0.299917952`、`90/100` 和 `9.66`。这些是新的 GLM-5.3 Z.AI FP8 续写，不得用 GLM 5.2 夹具替换。对于带 Q8 KDA 投影、嵌入和输出头的 Q4 布局，M3 Ultra 参考为 `0.300804038`、`90/100` 和 `9.48`。
- 对于 GLM 5.3 注意力变更，还要运行八个长 Z.AI FP8 用例。先运行 `python3 gguf-tools/quality-testing/render_glm_references.py gguf-tools/quality-testing/data/glm53-flash-openrouter-zai-fp8-long`，然后用 `--rendered-prompt` 在上下文 8192 下评分其 `manifest-rendered.tsv`。这会在评分答案前保留官方低努力模板和返回的推理。每个提示词都跨越 2,051 token 边界。在同一夹具上比较默认路径与标量控制。Z.AI 不提供输出 logprobs；不要把零 logprob-error 列报告为 API 一致性。上面的 100 用例参考数字使用无思考前缀，不能直接与渲染前缀分数比较。
- 对降精度 GLM 5.2 发布文件运行 GLM 5.2 夹具。Q2 路由参考质量较低，但除非量化有意改变，否则应接近首 token 匹配 `92/100`、API top-1 一致率约 `0.890`、API 对序一致率约 `0.800`。
- 每个 PRO GGUF 必须匹配其检查点。六月预览使用 `gguf-tools/quality-testing/data/pro/manifest.tsv`；八月 0813 发布使用 `gguf-tools/quality-testing/data/pro-0813/manifest.tsv`。绝不把跨检查点分数解释为量化结果。
- 对新发布 GGUF 运行 100 用例 DeepSeek V4 PRO 0813 夹具：
  `gguf-tools/quality-testing/score_official /path/to/deepseek-v4-pro-0813.gguf gguf-tools/quality-testing/data/pro-0813/manifest.tsv /tmp/pro-0813.tsv 4096 --ssd-streaming`。
- 对于 SSD 流式加载，对发布模型分别以完全常驻和 `--ssd-streaming` 运行同一官方续写评分器一次。摘要和 API 一致率应保持在同一质量区间。
- 将任何候选与上一发布或最后已知良好输出比较：
  `python3 gguf-tools/quality-testing/compare_scores.py /tmp/old.tsv /tmp/new.tsv`。
  首 token 匹配大幅下降、明显 NLL 回归或实质性 API top-1/对序回归视为阻断项，除非发布说明指出有意的质量权衡。
- 在发布说明或 QA 日志中保留原始 `summary` 和 `api_summary` 行。不要使用 `misc/` 中的过期清单作为发布证据。

## 4. Metal Flash 路径

使用 128 GB 用户运行的常规 Flash GGUF。

- 单次 CLI：
  `./ds4 -m ds4flash.gguf --ctx 32768 --nothink -p "Explain C pointers in one paragraph."`
- 思考与最大思考提示词：
  运行一个短编码提示词，分别使用默认思考和最大思考。
- 长上下文回忆：
  运行用于捕获注意力和 MoE 路由漂移的长名称/数字或档案回忆测试。
- Logprob 健全性：
  `./ds4 --nothink --temp 0 --dump-logprobs /tmp/ds4-logprobs.json --logprobs-top-k 20 -p "..."`
  并检查续写是否合理。
- 速度健全性：
  用 `speed-bench/promessi_sposi.txt` 运行 `ds4-bench`，将预填充、生成速度和 KV 字节与同一机器上次已知良好数字比较。
- 对于原生 MXFP4 变更，运行 `make mxfp4-dot-test test-mxfp4-metal`，然后用 MXFP4 GGUF 运行一个短贪婪提示词和第 3 节的续写夹具。合成融合 MoE 测试和全模型质量门禁都必须通过。

### DSpark / DeepSpec 运行时

DSpark 是可选启用的，但它会修改验证器、目标隐藏捕获、支持模型加载和调度器路径。每当 DSpark 支持、推测验证、置信度/调度器策略、目标隐藏捕获、小型路由 MoE 验证器内核或共享 `--mtp-model` 支持模型代码变更时，运行这些：

0731 DSpark 支持 GGUF 只能与 Flash 0731 目标一起使用。来自其他检查点的支持模型可能有看似合理的接受统计，却产生不同的贪婪续写。

常规 DSpark 运行直接提交已接受的目标验证器状态。批量验证器和单 token 解码使用同一图但浮点运算顺序不同，因此相对基线的 `output_match=0` 是诊断信息而非失败。`--dspark-strict` 仍是字节一致的目标专用模式。

- 默认贪婪