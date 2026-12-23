<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <a href="README.md">Русский</a> | <a href="README_EN.md">English</a> | <b>中文</b>
</p>

# danusha Pearl Miner

> **v0.2.7** · 更新 **Pearl V3** SM120 内核（`srb_v3_ps4` / `srb_v3_srbpace`，兼容 R610/R620+，`ldsm8` 默认 `1×SM` 网格）与 **Pearl V4**。**RTX 5090**（`575 W`，Suprnova，`1%` vs SRBMiner 3.9.9 `2%` 抽水）实测对比：`ps4` **`450.68 TH/s @ 542.63 W`**（**`822.2` 净 GH/W，`+4.5%`**，**`-32.4 W`**）；`srbpace`（eco `PS2`）**`444.89 TH/s @ 514.72 W`**（**`855.7` 净 GH/W，`+8.8%`**，**`-60.3 W`**）。**Pearl V4**（`verify_plain_proof` PASS，`0%` CPU 预处理）：RTX 5090（`480 W`）**`144.44 TMAC/s`** avg（`149.6–157.2` steady，较 `v0.2.6` **`+19.3%`**），RTX 5080（`302 W`）**`84.48 TMAC/s`**（**`+15.1%`**），RTX 4090（`382 W`）**`2.825 TMAC/s`**（`+2.4%`），RTX 3090 eco **`843.8 GMAC/s`**（`+1.75%`）。下方表格保留原始测试版本。

## `v0.2.7` 多点能效实测（Root KVM-VM / 裸机，2026-12-23）

完整频率与降压说明见 **[交互式计算器](https://danusha2345.github.io/danusha-pearl-miner/)**。

| GPU（驱动） | 算法 | Stock | 最佳能效点 | 能效提升 |
| :--- | :---: | :--- | :--- | :---: |
| **RTX 5090** *(VM, `580.196.07`, `600 W`)* | **V3** | `461.74 TH/s @ 571.10 W` (`0.809 TH/W`) | `1800/810 +300 PS2`: **`298.58 TH/s @ 215.22 W`** (**`1.387 TH/W`**) | **`+71.6%`** |
| **RTX 5090** *(VM, `580.196.07`)* | **V4** (FP8) | `59.44 TMAC/s @ 481.11 W` (`123.5 GMAC/W`) | `1800`: **`36.49 TMAC/s @ 201.64 W`** (**`181.0 GMAC/W`**) | **`+46.5%`** |
| **RTX 4090** *(VM, `535.183.01`, `450 W`)* | **V3** | `347.56 TH/s @ 448.50 W` (`0.775 TH/W`) | `2100/810 PS3`: **`273.09 TH/s @ 225.35 W`** (**`1.212 TH/W`**) | **`+56.4%`** |
| **RTX 4090** *(VM, `535.183.01`)* | **V4** | `2.289 TMAC/s @ 236.50 W` (`9.68 GMAC/W`) | `2100`: **`1.776 TMAC/s @ 135.78 W`** (**`13.08 GMAC/W`**) | **`+35.1%`** |
| **RTX 3090** *(裸机, `621.47`, `350 W`)* | **V3** | `137.67 TH/s @ 328.02 W` (`0.420 TH/W`) | `1500/405 +200 xbar0.6 PS2`: **`124.43 TH/s @ 168.11 W`** (**`0.740 TH/W`**) | **`+76.4%`** |
| **RTX 3090** *(裸机, `621.47`)* | **V4** (SIMT) | `1.066 TMAC/s @ 295.90 W` (`3.60 GMAC/W`) | `1500 +200 PS2`: **`0.831 TMAC/s @ 158.85 W`** (**`5.23 GMAC/W`**) | **`+45.2%`** |

高性能 **Pearl (PRL)** GPU 挖矿软件，支持 **Pearl V3** 与 **Pearl V4 (FP8 / PIP-3)**，适用于 **Windows x64** 与 **Linux x64**（NVIDIA CUDA + AMD ROCm/HIP + Intel Arc XMX `[experimental]`）。

> ⚠️ **招募测试者！** 欢迎在 [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues) 中反馈您的显卡型号、系统/驱动版本、算力与功耗数据。

## 核心特性

- 支持 **Pearl V3 + V4 (FP8 / PIP-3)**，自动识别矿池协议版本（**`v0.2.5`**：Blackwell `sm_120` 默认持久化网格从 `4×SM` 升级至 **`8×SM`**，RTX 5080 达 **`216.09 TH/s @ 249.99 W`**、RTX 5090 达 **`453.0–453.66 TH/s @ 552 W`** / `439.65 TH/s @ 500 W`，净算力与 SRBMiner 3.9.9 差距仅 **`−0.55%..−0.67%`**；延续 `v0.2.4` **Pearl V4 (FP8)** 突破 — `V4_SELFTEST rc=0`、`0` spills，`sm_120` TMA `v=8` `elect.sync` + L2 swizzle `swz_w=8`，`sm_89` 解锁 `v=6`，RTX 4090 **+32.3%** (`317.13 TH/s`)、RTX 5080 **+50.3%** (`195.64 TH/s @ 250 W PL`)、RTX 5090 **`406.20 TH/s`**；**Pearl V3** SM120 SASS 冠军 `st6_11_rb336_ldgnc` + 异步双槽管线 `DANUSHA_CONCURRENT_SLOTS=1` + `0.15 ms` 8-lane LDSM 调度器 `DANUSHA_PLAN_MODE=1`）。
- **通用兼容性（`v0.2.5`）** — 静态链接 CUDA 运行时（`-cudart static`）、通用 fatbin（`sm_80, sm_86, sm_89, sm_90, sm_120` + PTX `compute_80`）、Linux `GLIBC <= 2.34`（开箱支持 Ubuntu 22.04+ 与 HiveOS）。
- 支持 **NVIDIA Blackwell / Hopper / Ada / Ampere**（RTX 50xx、PRO 5000/6000、H100、L40S、RTX 40xx、RTX 30xx），根据驱动版本自动选择最佳 CUDA 后端及通用 PTX 灾备。
- 支持 **AMD Radeon RX（Linux ROCm 7+）** — RDNA4 与 RDNA3 的 V3 及比特精确 `Device::B200` `window32_opt` V4 加速（`0` 寄存器溢出）+ 原生 sysfs 降压（`--amd-vo`、`--amd-sclk`、`--amd-soc-floor`）。
- 支持 **Intel Arc XMX（Linux oneAPI `[experimental]`）** — Alchemist 与 Battlemage 原生 XMX DPAS 内核（V3 & 比特精确 V4）+ sysfs（`--pl`、`--cclk`）。
- **智能矿池屏蔽诊断（`[danusha][NET-DIAG]`）** — 自动识别 DNS 劫持、TLS SNI DPI 阻断或 IP 封锁并在 Web UI 显示提示，推荐使用代理 `--proxy socks5://...` 或 `--pool-auto-ping` 多矿池故障转移。
- 极低 CPU 占用（Blocking Sync 多卡矿机省电 `50–100 W`），内置超频与降压（`--preset quiet|eco|balanced|max|safe-12v`、`--cclk`、`--mclk`、`--coff`、`--moff`、`--pl`、Windows `--vf-lock-mv`）、Linux 锁频自动开启 Persistence Mode、风扇温控（`--fan-eco`、`--fan`、`--target-temp`）、Linux `--deep-eco` / `--pcie-gen`、单卡 + Stratum Watchdog、智能故障转移与主池回切、Webhook 告警（`--alert-webhook`）、`--update`（SHA-256）、`--yield-gpu`、Web 仪表盘与 HTTP JSON API。
- 📊 **[交互式功耗 / 能效 / 收益计算器（V3 & V4）](https://danusha2345.github.io/danusha-pearl-miner/)** — 17 张显卡实测曲线、自定义电价与一键复制启动参数。
- 📘 **[完整调优指南（自动预设与手动降压 / English）](TUNING_GUIDE_EN.md)** — 预设、安全 24/7 `--find-undervolt`、JSON 配置文件、混合多卡矿机与 HiveOS 教程。
- 开发者抽水：**1%**。

## `v0.2.5` 实测亮点（单卡）

*以下为 **`v0.2.5`** 真机实测数据（`V4_SELFTEST rc=0`，`sm_80..sm_120` 全系列 `0` register spills，Blackwell 默认 `8×SM` 网格）。*

| GPU | 架构 | Pearl V3 (`pearlhash`) | Pearl V4 (FP8) | 对比 / 竞品 |
| :--- | :---: | :---: | :---: | :--- |
| **RTX 5090** | `sm_120` | **`453.0–453.66 TH/s @ 552.1 W`** *(600 W PL)*<br>**`439.65 TH/s @ 500 W`** (`0.879 TH/W`)<br>`425.74 TH/s @ 475 W` (**`0.896 TH/W`**, `97.6%` TC) | **`406.20 TH/s @ 487.1 W`** (**`0.834 TH/W`**, 500 W PL `v=8`)<br>`319.06 TH/s @ 382.9 W` (`0.833 TH/W`, 400 W PL; autotune `365.47`) | V3: 净算力仅落后 SRBMiner 3.9.9 **`−0.55%`** (`1%` vs `3%` 抽水)<br>V4: **`+14.53 TH/s`** (`+4.3% TH/W`) vs `v0.2.3` |
| **RTX 4090** | `sm_89` | **`353.20 TH/s @ 440.2 W`** (**`0.802 TH/W`**, 450 W PL)<br>`356.6 TH/s` *(488 W)* | **`317.13 TH/s @ 392.2 W`** (**`0.809 TH/W`**, 450 W, `v=6`) | V3: 比 OneZeroMiner 1.8.7 (`309.3`) 快 **`+14..+15%`**，净算力持平/领先 SRBMiner 3.9.8 (`1%` vs `3%` 抽水)<br>V4: **`+77.35 TH/s (+32.3%)`**, **`+9.5% TH/W`** vs `239.78` |
| **RTX 5080** | `sm_120` | **`215.39 TH/s @ 250.0 W`** (**`0.862 TH/W`**, 250 W PL, `97.4%` TC) | **`195.64 TH/s @ 238.5 W`** (**`0.820 TH/W`**, 250 W PL `v=8`)<br>`192.98 TH/s @ 233.7 W` (**`0.826 TH/W`**, `v=11`) | V4: **`+65.47 TH/s (+50.3%)`**, **`+21.1% TH/W`** vs `130.17` |
| **RTX 3090** | `sm_86` | `~140.6 TH/s` *(stock)*<br>**`121.4 TH/s @ 259.5 W`** (**`0.468 TH/W`**, PL 260 W) | `1.35 TMAC/s` *(SIMT)* | V3 PL 260 W 甜点：**`+15.3% TH/W`** *(配合 `--xbar-ratio 0.6` 可达 `0.770 TH/W`)* |

## 全型号实测算力表（单卡默认频率 / Stock）

*以下均为 **默认频率与默认功耗上限（stock）下的单卡实测数据**。单位：**V3** — `TH/s`（`TH/J = TH/s ÷ W`），**V4 (FP8)** — `TMAC/s`（`TMAC/J = TMAC/s ÷ W`）。*

> 💡 **降压与锁频提示：** 挖矿软件内置 `--cclk`、`--mclk`、`--coff`、`--pl`。在 **Pearl V3** 上锁定显存（`--mclk 810`）+ 核心降压可降低 **30–50%** 功耗，能效高达 **`1.22–1.59 TH/W`**；在 **Pearl V4** 上请保持默认显存频率，仅对核心降压。查看各显卡曲线 → **[交互式计算器](https://danusha2345.github.io/danusha-pearl-miner/)**。

| GPU | 架构 | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`440.8–443+`** *(475 W: `425.7`)* | `475 W` · **`0.896`** *(eco **`1.351`**)* | **`406.2 TH/s`** *(v0.2.4)* | `487 W` · **`0.834 TH/W`** |
| **H100 SXM** | Hopper | **`430.3`** | `555 W` · `0.776` | **`454.3`** | `350 W` · **`1.297`** |
| **RTX PRO 5000 Blackwell** *(615+)* | Blackwell | **`263.6`** | `289 W` · `0.911` | **`2.16`** *(自检)* | — |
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

## 快速开始

从 [Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) 下载最新版本（[GitLab 镜像](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)）。

### Windows x64 (`danusha_pearl_miner-0.2.7-win-x64.zip`)
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

### HiveOS（一键 Custom Miner）
在 Flight Sheet 中选择 **Custom** → **Setup Miner Config**，填入 **Installation URL**：
```text
https://github.com/danusha2345/danusha-pearl-miner/releases/download/v0.2.7/danusha_pearl_miner-0.2.7-hiveos.tar.gz
```
*（GitLab 镜像：`https://gitlab.com/api/v4/projects/pipecpriam%2Fdanusha-pearl-miner/packages/generic/danusha-pearl-miner/0.2.7/danusha_pearl_miner-0.2.7-hiveos.tar.gz`）*
- **Miner name**: `danusha_pearl_miner` · **Wallet & worker template**: `%WAL%.%WORKER_NAME%` · **Extra config**（可选）：`--preset eco --fan-eco`

### Linux x64（Ubuntu 22.04+ / Debian / HiveOS / WSL2，`GLIBC <= 2.34`）
```bash
tar -xzf danusha_pearl_miner-0.2.7-linux-x64.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner -o ssl://stratum-ru.suprnova.cc:3374 -u YOUR_WALLET -w rig1
```

### 已验证的 Pearl 矿池
- **HeroMiners**：`ssl://fi.pearl.herominers.com:1200` · `ssl://de.pearl.herominers.com:1200` · `stratum+tcp://ru.pearl.herominers.com:1200`
- **Suprnova**：`ssl://stratum-ru.suprnova.cc:3374` · `ssl://prl.suprnova.cc:3374` · V4 测试网：`stratum+tcp://prl-test.suprnova.cc:3390`
- **Kryptex**：`ssl://prl-ru.kryptex.network:8048` · `ssl://prl.kryptex.network:8048` · `stratum+tcp://prl.kryptex.network:7048`
- **LuckyPool**：`stratum+tcp://pearl-eu1.luckypool.io:3360` · 备用路由：`stratum+tcp://pearl-eu1.lproute.com:3360`
- **K1Pool**：`stratum+tcp://eu.pearl.k1pool.com:3360`

在 **AMD Radeon RX（Linux ROCm）** 上运行自检与基准测试：
```bash
./danusha-pearl-miner --backend hip --hip-selftest
./danusha-pearl-miner --backend hip --hip-bench
```

## 常用参数

- `--algo auto|v3|v4` — 算法模式（默认 `auto`）。
- `--backend auto|cuda|hip` — Linux 显卡后端选择（默认 `auto`）。
- `-d 0,1` — 指定运行的 GPU。
- `--preset quiet|eco|balanced|max|safe-12v` — 内置单卡预设（`safe-12v` / `safe` 提供 `12VHPWR` 防峰值功耗上限，支持逗号分隔适配混合矿机）。
- `--find-undervolt` / `--uv-margin 30` — 自动降压扫描（含 `Stock vs Tuned` 对比与默认 `-30 MHz` 24/7 稳定余量）。
- `--save-profile rig.json` / `--profile rig.json` — 保存与加载单卡 JSON 调优配置。
- `--cclk MHz` / `--mclk MHz` / `--coff MHz` / `--moff MHz` / `--pl W` — 内置核心/显存锁频、频率偏移与功耗上限（支持按卡逗号分隔，如 `--coff 300,255`）。
- `--lock-mclk MHz` / `--force-low-mclk` — 显存锁频（`nvidia-smi -lmc`）或解除 V4 `< 1500 MHz` 下限限制；`--mclk 810` 若跳升至 P3 `5001 MHz` 会自动限制为 `[405, 810]`。
- `--xbar-ratio R`（`--fabric-clock-ratio`，`0.45..1.00`）/ `--fabric-min-mv mV` / `--nvrm-probe` — Windows（`D3DKMTEscape`）与 Linux（`/dev/nvidiactl`）XBAR 总线分频与 MSVDD 降压控制（需配合 `--cclk`；例如 RTX 3090 `--xbar-ratio 0.6` 可将 MSVDD 从 `937` 降至 `750 mV`）。
- `--power-save 0..3` — V3 内核省电档位（支持逗号分隔按卡设置，如 `--power-save 2,1,2`）。
- `--eff-tune [PCT]` / `--retune` / `--kwh-price USD` / `--coin-rev USD` — 4 阶段在线能效调优（按 GPU UUID 缓存至 `danusha_eff_tuned_profile.json`，`--retune` 强制重调，并结合电价优化净收益）。
- `--alert-webhook URL` / `--alert-drop-pct PCT` / `--alert-temp C` / `--alert-cooldown S` — Discord / Telegram / JSON Webhook 异步告警。
- `--pool-auto-ping` / `--proxy socks5://...` — 自动测速选择最低延迟矿池，并支持 SOCKS5 代理。
- `--gpu-test [quick|full]` / `--mem-test [quick|full]` — 内置 GPU 稳定性（Compute SDC + Vdroop）与显存诊断测试（4 种显存模式 + GDDR6X/7 EDC 重传检测 + NVML `RemappedRows`；退出码 `0=PASS`, `2=WARN`, `1=FAIL`）。
- `--reset-gpus` — 立即恢复所有显卡默认频率/功耗/风扇/VF 曲线及 NVRM XBAR 并退出。
- `--vf-lock-mv mV` / `--vcore-target mV`（`--override-voltage-cap` 支持 `575..699 mV`）— Windows NVAPI 逐点 VF 曲线锁压（无需 Afterburner）。
- `--fan-eco` / `--target-temp 52` / `--fan 70,65` — 智能风扇温控与固定转速（退出自动恢复）。
- `--yield-gpu` — 检测到游戏 / 3D / AI 负载时自动暂停。
- `--max-temp 80` — 温度保护阈值。
- `--api-port 4067` / `--oc-live`（`--api-control`）— Web 监控面板、在线超频调优与 HTTP JSON API（`http://127.0.0.1:4067`）。
