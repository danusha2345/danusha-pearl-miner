# Danusha Pearl Miner (Windows x64 + Linux x64)

[🇷🇺 Русский](README.md) | [🇬🇧 English](README_EN.md) | 🇨🇳 **中文**

**0.1.0-test.23** — 跨平台 **Pearl V3 + Pearl V4 (FP8 E4M3 / PIP-3)** GPU 挖矿软件，**Windows (`13.5/12.8`) 与 Linux (`13.3/12.8`, `GLIBC <= 2.35`) 双端双 CUDA** — **新增 Blackwell `ptxas -O1` 变体（`0/0` 零溢出）、L2 CTA 重排、硬件 `__funnelshift` BLAKE3 与 `LDG.128`**，**双卡 RTX 3090 V4 实测 `1.346 TMAC/s` (`32/32` 校验通过)**，**双卡 V3 `298.5 TH/s`**：
- **统一支持 Pearl V3 + V4 (FP8 E4M3)**，自动识别矿池 `V3 ↔ V4` 切换（`cert_version` / `required_cert_version` / `quant` / `ancestor_header`）。
- **旗舰融合内核 `v4_fp8_mma_128x128_k64_fused`**：显存 `dout` 零写入（在 SMEM 中融合完成 BLAKE3 与 256-bit 难度过滤），静态 SASS 审计确认在 **`sm_120` (RTX 50xx / RTX PRO Blackwell)、`sm_107` (Vera Rubin)、`sm_100` (B200)、`sm_103` (B300 Ultra) 和 `sm_89` (RTX 40xx Ada)** 上实现 **`0 LDL / 0 STL`**（零寄存器溢出）。
- **智能自动调优 (`--tune` / `--retune`) + 磁盘缓存 (`danusha_tune.json`)**：启动时自动测试 4 种原生 FP8 内核并缓存最优结果，重启 0 ms 秒加载。
- **内置 Web 监控面板与 HTTP JSON API**（`--api-port 4067`、`--api-control`）、**多卡 Stratum V3/V4**（`-d all`）、**多矿池故障转移（Failover）**、**后台让渡 GPU (`--yield-gpu`)**、**高温保护 (`--max-temp`)**、**看门狗自动重启 (`--watchdog`)** 及 **HiveOS `hiveos/h-stats.sh`**。
- **双 CUDA 自动调度**（R620+ 驱动自动使用 `CUDA 13.5`，R570–R610 使用 `CUDA 12.8`）与 **CUDA Graphs**，大幅降低低配 CPU 占用。
- **已实测兼容 11/11 主流 Pearl 矿池 Stratum API**：Suprnova、Kryptex、2Miners、HeroMiners、AlphaPool、BaikalMine、JetSkiPool、K1Pool、F2Pool（自动 `mining.subscribe`）、unMineable（`--tls-insecure`）、GrandPool（`--agent`）。

> **早期测试版本提示**：目前硬件实测仅在 GeForce RTX 3090（Windows 与 Linux）上完成，仍有大量显卡型号与环境尚未验证，诚邀 **RTX 40xx / RTX 50xx (Blackwell)、Linux 矿机及 HiveOS** 用户参与测试反馈！

请下载对应系统的压缩包（`Windows x64 .zip` 或 `Linux x64 .tar.gz`）及 `SHA256SUMS`：[GitHub 发布页](https://github.com/danusha2345/danusha-pearl-miner/releases/tag/0.1.0-test.23) · [GitLab 发布页](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases/0.1.0-test.23)

### 校验 SHA-256
- **Windows**：`certutil -hashfile danusha-pearl-miner-windows-x64-test.23.zip SHA256` → `efd3b989b407d0607cca320782f492d3dc2a9fcafe43827f79c90288b465a5bf`
- **Linux**：`sha256sum danusha-pearl-miner-linux-x64-test.23.tar.gz` → `e5ca855e6884eacdf219595c455a119a4659dcd4dadaead8c489e6b8f702e9c6`

## 快速开始

### Windows x64
```bat
danusha_pearl_miner.exe --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all
# Pearl V4 (FP8) 自动调优基准测试：
danusha_pearl_miner.exe --algo v4 --tune --v4-m 1024 --v4-n 1024 --v4-batches 5
```

### Linux x64（`GLIBC <= 2.35`，仅 3.3 MB，无需安装 CUDA Toolkit 或额外 Python 包）
```bash
tar -xzf danusha-pearl-miner-linux-x64-test.23.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner --list-devices
./danusha-pearl-miner --algo auto --pool ssl://stratum-ru.suprnova.cc:3374 --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all --api-port 4067 --api-control --max-temp 80
# Pearl V4 (FP8) 自动调优基准测试：
./start-v4-test.sh
```

## 显卡兼容性
- **RTX 30 系 / Ampere (`SM86`)**：手调原生 SM86 SASS 内核（`u2_j57`），RTX 3090 实测 Pearl V3 **`149.0 TH/s @ 260 W (0.572 TH/W)`**，Pearl V4 **`757–775 GMAC/s`**。
- **RTX 50 系与 RTX PRO / Blackwell (`SM120/SM121`)**：原生 `sm_120`/`sm_121` FP8 融合内核（`0/0` 零溢出）。
- **RTX 40 系 / Ada (`SM89`)**：原生 `sm_89` FP8 融合内核（`0/0` 零溢出）。
- **数据中心 GPU**：`A100 (SM80)`、`H100/H200 (SM90)`、`B200/B300 (SM100/SM103)`、`Vera Rubin (SM107)`。
- **开发中（招募测试者！）**：面向 Pearl V4 的实验性 **AMD (ROCm/HIP: RDNA 4 / RDNA 3 / CDNA 3–4)** 与 **Intel Arc (Battlemage Xe2 / SYCL)** 后端已完成核心代码编写（本版本暂未打包二进制文件）。欢迎拥有 **RX 9070 XT / RX 7900 XTX / Intel Arc B580–B770** 的用户到 Issues 报名实测！

## RTX 3090 实测参考（Pearl V3，NVML 功耗）

| 模式（`mem = 810 MHz`） | 核心 / 偏移 / 功耗墙 | 内核算力 | 功耗 (NVML) | 能效比 | 温度 |
|---|---|---:|---:|---:|---:|
| **节能（最高能效）** | `1575 MHz / +210 / 280 W` | **130.57 TH/s** | **183.1 W** | **0.7130 TH/W** | 52°C |
| **均衡** | `1725 MHz / +210 / 305 W` | **142.90 TH/s** | **234.9 W** | **0.6083 TH/W** | 56°C |
| **24/7 推荐** | `1800 MHz / +210 / 305 W` | **148.94 TH/s** | **260.7 W** | **0.5712 TH/W** | 57°C |
| **极速** | `1860 MHz / +180 / 320 W` | **154.44 TH/s** | **301.6 W** | **0.5120 TH/W** | 59°C |

## 招募测试者！欢迎在 GitHub Issues 提交报告

欢迎使用 **RTX 50xx / RTX 40xx / Linux / HiveOS / 低配 CPU** 机器测试 **`0.1.0-test.23`** 并在 **[GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues/new)** 反馈：

```text
- GPU 型号与数量：例如 1x RTX 5090 / 2x RTX 4090 / 4x RTX 5070 Ti
- CPU 与内存：例如 Intel Celeron G6900 / Ryzen 5 5600, 16 GB
- 系统与驱动：例如 Ubuntu 24.04 / Windows 11, 572.xx / 621.xx
- 矿机软件版本：0.1.0-test.23
- 超频参数：--cclk / --mclk / --coff / --pl（或默认）
- Pearl V3（矿池、难度、时长）：算力 (TH/s)、功耗 (W)、温度 (°C)、份额 A/S/R
- Pearl V4（--algo v4 --tune）：SUMMARY 输出行（GMAC/s, avg_prep, verify_plain_proof）
- CPU 占用率 (%) 与其他日志/建议
```

提交日志前请删除个人钱包地址与密码。开发者抽水：**1%**（支持多矿池自动故障转移，不影响用户正常挖矿）。
