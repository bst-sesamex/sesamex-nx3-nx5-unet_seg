[English](./README.md) | 简体中文

# 语义分割（UNet）模型评测

本目录记录语义分割在 NX-5000-D016-M / NX-3000-D008-M 平台上的性能与精度口径。

## 1. 评测准备

在 NX-3000-D008-M 或 NX-5000-D016-M 上安装 libbsnnrt 0.13.0。Python 示例需要 Python 3、PyBSNN、NumPy 和 OpenCV。

## 2. 数据集

从数据集发布方获取 Cityscapes / COCO val2017，保留官方目录结构（`leftImg8bit/val/ + gtFine/val/`）。完整数据集和批量精度评测流程未随仓库发布。

## 3. 板端示例

从仓库根目录运行。输入位于 `test_data/`，本例使用 `test.png`，预期得到分割图 `test_data/pybsnn_seg_result.png`。此命令仅验证示例流程。

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

## 4. NPU 推理基准

2026-12-18 · libbsnnrt 0.13.0 · 固件 master-v8.0.0 · 自动选核。

| 板卡 | 系统 | 内核 | bstnpu 驱动 |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。

先独立探测两次调用的平均时延。低于 15 ms、15 至不足 80 ms、80 至不足 300 ms、300 ms 及以上分别使用 50、20、8、3 次。单包折算速率由工具使用未舍入时延计算。多包使用各段报告中的毫秒值相加。稳定性测试另行连续运行至少 5 秒，按执行状态统计调用次数。数字链接指向逐包报告。本次测试不验证精度。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `unet_512x1024` | 1 | 92.572 / 10.80 ([1](../benchmarks/a1000/unet_512x1024-a1000/performance.md)) | 53.554 / 18.67 ([1](../benchmarks/c1200/unet_512x1024-c1200/performance.md)) |
| `unet_512x512` | 1 | 43.996 / 22.73 ([1](../benchmarks/a1000/unet_512x512-a1000/performance.md)) | 28.516 / 35.07 ([1](../benchmarks/c1200/unet_512x512-c1200/performance.md)) |

### 复测步骤

在目标板安装 g++（C++17）、libbsnnrt 和 libbsrpc 开发文件。从仓库根目录在 Bash 中执行，按板卡选择一个平台。

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
for pkg in model/"$CHIP"/*/; do
    [ -f "$pkg/weights.bin" ] || continue
    printf "%s\n" "$pkg"
    sh tools/benchmark.sh "$pkg" || break
done
```

## 5. 精度评测

浮点 ONNX vs NX-3000-D008-M 量化 ONNX（`accuracy_level = 1`，使用 COCO `val2017` 50 张分割图像校准）：

| 模型 | 评测集 | 像素一致率（Float vs Quant） | mIoU（Float vs Quant） | Logits 余弦相似度 | Stage 301 PSNR / 余弦 |
|---|---|---:|---:|---:|---:|
| `unet_512x512` | Cityscapes `test.png` | 93.79% | 60.50% | 0.98818 | 25.27 dB / 0.99560 |
| `unet_512x512` | COCO `val2017`（`N = 10`） | 90.53% | 56.03% | 0.99423 | 25.27 dB / 0.99560 |
| `unet_512x1024` | Cityscapes `test.png` | 97.88% | 67.63% | 0.98676 | 23.84 dB / 0.99422 |
| `unet_512x1024` | COCO `val2017`（`N = 10`） | 88.92% | 49.96% | 0.99237 | 23.84 dB / 0.99422 |

## 6. 性能测试说明

统一测速使用本页的独立模型包测试命令。下游推理示例、流水线吞吐和历史数据分别记录。

## 7. 精度测试说明

- 指标：mIoU（19 类，Cityscapes 协议）、逐像素 argmax 一致率与 logits 余弦相似度
- 输出为 INT8 logits（逐通道量化 `dequant_scale_num = 19`）；`argmax` 前需先按通道乘以各自反量化 scale
- 校准数据：50 张取自 COCO `val2017` 的分割图像（与 10 张评测子集严格隔离）

## 8. 历史验证记录

2/2 变体均已通过 NX-5000-D016-M 与 NX-3000-D008-M 双平台板端推理验证（`512x512x19` / `1024x512x19` INT8 逐通道反量化输出；C++ `SUCCESS`）。
