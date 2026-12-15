<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

High-performance GPU miner for **Pearl (PRL)** supporting **Pearl V3** and **Pearl V4 (FP8 / PIP-3)** on **Windows x64** and **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP + Intel Arc XMX `[experimental]`).

> ⚠️ **Testers wanted!** Please report your GPU model, OS/driver, hashrate, and power draw in [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues).

## Highlights

- **Pearl V3 + V4 (FP8 / PIP-3)** with automatic pool protocol detection (`v0.2.3`: V3 worker reconnect generation fix + `req_id` correlation, blocking V4 thermal/idle `pause` ACK, unbounded V4 hit-tile verification + counters, strict `-d` validation & deduplication across CUDA/HIP/XMX, 1% time-based V4 dev fee, honest `NO_DATA` bench/diag output, atomic `--eff-tune` cache, fail-closed `--update` rollback, and 11 stability/watchdog fixes; retains `v0.2.2` Linux RMControl `535–620+`, `GLIBC 2.34` compatibility, and HiveOS integration).
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 5000/6000, H100, L40S, RTX 40xx, RTX 30xx) with automatic CUDA backend selection and automatic universal PTX fallback.
- **AMD Radeon RX (Linux ROCm 7+)** — RDNA4 (RX 9070 XT / 9060 XT) and RDNA3 (RX 7900 XTX / XT / 7800 XT) support for V3 and bit-exact `Device::B200` `window32_opt` V4 (`0` register spills) + native sysfs tuning (`--amd-vo`, `--amd-sclk`, `--amd-soc-floor`).
- **Intel Arc XMX (Linux oneAPI `[experimental]`)** — native XMX DPAS kernels for Alchemist (A770/A750) and Battlemage (B580/B570) with bit-exact V4 + sysfs (`--pl`, `--cclk`).
- **ISP / IP / DPI Pool-Block Auto-Diagnostics (`[danusha][NET-DIAG]`)** — detects DNS sinkholes (`127.0.0.1` / `0.0.0.0`), TLS SNI DPI resets, and ISP IP/port blocks while internet is online, surfaces a Web UI alert banner, and suggests `--proxy socks5://...` / backup mirrors / `--pool-auto-ping`.
- Minimal CPU overhead (Blocking Sync saves `50–100 W` on multi-GPU rigs), built-in tuning (`--preset quiet|eco|balanced|max|safe-12v`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, Windows `--vf-lock-mv`), auto Linux persistence mode on clock locks, fan control (`--fan-eco`, `--fan`, `--target-temp`), Linux `--deep-eco` / `--pcie-gen`, per-GPU + Stratum Watchdog (`90s` silent pool / `15s` unacked share), health-score pool failover/failback, webhook alerts (`--alert-webhook`), `--update` (SHA-256), `--yield-gpu`, web dashboard, and HTTP JSON API.
- 📊 **[Interactive GPU Power, Efficiency & Profitability Calculator (V3 & V4)](https://danusha2345.github.io/danusha-pearl-miner/)** — 17 real measured GPUs, custom power rates, and copyable launch flags.
- 📘 **[Complete Tuning Guide (Automatic & Manual Setup)](TUNING_GUIDE_EN.md)** — presets, safe 24/7 `--find-undervolt`, JSON profiles, mixed multi-GPU rigs, HiveOS, and FAQ.
- Dev fee: **1%**.

## Real-World Benchmarks (per 1 GPU, stock clocks)

*All figures below are measured at **default stock clocks & power limit**, reported **per single GPU**. Units: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

> 💡 **Undervolting & tuning:** built-in `--cclk`, `--mclk`, `--coff`, `--pl` flags are included. On **Pearl V3**, locking memory (`--mclk 810`) + core undervolt cuts power by **30–50%** and lifts efficiency up to **`1.22–1.59 TH/W`**. On **Pearl V4**, keep memory at stock and undervolt core only. Explore exact curves → **[Interactive Calculator](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU | Architecture | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`442.2`** *(OC `453.7`)* | `455 W` · `0.973` *(eco **`1.351`**)* | **`203.5`** | `495 W` · `0.411` |
| **H100 SXM** | Hopper | **`430.3`** | `555 W` · `0.776` | **`454.3`** | `350 W` · **`1.297`** |
| **RTX PRO 5000 Blackwell** *(615+)* | Blackwell | **`263.6`** | `289 W` · `0.911` | **`2.16`** *(selftest)* | — |
| **RTX 4090** | Ada | **`352.2`** *(OC `368.0`)* | `400 W` · `0.880` *(eco **`1.435`**, VM `1.149`)* | `2.23` *(SIMT)* | `301 W` · `7.37 GMAC/W` *(eco `9.75`)* |
| **L40S 48GB** | Ada DC | `315.1` | `341 W` · `0.924` | SIMT | — |
| **RTX 6000 Ada 48GB** | Ada | `300.8` | `287 W` · **`1.047`** | SIMT | — |
| **RTX 5080** | Blackwell | **`233.6`** *(OC `251.6`)* | `298 W` · `0.785` *(eco **`1.464`**)* | `111.9` | `~260 W` · `~0.430` |
| **A100 PCIe 40GB** | Ampere | `198.2` | `249 W` · `0.795` | SIMT | — |
| **RTX 5070 Ti** | Blackwell | **`195.7`** *(OC `215.3`)* | `261 W` · `0.750` *(eco **`1.218`**)* | `89.2` | `218 W` · `0.409` |
| **RTX 4080 SUPER** | Ada | `193.1` | `242 W` · `0.799` | SIMT | — |
| **RTX 4070 Ti SUPER** | Ada | `182.4` *(VM)* | `277 W` · `0.659` *(eco **`0.952`**)* | `1.22` *(SIMT)* | `193 W` · `6.30 GMAC/W` *(eco `8.75`)* |
| **AMD RX 9070 XT** *(ROCm)* | RDNA4 | **`149.5 – 151.8`** | `~290 W` · `~0.52` | B200 `window32` | — |
| **RTX 3090** | Ampere | `149.2` | `270 W` · `0.554` *(eco `0.770`)* | `1.35` *(SIMT)* | — |
| **RTX 4070 Ti** *(180 W PL)* | Ada | `143.9` | `180 W` · `0.800` | SIMT | — |
| **RTX 3080 Ti** | Ampere | **`141.5`** | `349 W` · `0.406` | SIMT | — |
| **RTX 5070** | Blackwell | **`135.7`** *(OC `147.2`)* | `209 W` · `0.650` *(eco **`1.324`**)* | `67.0` | `198 W` · `0.338` |
| **RTX 3080** | Ampere | `127.3` | `367 W` · `0.347` *(eco **`0.592`**)* | SIMT | — |
| **RTX 5060 Ti** | Blackwell | **`99.2`** *(OC `107.1`)* | `142 W` · `0.699` *(eco **`1.614`**)* | `48.1` | `143 W` · `0.336` |
| **AMD RX 7900 XTX** *(ROCm)* | RDNA3 | **`92.4`** | `~355 W` · `~0.260` | B200 `window32` | — |
| **RTX 4060 Ti** *(16 GB)* | Ada | **`93.8`** *(OC `98.0`)* | `157 W` · `0.599` *(eco **`1.094`**)* | SIMT | — |
| **L4 24GB** | Ada DC | `85.1` | `72 W` · **`1.182`** | SIMT | — |
| **AMD RX 9060 XT** *(ROCm)* | RDNA4 | **`81.7`** | `~165 W` · `~0.49` | B200 `window32` | — |
| **AMD RX 7900 XT** *(ROCm)* | RDNA3 | **`79.6`** | `~315 W` · `~0.253` | B200 `window32` | — |
| **RTX 3070** *(8 GB)* | Ampere | `78.6` | `219 W` · `0.359` | SIMT | — |
| **RTX 5060** *(8 GB)* | Blackwell | `77.6` | `129 W` · `0.603` | `37.3` | `145 W` · `0.258` |
| **RTX 4060** *(8 GB)* | Ada | `55.2` | `~104 W` · `~0.533` | SIMT | — |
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

### HiveOS (1-Click Custom Miner)
In your Flight Sheet select **Custom** → **Setup Miner Config** and paste the **Installation URL**:
```text
https://github.com/danusha2345/danusha-pearl-miner/releases/download/v0.2.3/danusha_pearl_miner-0.2.3-hiveos.tar.gz
```
*(GitLab mirror: `https://gitlab.com/api/v4/projects/pipecpriam%2Fdanusha-pearl-miner/packages/generic/danusha-pearl-miner/0.2.3/danusha_pearl_miner-0.2.3-hiveos.tar.gz`)*
- **Miner name**: `danusha_pearl_miner` · **Wallet & worker template**: `%WAL%.%WORKER_NAME%` · **Extra config** *(optional)*: `--preset eco --fan-eco`

### Linux x64 (Ubuntu / Debian / HiveOS / WSL2)
```bash
tar -xzf danusha_pearl_miner-0.2.3-linux-x64.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

### Verified Pearl Pools
- **HeroMiners**: `ssl://fi.pearl.herominers.com:1200` · `ssl://de.pearl.herominers.com:1200` · `stratum+tcp://ru.pearl.herominers.com:1200`
- **Suprnova**: `ssl://stratum-ru.suprnova.cc:3374` · `ssl://prl.suprnova.cc:3374` · V4 Testnet: `stratum+tcp://prl-test.suprnova.cc:3390`
- **Kryptex**: `ssl://prl-ru.kryptex.network:8048` · `ssl://prl.kryptex.network:8048` · `stratum+tcp://prl.kryptex.network:7048`
- **LuckyPool**: `stratum+tcp://pearl-eu1.luckypool.io:3360` · alternate route: `stratum+tcp://pearl-eu1.lproute.com:3360`
- **K1Pool**: `stratum+tcp://eu.pearl.k1pool.com:3360`
*(If your ISP blocks pool IPs/SNI, the miner prints `[danusha][NET-DIAG]`; pass `--proxy socks5://USER:PASS@HOST:PORT` or multiple `-o` pools with `--pool-auto-ping`.)*

Self-test & benchmark on **AMD Radeon RX (Linux ROCm)**:
```bash
./danusha-pearl-miner --backend hip --hip-selftest
./danusha-pearl-miner --backend hip --hip-bench
```

## Useful Flags

- `--algo auto|v3|v4` — algorithm mode (default `auto`).
- `--backend auto|cuda|hip|xmx` — GPU backend on Linux (default `auto`).
- `-d 0,1` — select specific GPUs.
- `--preset quiet|eco|balanced|max|safe-12v` — built-in per-GPU frequency & undervolt presets (`safe-12v` / `safe` adds anti-spike PL caps for `12VHPWR`/`12V-2x6` connectors; supports comma-separated lists).
- `--find-undervolt` / `--uv-margin 30` — automatic undervolt scanner with `Stock vs Tuned` summary and safe 24/7 margin (`-30 MHz` default).
- `--save-profile rig.json` / `--profile rig.json` — save and load per-GPU tuning profiles in JSON (CLI flags override profile values).
- `--cclk MHz` / `--mclk MHz` / `--coff MHz` / `--moff MHz` / `--pl W` — per-GPU clock lock, core/memory offset, and power limit (comma-separated, e.g. `--coff 300,255`).
- `--lock-mclk MHz` / `--force-low-mclk` — explicit `nvidia-smi -lmc` lock or V4 `< 1500 MHz` floor override; auto-caps `[405, 810]` if `--mclk 810` jumps to P3 `5001 MHz`.
- `--xbar-ratio R` (`--fabric-clock-ratio`, `0.45..1.00`) / `--fabric-min-mv mV` / `--nvrm-probe` — RMControl XBAR clock ratio and MSVDD floor scaling on Windows (`D3DKMTEscape`) and Linux (`/dev/nvidiactl`, requires `--cclk`; e.g. `--xbar-ratio 0.6` drops RTX 3090 MSVDD `937 → 750 mV`).
- `--power-save 0..3` — V3 kernel power-save tier (supports per-GPU CSV, e.g. `--power-save 2,1,2`).
- `--eff-tune [PCT]` / `--retune` / `--kwh-price USD` / `--coin-rev USD` — 4-stage crash-safe online efficiency auto-tuner (`MCLK -> --power-save -> Vcore/NVRM -> --coff`, max hashrate drop `PCT%`, default `3.0%`) with GPU-UUID profile caching (`danusha_eff_tuned_profile.json`, use `--retune` to force re-tune) and power-cost net profit optimization.
- `--alert-webhook URL` / `--alert-drop-pct PCT` (`20`) / `--alert-temp C` (`85`) / `--alert-cooldown S` (`300`) — non-blocking Discord / Telegram Bot API / generic JSON webhook alerts for high temp, hashrate drops, GPU hangs, and pool failovers.
- `--pool-auto-ping` / `--proxy socks5://...` — concurrent TCP latency probe to pick the fastest pool, plus SOCKS5 proxy support.
- `--gpu-test [quick|full]` / `--mem-test [quick|full]` — built-in GPU stability (Compute SDC + Vdroop) & VRAM diagnostic (4 patterns + GDDR6X/7 EDC replay detector + NVML `RemappedRows`; exit codes `0=PASS`, `2=WARN`, `1=FAIL`).
- `--reset-gpus` — immediately restore stock clocks, offsets, PL, fans, VF curve, and NVRM XBAR, then exit.
- `--vf-lock-mv mV` / `--vcore-target mV` (`--override-voltage-cap` for `575..699 mV`) — per-point NVAPI VF curve lock on Windows (no Afterburner needed).
- `--fan-eco` / `--target-temp 52` / `--fan 70,65` / `--fan-min` / `--fan-max` — fan control (NVIDIA + AMD Linux, auto-restores on exit).
- `--deep-eco` / `--pcie-gen 2` — PCIe link downgrade & unused HDA/USB controller unbind (Linux root).
- `--amd-vo -80` / `--amd-sclk MHz` / `--amd-soc-floor` — native AMD RDNA3/RDNA4 Linux sysfs tuning.
- `--watchdog` / `--watchdog-timeout 45` — per-GPU fault watchdog (steps down only the faulted GPU).
- `--update` — fail-closed SHA-256 self-updater.
- `--yield-gpu` — automatically pause when games / 3D / LLM workloads run.
- `--max-temp 80` — thermal protection limit.
- `--api-port 4067` / `--oc-live` (`--api-control`) — web dashboard, Live OC, and `--eff-tune` controls (`http://127.0.0.1:4067`).
