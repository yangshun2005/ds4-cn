# GLM 5.3 视觉测试样本

这些小图片用于测试通用描述无法覆盖的事实：精确 OCR、图表顺序、空间关系、截图诊断、照片识别，以及对无关前提的拒绝。预期事实存放在 `cases.json` 中。

使用 GLM 5.3 Flash 文本 GGUF 和视觉 sidecar 运行本地 `ds4-server`，然后执行：

```sh
python3 tests/run_glm53_vision_quality.py
```

通过 OpenRouter 与官方 Z.AI 提供商对比：

```sh
DS4_VISION_ENDPOINT=https://openrouter.ai/api/v1/chat/completions \
DS4_VISION_OFFICIAL_ZAI=1 OPENROUTER_API_KEY=... \
python3 tests/run_glm53_vision_quality.py
```

测试 `ds4-agent` 时，只将 PNG/JPEG 文件复制到临时目录。若把矢量源文件或预期答案文件与图片放在一起，agent 就能用文本工具绕过视觉检查。

`earth.jpg` 是 NASA 公有领域的阿波罗 17 号图像 AS17-148-22727，下载自 Wikimedia Commons：
https://commons.wikimedia.org/wiki/File:Earth_apollo17.jpg