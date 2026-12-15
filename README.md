<p align="center">
  <img src="docs/banner.jpg" alt="danusha Pearl GPU Miner" width="100%" />
</p>

<p align="center">
  <b>Русский</b> | <a href="README_EN.md">English</a> | <a href="README_ZH.md">中文</a>
</p>

# danusha Pearl Miner

Высокопроизводительный GPU-майнер для **Pearl (PRL)** с поддержкой **Pearl V3** и **Pearl V4 (FP8 / PIP-3)** для **Windows x64** и **Linux x64** (NVIDIA CUDA + AMD ROCm/HIP + Intel Arc XMX `[experimental]`).

> ⚠️ **Нужны тестеры!** Релиз активно развивается — будем рады вашим отчётам в [Issues](https://github.com/danusha2345/danusha-pearl-miner/issues) с моделью GPU, ОС/драйвером, хэшрейтом и потреблением.

## Основные возможности

- **Pearl V3 + V4 (FP8 / PIP-3)** с автоматическим определением версии алгоритма пулом (`v0.2.3`: фикс поколений заданий V3 после переподключения и корреляция по `req_id`, блокирующий `pause` ACK при термопаузе/yield в V4, снятие лимита верификации hit-тайлов V4 + счётчики, строгая валидация и дедупликация `-d` в CUDA/HIP/XMX, 1% dev-fee V4 по времени, честный `NO_DATA` в бенчмарке и `--gpu-test`, атомарный кэш `--eff-tune`, fail-closed откат `--update` и ещё 11 исправлений стабильности; сохранены фиксы `v0.2.2` для Linux RMControl `535–620+`, `GLIBC 2.34` и HiveOS).
- **NVIDIA Blackwell / Hopper / Ada / Ampere** (RTX 50xx, PRO 5000/6000, H100, L40S, RTX 40xx, RTX 30xx) — автоматический выбор оптимального CUDA-бэкенда и резервный универсальный PTX при сбоях драйвера.
- **AMD Radeon RX (Linux ROCm 7+)** — поддержка RDNA4 (RX 9070 XT / 9060 XT) и RDNA3 (RX 7900 XTX / XT / 7800 XT) для V3 и V4 (бит-точный `Device::B200` `window32_opt`, `0` register spills) + встроенный sysfs-тюнинг (`--amd-vo`, `--amd-sclk`, `--amd-soc-floor`).
- **Intel Arc XMX (Linux oneAPI `[experimental]`)** — нативные XMX DPAS-ядра для Alchemist (A770/A750) и Battlemage (B580/B570) с бит-точным V4 + sysfs (`--pl`, `--cclk`).
- **Умная диагностика сети и блокировок пулов (`[danusha][NET-DIAG]`)** — автоматически определяет DNS-заглушки (`127.0.0.1` / `0.0.0.0`), DPI/ТСПУ-сбросы TLS и блокировки IP/портов провайдером, выводит баннер в Web UI и подсказывает RU-зеркала / `--proxy socks5://...` / `--pool-auto-ping`.
- Минимальная нагрузка на CPU (Blocking Sync экономит `50–100 Вт` на ригах), встроенный разгон/даунвольт (`--preset quiet|eco|balanced|max|safe-12v`, `--cclk`, `--mclk`, `--coff`, `--moff`, `--pl`, Windows `--vf-lock-mv`), авто-включение Linux `persistence mode` при блокировке частот, управление кулерами (`--fan-eco`, `--fan`, `--target-temp`), Linux `--deep-eco` / `--pcie-gen`, по-карточный + Stratum Watchdog (`90с` тихий пул / `15с` зависшая шара), умный failover/failback пулов, webhook-алерты (`--alert-webhook` Discord/Telegram/JSON), `--update` (SHA-256), `--yield-gpu`, веб-панель и HTTP JSON API.
- 📊 **[Интерактивный калькулятор мощности, эффективности и профита (V3 & V4)](https://danusha2345.github.io/danusha-pearl-miner/)** — 17 реально замеренных видеокарт, тарифы СПб/Москвы/коммерческие/двухтарифные + ручной ввод.
- 📘 **[Подробное руководство по настройке (Авто и Ручной тюнинг)](TUNING_GUIDE.md)** — пресеты, безопасный `--find-undervolt`, профили `--profile`, смешанные мульти-GPU риги, HiveOS и FAQ.
- Комиссия разработчика: **1%**.

## Реальные замеры (на 1 GPU, штатные частоты / stock)

*Все значения в таблице ниже сняты на **штатных частотах (stock) и штатном Power Limit** в пересчёте на **1 видеокарту**. Единицы: **V3** — `TH/s` (`TH/J = TH/s ÷ W`), **V4 (FP8)** — `TMAC/s` (`TMAC/J = TMAC/s ÷ W`).*

> 💡 **Даунвольт и настройка частот:** майнер поддерживает `--cclk`, `--mclk`, `--coff`, `--pl` из коробки. На **Pearl V3** фиксация памяти (`--mclk 810`) + даунвольт ядра снижают потребление на **30–50%** и поднимают КПД до **`1.22–1.59 TH/W`**. На **Pearl V4** память следует оставлять в стоке (даунвольт только ядра). Подобрать точку под вашу розетку → **[Калькулятор](https://danusha2345.github.io/danusha-pearl-miner/)**.

| GPU | Архитектура | V3 (`TH/s`) | V3 (`W` / `TH/J`) | V4 (`TMAC/s`) | V4 (`W` / `TMAC/J`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **RTX PRO 6000 Blackwell Max-Q** | Blackwell | `349.3` | `286 W` · **`1.221`** | **`224.1`** | `300 W` · **`0.747`** |
| **RTX 5090** | Blackwell | **`442.2`** *(OC `453.7`)* | `455 W` · `0.973` *(eco **`1.351`**)* | **`203.5`** | `495 W` · `0.411` |
| **H100 SXM** | Hopper | **`430.3`** | `555 W` · `0.776` | **`454.3`** | `350 W` · **`1.297`** |
| **RTX PRO 5000 Blackwell** *(615+)* | Blackwell | **`263.6`** | `289 W` · `0.911` | **`2.16`** *(тест)* | — |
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

## Быстрый старт

Скачайте архив из [Releases](https://github.com/danusha2345/danusha-pearl-miner/releases) (также доступно зеркало на [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)).

### Windows x64
```bat
danusha_pearl_miner.exe -o ssl://stratum-ru.suprnova.cc:3374 -u ВАШ_КОШЕЛЕК -w rig1
```

### HiveOS (1-click Custom Miner)
В Flight Sheet выберите **Custom** → **Setup Miner Config** и вставьте **Installation URL**:
```text
https://github.com/danusha2345/danusha-pearl-miner/releases/download/v0.2.3/danusha_pearl_miner-0.2.3-hiveos.tar.gz
```
*(Зеркало GitLab: `https://gitlab.com/api/v4/projects/pipecpriam%2Fdanusha-pearl-miner/packages/generic/danusha-pearl-miner/0.2.3/danusha_pearl_miner-0.2.3-hiveos.tar.gz`)*
- **Miner name**: `danusha_pearl_miner` · **Wallet & worker template**: `%WAL%.%WORKER_NAME%` · **Extra config** *(опционально)*: `--preset eco --fan-eco`

### Linux x64 (Ubuntu / Debian / HiveOS / WSL2)
```bash
tar -xzf danusha_pearl_miner-0.2.3-linux-x64.tar.gz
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
