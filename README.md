# ML Model Monitoring — практическое задание №4

Отдельный репозиторий с реализацией учебного контура мониторинга ML-модели на датасете **OpenML `credit-g`**.

## Что реализовано

1. Загрузка и кэширование `credit-g` из OpenML.
2. Обучение CatBoost (если установлен) с резервным sklearn RandomForest pipeline.
3. Контролируемая симуляция covariate drift (`age + 5`) и label shift.
4. Отчёт Evidently в HTML и JSON.
5. Fairness-метрики по группам `sex` (Demographic Parity, Disparate Impact, Equalized Odds).
6. Экспорт F1, drift, label shift и fairness в Prometheus; правила alerting находятся в `monitoring/`.

## Требования

- Python 3.11 или 3.12
- Poetry
- Docker (необязательно для локального запуска; нужен CI job для проверки Prometheus через `promtool`)

## Установка и запуск

```bash
poetry install --with dev --all-extras
poetry run python scripts/practical_assignment.py --hold-seconds 60
```

При первом запуске датасет скачивается из OpenML и кэшируется в `data/raw/credit_g_openml.csv`. Отчёты формируются в `reports/practical_assignment/`.

Для длительной работы exporter:

```bash
poetry run python scripts/practical_assignment.py --metrics-port 8001 --serve-forever
```

Метрики доступны по адресу `http://127.0.0.1:8001/metrics`.

## Проверки качества

```bash
poetry run ruff check .
poetry run ruff format --check .
poetry run mypy src
poetry run pytest
```

GitHub Actions запускает те же проверки, а также проверяет конфигурацию и alert rules Prometheus.

## Результаты контрольного запуска

По предоставленному логу запуска: 1 000 строк; CatBoost; F1 = 0.5926; ROC-AUC = 0.8097; средний возраст изменён с 35.55 до 40.55; доля `bad` — с 0.30 до 0.45; Evidently сообщил `dataset_drift = True`; Disparate Impact = 0.7295. Значения являются результатами одного учебного запуска, а не гарантированными метриками для любого окружения.

## Структура

- `src/churn_ml/` — функции мониторинга и пакет проекта.
- `scripts/practical_assignment.py` — end-to-end сценарий задания.
- `monitoring/` — конфигурация Prometheus и alert rules.
- `tests/` — unit/integration tests.
- `reports/practical_assignment/` — выходные отчёты (создаются при запуске).
- `.github/workflows/ci.yml` — CI quality gates.

## Скриншоты для сдачи

См. `docs/screenshots/README.md`: в этой копии намеренно нет вымышленных скриншотов. Добавьте фактические снимки терминала, GitHub Actions, Evidently и Prometheus после запуска в своём окружении.

## Ограничения интерпретации

Fairness-анализ — учебная диагностика. Использование чувствительных атрибутов в реальном продукте требует отдельного правового, этического и продуктового обоснования.
