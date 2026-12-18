# unet_seg · `unet_512x1024-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `unet_512x1024`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **92.572 ms** (rounds: 92.572, 92.578, 92.553 ms, 8 inferences per round) |
| Equivalent rate | **10.80 FPS** |
| Probe latency | 92.769 ms |
| NPU memory | 157.8 MiB (weights 12.3 MiB, internal 128.0 MiB, I/O 17.5 MiB) |
| Stability | 54 inferences in 5.06 s, 0 failures |
| Model UID | `0x49c5b18f` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 1024 × 512 × 3 × 1 | UINT8 | WHD |
| out 0 | 19 × 1024 × 512 × 1 | INT8 | DWH |

## Package

Directory `model/a1000/unet_512x1024-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `unet_512x1024.ModelGraph.bin` | 104 | `0e8dde3e28b7a9f320b97595c53063b8f0078502540f525ae4467aa33e3eb4f7` |
| `unet_512x1024.ModelGraph.bin.txt` | 1,625 | `965e63a44ae1ca7f4738da99c1a15c0dae3d4b3d639a17c898d6137033c59ca8` |
| `unet_512x1024.meta` | 1,834 | `de2e1a397f1a391518f0e686a97e147e8d6286c23c223d343480f51af8f3ee0c` |
| `unet_512x1024.sdag.bin` | 9,728 | `a8ceadfdfa98de7bf695fbb6e6a9ae72c1f7cc7a5925021b25c918c09161353b` |
| `weights.bin` | 12,936,128 | `ec32398e8d3f219fea8e46a57745ff39b8cb7a806f6bb81e3de006f1a1b98400` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/unet_512x1024-a1000
```
