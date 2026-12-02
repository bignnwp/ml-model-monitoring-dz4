# ДЗ_4 — результаты полного запуска

Эта папка предназначена для артефактов, которые создаёт команда:

```bash
poetry run python scripts/practical_assignment.py --metrics-port 8001 --hold-seconds 60
```

Ожидаемые файлы:

- `assignment_summary.json` — метрики модели и сводка сценария;
- `evidently_data_drift.html` — визуальный отчёт Evidently;
- `evidently_data_drift.json` — машиночитаемая сводка drift;
- `fairness_report.json` — fairness по `sex`;
- `execution_manifest.json` — результаты контрольных проверок.

В текущем архиве эти отчёты намеренно не подменены синтетическими заглушками: они должны быть получены фактическим запуском с OpenML и установленным Evidently. Для подтверждения Prometheus дополнительно приложите скриншоты `/targets`, `/alerts` и запросов метрик.
