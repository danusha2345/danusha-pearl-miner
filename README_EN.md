# Danusha Pearl Miner (Windows x64 + Linux x64)

[🇷🇺 Русский](README.md) | 🇬🇧 **English** | [🇨🇳 中文](README_ZH.md)

**0.1.0-test.22** — cross-platform **Pearl V3 + Pearl V4 (FP8 E4M3 / PIP-3)** GPU miner with **Dual-CUDA on BOTH Windows (`13.5/12.8`) & Linux (`13.3/12.8`, `GLIBC <= 2.35`)** — **new `ptxas -O1` Blackwell variant (`0/0` spill `sm_120/107/100/89`), L2 CTA swizzle, hardware `__funnelshift` BLAKE3 + `LDG.128`**, **`1.346 TMAC/s` Dual-GPU V4 `mining_wall` (2× RTX 3090, `32/32` PASS)** & **`298.5 TH/s` Dual-GPU V3**:
- **Unified Pearl V3 + V4 (FP8 E4M3)** with automatic `V3 ↔ V4` pool switching (`cert_version` / `required_cert_version` / `quant` / `ancestor_header`).
- **Flagship `v4_fp8_mma_128x128_k64_fused` kernel**: `0 bytes` of `dout` written to VRAM (fused SMEM BLAKE3 + 256-bit target scan), static SASS verified **`0 LDL / 0 STL`** (zero register spill) across **`sm_120` (RTX 50xx / RTX PRO Blackwell), `sm_107` (Vera Rubin), `sm_100` (B200), `sm_103` (B300 Ultra), and `sm_89` (RTX 40xx Ada)**.
- **Smart Auto-Tuner (`--tune` / `--retune`)** with disk cache (`danusha_tune.json`) — benchmarks 4 native FP8 kernel variants and loads the fastest in 0 ms on restart.
- **Built-in Web UI & HTTP JSON API** (`--api-port 4067`, `--api-control`), **Multi-GPU Stratum V3/V4** (`-d all`), **Pool Failover** (multiple `--pool`), **`--yield-gpu`** (auto-pause for games/LLMs), **Thermal Guard (`--max-temp`)**, **GPU Watchdog (`--watchdog`)**, and **HiveOS `hiveos/h-stats.sh`**.
- **Dual-CUDA Auto-Dispatch** (`CUDA 13.5` on R620+ drivers, `CUDA 12.8` on R570–R610) & **CUDA Graphs** for minimal CPU overhead.
- **Verified Stratum API compatibility with 11/11 active Pearl pools**: Suprnova, Kryptex, 2Miners, HeroMiners, AlphaPool, BaikalMine, JetSkiPool, K1Pool, F2Pool (auto `mining.subscribe`), unMineable (`--tls-insecure`), GrandPool (`--agent`).

> **Early Test Build**: Hardware testing so far has been conducted on GeForce RTX 3090 (Windows & Linux). Much is still untested on other GPUs — we need live test reports from **RTX 40xx / RTX 50xx (Blackwell), Linux rigs, and HiveOS**!

Download the archive for your OS (`Windows x64 .zip` or `Linux x64 .tar.gz`) and `SHA256SUMS`: [GitHub Release](https://github.com/danusha2345/danusha-pearl-miner/releases/tag/0.1.0-test.22) · [GitLab Release](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases/0.1.0-test.22)

### Verify SHA-256 Checksums
- **Windows**: `certutil -hashfile danusha-pearl-miner-windows-x64-test.22.zip SHA256` → `9d9d6e2932dfa2b8b048eb53616def2a11131b33d74eb8ea70d40906bbe26fd5`
- **Linux**: `sha256sum danusha-pearl-miner-linux-x64-test.22.tar.gz` → `31977c161b4de1291afac3bf02fa244addc16dd7fc4d34b64c387f866fe154c6`

## Quick Start

### Windows x64
```bat
danusha_pearl_miner.exe --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all
# Pearl V4 (FP8) benchmark with auto-tuner:
danusha_pearl_miner.exe --algo v4 --tune --v4-m 1024 --v4-n 1024 --v4-batches 5
```

### Linux x64 (`GLIBC <= 2.35`, 3.3 MB — no CUDA Toolkit or pip packages required)
```bash
tar -xzf danusha-pearl-miner-linux-x64-test.22.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner --list-devices
./danusha-pearl-miner --algo auto --pool ssl://stratum-ru.suprnova.cc:3374 --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all --api-port 4067 --api-control --max-temp 80
# Pearl V4 (FP8) benchmark with auto-tuner:
./start-v4-test.sh
```

## GPU Compatibility
- **RTX 30xx / Ampere (`SM86`)**: hand-tuned native SM86 SASS kernel (`u2_j57`), `149.0 TH/s @ 260 W (0.572 TH/W)` on RTX 3090 (Pearl V3), `757–775 GMAC/s` on Pearl V4.
- **RTX 50xx & RTX PRO / Blackwell (`SM120/SM121`)**: native `sm_120`/`sm_121` FP8 fused kernels (`0/0` spill).
- **RTX 40xx / Ada (`SM89`)**: native `sm_89` FP8 fused kernels (`0/0` spill).
- **Datacenter GPUs**: `A100 (SM80)`, `H100/H200 (SM90)`, `B200/B300 (SM100/SM103)`, `Vera Rubin (SM107)`.
- **In Development (Looking for Testers!)**: Experimental **AMD (ROCm/HIP: RDNA 4 / RDNA 3 / CDNA 3–4)** and **Intel Arc (Battlemage Xe2 / SYCL)** backends for Pearl V4 are written and ready for first hardware builds (binaries not yet included in this archive). If you have an **RX 9070 XT / RX 7900 XTX / Intel Arc B580–B770** and want to help test, please open an issue!

## Reference Benchmarks (RTX 3090, Pearl V3, NVML Power)

| Preset (`mem = 810 MHz`) | Core / Offset / PL | Kernel Hashrate | Power (NVML) | Efficiency | Temp |
|---|---|---:|---:|---:|---:|
| **Eco (Max TH/W)** | `1575 MHz / +210 / 280 W` | **130.57 TH/s** | **183.1 W** | **0.7130 TH/W** | 52°C |
| **Balanced** | `1725 MHz / +210 / 305 W` | **142.90 TH/s** | **234.9 W** | **0.6083 TH/W** | 56°C |
| **24/7 Sweet Spot** | `1800 MHz / +210 / 305 W` | **148.94 TH/s** | **260.7 W** | **0.5712 TH/W** | 57°C |
| **Max Speed** | `1860 MHz / +180 / 320 W` | **154.44 TH/s** | **301.6 W** | **0.5120 TH/W** | 59°C |

## Testers Needed! Report Results in GitHub Issues

Please test **`0.1.0-test.22`** on **RTX 50xx / RTX 40xx / Linux / HiveOS / weak-CPU rigs** and post a report in **[GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues/new)**:

```text
- GPU(s): e.g. 1x RTX 5090 / 2x RTX 4090 / 4x RTX 5070 Ti
- CPU & RAM: e.g. Intel Celeron G6900 / Ryzen 5 5600, 16 GB
- OS & NVIDIA Driver: e.g. Ubuntu 24.04 / Windows 11, 572.xx / 621.xx
- Miner Version: 0.1.0-test.22
- OC Settings: --cclk / --mclk / --coff / --pl (or stock)
- Pearl V3 (pool, diff, duration): hashrate (TH/s), power (W), temp (°C), shares A/S/R
- Pearl V4 (--algo v4 --tune): SUMMARY line (GMAC/s, avg_prep, verify_plain_proof)
- CPU usage (%) & any errors/notes
```

Remove wallet addresses and passwords before posting logs. Developer fee: **1%** (non-blocking multi-pool failover).
