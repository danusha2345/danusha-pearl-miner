<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <b>Русский</b> | <a href="README_EN.md">English</a> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

> **v0.2.9** · Обновлены SM120-ядра **Pearl V3** (`srb_v3_ps4` / `srb_v3_srbpace` без `.reuse`-конфликтов, совместимы с R610/R620+, сетка `1×SM` по умолчанию для `ldsm8`) и **Pearl V4**. В живом H2H-тесте на **RTX 5090** (`575 W`, Suprnova, `1%` fee vs `2%` SRBMiner 3.9.9): `ps4` — **`450.68 TH/s @ 542.63 W`** (**`822.2` net GH/W, `+4.5%`**, **`-32.4 W`**), `srbpace` (eco `PS2`) — **`444.89 TH/s @ 514.72 W`** (**`855.7` net GH/W, `+8.8%`**, **`-60.3 W`**). На **Pearl V4** (`verify_plain_proof` PASS, `0%` CPU prep): RTX 5090 (`480 W`) — **`144.44 TMAC/s`** avg (`149.6–157.2` steady, **`+19.3%`** к `v0.2.6`), RTX 5080 (`302 W`) — **`84.48 TMAC/s`** (**`+15.1%`**), RTX 4090 (`382 W`) — **`2.825 TMAC/s`** (`+2.4%`), RTX 3090 eco — **`843.8 GMAC/s`** (`+1.75%`). Старые таблицы ниже сохраняют версии исходных замеров.

## Многоточечные замеры энергоэффективности `v0.2.9` (root KVM-VM / bare-metal, 23.12.2026)

Полные кривые частот/мощности/андервольта добавлены в **[интерактивный калькулятор](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU (драйвер) | Режим | Stock | Лучшая точка КПД | Прирост КПД |
| :--- | :---: | :--- | :--- | :---: |
| **RTX 5090** *(VM, `580.196.07`, `600 W`)* | **V3** | `461.74 TH/s @ 571.10 W` (`0.809 TH/W`) | `1800/810 +300 PS2`: **`298.58 TH/s @ 215.22 W`** (**`1.387 TH/W`**) | **`+71.6%`** |
| **RTX 5090** *(VM, `580.196.07`)* | **V4** (FP8) | `59.44 TMAC/s @ 481.11 W` (`123.5 GMAC/W`) | `1800`: **`36.49 TMAC/s @ 201.64 W`** (**`181.0 GMAC/W`**) | **`+46.5%`** |
| **RTX 4090** *(VM, `535.183.01`, `450 W`)* | **V3** | `347.56 TH/s @ 448.50 W` (`0.775 TH/W`) | `2100/810 PS3`: **`273.09 TH/s @ 225.35 W`** (**`1.212 TH/W`**) | **`+56.4%`** |
| **RTX 4090** *(VM, `535.183.01`)* | **V4** | `2.289 TMAC/s @ 236.50 W` (`9.68 GMAC/W`) | `2100`: **`1.776 TMAC/s @ 135.78 W`** (**`13.08 GMAC/W`**) | **`+35.1%`** |
| **RTX 3090** *(bare-metal, `621.47`, `350 W`)* | **V3** | `137.67 TH/s @ 328.02 W` (`0.420 TH/W`) | `1500/405 +200 xbar0.6 PS2`: **`124.43 TH/s @ 168.11 W`** (**`0.740 TH/W`**) | **`+76.4%`** |
| **RTX 3090** *(bare-metal, `621.47`)* | **V4** (SIMT) | `1.066 TMAC/s @ 295.90 W` (`3.60 GMAC/W`) | `1500 +200 PS2`: **`0.831 TMAC/s @ 158.85 W`** (**`5.23 GMAC/W`**) | **`+45.2%`** |

*(На RTX 5090 для `2600/810 +350 PS2` также проверено `429.44 TH/s @ 388.58 W` = `1.105 TH/W`, `A/R=1/0`; на RTX 3090 `1800/405 +150 xbar0.6 PS2` быстрее стока: `141.86 TH/s @ 248.95 W`.)*

Высокопроизводительный GPU-майнер для **Pearl (PRL)** с поддержкой **Pearl V3** и **Pearl V4 (FP8 / PIP-3)** для **Windows x64** и **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP + Intel Arc XMX `[experimental]`).

> ⚠️ **Нужны тестеры!** Релиз активно развивается — будем рады вашим отчётам в [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues) с моделью GPU, ОС/драйвером, хэшрейтом и потреблением.

## Основные возможности

- **Pearl V3 + V4 (FP8 / PIP-3)** с автоматическим определением версии алгоритма пулом (**`v0.2.5`**: на Blackwell `sm_120` дефолтная persistent-сетка поднята с `4×SM` до **`8×SM`** (`672` на RTX 5080 -> **`216.09 TH/s @ 249.99 W`**, `1360` на RTX 5090 -> **`453.0–453.66 TH/s @ 552 W`** / `439.65 TH/s @ 500 W`, в пределах **`−0.55%..−0.67%` net** от SRBMiner 3.9.9); прорыв в **Pearl V4 (FP8)** из `v0.2.4` — `V4_SELFTEST rc=0`, `0` spills, TMA `v=8` с `elect.sync` + L2 swizzle `swz_w=8`, `v=6` на `sm_89` (**+32.3%** на RTX 4090, **+50.3%** на RTX 5080, **`406.20 TH/s`** на RTX 5090); в **Pearl V3** — SM120 SASS-чемпион `st6_11_rb336_ldgnc` (`100% Rb.reuse 336/336`, `LDG.E.CONSTANT`), 2-слотовый пайплайн `DANUSHA_CONCURRENT_SLOTS=1` + `inflight=3` + `0.15 мс` 8-lane LDSM planner `DANUSHA_PLAN_MODE=1` без spills на `sm_80..sm_120`).
- **Универсальная совместимость (`v0.2.5`)** — статический CUDA runtime (`-cudart static`), универсальные fatbin (`sm_80, sm_86, sm_89, sm_90, sm_120` + PTX `compute_80`), Linux `GLIBC <= 2.34` (Ubuntu 22.04+, HiveOS из коробки).
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 5000/6000, H100, L40S, RTX 40xx, RTX 30xx) — автоматический выбор оптимального CUDA-бэкенда и резервный универсальный PTX при сбоях драйвера.
- **AMD Radeon RX (Linux ROCm 7+)** — поддержка RDNA4 (RX 9070 XT / 9060 XT) и RDNA3 (RX 7900 XTX / XT / 7800 XT) для V3 и V4 (бит-точный `Device::B200` `window32_opt`, `0` register spills) + встроенный sysfs-тюнинг (`--amd-vo`, `--amd-sclk`, `--amd-soc-floor`).
- **Intel Arc XMX (Linux oneAPI `[experimental]`)** — нативные XMX DPAS-ядра для Alchemist (A770/A750) и Battlemage (B580/B570) с бит-точным V4 + sysfs (`--pl`, `--cclk`).
- **Умная диагностика сети и блокировок пулов (`[danusha][NET-DIAG]`)** — автоматически определяет DNS-заглушки (`127.0.0.1` / `0.0.0.0`), DPI/ТСПУ-сбросы TLS и блокировки IP/портов провайдером, выводит баннер в Web UI и подсказывает RU-зеркала / `--proxy socks5://...` / `--pool-auto-ping`.
- Минимальная нагрузка на CPU (Blocking Sync экономит `50–100 Вт` на ригах), встроенный разгон/даунвольт (`--preset quiet|eco|balanced|max|safe-12v`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, Windows `--vf-lock-mv`), авто-включение Linux `persistence mode` при блокировке частот, управление кулерами (`--fan-eco`, `--fan`, `--target-temp`), Linux `--deep-eco` / `--pcie-gen`, по-карточный + Stratum Watchdog (`90с` тихий пул / `15с` зависшая шара), умный failover/failback пулов, webhook-алерты (`--alert-webhook` Discord/Telegram/JSON), `--update` (SHA-256), `--yield-gpu`, веб-панель и HTTP JSON API.
- 📊 **[Интерактивный калькулятор мощности, эффективности и профита (V3 & V4)](https://danusha2345.github.io/danusha-pearl-miner/)** — 17 реально замеренных видеокарт, тарифы СПб/Москвы/коммерческие/двухтарифные + ручной ввод.
- 📘 **[Подробное руководство по настройке (Авто и Ручной тюнинг)](TUNING_GUIDE.md)** — пресеты, безопасный `--find-undervolt`, профили `--profile`, смешанные мульти-GPU риги, HiveOS и FAQ.
- Комиссия разработчика: **1%**.

## Проверенные бенчмарки `v0.2.5` (на 1 GPU)

*Новые замеры на реальном железе в **`v0.2.5`** (`V4_SELFTEST rc=0`, `0` register spills на `sm_80..sm_120`, `8×SM` default grid на Blackwell).*

| GPU | Архитектура | Pearl V3 (`pearlhash`) | Pearl V4 (FP8) | Прирост / сравнение |
| :--- | :---: | :---: | :---: | :--- |
| **RTX 5090** | `sm_120` | **`453.0–453.66 TH/s @ 552.1 W`** *(600 W PL, live `A/R=6/0`)*<br>**`439.65 TH/s @ 500 W`** (`0.879 TH/W`)<br>`425.74 TH/s @ 475 W` (**`0.896 TH/W`**, `97.6%` TC) | **`406.20 TH/s @ 487.1 W`** (**`0.834 TH/W`**, 500 W PL `v=8`)<br>`319.06 TH/s @ 382.9 W` (`0.833 TH/W`, 400 W PL; autotune `365.47`) | V3: в пределах **`−0.55%` net** от SRBMiner 3.9.9 (`1%` vs `3%` fee)<br>V4: **`+14.53 TH/s`** (`+4.3% TH/W`) vs `v0.2.3` |
| **RTX 4090** | `sm_89` | **`353.20 TH/s @ 440.2 W`** (**`0.802 TH/W`**, 450 W PL)<br>`356.6 TH/s` *(488 W)* | **`317.13 TH/s @ 392.2 W`** (**`0.809 TH/W`**, 450 W, `v=6`) | V3: **`+14..+15%`** vs OneZeroMiner 1.8.7 (`309.3`), паритет/быстрее SRBMiner 3.9.8 net (`1%` vs `3%` fee)<br>V4: **`+77.35 TH/s (+32.3%)`**, **`+9.5% TH/W`** vs `239.78` |
| **RTX 5080** | `sm_120` | **`215.39 TH/s @ 250.0 W`** (**`0.862 TH/W`**, 250 W PL, `97.4%` TC) | **`195.64 TH/s @ 238.5 W`** (**`0.820 TH/W`**, 250 W PL `v=8`)<br>`192.98 TH/s @ 233.7 W` (**`0.826 TH/W`**, `v=11`) | V4: **`+65.47 TH/s (+50.3%)`**, **`+21.1% TH/W`** vs `130.17` |
| **RTX 3090** | `sm_86` | `~140.6 TH/s` *(stock)*<br>**`121.4 TH/s @ 259.5 W`** (**`0.468 TH/W`**, PL 260 W) | `1.35 TMAC/s` *(SIMT)* | V3 sweet spot PL 260 W: **`+15.3% TH/W`** *(до `0.770 TH/W` с `--xbar-ratio 0.6`)* |

## Сводная таблица замеров по всем GPU (на 1 GPU, штатные частоты / stock)

*Все значения в таблице ниже сняты на **штатных частотах (stock) и штатном Power Limit** в пересчёте на **1 видеокарту**. Единицы: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

> 💡 **Даунвольт и настройка частот:** майнер поддерживает `--cclk`, `--mclk`, `--coff`, `--pl` из коробки. На **Pearl V3** фиксация памяти (`--mclk 810`) + даунвольт ядра снижают потребление на **30–50%** и поднимают КПД до **`1.22–1.59 TH/W`**. На **Pearl V4** память следует оставлять в стоке (даунвольт только ядра). Подобрать точку под вашу розетку → **[Калькулятор](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU | Архитектура | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`440.8–443+`** *(475 W: `425.7`)* | `475 W` · **`0.896`** *(eco **`1.351`**)* | **`406.2 TH/s`** *(v0.2.4)* | `487 W` · **`0.834 TH/W`** |
| **H100 SXM** | Hopper | **`430.3`** | `555 W` · `0.776` | **`454.3`** | `350 W` · **`1.297`** |
| **RTX PRO 5000 Blackwell** *(615+)* | Blackwell | **`263.6`** | `289 W` · `0.911` | **`2.16`** *(тест)* | — |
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

## Быстрый старт

Скачайте архив из [Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) (также доступно зеркало на [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)).

### Windows x64 (`danusha_pearl_miner-0.2.9-win-x64.zip`)
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u ВАШ_КОШЕЛЕК -w rig1
```

### HiveOS (1-click Custom Miner)
В Flight Sheet выберите **Custom** → **Setup Miner Config** и вставьте **Installation URL**:
```text
https://github.com/danusha2345/danusha-pearl-miner/releases/download/v0.2.9/danusha_pearl_miner-0.2.9-hiveos.tar.gz
```
*(Зеркало GitLab: `https://gitlab.com/api/v4/projects/pipecpriam%2Fdanusha-pearl-miner/packages/generic/danusha-pearl-miner/0.2.9/danusha_pearl_miner-0.2.9-hiveos.tar.gz`)*
- **Miner name**: `danusha_pearl_miner` · **Wallet & worker template**: `%WAL%.%WORKER_NAME%` · **Extra config** *(опционально)*: `--preset eco --fan-eco`

### Linux x64 (Ubuntu 22.04+ / Debian / HiveOS / WSL2, `GLIBC <= 2.34`)
```bash
tar -xzf danusha_pearl_miner-0.2.9-linux-x64.tar.gz
cd danusha-pearl-miner-linux-x64
./danusha-pearl-miner -o ssl://stratum-ru.suprnova.cc:3374 -u ВАШ_КОШЕЛЕК -w rig1
```

### Проверенные пулы Pearl (доступны из РФ без VPN)
- **HeroMiners**: `ssl://fi.pearl.herominers.com:1200` · `stratum+tcp://ru.pearl.herominers.com:1200`
- **Suprnova**: `ssl://stratum-ru.suprnova.cc:3374` · `ssl://prl.suprnova.cc:3374` · V4 Testnet: `stratum+tcp://prl-test.suprnova.cc:3390`
- **Kryptex**: `ssl://prl-ru.kryptex.network:8048` · `stratum+tcp://prl.kryptex.network:7048`
- **LuckyPool**: `stratum+tcp://pearl-eu1.luckypool.io:3360` · обходной маршрут: `stratum+tcp://pearl-eu1.lproute.com:3360`
- **K1Pool**: `stratum+tcp://eu.pearl.k1pool.com:3360`
*(При блокировке пула провайдером майнер выведет `[danusha][NET-DIAG]`; используйте `--proxy socks5://USER:PASS@HOST:PORT` или несколько `-o` + `--pool-auto-ping`.)*

Для запуска бенчмарка/проверки на **AMD Radeon RX (Linux ROCm)**:
```bash
./danusha-pearl-miner --backend hip --hip-selftest
./danusha-pearl-miner --backend hip --hip-bench
```

## Полезные флаги

- `--algo auto|v3|v4` — режим алгоритма (по умолчанию `auto`).
- `--backend auto|cuda|hip|xmx` — выбор GPU-бэкенда на Linux (по умолчанию `auto`).
- `-d 0,1` — выбор конкретных GPU.
- `--preset quiet|eco|balanced|max|safe-12v` — готовые профили частот и андервольта под вашу карту (`safe-12v` / `safe` добавляет безопасные анти-спайк PL-лимиты для `12VHPWR`/`12V-2x6`, поддерживает списки через запятую).
- `--find-undervolt` / `--uv-margin 30` — автоподбор андервольта со сводкой `Stock vs Tuned` и безопасным запасом стабильности 24/7 (`-30 MHz` по умолчанию).
- `--save-profile rig.json` / `--profile rig.json` — сохранение и загрузка по-карточного профиля в JSON (флаги CLI переопределяют профиль).
- `--cclk MHz` / `--mclk MHz` / `--coff MHz` / `--moff MHz` / `--pl W` — настройка частот, смещения ядра/памяти и лимита мощности (через запятую по картам, напр. `--coff 300,255`).
- `--lock-mclk MHz` / `--force-low-mclk` — принудительная фиксация памяти (`nvidia-smi -lmc`) или снятие защиты `< 1500 MHz` в V4; при скачке `--mclk 810` в `5001 MHz` срабатывает авто-ограничение `[405, 810]`.
- `--xbar-ratio R` (`--fabric-clock-ratio`, `0.45..1.00`) / `--fabric-min-mv mV` / `--nvrm-probe` — управление делителем шины XBAR и нижним порогом MSVDD на Windows (`D3DKMTEscape`) и Linux (`/dev/nvidiactl`, требуется `--cclk`; пример на RTX 3090: `--xbar-ratio 0.6` снижает MSVDD с `937` до `750 mV`).
- `--power-save 0..3` — режимы энергосбережения ядра V3 (поддерживает списки через запятую по картам, напр. `--power-save 2,1,2`).
- `--eff-tune [PCT]` / `--retune` / `--kwh-price USD` / `--coin-rev USD` — 4-этапный онлайн-автотюнер эффективности (`MCLK -> --power-save -> Vcore/NVRM -> --coff`, макс. просадка `PCT%`, по умолчанию `3.0%`) с кэшем профилей по GPU UUID (`danusha_eff_tuned_profile.json`, `--retune` переподбирает) и оптимизацией чистого профита `$/день` с учётом розетки.
- `--alert-webhook URL` / `--alert-drop-pct PCT` (`20`) / `--alert-temp C` (`85`) / `--alert-cooldown S` (`300`) — неблокирующие уведомления о перегреве, просадке хэшрейта, перезапуске GPU и failover пула в Discord / Telegram Bot API / generic JSON webhook.
- `--pool-auto-ping` / `--proxy socks5://...` — автоматический замер TCP-пинга до пулов `-o` и обход блокировок через SOCKS5.
- `--gpu-test [quick|full]` / `--mem-test [quick|full]` — встроенный тест стабильности GPU (Compute SDC + Vdroop) и видеопамяти (4 паттерна + детектор GDDR6X/7 EDC-реплеев + NVML `RemappedRows`; коды возврата `0=PASS`, `2=WARN`, `1=FAIL`).
- `--reset-gpus` — мгновенный сброс всех настроек GPU (частоты, офсеты, PL, кулеры, VF-кривая и NVRM XBAR) в сток и выход.
- `--vf-lock-mv mV` / `--vcore-target mV` (`--override-voltage-cap` для `575..699 mV`) — поточечная фиксация VF-кривой через NVAPI на Windows (без Afterburner).
- `--fan-eco` / `--target-temp 52` / `--fan 70,65` / `--fan-min` / `--fan-max` — управление кулерами (NVIDIA + AMD Linux, авто-возврат при выходе).
- `--deep-eco` / `--pcie-gen 2` — снижение PCIe-линка и отключение неиспользуемых HDA/USB контроллеров (Linux root).
- `--amd-vo -80` / `--amd-sclk MHz` / `--amd-soc-floor` — нативный sysfs-тюнинг AMD RDNA3/RDNA4 на Linux.
- `--watchdog` / `--watchdog-timeout 45` — по-карточный watchdog (сбрасывает разгон только на зависшей карте).
- `--update` — безопасное автообновление с проверкой SHA-256.
- `--yield-gpu` — автоматическая пауза майнинга при запуске игр / 3D / LLM.
- `--max-temp 80` — температурная защита.
- `--api-port 4067` / `--oc-live` (`--api-control`) — веб-дашборд, Live OC и `--eff-tune` из браузера (`http://127.0.0.1:4067`).
