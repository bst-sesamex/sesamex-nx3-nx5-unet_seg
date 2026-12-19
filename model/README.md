English | [简体中文](./README_cn.md)

# UNet Model Files

See [current performance](../README.md) and [the per-package protocol](../evaluator/README.md). The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only.

The quantized model packages for NX-5000-D016-M and NX-3000-D008-M are committed under `model/c1200/<variant>-c1200/` and `model/a1000/<variant>-a1000/`.

## Default model

- `unet_512x512` (`c1200`)

## Supported models

| Model | Platform | Files |
|---|---|---|
| `unet_512x512` | `c1200` | `unet_512x512.meta`, `unet_512x512.ModelGraph.bin`, `unet_512x512.ModelGraph.bin.txt`, `unet_512x512.sdag.bin`, `weights.bin` |
| `unet_512x1024` | `c1200` | `unet_512x1024.meta`, `unet_512x1024.ModelGraph.bin`, `unet_512x1024.ModelGraph.bin.txt`, `unet_512x1024.sdag.bin`, `weights.bin` |
| `unet_512x512` | `a1000` | `unet_512x512.meta`, `unet_512x512.ModelGraph.bin`, `unet_512x512.ModelGraph.bin.txt`, `unet_512x512.sdag.bin`, `weights.bin` |
| `unet_512x1024` | `a1000` | `unet_512x1024.meta`, `unet_512x1024.ModelGraph.bin`, `unet_512x1024.ModelGraph.bin.txt`, `unet_512x1024.sdag.bin`, `weights.bin` |
