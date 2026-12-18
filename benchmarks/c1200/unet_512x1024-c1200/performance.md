# unet_seg · `unet_512x1024-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `unet_512x1024`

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
| Latency (median) | **53.554 ms** (rounds: 53.553, 53.564, 53.554 ms, 20 inferences per round) |
| Equivalent rate | **18.67 FPS** |
| Probe latency | 53.545 ms |
| NPU memory | 157.8 MiB (weights 12.3 MiB, internal 128.0 MiB, I/O 17.5 MiB) |
| Stability | 93 inferences in 5.04 s, 0 failures |
| Model UID | `0x017b7540` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 1024 × 512 × 3 × 1 | UINT8 | WHD |
| out 0 | 19 × 1024 × 512 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/unet_512x1024-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `unet_512x1024.ModelGraph.bin` | 104 | `0e8dde3e28b7a9f320b97595c53063b8f0078502540f525ae4467aa33e3eb4f7` |
| `unet_512x1024.ModelGraph.bin.txt` | 1,625 | `965e63a44ae1ca7f4738da99c1a15c0dae3d4b3d639a17c898d6137033c59ca8` |
| `unet_512x1024.meta` | 1,824 | `c3515cd8903c97ae9a248bf06fb145cdfb7034783c85825ec06eae2f638087f9` |
| `unet_512x1024.sdag.bin` | 9,728 | `9a01b9f35ffb10693208bd07abe834bc5ca85776194c2d72caa86e95c075e906` |
| `weights.bin` | 12,936,128 | `32d2e9e0e3e662234d0bb905998015e3c260a226c86b6e935e21579a8e1f3c4f` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/unet_512x1024-c1200
```
