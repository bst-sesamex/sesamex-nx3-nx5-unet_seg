English | [简体中文](./README_cn.md)

# Semantic Segmentation (UNet) Evaluation

Performance & accuracy reference for semantic segmentation on NX-5000-D016-M / NX-3000-D008-M.

## 1. Prerequisites

Use libbsnnrt 0.13.0 on NX-3000-D008-M or NX-5000-D016-M. The Python example requires Python 3, PyBSNN, NumPy and OpenCV.

## 2. Dataset

Obtain Cityscapes / COCO val2017 from the dataset publisher. Keep the original layout (`leftImg8bit/val/ + gtFine/val/`). Full datasets and batch accuracy pipelines are not included.

## 3. Board example

Run from the repository root. The example uses `test.png` under `test_data/` and produces a segmentation mask in `test_data/pybsnn_seg_result.png`. This command checks the example only.

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

## 4. NPU inference benchmark

2026-12-18 · libbsnnrt 0.13.0 · firmware master-v8.0.0 · automatic engine selection.

| Board | System | Kernel | bstnpu driver |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds.

An independent two-call probe sets N to 50 below 15 ms, 20 from 15 to under 80 ms, 8 from 80 to under 300 ms, or 3 at 300 ms and above. Single-package rates use unrounded latency. Split estimates add the reported millisecond values. A separate stability test runs for at least five seconds and counts calls by completion status. Numbered links lead to the reports. Timing does not verify accuracy.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `unet_512x1024` | 1 | 92.572 / 10.80 ([1](../benchmarks/a1000/unet_512x1024-a1000/performance.md)) | 53.554 / 18.67 ([1](../benchmarks/c1200/unet_512x1024-c1200/performance.md)) |
| `unet_512x512` | 1 | 43.996 / 22.73 ([1](../benchmarks/a1000/unet_512x512-a1000/performance.md)) | 28.516 / 35.07 ([1](../benchmarks/c1200/unet_512x512-c1200/performance.md)) |

### Reproduce on the board

Install g++ with C++17 support and the libbsnnrt and libbsrpc development files on the board. Start Bash at the repository root and select the target platform.

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
for pkg in model/"$CHIP"/*/; do
    [ -f "$pkg/weights.bin" ] || continue
    printf "%s\n" "$pkg"
    sh tools/benchmark.sh "$pkg" || break
done
```

## 5. Accuracy Benchmark

Float ONNX vs NX-3000-D008-M Quant ONNX (`accuracy_level = 1`, calibrated on 50 COCO segmentation images from `val2017`):

| Model | Eval Set | Pixel Accuracy (Float vs Quant) | mIoU (Float vs Quant) | Logit Cosine Similarity | Stage 301 PSNR / Cosine |
|---|---|---:|---:|---:|---:|
| `unet_512x512` | Cityscapes `test.png` | 93.79% | 60.50% | 0.98818 | 25.27 dB / 0.99560 |
| `unet_512x512` | COCO `val2017` (`N = 10`) | 90.53% | 56.03% | 0.99423 | 25.27 dB / 0.99560 |
| `unet_512x1024` | Cityscapes `test.png` | 97.88% | 67.63% | 0.98676 | 23.84 dB / 0.99422 |
| `unet_512x1024` | COCO `val2017` (`N = 10`) | 88.92% | 49.96% | 0.99237 | 23.84 dB / 0.99422 |

## 6. Performance notes

Use the standalone package benchmark on this page for comparable results. The task demos, pipelined throughput and earlier measurements use separate protocols.

## 7. Accuracy notes

- Metric: mIoU (19 classes, Cityscapes protocol), pixel argmax agreement, and logit cosine similarity between float and quantized ONNX
- Output is INT8 logits with per-channel dequant scales (`dequant_scale_num = 19`); per-channel dequantization must be applied before `argmax`
- Calibration data: 50 COCO segmentation images from `val2017` (strictly disjoint from the 10-image evaluation subset)

## 8. Previous validation results

2/2 variants verified on both NX-5000-D016-M and NX-3000-D008-M boards (`512x512x19` / `1024x512x19` INT8 output tensors with per-channel dequantization; C++ `SUCCESS`).
