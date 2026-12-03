# Danusha Pearl Miner для Windows

**0.1.0-test.1** — тестовая версия майнера Pearl (PRL) для видеокарт NVIDIA. На одной GeForce RTX 3090 проверены работа с пулом и управление настройками карты. Нужны результаты для других моделей и ригов с несколькими GPU.

Архив для Windows публикуется в разделе Releases. [Релизы на GitHub](https://github.com/danusha2345/danusha-pearl-miner/releases) · [Релизы на GitLab](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/releases)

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

В примерах `-d 0` выбирает первую карту. Список карт покажет `danusha_pearl_miner.exe --list-devices`. Для двух карт укажите `-d 0,1`. Для запуска двойным щелчком укажите свои параметры в `start-pool.bat` из архива.

В колонке «Шары A/R» отображаются принятые и отклонённые шары. Сверьте имя воркера со статистикой на сайте пула. Остановить майнер можно сочетанием Ctrl+C. Справку по параметрам покажет `danusha_pearl_miner.exe --help`. В архиве есть руководства `RIG.md` и `GPU-PROFILES.md`.

## Результаты тестов

Присылайте результаты с моделью и числом GPU, версией драйвера и майнера, пулом, сложностью и длительностью замера. Укажите принятые и отклонённые шары, скорость по данным пула, среднюю мощность платы в ваттах и приложите обезличенную статистику. Для рига с несколькими картами укажите показатели по каждой карте. Удалите адрес кошелька и пароли из логов перед публикацией. [GitHub Issues](https://github.com/danusha2345/danusha-pearl-miner/issues) · [GitLab Issues](https://gitlab.com/pipecpriam/danusha-pearl-miner/-/issues)

Комиссия разработчика — 1%.
