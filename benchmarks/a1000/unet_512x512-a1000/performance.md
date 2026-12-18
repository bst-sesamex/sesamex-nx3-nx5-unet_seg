# unet_seg · `unet_512x512-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `unet_512x512`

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
| Latency (median) | **43.996 ms** (rounds: 43.990, 44.034, 43.996 ms, 20 inferences per round) |
| Equivalent rate | **22.73 FPS** |
| Probe latency | 43.981 ms |
| NPU memory | 85.1 MiB (weights 12.3 MiB, internal 64.0 MiB, I/O 8.8 MiB) |
| Stability | 113 inferences in 5.04 s, 0 failures |
| Model UID | `0x36220dc1` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 512 × 3 × 1 | UINT8 | WHD |
| out 0 | 19 × 512 × 512 × 1 | INT8 | DWH |

## Package

Directory `model/a1000/unet_512x512-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `unet_512x512.ModelGraph.bin` | 104 | `0e8dde3e28b7a9f320b97595c53063b8f0078502540f525ae4467aa33e3eb4f7` |
| `unet_512x512.ModelGraph.bin.txt` | 1,625 | `965e63a44ae1ca7f4738da99c1a15c0dae3d4b3d639a17c898d6137033c59ca8` |
| `unet_512x512.meta` | 1,829 | `a10c7f30cc96a6c374126f5556dcd08f268e174d262f2bb27f5eddf25e70f378` |
| `unet_512x512.sdag.bin` | 9,728 | `ed44bbf2df27c02b1acac83392223f57a43165a111bf5d5fee4656a06261ac6e` |
| `weights.bin` | 12,936,128 | `c3d648ab2f881948646c05b4a19b64bf8afbf220a0edfc8e9d01fc433e6a8305` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/unet_512x512-a1000
```
