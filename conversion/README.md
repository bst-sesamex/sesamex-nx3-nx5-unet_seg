English | [简体中文](./README_cn.md)

# Semantic Segmentation (UNet) Model Conversion

Three steps: export ONNX -> generate calibration data -> quantized compile with
bstnnx_run. Training-side code is not part of this repository.

## Published models

| Model | Input | Output | Format |
|---|---|---|---|
| `unet_512x512` | 3x512x512 RGB888P (published package) | 19x512x512 logits | `.bin` model package |
| `unet_512x1024` | 3x512x1024 RGB888P (published package) | 19x512x1024 logits | `.bin` model package |

## Step 1: Export ONNX

Upstream implementation: [Efficient-Segmentation-Networks](https://github.com/xiaoyufenfei/Efficient-Segmentation-Networks)
(ESPNet-v2 based UNet, MIT license). The repo also ships an export helper
(`export_unet_onnx.py`) in the upstream project; export with fixed input shapes
`3x512x512` / `3x512x1024` (calibration images are BGR and use the mean/scale in the YAML).

Check `model_path` in the target YAML against the files under [assets/](./assets/). See the [conversion file checksums](./ASSETS.md).

## Step 2: Calibration data

Place representative Cityscapes street-scene calibration images in the folder named in the YAML. `Quant.inputs` defines the image color conversion, mean and scale used at calibration time.

## Step 3: Quantized compile (bstnnx_run)

The [BSTNNX 8.3.1 example](./configs/c1200/unet_seg_c1200_512x512_rgb.yaml) reads the included ONNX from `assets/unet_512x512/`. Put representative images in `calibration_images/unet_512x512/` (create the folder) and run from the repository root:

```bash
cd conversion
bstnnx_run --config configs/c1200/unet_seg_c1200_512x512_rgb.yaml
```

## Variant examples

- `unet_512x512` (NX-5000-D016-M): [configs/c1200/unet_seg_c1200_512x512_rgb.yaml](./configs/c1200/unet_seg_c1200_512x512_rgb.yaml)
- `unet_512x1024` (NX-5000-D016-M): [configs/c1200/unet_seg_c1200_1024x512_rgb.yaml](./configs/c1200/unet_seg_c1200_1024x512_rgb.yaml)
- `unet_512x512` (NX-3000-D008-M): [configs/a1000/unet_seg_a1000_512x512_rgb.yaml](./configs/a1000/unet_seg_a1000_512x512_rgb.yaml)
- `unet_512x1024` (NX-3000-D008-M): [configs/a1000/unet_seg_a1000_1024x512_rgb.yaml](./configs/a1000/unet_seg_a1000_1024x512_rgb.yaml)

## Output protocol

Per-pixel logits over 19 Cityscapes classes (`19xHxW`, INT8, `DWH` layout with per-channel `dequant_scale_num = 19`);
postprocess dequantizes each channel using its per-channel scale before taking `argmax` to obtain the class-index map. The C++ demo overlays the Cityscapes color mask
on the input image (`output/inference_*.jpg`); the Python demo saves an
argmax grayscale map (`pybsnn_seg_result.png`).

See runtime/python/pybsnn_demo.py for the authoritative parsing.
