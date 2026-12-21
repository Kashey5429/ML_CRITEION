# ML Criterion

Стенд сравнивает два способа построения линейной регрессии на данных PostgreSQL. Apache MADlib выполняет расчёты в базе, а Python обрабатывает данные с помощью NumPy и scikit-learn. Обе модели получают одинаковые обучающие и тестовые строки.

Для [запуска](docs/development.md) нужен Docker Compose. Откройте [интерфейс](http://localhost:8080), выберите «Попробовать пример» и запустите сравнение по [инструкции](docs/frontend.md).

## Устройство стенда

- [Компоненты и базы данных](docs/modules.md)
- [Импорт и версии данных](docs/datasets.md)
- [Порядок запусков](docs/experiments.md)
- [Реализация линейной регрессии](docs/backends.md)

## Исследование

- [Измерения и правила выбора](docs/measurement-and-recommendations.md)
- [Результаты на шести наборах данных](docs/benchmark-series-2026-10-21.md)
- [Проверка корректности](docs/validation.md)
