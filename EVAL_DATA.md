# 评估数据

`ds4-eval` 包含外部基准的小型精选子集。它们是 DwarfStar 的集成测试，不是官方基准发布版本或排行榜分数。保留用例 ID，以便每个提示词都能对照其来源核查。

## Hard 套件

50 个用例的 `hard` 套件于 2026-09-03 组装：

| 来源 | 用例数 | 来源修订 | 许可证 |
|---|---:|---|---|
| [MMLU-Pro](https://github.com/TIGER-AI-Lab/MMLU-Pro) | 30 | `f418b116db00b065c2aea046518d8fcf74d39872` | Apache-2.0 |
| [OlympiadBench](https://huggingface.co/datasets/Hothan/OlympiadBench) | 10 | `91184b52131e7fc9455fef848035173aea8cc01a` | Apache-2.0 |
| [LiveBench](https://huggingface.co/datasets/livebench/reasoning) | 5 | `6fc6498a5dfba553f69f4413feabade1f1a2d384` | Apache-2.0 |
| [NIST Juliet 1.3](https://samate.nist.gov/SARD/test-suites/112) | 5 | 归档 SHA-256 `ada9d7e1c323d283446df3f55bdee0d00bda1fed786785fe98764d58688f38eb` | CC0-1.0 / 公有领域 |

选用的来源 ID：

- MMLU-Pro：`86`、`671`、`899`、`1467`、`1995`、`2398`、`2826`、`3024`、`3546`、`3696`、`4674`、`4699`、`5078`、`5848`、`6034`、`6500`、`6844`、`6955`、`7738`、`7754`、`8771`、`8863`、`9055`、`9487`、`10360`、`10567`、`10775`、`11120`、`11292`、`11346`。
- OlympiadBench：`1606`、`1613`、`1614`、`1618`、`1697`、`1709`、`1716`、`1736`、`1750`、`1766`。
- LiveBench：`c833574b0ff6e8609bee19b36fabc48501cdcd9a64b99cd0422f54ada1acc53d`、`b7b7e331df4614775210ef5e524ed7f20c5fec6655fb0dd179c94e4d71170862`、`0daa7ca38beec4441b9d5c04d0b98912322926f0a3ac28a5097889d4ed83506f`、`9ee37b9a04ab050936c86b2c5bb7abbaa0bc0e737d59a7bff9ba11e9b4069c1d`、`d7071c9ff5d9779e7ab955366d0ae8db40f785aadfe7ff0b5a7ede98c05c44ea`。
- NIST Juliet 精简用例使用 `ds4_eval_cases.c` 中以 `juliet-` 开头的本地 ID。

MMLU-Pro 的选项和答案键未改动。OlympiadBench 用例为英文纯文本行，仅嵌入其公布的最终答案。LiveBench 的基准专用输出包装已移除，因为 `ds4-eval` 提供统一的最终答案指令。NIST 用例是本地编写的 Juliet 弱点模式简短精简版，而非完整 Juliet 测试用例的副本。

MMLU-Pro 保留多选题顺序。开放题声明其评分类型，并在需要时附带一小份等价表面形式列表。12 个用例的 `hard-smoke` 套件是 `hard` 的固定子集。

再分发的基准材料所适用的 Apache-2.0 条款包含在 [`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt) 中。DwarfStar 自身源码仍遵循仓库顶层的 MIT 许可证。

## Core 套件

原有的 92 个用例的 `core` 套件包含 25 个 GPQA Diamond、25 个 SuperGPQA、25 个 AIME 2025 和 17 个精简防御性代码审查用例。新增 hard 套件未改动其现有的来源 ID、顺序、提示词和答案键。