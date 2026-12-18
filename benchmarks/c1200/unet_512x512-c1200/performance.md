# unet_seg · `unet_512x512-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `unet_512x512`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **28.516 ms** (rounds: 28.512, 28.516, 28.534 ms, 20 inferences per round) |
| Equivalent rate | **35.07 FPS** |
| Probe latency | 28.610 ms |
| NPU memory | 85.1 MiB (weights 12.3 MiB, internal 64.0 MiB, I/O 8.8 MiB) |
| Stability | 174 inferences in 5.02 s, 0 failures |
| Model UID | `0x7e9cc90e` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 512 × 3 × 1 | UINT8 | WHD |
| out 0 | 19 × 512 × 512 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/unet_512x512-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `unet_512x512.ModelGraph.bin` | 104 | `0e8dde3e28b7a9f320b97595c53063b8f0078502540f525ae4467aa33e3eb4f7` |
| `unet_512x512.ModelGraph.bin.txt` | 1,625 | `965e63a44ae1ca7f4738da99c1a15c0dae3d4b3d639a17c898d6137033c59ca8` |
| `unet_512x512.meta` | 1,822 | `a54e5fddfcf5b46f9bb514062579b3162e42d53ede088ac8bffac60554d73090` |
| `unet_512x512.sdag.bin` | 9,728 | `0ced03393ff475b6786c6e349e4f255edc0f1ddee6979edf0f77e5416f02f128` |
| `weights.bin` | 12,936,128 | `792a0b708860c3f56feb3b95dd601be5e7785ec0cf3480562d9696c32cd43633` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/unet_512x512-c1200
```
