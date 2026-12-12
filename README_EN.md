<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

High-performance GPU miner for **Pearl (PRL)** supporting **Pearl V3** and **Pearl V4 (FP8 / PIP-3)** on **Windows x64** and **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP).

> ⚠️ **Testers wanted!** Please report your GPU model, OS/driver, hashrate, and power draw in [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues).

## Highlights

- **Pearl V3 + V4 (FP8 / PIP-3)** with automatic pool protocol detection.
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 6000, H100, L40S, RTX 40xx, RTX 30xx) with automatic CUDA runtime selection based on your driver.
- **AMD Radeon RX (Linux ROCm 7+)** — RDNA4 (RX 9070 XT / 9060 XT) and RDNA3 (RX 7900 XTX / XT / 7800 XT) support for both V3 and V4.
- Minimal CPU overhead, built-in clock & undervolt controls (`--cclk`, `--mclk`, `--coff`, `--pl`), background yield mode (`--yield-gpu`), pool failover, web dashboard, and HTTP JSON API.
- 📊 **[Interactive GPU Power, Efficiency & Profitability Calculator (V3 & V4)](https://danusha2345.github.io/danusha-pearl-miner/)** — 13 real measured GPUs, custom power rates, and copyable launch flags.
- Dev fee: **1%**.

## Real-World Benchmarks (per 1 GPU, stock clocks)

*All figures below are measured at **default stock clocks & power limit**, reported **per single GPU**. Units: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

> 💡 **Undervolting & tuning:** built-in `--cclk`, `--mclk`, `--coff`, `--pl` flags are included. On **Pearl V3**, locking memory (`--mclk 810`) + core undervolt cuts power by **30–50%** and lifts efficiency up to **`1.22–1.59 TH/W`**. On **Pearl V4**, keep memory at stock and undervolt core only. Explore exact curves → **[Interactive Calculator](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU | Architecture | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`431.2`** | `528 W` · `0.816` | **`203.5`** | `495 W` · `0.411` |
| **RTX 4090** | Ada | **`335.6`** | `415 W` · `0.808` | `166.7` | `420 W` · `0.397` |
| **L40S 48GB** | Ada DC | `315.1` | `341 W` · `0.924` | `165.2` | `344 W` · `0.480` |
| **RTX 6000 Ada 48GB** | Ada | `300.8` | `287 W` · **`1.047`** | `127.1` | `264 W` · `0.482` |
| **H100** | Hopper | `376.8` *(SXM)* | `508 W` · `0.742` | `105.1` *(PCIe)* | `350 W` · `0.300` |
| **RTX 5080** | Blackwell | `201.0 – 216.5` | `260 W` · `0.833` | `103.4` | `~260 W` · `~0.398` |
| **A100 PCIe 40GB** | Ampere | `198.2` | `249 W` · `0.795` | SIMT | — |
| **RTX 4080 SUPER** | Ada | `193.1` | `242 W` · `0.799` | `95.6` | `215 W` · `0.446` |
| **RTX 5070 Ti** | Blackwell | `174.2` | `220 W` · `0.791` | `89.2` | `218 W` · `0.409` |
| **RTX 4070 Ti SUPER** | Ada | `163.3` | `200 W` · `0.818` | `73.5` | `200 W` · `0.368` |
| **AMD RX 9070 XT** *(ROCm)* | RDNA4 | **`149.5 – 151.8`** | `~290 W` · `~0.52` | **`110.7 – 118.7`** | `~290 W` · `~0.39` |
| **RTX 3090** | Ampere | `149.2` | `270 W` · `0.554` | `1.35` *(SIMT)* | — |
| **RTX 4070 Ti** *(180 W PL)* | Ada | `143.9` | `180 W` · `0.800` | `68.4` | `153 W` · `0.447` |
| **RTX 3080 Ti** | Ampere | **`141.5`** | `349 W` · `0.406` | SIMT | — |
| **RTX 5070** | Blackwell | `126.9` | `204 W` · `0.622` | `65.6` | `198 W` · `0.332` |
| **RTX 3080** | Ampere | `121.4` | `312 W` · `0.389` | SIMT | — |
| **RTX 5060 Ti** | Blackwell | `92.8` | `142 W` · `0.655` | `48.1` | `143 W` · `0.336` |
| **AMD RX 7900 XTX** *(ROCm)* | RDNA3 | **`92.4`** | `~355 W` · `~0.260` | **`37.6`** | `~355 W` · `~0.106` |
| **RTX 4060 Ti** *(16 GB)* | Ada | `86.3` | `143 W` · `0.605` | `42.0` | `145 W` · `0.289` |
| **L4 24GB** | Ada DC | `85.1` | `72 W` · **`1.182`** | `49.3` | `71 W` · **`0.696`** |
| **AMD RX 9060 XT** *(ROCm)* | RDNA4 | **`81.7`** | `~165 W` · `~0.49` | **`55.9`** | `~165 W` · `~0.34` |
| **AMD RX 7900 XT** *(ROCm)* | RDNA3 | **`79.6`** | `~315 W` · `~0.253` | **`34.0`** | `~315 W` · `~0.108` |
| **RTX 3070** *(8 GB)* | Ampere | `78.6` | `219 W` · `0.359` | SIMT | — |
| **RTX 5060** *(8 GB)* | Blackwell | `77.6` | `129 W` · `0.603` | `37.3` | `145 W` · `0.258` |
| **RTX 4060** *(8 GB)* | Ada | `55.2` | `~104 W` · `~0.533` | `28.4` | `~104 W` · `~0.275` |
| **RTX 3060 Ti** *(100 W PL)* | Ampere | `55.0` | `100 W` · `0.551` | SIMT | — |
| **RTX 3060** *(12 GB)* | Ampere | `54.7` | `174 W` · `0.315` | SIMT | — |
| **AMD RX 7800 XT** *(ROCm)* | RDNA3 | **`50.6`** | `~263 W` · `~0.192` | **`19.5`** | `~263 W` · `~0.074` |
| **RTX 5050** *(8 GB)* | Blackwell | `49.1` | `114 W` · `0.430` | `27.5` | `91 W` · `0.302` |

## Quick Start

Download the latest archive from [Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) (mirror on [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)).

### Windows x64
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

### Linux x64 (Ubuntu / Debian / HiveOS / WSL2)
```bash
tar -xzf danusha-pearl-miner-0.1.0-test.27-linux-x64.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

Self-test & benchmark on **AMD Radeon RX (Linux ROCm)**:
```bash
./danusha-pearl-miner --backend hip --hip-selftest
./danusha-pearl-miner --backend hip --hip-bench
```

## Useful Flags

- `--algo auto|v3|v4` — algorithm mode (default `auto`).
- `--backend auto|cuda|hip` — GPU backend on Linux (default `auto`).
- `-d 0,1` — select specific GPUs.
- `--cclk MHz` / `--mclk MHz` / `--coff MHz` / `--pl W` — built-in core/memory clock lock, core offset, and power limit (NVIDIA).
- `--yield-gpu` — automatically pause when games / 3D / LLM workloads run.
- `--max-temp 80` — thermal protection limit.
- `--api-port 4067` — web dashboard & HTTP JSON API (`http://127.0.0.1:4067`).
