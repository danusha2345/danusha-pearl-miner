# Danusha Pearl Miner (Windows x64 + Linux x64)

🇷🇺 **Русский** | [🇬🇧 English](README_EN.md) | [🇨🇳 中文](README_ZH.md)

**0.1.0-test.23** — кроссплатформенный майнер **Pearl V3 + форк Pearl V4 (FP8 E4M3 / PIP-3)** с **Dual-CUDA на ОБЕИХ ОС** (Windows `13.5/12.8`, Linux `13.3/12.8`, `GLIBC <= 2.35`): **новый `ptxas -O1` Blackwell-вариант (`variant=4`, до +38% на `sm_120`, `0/0` spill на `sm_120`/`sm_107`/`sm_100`/`sm_89`)**, **L2-свиззл CTA**, **аппаратный `__funnelshift` в BLAKE3 + `LDG.128` в сканере**, **живой Dual-GPU V4 на 2× RTX 3090: `1,346.2 GMAC/s` (`1.346 TMAC/s`) `mining_wall` (`32/32` `verify_plain_proof` PASS!)**, **Dual-GPU Pearl V3: `298.5 TH/s` (`139/139` шар)**, **Web UI (`:4067`)**, **`--tune` (5 вариантов)**, **`--yield-gpu`** и **11/11 пулов Pearl**. Нужны живые замеры с RTX 40xx / RTX 50xx (Blackwell), Linux-ригов и HiveOS.

Скачайте архив для своей ОС (`Windows x64 .zip` или `Linux x64 .tar.gz`) и файл контрольных сумм `SHA256SUMS`. [Релиз на GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases/tag/0.1.0-test.23) · [Релиз на GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases/0.1.0-test.23)

Перед распаковкой проверьте контрольную сумму архива:

- **Windows**: `certutil -hashfile danusha-pearl-miner-windows-x64-test.23.zip SHA256` → `efd3b989b407d0607cca320782f492d3dc2a9fcafe43827f79c90288b465a5bf`
- **Linux**: `sha256sum danusha-pearl-miner-linux-x64-test.23.tar.gz` → `e5ca855e6884eacdf219595c455a119a4659dcd4dadaead8c489e6b8f702e9c6`

## Что нового в `0.1.0-test.23`

- **Новые оптимизации под Blackwell (`sm_120`/`sm_100`), Vera Rubin (`sm_107`), Ada (`sm_89`) и Ampere (`sm_86`)**:
  - **5-й вариант автотюнера `--tune`: `v4_fp8_mma_128x128_k64_fused_o1`** (собран с `-Xptxas -O1`, который на Blackwell избегает деградации планировщика `ptxas -O3`) — подтверждён статический SASS **`LDL=0 / STL=0`** на `sm_120`, `sm_107`, `sm_100` и `sm_89`!
  - **Column-major L2 CTA-свиззл** (8-колоночные полосы держат матрицы `A'`/`B'` горячими в 64–96 МБ L2-кэше Blackwell).
  - **Аппаратный `__funnelshift_r`/`__funnelshift_l` (`SHF`) в BLAKE3** + **128-бит векторные чтения `LDG.128` (`uint4`)** в `v4_scan_tiles_blake3`.
- **Живой A/B-замер на `2× RTX 3090` (`win-epyc`, `1024×1024×1024`, 20 батчей, `CUDA 13.5`)**:
  - **1× RTX 3090**: `mining_wall` вырос с `680.36` до **`686.62 GMAC/s`** (`avg_gpu_graph = 728.99 GMAC/s`), `verify_plain_proof = 16/16 PASS`.
  - **2× RTX 3090 (`-d 0,1`)**: **`1,346.18 GMAC/s` (`1.3462 TMAC/s`)** реального `mining_wall`, **`32/32` `verify_plain_proof` PASS (0 откл.)**!
- **Быстрый старт на Linux (`GLIBC <= 2.35`, Dual-CUDA `13.3/12.8`)**:
  ```bash
  tar -xzf danusha-pearl-miner-linux-x64-test.23.tar.gz
  cd danusha-pearl-miner-linux-x64
  ./danusha-pearl-miner --algo auto --pool ssl://stratum-ru.suprnova.cc:3374 --pool ssl://prl.kryptex.network:8048 --wallet YOUR_PRL_ADDRESS --worker rig01 -d all --api-port 4067 --api-control --max-temp 80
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

Просим всех владельцев **RTX 50xx (Blackwell)**, **RTX 40xx (Ada)**, **RTX 30xx**, **Linux-ригов (Ubuntu / Debian / HiveOS)** и систем со **слабыми CPU** (Celeron / Pentium / Athlon) протестировать **`0.1.0-test.23`** и оставить отчёт в **[GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues/new)** (или [GitLab Issues](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/issues)) — это поможет дожать производительность и энергоэффективность под каждую линейку карт.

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
- Версия майнера: 0.1.0-test.23
- Настройки разгона/андервольта: --cclk / --mclk / --coff / --pl (или сток)
- Pearl V3 (пул, сложность, длительность): хэшрейт (TH/s), мощность (Вт), температура (°C), шары A/S/R
- Pearl V4 (`--algo v4` / `start-v4-test.bat`): вывод строки SUMMARY (GMAC/s, avg_cpu_prep, verify_plain_proof)
- Загрузка CPU (%) и комментарии / ошибки (если были)
```

Перед публикацией удалите адрес кошелька и пароли из логов.

Комиссия разработчика — 1%.








