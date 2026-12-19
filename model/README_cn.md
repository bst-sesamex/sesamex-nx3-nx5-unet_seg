[English](./README.md) | 简体中文

# UNet 模型文件

本版 [统一测速结果](../README_cn.md) 与 [分包计时方法](../evaluator/README_cn.md) 使用同一测试流程。以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。

NX-5000-D016-M 与 NX-3000-D008-M 量化模型包分别位于 `model/c1200/<variant>-c1200/` 与 `model/a1000/<variant>-a1000/`，随仓库分发。

## 默认模型

- `unet_512x512`（`c1200`）

## 支持模型

| 模型 | 芯片型号 | 文件构成 |
|---|---|---|
| `unet_512x512` | `c1200` | `unet_512x512.meta`、`unet_512x512.ModelGraph.bin`、`unet_512x512.ModelGraph.bin.txt`、`unet_512x512.sdag.bin`、`weights.bin` |
| `unet_512x1024` | `c1200` | `unet_512x1024.meta`、`unet_512x1024.ModelGraph.bin`、`unet_512x1024.ModelGraph.bin.txt`、`unet_512x1024.sdag.bin`、`weights.bin` |
| `unet_512x512` | `a1000` | `unet_512x512.meta`、`unet_512x512.ModelGraph.bin`、`unet_512x512.ModelGraph.bin.txt`、`unet_512x512.sdag.bin`、`weights.bin` |
| `unet_512x1024` | `a1000` | `unet_512x1024.meta`、`unet_512x1024.ModelGraph.bin`、`unet_512x1024.ModelGraph.bin.txt`、`unet_512x1024.sdag.bin`、`weights.bin` |
