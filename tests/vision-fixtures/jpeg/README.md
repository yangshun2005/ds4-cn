# 渐进式 JPEG AC 精化 ZRL 测试样本

这些图像用于测试带重启标记的逐次逼近 AC 精化（`Ss=1, Se=63, Ah=2, Al=1`）。未打补丁的 Iris 解码器在该扫描中错误处理 ZRL（`run=15, size=0`）：在第 16 个当前为零的系数之后仍继续读取修正位。

使用 libjpeg-turbo 3.2.0 的 `cjpeg` 生成。如果 `PATH` 中有 `cjpeg`，可重新运行 `./generate.sh`。

| 文件 | 大小 | 用途 |
| --- | --- | --- |
| `prog_ac_refine_zrl_gray.jpg` | 24x16 灰度 | 未打补丁时解码成功，但像素与 libjpeg-turbo 不同。打补丁后解码与 `djpeg` 逐位一致。 |
| `prog_ac_refine_zrl_420.jpg` | 64x48 YCbCr 4:2:0 | 未打补丁时 `jpeg_load` 返回 NULL。打补丁后解码与 `djpeg` 逐位一致。 |

`make test` 通过 `tests/test_image_decode` 覆盖这两个用例。