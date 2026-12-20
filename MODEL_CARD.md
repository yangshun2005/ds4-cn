# DeepSeek v4 模型卡摘要

本文档从官方 DeepSeek-V4-Flash Hugging Face 模型卡中提取最重要的信息，重点是与本地推理、DS4 开发和基准解读相关的事实。

来源：https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash

## 模型家族

DeepSeek-V4 是一个预览模型家族，包含两个混合专家（MoE）语言模型：

| 模型 | 总参数 | 激活参数 | 上下文长度 |
|---|---:|---:|---:|
| DeepSeek-V4-Flash | 284B | 13B | 1M tokens |
| DeepSeek-V4-Pro | 1.6T | 49B | 1M tokens |

Flash 是更小、更高效的模型。模型卡称，在给定更大思考预算时，Flash-Max 的推理性能可接近 Pro，但在纯知识和最复杂的智能体任务上仍落后于 Pro。

## 架构

DeepSeek-V4 使用长上下文压缩注意力。模型卡将这种混合设计称为压缩稀疏注意力（CSA）加高度压缩注意力（HCA）。用 DS4 的术语来说，每层为最近 128 个 token 保留原始滑动窗口 KV 缓存。这是高分辨率的局部上下文。

在该原始窗口之后，模型使用依赖层级的压缩 KV 行：

| 从 0 开始的层索引 | DS4 比率 | 额外状态 | 含义 |
|---|---:|---|---|
| 0, 1 | 无 | 无 | 仅原始 128 token 滑动窗口 |
| 从 2 开始的偶数层 | 4 | 压缩 KV + 索引器 KV | 每 4 个 token 一行压缩行，由索引器选择可见的压缩行 |
| 从 3 开始的奇数层 | 128 | 压缩 KV | 每 128 个 token 一行压缩行 |

因此，前两层之后，模型交替使用比率 4 和比率 128 的压缩注意力。压缩层中的 token 同时关注原始最近 128 token 窗口和更早的压缩历史。这里的压缩是时间轴压缩：多个 token 位置被池化为一行 KV。注意力行仍使用模型的注意力/值维度，因此原始行和压缩行可由同一混合注意力计算消费。

比率 4 层是选择性压缩注意力层。它们为索引器维护第二条压缩流；当压缩历史大于配置的 top-k 时，DS4 对压缩行打分，并最多选择 512 行参与注意力。比率 128 层是高度压缩路径：它们没有索引器流，直接使用可用的比率 128 压缩行。

DS4 从 GGUF 元数据验证这些细节。相关的固定实现常量：

- 层数：43
- 原始滑动窗口注意力：128 tokens
- 索引器头数：64
- 索引器头维度：128
- 索引器 top-k：512

这就是模型能在不维护每层每个 token 的标准完整 KV 缓存的情况下暴露 1M token 上下文的实际原因。模型卡报告，在 1M tokens 时，DeepSeek-V4-Pro 所需的单 token 推理计算量和 KV 缓存远少于 DeepSeek-V3.2。

该家族还使用：

- 流形约束超连接（mHC），旨在改善跨层信号传播稳定性。
- Muon 优化器，用于更快收敛和训练稳定性。
- 后训练流水线：先培养领域专家，再通过 on-policy 蒸馏统一整合。

## 精度与权重

官方下载条目包括：

| 模型 | 精度 |
|---|---|
| DeepSeek-V4-Flash-Base | FP8 Mixed |
| DeepSeek-V4-Flash | FP4 + FP8 Mixed |
| DeepSeek-V4-Pro-Base | FP8 Mixed |
| DeepSeek-V4-Pro | FP4 + FP8 Mixed |

对于指令模型，模型卡将 FP4 + FP8 Mixed 描述为：MoE 专家参数使用 FP4，大多数其他参数使用 FP8。

## 推理模式

指令模型支持三种推理强度模式：

| 模式 | 预期行为 | 输出形态 |
|---|---|---|
| Non-think | 快速、直观的回复 | `</think>` 摘要 |
| High | 针对更难任务的审慎推理 | `<think>... </think>` 摘要 |
| Max | 最大推理预算 | 特殊系统提示词加思考和摘要 |

模型卡建议 Think Max 至少使用 384K token 上下文窗口。

## 重要 Flash 基准

### DeepSeek-V4-Flash 各推理模式

| 基准 | Non-Think | High | Max |
|---|---:|---:|---:|
| GPQA Diamond Pass@1 | 71.2 | 87.4 | 88.1 |
| MMLU-Pro EM | 83.0 | 86.4 | 86.2 |
| SimpleQA-Verified Pass@1 | 23.1 | 28.9 | 34.1 |
| Chinese-SimpleQA Pass@1 | 71.5 | 73.2 | 78.9 |
| HLE Pass@1 | 8.1 | 29.4 | 34.8 |
| LiveCodeBench Pass@1 | 55.2 | 88.4 | 91.6 |
| HMMT 2026 Feb Pass@1 | 40.8 | 91.9 | 94.8 |
| IMOAnswerBench Pass@1 | 41.9 | 85.1 | 88.4 |
| SWE Verified Resolved | 73.7 | 78.6 | 79.0 |
| Terminal Bench 2.0 Acc | 49.1 | 56.6 | 56.9 |
| MCPAtlas Pass@1 | 64.0 | 67.4 | 69.0 |
| Toolathlon Pass@1 | 40.7 | 43.5 | 47.8 |

### DeepSeek-V4-Flash-Base

基础模型表报告以下 Flash-Base 分数：

| 基准 | Shots | 分数 |
|---|---:|---:|
| SuperGPQA EM | 5-shot | 46.5 |
| MMLU EM | 5-shot | 88.7 |
| MMLU-Pro EM | 5-shot | 68.3 |
| Simple-QA verified EM | 25-shot | 30.1 |
| HumanEval Pass@1 | 0-shot | 69.5 |
| GSM8K EM | 8-shot | 90.8 |
| LongBench-V2 EM | 1-shot | 44.7 |

模型卡在基础模型表中报告 SuperGPQA，而非在指令模型推理模式对比表中。

## 聊天模板与编码

本次发布不以 Jinja 聊天模板作为事实来源。官方提示词渲染器是 `encoding/encoding_dsv4.py` 中的 Python 代码，示例和测试位于同一 `encoding` 目录：

- https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash/raw/main/encoding/encoding_dsv4.py
- https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash/raw/main/encoding/test_encoding_dsv4.py

重要的特殊 token 如下：

| 用途 | Token |
|---|---|
| 序列开始 | `<｜begin▁of▁sentence｜>` |
| 助手回合结束 | `<｜end▁of▁sentence｜>` |
| 用户回合前缀 | `<｜User｜>` |
| 助手回合前缀 | `<｜Assistant｜>` |
| 最新提醒前缀 | `<｜latest_reminder｜>` |
| 思考开始 | `<think>` |
| 思考结束 / 非思考标记 | `</think>` |
| DSML 工具标记 | `｜DSML｜` |

渲染器接受 `system`、`user`、`assistant`、`tool`、`latest_reminder` 和 `developer` 角色。Python 注释将 `developer` 角色描述为内部搜索智能体角色，而非普通公开聊天角色。

普通聊天模式以 BOS token 开始，然后是可选的系统文本，再是交替的用户和助手标记。在非思考聊天模式中，新的助手生成以如下内容开启：

```text
<｜Assistant｜></think>
```

紧随其后的 `</think>` 告诉模型跳过隐藏推理，直接生成可见答案。在思考模式中，新的助手生成以如下内容开启：

```text
<｜Assistant｜><think>
```

已完成的助手思考回合渲染为 `<think>...</think>` 内的推理内容，随后是可见答案和 EOS token。

默认情况下，Python 渲染器会丢弃最后一条用户消息之前的助手推理内容。如果任何消息中存在工具，则禁用该丢弃行为，保留完整的推理/工具上下文。`reasoning_effort=max` 还会在思考模式下于第一条渲染消息前添加特殊的高强度指令前缀。

工具定义以 OpenAI 兼容的函数 Schema 形式传入，但模型被指示输出 DSML。工具调用渲染为 DSML `tool_calls` 块，包含一个或多个 `invoke` 条目，每个条目带命名参数。参数携带 `string="true"` 标志表示原始字符串，`string="false"` 表示 JSON 值（如数字、布尔值、数组或对象）。

DeepSeek-V4 不渲染独立的 `tool` 角色消息。Python 预处理器将工具结果转换为用户内容块，并将每个结果渲染为：

```text
<tool_result>...</tool_result>
```

工具结果正文按原始文本渲染。文件内容或 shell 输出中的字面 `<`、`>` 和 `&` 会保留；只有精确的结束哨兵 `</tool_result>` 会被转义，防止数据提前终止包装。

存在多个工具结果时，渲染器会排序使其与前面助手工具调用的顺序一致。

同一脚本还定义了用于内部快速任务的特殊任务 token，如标题生成、搜索查询生成、动作选择、权限分类、领域分类和 URL 读取决策。这些与普通聊天/工具渲染相互独立。

## 本地运行说明

模型卡列出了 vLLM 和 SGLang 的 OpenAI 兼容服务示例。对于本地部署，建议：

- `temperature = 1.0`
- `top_p = 1.0`
- Think Max 至少 384K 上下文

这些是模型卡的部署建议，不一定与确定性基准测试所用设置相同。DS4 保留 `top_p=1.0`，但增加本地默认 `min_p=0.05`，以避免采样概率远低于最佳 token 的 token。

## 许可

仓库和模型权重采用 MIT License 许可。

## 引用

模型卡引用：

```bibtex
@misc{deepseekai2026deepseekv4,
      title={DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence},
      author={DeepSeek-AI},
      year={2026},
}
```