![danusha Pearl Miner](https://danusha2345.github.io/danusha-pearl-miner/banner.jpg)

# danusha Pearl Miner 0.2.10

**Русский** · [English](README_EN.md) · [中文](README_ZH.md)

Майнер Pearl (PRL) для V3 и V4 FP8. Windows и Linux x64, HiveOS. Комиссия разработчика 1%.

**Скачать** · [GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

## Запуск

Распакуйте архив целиком. Замените `POOL_URL` на адрес пула с протоколом и портом, `WALLET` на адрес кошелька PRL. Первая команда для Windows, вторая для Linux.

```powershell
.\danusha_pearl_miner.exe -o POOL_URL -u WALLET -w rig01
```

```bash
./danusha-pearl-miner -o POOL_URL -u WALLET -w rig01
```

В HiveOS выберите **Custom**, укажите имя `danusha_pearl_miner` и прямую ссылку на архив `*-hiveos.tar.gz` из релиза. Шаблон кошелька `%WAL%.%WORKER_NAME%`.

## Настройки и результаты

- `--algo auto` выбирает версию по заданию пула. Для ручного выбора укажите `--algo v3` или `--algo v4`.
- `--preset perf-watt` задаёт 1800 МГц по ядру на настольной RTX 5090. Память и лимит мощности остаются без изменений.
- Для ручной настройки используйте `--cclk`, `--mclk`, `--pl`. Для андервольта есть `--find-undervolt`.

На RTX 5090 при ядре 1650 МГц снижение частоты памяти с 13 801 до 810 МГц в V3 сократило потребление с 238 до 226 Вт при 275 TH/s. В тесте V4 FP8 на 7001 МГц памяти КПД вырос на 3,8–4,2%. Замеры локальные, без пула.

[Руководство по настройке](TUNING_GUIDE.md) · [Калькулятор](https://danusha2345.github.io/danusha-pearl-miner/)
