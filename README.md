# Danusha Pearl Miner (Windows x64 + Linux x64)

**0.1.0-test.17** — кроссплатформенный майнер **Pearl V3 + форк Pearl V4 (FP8 E4M3)** для **Windows x64** и **Linux x64 (Ubuntu 22.04/24.04+, Debian 12/13, Fedora, Arch, Mint, Pop!_OS, HiveOS 22.04+, WSL2)** с **встроенным автотюнером `--tune`**, **фоновым режимом `--yield-gpu`**, **HTTP JSON API (`--api-port` / `--api-control`)**, **отказоустойчивостью пулов (Failover)**, **Multi-GPU Stratum V3/V4 под Linux**, **HiveOS `h-stats.sh`**, **слитым ядром `v4_fp8_mma_128x64_k64_fused` (0 байт записи `dout` в VRAM, `0/0` spill на `sm_120`, `sm_107`, `sm_89`)** под **всю линейку Blackwell (`RTX 5060–5090`, `RTX PRO Blackwell`, `B200 sm_100`, `B300 Ultra sm_103`, `DGX Spark sm_121`), Ada (`RTX 40xx sm_89`) и Vera Rubin (`sm_107`)**, **CUDA Graphs** и **автовыбором CUDA (`13.5` / `12.8`)**. Аппаратные испытания базовой ветки проведены на GeForce RTX 3090 под Windows и Linux. Нужны живые замеры с RTX 40xx / RTX 50xx (Blackwell), Linux-ригов и HiveOS.

Скачайте архив для своей ОС (`Windows x64 .zip` или `Linux x64 .tar.gz`) и файл контрольных сумм `SHA256SUMS`. [Релиз на GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases/tag/0.1.0-test.17) · [Релиз на GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

Перед распаковкой проверьте контрольную сумму архива:

- **Windows**: `certutil -hashfile danusha-pearl-miner-windows-x64-test.17.zip SHA256` → `35ecd7950c2f41b4ce13898ee78ff1e3542b667c4356fc6842d5119880f59502`
- **Linux**: `sha256sum danusha-pearl-miner-linux-x64-test.17.tar.gz` → `64ebfa15f69e07dbb140a5032a486802950269149d9319794f887a2c089f4afd`

## Что нового в `0.1.0-test.17`

- **Автотюнинг FP8-ядер Pearl V4 (`--tune`) на Windows и Linux**:
  - При старте прогоняет 3 нативных FP8-варианта (`v4_fp8_mma_128x64_k64_fused` 0-VRAM, `64x64_k32 + scan`, `128x64_k64 + scan`), измеряет реальную скорость в `GMAC/s` на конкретной видеокарте и кэширует самый быстрый вариант для сессии.
  - Снято ограничение `-maxrregcount=96` при компиляции под Blackwell / Vera Rubin: на **`sm_120` (RTX 50xx / RTX PRO)**, **`sm_107` (Vera Rubin)** и **`sm_89` (RTX 40xx)** подтверждён статический SASS **`0 LDL / 0 STL`** (нулевой спилл регистров).
- **Улучшения Linux-лаунчера и интеграции с ригами (`danusha-pearl-miner-linux-x64-test.17.tar.gz`, 3.1 МБ, `GLIBC <= 2.35`)**:
  - **Multi-GPU Stratum V3/V4 (`-d 0,1` / `-d all`)**: параллельные потоки на каждую GPU в одном процессе.
  - **Отказоустойчивость пулов (Pool Failover)**: можно указать несколько `--pool` — при обрыве основного пула майнер автоматически переключается на резервный.
  - **HTTP JSON API (`--api-port 4067` + `--api-control`)**: эндпоинт `/api/v1/stats` (хэшрейт, шары, температуры, кулеры, потребление, алгоритм) и `/api/v1/control` (`pause` / `resume` / `exit`).
  - **Фоновый режим `--yield-gpu`**: отслеживает другие GPU-приложения (игры, локальные LLM, рендер) и автоматически ставит майнинг на паузу за ~0.25 с, возвращаясь к работе после освобождения карты.
  - **Готовый `hiveos/h-stats.sh`**: нативная передача статистики по картам в дашборд HiveOS через HTTP JSON API.
- **Проверенная совместимость Stratum API с 11 активными пулами Pearl (Windows + Linux)**:
  - Suprnova, Kryptex, 2Miners, HeroMiners, AlphaPool, BaikalMine, JetSkiPool (`required_cert_version`), K1Pool, F2Pool (авто-`mining.subscribe`), unMineable (`--tls-insecure` для SSL `:4444`), GrandPool (`--agent`).
- **Быстрый старт на Linux (Ubuntu / Debian / HiveOS)**:
  ```bash
  tar -xzf danusha-pearl-miner-linux-x64-test.17.tar.gz
  cd danusha-pearl-miner-linux-x64
  ./danusha-pearl-miner --list-devices
  ./danusha-pearl-miner --algo auto --pool ssl://stratum-ru.suprnova.cc:3374 --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all --api-port 4067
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

Просим всех владельцев **RTX 50xx (Blackwell)**, **RTX 40xx (Ada)**, **RTX 30xx**, **Linux-ригов (Ubuntu / Debian / HiveOS)** и систем со **слабыми CPU** (Celeron / Pentium / Athlon) протестировать **`0.1.0-test.17`** и оставить отчёт в **[GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues/new)** (или [GitLab Issues](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/issues)) — это поможет дожать производительность и энергоэффективность под каждую линейку карт.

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
- Версия майнера: 0.1.0-test.17
- Настройки разгона/андервольта: --cclk / --mclk / --coff / --pl (или сток)
- Pearl V3 (пул, сложность, длительность): хэшрейт (TH/s), мощность (Вт), температура (°C), шары A/S/R
- Pearl V4 (`--algo v4` / `start-v4-test.bat`): вывод строки SUMMARY (GMAC/s, avg_cpu_prep, verify_plain_proof)
- Загрузка CPU (%) и комментарии / ошибки (если были)
```

Перед публикацией удалите адрес кошелька и пароли из логов.

Комиссия разработчика — 1%.








