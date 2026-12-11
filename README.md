# Danusha Pearl Miner (Windows x64 + Linux x64)

**0.1.0-test.18** — кроссплатформенный майнер **Pearl V3 + форк Pearl V4 (FP8 E4M3 / PIP-3)** с **полным паритетом Windows x64 и Linux x64 (Ubuntu 22.04/24.04+, Debian 12/13, Fedora, Arch, Mint, Pop!_OS, HiveOS 22.04+, WSL2)**: **новое 2×-reuse ядро `v4_fp8_mma_128x128_k64_fused` (`0/0` spill на `sm_120`, `sm_107`, `sm_100`, `sm_103`, `sm_89`)**, **автотюнер `--tune` / `--retune` с дисковым кэшем `danusha_tune.json`**, **встроенный Web UI + HTTP JSON API (`--api-port 4067` + `--api-control`)**, **Multi-GPU Stratum V3/V4**, **Pool Failover**, **`--yield-gpu`**, **термозащита `--max-temp` + GPU Watchdog (`--watchdog`)**, **динамические параметры PIP-3 (`m/n/k/target`)**, **совместимость с 11/11 активных пулов Pearl**, **CUDA Graphs** и **автовыбор CUDA (`13.5` / `12.8`)**. Аппаратные испытания базовой ветки проведены на GeForce RTX 3090 под Windows и Linux. Нужны живые замеры с RTX 40xx / RTX 50xx (Blackwell), Linux-ригов и HiveOS.

Скачайте архив для своей ОС (`Windows x64 .zip` или `Linux x64 .tar.gz`) и файл контрольных сумм `SHA256SUMS`. [Релиз на GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases/tag/0.1.0-test.18) · [Релиз на GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

Перед распаковкой проверьте контрольную сумму архива:

- **Windows**: `certutil -hashfile danusha-pearl-miner-windows-x64-test.18.zip SHA256` → `dccd7f945c70aeb4fca4460640f2da40c03de2e0adee12606b1fc25012925347`
- **Linux**: `sha256sum danusha-pearl-miner-linux-x64-test.18.tar.gz` → `2d80d92277c142847df17c648b932c8672793666272e644f4eb9dd43eb69e8dd`

## Что нового в `0.1.0-test.18`

- **Новое флагманское FP8-ядро `v4_fp8_mma_128x128_k64_fused` (`0/0` spill на ВСЕХ архитектурах)**:
  - Вдвое снижен трафик чтения матриц `A` и `B` из VRAM (оптимально для **RTX 5090 / RTX PRO Blackwell / B200 / B300 / Vera Rubin**), `0 байт` записи `dout` в VRAM (BLAKE3-сканер встроен в SMEM).
  - Статический SASS-аудит подтвердил **`LDL=0 / STL=0`** сразу на **`sm_120`, `sm_107`, `sm_100`, `sm_103` и `sm_89`**.
- **Умный автотюнер `--tune` / `--retune` с кэшированием на диск (`danusha_tune.json`)**:
  - Автоматически прогоняет 4 нативных FP8-варианта (`128x64_k64_fused`, `64x64_k32+scan`, `128x64_k64+scan`, `128x128_k64_fused`), сохраняет победителя в `danusha_tune.json` по `(CC, DLL, M×N×K)` и при перезапуске рига загружает его мгновенно (0 мс).
- **Полный паритет Windows x64 и Linux x64 + встроенный Web UI**:
  - **Встроенный Web-дашборд** на `http://127.0.0.1:4067/` (при `--api-port 4067`): live-таблица карт, хэшрейт, ватты, температуры, кулеры, шары и кнопки `Pause / Resume` (`--api-control`).
  - **Multi-GPU Stratum V4**, **Pool Failover** (несколько `--pool`), фоновый **`--yield-gpu`**, термозащита **`--max-temp <C>`** (автопауза с гистерезисом 5°C) и **GPU Watchdog (`--watchdog 90`)** теперь работают **и на Windows, и на Linux**.
- **Динамический PIP-3 Stratum V4 + совместимость с 11/11 пулов Pearl**:
  - Поддержка динамических `m`, `n`, `k` и пулового `target` из `mining.notify`, двустороннее переключение `V3 ↔ V4`.
  - Проверен живой Stratum-handshake на 11 пулах: **Suprnova, Kryptex, 2Miners, HeroMiners, AlphaPool, BaikalMine, JetSkiPool (`required_cert_version`), K1Pool, F2Pool (авто-`mining.subscribe`), unMineable (`--tls-insecure`), GrandPool (`--agent`)**.
- **Быстрый старт на Linux (`GLIBC <= 2.35`, 3.3 МБ)**:
  ```bash
  tar -xzf danusha-pearl-miner-linux-x64-test.18.tar.gz
  cd danusha-pearl-miner-linux-x64
  ./danusha-pearl-miner --algo auto --pool ssl://stratum-ru.suprnova.cc:3374 --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all --api-port 4067 --api-control --max-temp 80
  # Тест форка Pearl V4 (FP8) с автотюнером:
  ./start-v4-test.sh
  ```

## Совместимость с видеокартами NVIDIA (`compact-ready2`)

- **RTX 30-я серия / Ampere SM86** (`RTX 3050–3090 Ti`, `A2000–A6000`, `A40`): нативное ручное SM86 SASS-ядро (`u2_j57`, автовыбор `bx64`/`bx16`).
- **RTX 50-я серия / Blackwell SM120** (`RTX 5060`, `RTX 5070`, `RTX 5070 Ti`, `RTX 5080`, `RTX 5090`): нативный `sm_120` cubin + автоподбор `grid_x` по SM.
- **RTX 40-я серия / Ada SM89** (`RTX 4060–4090`, `L4`, `L40S`): нативный `sm_89` cubin (`16 B` stack) + автоподбор `grid_x`.
- **Серверные GPU**: `A100/A30 (SM80)`, `H100/H200 (SM90)`, `B100/B200 (SM100)` + `compute_120` PTX для новых архитектур.
- **Требования**: Compute Capability `>= 8.0`, драйвер NVIDIA с поддержкой CUDA 12.8 (рекомендуется R570+ для RTX 50xx), `~100 МБ` VRAM. Карты `RTX 20xx (SM75)` и старше не поддерживают `m16n8k32` и 99 КБ SMEM.

## Быстрый старт

Установите драйвер NVIDIA, распакуйте ZIP в отдельную папку и откройте в ней командную строку Windows. Замените `YOUR_PRL_ADDRESS` своим публичным адресом кошелька Pearl, а `rig01` — именем воркера.

**Kryptex**

```bat
danusha_pearl_miner.exe --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d 0
```

**Suprnova RU с фиксированной сложностью 16777216**

```bat
danusha_pearl_miner.exe --pool ssl://stratum-ru.suprnova.cc:3374 --wallet YOUR_PRL_ADDRESS --worker rig01 -d 0 --pass d=16777216 --difficulty 16777216
```

В примерах `-d 0` выбирает первую карту. Список карт покажет `danusha_pearl_miner.exe --list-devices`. Для двух карт укажите `-d 0,1`, для всех NVIDIA — `-d all`.

Для запуска двойным щелчком откройте `start-pool.bat` из архива в Блокноте. В строке `set "WALLET="` добавьте свой адрес после знака `=` внутри кавычек. Имя воркера задаёт `WORKER`, номера карт — `DEVICES`. Сохраните файл и запустите его. Готовый BAT настроен на Suprnova RU.

## Панель майнера

Строки GPU остаются на месте. При обновлении меняются только ячейки с новыми показаниями. В колонке «Шары A/S/R» зелёное число показывает принятые шары, жёлтое — устаревшие по ответу пула, красное — прочие отклонённые. Нули остаются нейтральными.

«Пул TH/s» показывает скорость по принятым шарам. Рядом с адресом пула видно среднюю работу на шару при текущей сложности. «Соед.» показывает время открытия соединения, а «ACK» — время от отправки шары до ответа пула, включая её обработку. Для поддерживаемых пулов панель также показывает доступные сведения о начислениях.

![Панель Danusha Pearl Miner для Windows](assets/panel.png)

Чтобы сверить результат, найдите своего воркера на сайте пула. Для остановки нажмите Ctrl+C. Список параметров покажет `danusha_pearl_miner.exe --help`. В ZIP есть руководства `RIG.md` и `GPU-PROFILES.md`.

## Контрольный замер на RTX 3090 (`0.1.0-test.5`)

Замеры проведены на одной GeForce RTX 3090 в профиле `compact-ready2` (`1800/810 МГц, offset +150 МГц, PL 305 Вт`, аппаратный счётчик энергии NVML):

| Пул / Стенд | Хэшрейт (Wall) | Скорость ядра | Средняя мощность GPU | Принято / отклонено |
|---|---:|---:|---:|---:|
| Suprnova RU (`d=256M`, 60 с, `test.5`) | **148.5–148.9 TH/s** | **150.13 TH/s** (112.6 ms) | **288.1 Вт** (`-5.1 Вт` к `test.4`) | 100% принято / 0 откл. |
| 2Miners SSL (60 с) | **148.72 TH/s** | **150.27 TH/s** (112.5 ms) | 284.1 Вт | 0 отклонённых |
| Чистое ядро (`1800/+150`, ABAB NVML) | **149.18 TH/s** | **150.27 TH/s** (112.5 ms) | **286.4 Вт** (`-5.5 Вт` к `test.4`) | 100% SHA-256 |
| Фикс. `1650/810` сток V/F | **136.83 TH/s** | **137.93 TH/s** (99.5% пика) | 266.3 Вт (0.513 TH/W) | 100% SHA-256 |

### Рекомендуемые пресеты разгона/андервольта для RTX 3090 (`mem = 810 МГц`, все прошли SHA-256 Gate)

| Режим | Ядро / Офсет / PL | Хэшрейт (ядро) | Мощность (NVML) | Эффективность | Температура |
|---|---|---:|---:|---:|---:|
| **Эко (макс. TH/W)** | `1575 МГц / +210 / 280 Вт` | **130.57 TH/s** | **183.1 Вт** | **0.7130 TH/W** | 52°C |
| **Баланс** | `1725 МГц / +210 / 305 Вт` | **142.90 TH/s** | **234.9 Вт** | **0.6083 TH/W** | 56°C |
| **Оптимум 24/7** | `1800 МГц / +210 / 305 Вт` | **148.94 TH/s** | **260.7 Вт** | **0.5712 TH/W** | 57°C |
| **Макс. скорость** | `1860 МГц / +180 / 320 Вт` | **154.44 TH/s** | **301.6 Вт** | **0.5120 TH/W** | 59°C |

## Нужны тесты! Присылайте отчёты в Issues

Просим всех владельцев **RTX 50xx (Blackwell)**, **RTX 40xx (Ada)**, **RTX 30xx**, **Linux-ригов (Ubuntu / Debian / HiveOS)** и систем со **слабыми CPU** (Celeron / Pentium / Athlon) протестировать **`0.1.0-test.18`** и оставить отчёт в **[GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues/new)** (или [GitLab Issues](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/issues)) — это поможет дожать производительность и энергоэффективность под каждую линейку карт.

Что желательно прогнать:
1. **Pearl V3 на пуле** (`danusha_pearl_miner.exe --pool ...`) — 5–10 минут, чтобы увидеть стабильный хэшрейт, шары и потребление.
2. **Тест форка Pearl V4 (FP8) с автотюнером** — двойной клик по `start-v4-test.bat` или в консоли:
   ```bat
   danusha_pearl_miner.exe --algo v4 --tune --v4-m 1024 --v4-n 1024 --v4-batches 5
   ```

### Шаблон отчёта для Issues (можно просто скопировать и заполнить)

```text
- GPU (модель и количество): например, 1x RTX 5090 / 2x RTX 4090 / 4x RTX 5070 Ti
- CPU и ОЗУ: например, Intel Celeron G6900 / Ryzen 5 5600, 16 ГБ
- ОС и драйвер NVIDIA: например, Windows 11, 572.xx
- Версия майнера: 0.1.0-test.18
- Настройки разгона/андервольта: --cclk / --mclk / --coff / --pl (или сток)
- Pearl V3 (пул, сложность, длительность): хэшрейт (TH/s), мощность (Вт), температура (°C), шары A/S/R
- Pearl V4 (`--algo v4` / `start-v4-test.bat`): вывод строки SUMMARY (GMAC/s, avg_cpu_prep, verify_plain_proof)
- Загрузка CPU (%) и комментарии / ошибки (если были)
```

Перед публикацией удалите адрес кошелька и пароли из логов.

Комиссия разработчика — 1%.








