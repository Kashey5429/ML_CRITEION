# Сравнение на шести наборах данных

21 октября 2026 года в серии `20261021_a` Python оказался быстрее на 1 000 и 10 000 строках, MADlib — на 100 000. Промежуточные размеры между 10 000 и 100 000 строками не проверялись.

[Генератор](../deploy/bench/generate_series.py) создал синтетические данные с 5 и 20 признаками. На каждом наборе использовалось одно разбиение 80/20 с начальным значением 42. Из 132 запусков исключили 12 прогревочных. Осталось 60 пар.

Серия выполнена в Docker Desktop под WSL2. Исполнителю выделили 2 ядра и 1 ГиБ памяти, PostgreSQL — 2 ядра и 2 ГиБ. BLAS работал в один поток. Использовались PostgreSQL 15.19, MADlib 2.1.0, Python 3.12.15, NumPy 2.5.4 и scikit-learn 1.9.1.

## Медианы времени и парных отношений

| Строк | Признаков | MADlib, с | scikit-learn, с | MADlib/sklearn | 95% интервал отношения | Рекомендация | RMSE обоих |
| ---: | ---: | ---: | ---: | ---: | --- | --- | ---: |
| 1 000 | 5 | 0,175 | 0,026 | 6,221 | 3,718–7,393 | scikit-learn | 0,10947 |
| 10 000 | 5 | 0,208 | 0,065 | 3,001 | 2,384–3,635 | scikit-learn | 0,09841 |
| 100 000 | 5 | 0,307 | 0,454 | 0,705 | 0,628–0,860 | MADlib | 0,09950 |
| 1 000 | 20 | 0,250 | 0,086 | 3,077 | 2,121–4,835 | scikit-learn | 0,11065 |
| 10 000 | 20 | 0,205 | 0,136 | 1,521 | 1,371–1,655 | scikit-learn | 0,09834 |
| 100 000 | 20 | 0,327 | 1,034 | 0,314 | 0,289–0,348 | MADlib | 0,09951 |

На 100 000 строках с 20 признаками Python быстрее обучил модель (0,034 против 0,213 с), но потратил 0,931 с на подготовку данных против 0,007 с у MADlib. В текущей версии Python читает обучающие строки блоками уже на этапе обучения. При повторении сравнивайте [общее время расчёта](measurement-and-recommendations.md).

## Ресурсы на 100 000 строках с 20 признаками

| Область | MADlib CPU, с | sklearn CPU, с | MADlib RAM, MiB | sklearn RAM, MiB |
| --- | ---: | ---: | ---: | ---: |
| Python-исполнитель | 0,0100 | 0,7100 | 142,62 | 256,11 |
| Контейнер PostgreSQL | 0,2561 | 0,4239 | 737,36 | 728,30 |

## Повторение серии

Запустите [стенд](development.md), выполните `yarn install --frozen-lockfile` в папке `frontend` и вернитесь в корень проекта. Сценарий использует Microsoft Edge. Для каждой новой серии задавайте уникальное имя вместо `next_series` и новые имена файлов.

```powershell
New-Item -ItemType Directory -Force artifacts | Out-Null
Get-Content deploy/bench/generate_series.py -Raw | docker compose exec -T worker python - --series next_series > artifacts/series-next.json
node frontend/scripts/run-series.mjs artifacts/series-next.json
docker compose cp artifacts/series-next-state.json worker:/tmp/series-state.json
Get-Content deploy/bench/verify_series.py -Raw | docker compose exec -T worker python - /tmp/series-state.json > artifacts/series-next-audit.json
```
