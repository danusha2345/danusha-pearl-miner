<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <b>Русский</b> | <a href="README_EN.md">English</a> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

Высокопроизводительный GPU-майнер для **Pearl (PRL)** с поддержкой **Pearl V3** и **Pearl V4 (FP8 / PIP-3)** для **Windows x64** и **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP).

> ⚠️ **Нужны тестеры!** Релиз активно развивается — будем рады вашим отчётам в [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues) с моделью GPU, ОС/драйвером, хэшрейтом и потреблением.

## Основные возможности

- **Pearl V3 + V4 (FP8 / PIP-3)** с автоматическим определением версии алгоритма пулом.
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 6000, H100, L40S, RTX 40xx, RTX 30xx) — автоматический выбор оптимального CUDA-бэкенда под установленный драйвер.
- **AMD Radeon RX (Linux ROCm 7+)** — поддержка RDNA4 (RX 9070 XT / 9060 XT) и RDNA3 (RX 7900 XTX / XT / 7800 XT) для V3 и V4.
- Минимальная нагрузка на CPU, встроенный автотюнинг (`--tune`), фоновый режим (`--yield-gpu`), failover пулов, веб-панель и HTTP JSON API.
- Комиссия разработчика: **1%**.

## Реальные замеры (на 1 GPU)

*Все значения приведены в пересчёте на **1 видеокарту**. Единицы: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

| GPU | Архитектура | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `318.0` | `~280 W` · `~1.136` | **`223.7`** | `249 W` · **`0.898`** |
| **RTX 5090** | Blackwell | **`421.7 – 435.1`** | `593 W` · `0.733` | **`212.1 – 213.7`** | `600 W` · `0.356` |
| **L40S 48GB** | Ada DC | `300.0 – 313.6` | `350 W` · `0.896` | `186.5` | `~350 W` · `~0.533` |
| **RTX 4090** | Ada | `297.0 – 303.8` | `350 W` · `0.868` | `135.6 – 148.2` | `350 W` · `0.388` |
| **RTX 6000 Ada 48GB** | Ada | `295.6` | `298 W` · **`0.992`** | `135.1` | `300 W` · `0.451` |
| **H100** | Hopper | `376.8` *(SXM)* | `508 W` · `0.742` | `105.1` *(PCIe)* | `350 W` · `0.300` |
| **RTX 5080** | Blackwell | `201.0 – 216.5` | `260 W` · `0.833` | `103.4` | `~260 W` · `~0.398` |
| **A100 PCIe 40GB** | Ampere | `198.2` | `249 W` · `0.795` | SIMT | — |
| **RTX 4080 SUPER** | Ada | `193.1` | `242 W` · `0.799` | `95.6` | `215 W` · `0.446` |
| **RTX 4070 Ti SUPER** | Ada | `163.3` | `200 W` · `0.818` | `73.5` | `200 W` · `0.368` |
| **AMD RX 9070 XT** *(ROCm)* | RDNA4 | **`149.5 – 151.8`** | `~290 W` · `~0.52` | **`110.7 – 118.7`** | `~290 W` · `~0.39` |
| **RTX 3090** | Ampere | `149.2` | `270 W` · `0.554` | `1.35` *(SIMT)* | — |
| **RTX 4070 Ti** *(180 W PL)* | Ada | `143.9` | `180 W` · `0.800` | `68.4` | `153 W` · `0.447` |
| **RTX 5070** | Blackwell | `122.4 – 126.3` | `180 W` · `0.702` | `62.4` | `~180 W` · `~0.347` |
| **RTX 3080 Ti** | Ampere | `122.6` | `239 W` · `0.513` | SIMT | — |
| **RTX 3080** | Ampere | `121.4` | `312 W` · `0.389` | SIMT | — |
| **RTX 5060 Ti** | Blackwell | `93.1` | `141 W` · `0.659` | `45.2` | `150 W` · `0.302` |
| **AMD RX 7900 XTX** *(ROCm)* | RDNA3 | **`92.4`** | `~355 W` · `~0.260` | **`37.6`** | `~355 W` · `~0.106` |
| **RTX 4060 Ti** *(16 GB)* | Ada | `88.8` | `150 W` · `0.594` | `40.9` | `165 W` · `0.248` |
| **L4 24GB** | Ada DC | `85.1` | `72 W` · **`1.182`** | `49.3` | `71 W` · **`0.696`** |
| **AMD RX 9060 XT** *(ROCm)* | RDNA4 | **`81.7`** | `~165 W` · `~0.49` | **`55.9`** | `~165 W` · `~0.34` |
| **AMD RX 7900 XT** *(ROCm)* | RDNA3 | **`79.6`** | `~315 W` · `~0.253` | **`34.0`** | `~315 W` · `~0.108` |
| **RTX 3070** *(8 GB)* | Ampere | `78.6` | `219 W` · `0.359` | SIMT | — |
| **RTX 5060** *(8 GB)* | Blackwell | `77.6` | `129 W` · `0.603` | `37.3` | `145 W` · `0.258` |
| **RTX 5070 Ti** *(1342 MHz)* | Blackwell | `76.2` | `74 W` · `1.035` | `43.5` | `82 W` · `0.530` |
| **RTX 4060** *(8 GB)* | Ada | `55.2` | `~104 W` · `~0.533` | `28.4` | `~104 W` · `~0.275` |
| **RTX 3060 Ti** *(100 W PL)* | Ampere | `55.0` | `100 W` · `0.551` | SIMT | — |
| **RTX 3060** *(12 GB)* | Ampere | `53.6` | `169 W` · `0.317` | SIMT | — |
| **AMD RX 7800 XT** *(ROCm)* | RDNA3 | **`50.6`** | `~263 W` · `~0.192` | **`19.5`** | `~263 W` · `~0.074` |
| **RTX 5050** *(8 GB)* | Blackwell | `49.1` | `114 W` · `0.430` | `27.5` | `91 W` · `0.302` |

## Быстрый старт

Скачайте архив из [Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) (также доступно зеркало на [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)).

### Windows x64
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u ВАШ_КОШЕЛЕК -w rig1
```

### Linux x64 (Ubuntu / Debian / HiveOS / WSL2)
```bash
tar -xzf danusha-pearl-miner-0.1.0-test.26-linux-x64.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner -o ssl://stratum-ru.suprnova.cc:3374 -u ВАШ_КОШЕЛЕК -w rig1
```

Для запуска бенчмарка/проверки на **AMD Radeon RX (Linux ROCm)**:
```bash
./danusha-pearl-miner --backend hip --hip-selftest
./danusha-pearl-miner --backend hip --hip-bench
```

## Полезные флаги

- `--algo auto|v3|v4` — режим алгоритма (по умолчанию `auto`).
- `--backend auto|cuda|hip` — выбор GPU-бэкенда на Linux (по умолчанию `auto`).
- `-d 0,1` — выбор конкретных GPU.
- `--tune` — быстрый автоподбор параметров под вашу карту.
- `--yield-gpu` — автоматическая пауза майнинга при запуске игр / 3D / LLM.
- `--max-temp 80` — температурная защита.
- `--api-port 4067` — веб-дашборд и HTTP JSON API (`http://127.0.0.1:4067`).
