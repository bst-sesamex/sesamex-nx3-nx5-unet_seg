[English](./README.md) | 简体中文

# 语义分割（UNet，ESPNet-v2 骨干）模型说明

适用平台为 **NX-3000-D008-M** 和 **NX-5000-D016-M**。

本目录给出实时语义分割示例的部署说明，包括模型转换、
模型包使用、运行时推理与评测说明。

## 算法概述

- **任务**：语义分割（19 类，Cityscapes 协议）
- **上游实现**：https://github.com/xiaoyufenfei/Efficient-Segmentation-Networks（ESPNet-v2）

训练侧代码不随本仓库发布（许可与来源说明见 `conversion/README_cn.md`）。

## NPU 推理基准

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `unet_512x1024` | 1 | 92.572 / 10.80 ([1](benchmarks/a1000/unet_512x1024-a1000/performance.md)) | 53.554 / 18.67 ([1](benchmarks/c1200/unet_512x1024-c1200/performance.md)) |
| `unet_512x512` | 1 | 43.996 / 22.73 ([1](benchmarks/a1000/unet_512x512-a1000/performance.md)) | 28.516 / 35.07 ([1](benchmarks/c1200/unet_512x512-c1200/performance.md)) |

数字链接为逐包报告。详见 [测试环境和复测命令](./evaluator/README_cn.md)。

以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。

## 支持的模型

| 模型 | 输入尺寸 | 输出 |
| --- | --- | --- |
| `unet_512x512` | 512x512 | 512x512x19 |
| `unet_512x1024` | 512x1024 | 512x1024x19 |

## 目录结构

```text
.
├── conversion/                   # 模型转换说明（引用型）
├── evaluator/                    # 精度/性能评测说明
├── model/                        # NX-3000-D008-M 和 NX-5000-D016-M 预编译模型包及说明
├── runtime/python/               # PyBSNN Python 推理
├── runtime/cpp/                  # C++ 推理（源码 + build.sh）
└── test_data/                    # 测试图与板端输出结果图
```

## 快速开始

将完整仓库复制到目标板并保留目录结构和执行权限。NX-3000-D008-M 使用 `a1000`，NX-5000-D016-M 使用 `c1200`。板端需安装 libbsnnrt 0.13.0。Python 示例还需要与系统镜像匹配的 PyBSNN、NumPy 和 OpenCV。以下命令在板端仓库根目录分别执行，任选所需示例。

### Python

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

### C++

使用随附的预编译程序即可跳过编译。启动脚本根据板卡选择模型。

```bash
(cd runtime/cpp && bash run_demo.sh)
```

如需在板端重新编译，先安装 CMake、g++、OpenCV 和 BSNN 开发文件，再从仓库根目录执行以下命令。

```bash
(cd runtime/cpp && bash build.sh)
```

## 评测说明

性能与精度口径见 [evaluator/README_cn.md](./evaluator/README_cn.md)。
