<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

> **v0.2.9** · Updated **Pearl V3** SM120 kernels (`srb_v3_ps4` / `srb_v3_srbpace`, R610/R620+ safe `nomerc` cubins, default `1×SM` grid for `ldsm8`) and **Pearl V4**. In live H2H on **RTX 5090** (`575 W`, Suprnova, `1%` fee vs `2%` SRBMiner 3.9.9): `ps4` — **`450.68 TH/s @ 542.63 W`** (**`822.2` net GH/W, `+4.5%`**, **`-32.4 W`**), `srbpace` (eco `PS2`) — **`444.89 TH/s @ 514.72 W`** (**`855.7` net GH/W, `+8.8%`**, **`-60.3 W`**). On **Pearl V4** (`verify_plain_proof` PASS, `0%` CPU prep): RTX 5090 (`480 W`) — **`144.44 TMAC/s`** avg (`149.6–157.2` steady, **`+19.3%`** vs `v0.2.6`), RTX 5080 (`302 W`) — **`84.48 TMAC/s`** (**`+15.1%`**), RTX 4090 (`382 W`) — **`2.825 TMAC/s`** (`+2.4%`), RTX 3090 eco — **`843.8 GMAC/s`** (`+1.75%`). Historical tables below retain their original benchmark versions.

## Multi-Point Efficiency Sweeps `v0.2.9` (Root KVM-VM / Bare-Metal, Dec 23, 2026)

Full clock/power/undervolt notes are recorded in the **[Interactive Calculator](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU (Driver) | Algo | Stock | Best Efficiency Point | Gain |
| :--- | :---: | :--- | :--- | :---: |
| **RTX 5090** *(VM, `580.196.07`, `600 W`)* | **V3** | `461.74 TH/s @ 571.10 W` (`0.809 TH/W`) | `1800/810 +300 PS2`: **`298.58 TH/s @ 215.22 W`** (**`1.387 TH/W`**) | **`+71.6%`** |
| **RTX 5090** *(VM, `580.196.07`)* | **V4** (FP8) | `59.44 TMAC/s @ 481.11 W` (`123.5 GMAC/W`) | `1800`: **`36.49 TMAC/s @ 201.64 W`** (**`181.0 GMAC/W`**) | **`+46.5%`** |
| **RTX 4090** *(VM, `535.183.01`, `450 W`)* | **V3** | `347.56 TH/s @ 448.50 W` (`0.775 TH/W`) | `2100/810 PS3`: **`273.09 TH/s @ 225.35 W`** (**`1.212 TH/W`**) | **`+56.4%`** |
| **RTX 4090** *(VM, `535.183.01`)* | **V4** | `2.289 TMAC/s @ 236.50 W` (`9.68 GMAC/W`) | `2100`: **`1.776 TMAC/s @ 135.78 W`** (**`13.08 GMAC/W`**) | **`+35.1%`** |
| **RTX 3090** *(bare-metal, `621.47`, `350 W`)* | **V3** | `137.67 TH/s @ 328.02 W` (`0.420 TH/W`) | `1500/405 +200 xbar0.6 PS2`: **`124.43 TH/s @ 168.11 W`** (**`0.740 TH/W`**) | **`+76.4%`** |
| **RTX 3090** *(bare-metal, `621.47`)* | **V4** (SIMT) | `1.066 TMAC/s @ 295.90 W` (`3.60 GMAC/W`) | `1500 +200 PS2`: **`0.831 TMAC/s @ 158.85 W`** (**`5.23 GMAC/W`**) | **`+45.2%`** |

*(RTX 5090 `2600/810 +350 PS2`: `429.44 TH/s @ 388.58 W` = `1.105 TH/W`, `A/R=1/0`; RTX 3090 `1800/405 +150 xbar0.6 PS2` beats stock at `141.86 TH/s @ 248.95 W`.)*

High-performance GPU miner for **Pearl (PRL)** supporting **Pearl V3** and **Pearl V4 (FP8 / PIP-3)** on **Windows x64** and **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP + Intel Arc XMX `[experimental]`).

> ⚠️ **Testers wanted!** Please report your GPU model, OS/driver, hashrate, and power draw in [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues).

## Highlights

- **Pearl V3 + V4 (FP8 / PIP-3)** with automatic pool protocol detection (**`v0.2.5`**: Blackwell `sm_120` default persistent grid bumped from `4×SM` to **`8×SM`** (`672` on RTX 5080 -> **`216.09 TH/s @ 249.99 W`**, `1360` on RTX 5090 -> **`453.0–453.66 TH/s @ 552 W`** / `439.65 TH/s @ 500 W`, within **`−0.55%..−0.67%` net** of SRBMiner 3.9.9); **Pearl V4 (FP8)** breakthrough from `v0.2.4` — `V4_SELFTEST rc=0`, `0` spills, `sm_120` TMA `v=8` with `elect.sync` + L2 swizzle `swz_w=8`, `sm_89` `v=6` unlocked (**+32.3%** on RTX 4090, **+50.3%** on RTX 5080, **`406.20 TH/s`** on RTX 5090); **Pearl V3** — SM120 SASS champion `st6_11_rb336_ldgnc` (`100% Rb.reuse 336/336`, `LDG.E.CONSTANT`), 2-slot concurrent pipeline `DANUSHA_CONCURRENT_SLOTS=1` + `inflight=3` + `0.15 ms` 8-lane LDSM greedy planner `DANUSHA_PLAN_MODE=1` with `0` spills across `sm_80..sm_120`).
- **Universal Compatibility (`v0.2.5`)** — static CUDA runtime (`-cudart static`), universal fatbins (`sm_80, sm_86, sm_89, sm_90, sm_120` + PTX `compute_80`), Linux `GLIBC <= 2.34` (Ubuntu 22.04+ and HiveOS ready).
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 5000/6000, H100, L40S, RTX 40xx, RTX 30xx) with automatic CUDA backend selection and automatic universal PTX fallback.
- **AMD Radeon RX (Linux ROCm 7+)** — RDNA4 (RX 9070 XT / 9060 XT) and RDNA3 (RX 7900 XTX / XT / 7800 XT) support for V3 and bit-exact `Device::B200` `window32_opt` V4 (`0` register spills) + native sysfs tuning (`--amd-vo`, `--amd-sclk`, `--amd-soc-floor`).
- **Intel Arc XMX (Linux oneAPI `[experimental]`)** — native XMX DPAS kernels for Alchemist (A770/A750) and Battlemage (B580/B570) with bit-exact V4 + sysfs (`--pl`, `--cclk`).
- **ISP / IP / DPI Pool-Block Auto-Diagnostics (`[danusha][NET-DIAG]`)** — detects DNS sinkholes (`127.0.0.1` / `0.0.0.0`), TLS SNI DPI resets, and ISP IP/port blocks while internet is online, surfaces a Web UI alert banner, and suggests `--proxy socks5://...` / backup mirrors / `--pool-auto-ping`.
- Minimal CPU overhead (Blocking Sync saves `50–100 W` on multi-GPU rigs), built-in tuning (`--preset quiet|eco|balanced|max|safe-12v`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, Windows `--vf-lock-mv`), auto Linux persistence mode on clock locks, fan control (`--fan-eco`, `--fan`, `--target-temp`), Linux `--deep-eco` / `--pcie-gen`, per-GPU + Stratum Watchdog (`90s` silent pool / `15s` unacked share), health-score pool failover/failback, webhook alerts (`--alert-webhook`), `--update` (SHA-256), `--yield-gpu`, web dashboard, and HTTP JSON API.
- 📊 **[Interactive GPU Power, Efficiency & Profitability Calculator (V3 & V4)](https://danusha2345.github.io/danusha-pearl-miner/)** — 17 real measured GPUs, custom power rates, and copyable launch flags.
- 📘 **[Complete Tuning Guide (Automatic & Manual Setup)](TUNING_GUIDE_EN.md)** — presets, safe 24/7 `--find-undervolt`, JSON profiles, mixed multi-GPU rigs, HiveOS, and FAQ.
- Dev fee: **1%**.

## Verified `v0.2.5` Benchmarks (per 1 GPU)

*Hardware-verified **`v0.2.5`** results (`V4_SELFTEST rc=0`, `0` register spills across `sm_80..sm_120`, `8×SM` default grid on Blackwell).*

| GPU | Arch | Pearl V3 (`pearlhash`) | Pearl V4 (FP8) | Gain / Comparison |
| :--- | :---: | :---: | :---: | :--- |
| **RTX 5090** | `sm_120` | **`453.0–453.66 TH/s @ 552.1 W`** *(600 W PL, live `A/R=6/0`)*<br>**`439.65 TH/s @ 500 W`** (`0.879 TH/W`)<br>`425.74 TH/s @ 475 W` (**`0.896 TH/W`**, `97.6%` TC) | **`406.20 TH/s @ 487.1 W`** (**`0.834 TH/W`**, 500 W PL `v=8`)<br>`319.06 TH/s @ 382.9 W` (`0.833 TH/W`, 400 W PL; autotune `365.47`) | V3: within **`−0.55%` net** of SRBMiner 3.9.9 (`1%` vs `3%` fee)<br>V4: **`+14.53 TH/s`** (`+4.3% TH/W`) vs `v0.2.3` |
| **RTX 4090** | `sm_89` | **`353.20 TH/s @ 440.2 W`** (**`0.802 TH/W`**, 450 W PL)<br>`356.6 TH/s` *(488 W)* | **`317.13 TH/s @ 392.2 W`** (**`0.809 TH/W`**, 450 W, `v=6`) | V3: **`+14..+15%`** vs OneZeroMiner 1.8.7 (`309.3`), tied/ahead of SRBMiner 3.9.8 net (`1%` vs `3%` fee)<br>V4: **`+77.35 TH/s (+32.3%)`**, **`+9.5% TH/W`** vs `239.78` |
| **RTX 5080** | `sm_120` | **`215.39 TH/s @ 250.0 W`** (**`0.862 TH/W`**, 250 W PL, `97.4%` TC) | **`195.64 TH/s @ 238.5 W`** (**`0.820 TH/W`**, 250 W PL `v=8`)<br>`192.98 TH/s @ 233.7 W` (**`0.826 TH/W`**, `v=11`) | V4: **`+65.47 TH/s (+50.3%)`**, **`+21.1% TH/W`** vs `130.17` |
| **RTX 3090** | `sm_86` | `~140.6 TH/s` *(stock)*<br>**`121.4 TH/s @ 259.5 W`** (**`0.468 TH/W`**, 260 W PL) | `1.35 TMAC/s` *(SIMT)* | V3 260 W PL sweet spot: **`+15.3% TH/W`** *(up to `0.770 TH/W` with `--xbar-ratio 0.6`)* |

## All-GPU Real-World Benchmarks (per 1 GPU, stock clocks)

*All figures below are measured at **default stock clocks & power limit**, reported **per single GPU**. Units: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

> 💡 **Undervolting & tuning:** built-in `--cclk`, `--mclk`, `--coff`, `--pl` flags are included. On **Pearl V3**, locking memory (`--mclk 810`) + core undervolt cuts power by **30–50%** and lifts efficiency up to **`1.22–1.59 TH/W`**. On **Pearl V4**, keep memory at stock and undervolt core only. Explore exact curves → **[Interactive Calculator](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU | Architecture | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`440.8–443+`** *(475 W: `425.7`)* | `475 W` · **`0.896`** *(eco **`1.351`**)* | **`406.2 TH/s`** *(v0.2.4)* | `487 W` · **`0.834 TH/W`** |
| **H100 SXM** | Hopper | **`430.3`** | `555 W` · `0.776` | **`454.3`** | `350 W` · **`1.297`** |
| **RTX PRO 5000 Blackwell** *(615+)* | Blackwell | **`263.6`** | `289 W` · `0.911` | **`2.16`** *(selftest)* | — |
| **RTX 4090** | Ada | **`353.2`** *(488 W: `356.6`)* | `440 W` · **`0.802`** *(eco **`1.435`**, VM `1.149`)* | **`317.1 TH/s`** *(v0.2.4)* | `392 W` · **`0.809 TH/W`** |
| **L40S 48GB** | Ada DC | `315.1` | `341 W` · `0.924` | SIMT | — |
| **RTX 6000 Ada 48GB** | Ada | `300.8` | `287 W` · **`1.047`** | SIMT | — |
| **RTX 5080** | Blackwell | **`233.6`** *(250 W PL: `215.4`)* | `250 W` · **`0.862`** *(eco **`1.464`**)* | **`195.6 TH/s`** *(v0.2.4)* | `239 W` · **`0.820 TH/W`** |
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

### Windows x64 (`danusha_pearl_miner-0.2.9-win-x64.zip`)
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

### HiveOS (1-Click Custom Miner)
In your Flight Sheet select **Custom** → **Setup Miner Config** and paste the **Installation URL**:
```text
https://github.com/danusha2345/danusha-pearl-miner/releases/download/v0.2.9/danusha_pearl_miner-0.2.9-hiveos.tar.gz
```
*(GitLab mirror: `https://gitlab.com/api/v4/projects/pipecpriam%2Fdanusha-pearl-miner/packages/generic/danusha-pearl-miner/0.2.9/danusha_pearl_miner-0.2.9-hiveos.tar.gz`)*
- **Miner name**: `danusha_pearl_miner` · **Wallet & worker template**: `%WAL%.%WORKER_NAME%` · **Extra config** *(optional)*: `--preset eco --fan-eco`

### Linux x64 (Ubuntu 22.04+ / Debian / HiveOS / WSL2, `GLIBC <= 2.34`)
```bash
tar -xzf danusha_pearl_miner-0.2.9-linux-x64.tar.gz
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
