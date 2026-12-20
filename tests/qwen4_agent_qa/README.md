# 四轮编码试验

ledger 测试夹具起始于一个小型 Python 库存程序。prefix 测试夹具使用 DwarfStar 的 C 转录解析器及其现有测试。智能体一次只收到一个新请求，并在全部四轮中保持同一会话。运行器在每次回复后保存源码。

在推理机器上从 DwarfStar 检出目录运行，Qwen4 GGUF 位于 `gguf/`。每次试验使用检出目录之外的新目录。智能体在测试账户下运行 shell 命令。选择一个适合执行模型生成代码的账户和工作区。

```sh
python3 tests/qwen4_agent_qa/campaign.py ledger q4 /tmp/ledger-trial --mode defaults
python3 tests/qwen4_agent_qa/campaign.py prefix q4 /tmp/prefix-trial --mode direct
```

默认设置试验使用智能体自身的上下文和输出限制。high 和 direct 模式使用 32,768 token 上下文，并允许每次工具调用之间的助手回复最多 12,000 token。direct 额外加上 `--nothink`。三种模式都将采样种子设为 44031。压力测试中每个请求最多 20 分钟，默认设置下为 45 分钟。

将快照复制到评分机器，并在沙箱中运行评分器。每次评分都包含前几轮的要求。失败会出现在 JSON 报告中，并设置非零退出状态。

```sh
for stage in 1 2 3 4
do
    python3 tests/qwen4_agent_qa/grade.py /tmp/ledger-trial "$stage" ledger
done
```

在最终可见回复中单独对发布短语评分。评分器可使用原始源码和独立测试。运行器不会将评分器或其输出放入测试夹具仓库。

单独的运行后 ledger 检查覆盖冲突 ID、透支以及截止点为 0、1 和 999 的精确重放。这些用例是在 Spark 试验暴露部分验证缺陷后添加的。主评分器保持原始分数可比。

```sh
python3 tests/qwen4_agent_qa/recheck_ledger.py /tmp/ledger-trial/stage4
```