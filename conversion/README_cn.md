[English](./README.md) | 简体中文

# 语义分割（UNet）模型转换

本目录记录语义分割在 Black Sesame 平台上的转换侧说明。模型转换分三步：导出 ONNX → 生成校准数据 → bstnnx_run 量化编译。

## 已发布模型

| 模型 | 输入 | 输出 | 运行格式 |
|---|---|---|---|
| `unet_512x512` | 3x512x512 RGB888P（已发布模型包） | 19x512x512 logits | `.bin` 模型包 |
| `unet_512x1024` | 3x512x1024 RGB888P（已发布模型包） | 19x512x1024 logits | `.bin` 模型包 |

## 三步转换流程

### 第 1 步：导出 ONNX

上游实现：[Efficient-Segmentation-Networks](https://github.com/xiaoyufenfei/Efficient-Segmentation-Networks)
（基于 ESPNet-v2 的 UNet，MIT 许可）。上游项目自带导出脚本（`export_unet_onnx.py`）；
以固定输入 shape `3x512x512` / `3x512x1024`（校准图像采用 BGR，mean/scale 见 YAML）导出。

使用 [assets/](./assets/) 中的文件时，请按目标 YAML 核对 `model_path`。文件摘要见 [转换资产清单](./ASSETS.md)。

### 第 2 步：准备校准数据

按照 YAML 中的目录准备有代表性的校准图像。`Quant.inputs` 定义校准时的颜色转换、mean 和 scale。

分割模型的图像预处理参数如下。

### 第 3 步：bstnnx_run 量化编译

使用 [BSTNNX 8.3.1 示例配置](./configs/c1200/unet_seg_c1200_512x512_rgb.yaml)。ONNX 已放在 `assets/unet_512x512/`；请自行创建 `calibration_images/unet_512x512/` 并放入有代表性的图片，从仓库根目录执行：

```bash
cd conversion
bstnnx_run --config configs/c1200/unet_seg_c1200_512x512_rgb.yaml
```

## 各变体示例

- `unet_512x512`（NX-5000-D016-M）: [configs/c1200/unet_seg_c1200_512x512_rgb.yaml](./configs/c1200/unet_seg_c1200_512x512_rgb.yaml)
- `unet_512x1024`（NX-5000-D016-M）: [configs/c1200/unet_seg_c1200_1024x512_rgb.yaml](./configs/c1200/unet_seg_c1200_1024x512_rgb.yaml)
- `unet_512x512`（NX-3000-D008-M）: [configs/a1000/unet_seg_a1000_512x512_rgb.yaml](./configs/a1000/unet_seg_a1000_512x512_rgb.yaml)
- `unet_512x1024`（NX-3000-D008-M）: [configs/a1000/unet_seg_a1000_1024x512_rgb.yaml](./configs/a1000/unet_seg_a1000_1024x512_rgb.yaml)

## 输出协议

19 类 Cityscapes 逐像素 logits（`19xHxW`，INT8，`DWH` 布局，逐通道量化 `dequant_scale_num = 19`）；后处理需先按通道乘以各自反量化 scale，再取 `argmax` 得到类别索引图。
C++ demo 将 Cityscapes 彩色分割掩码叠加到输入图（`output/inference_*.jpg`）；Python demo 保存 argmax 灰度图（`pybsnn_seg_result.png`）。
