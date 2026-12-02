# Практическое задание №4 — мониторинг ML-модели

Задание состоит из шести этапов: загрузить `credit-g`; обучить модель; сымитировать drift с изменением `age` на +5 лет и распределения целевых классов; обнаружить drift через Evidently; посчитать fairness по `sex`; экспортировать F1 в Prometheus и настроить alert.

## Как воспроизвести

```bash
poetry install --with dev --all-extras
poetry run python scripts/practical_assignment.py --hold-seconds 60
```

## Ожидаемые артефакты

- `reports/practical_assignment/assignment_summary.json`
- `reports/practical_assignment/evidently_data_drift.html`
- `reports/practical_assignment/evidently_data_drift.json`
- `reports/practical_assignment/fairness_report.json`
- `reports/practical_assignment/execution_manifest.json`

Скриншоты фактического запуска перечислены в `docs/screenshots/README.md`.
