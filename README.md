# PC Health Monitor

Predictive maintenance for my own desktop PC. The same approach industry uses for pumps and turbines, applied to a machine I use every day.

A collector logs hardware sensors (temperatures, fan speeds, power draw, disk health) into PostgreSQL. Machine-learning models learn what "normal" looks like for the current workload and warn me early about slow cooling degradation, abnormal fan behaviour or disk wear.

> **Status:** 🚧 Week 1 of ~10: setup and sensor exploration. See the [roadmap](docs/plan.md).

## Planned architecture

```
LibreHardwareMonitor ┐
smartctl             ├─> Collector (Windows host) ─> PostgreSQL ─> ML scoring ─> anomalies
nvidia-smi / psutil  ┘                                                │
                          Grafana dashboard <─ FastAPI (/status, /anomalies) ─> Windows notification
```

The collector runs directly on Windows because containers can't read the host's hardware sensors. Everything else runs in Docker Compose.

## Planned stack

Python · pandas · scikit-learn · MLflow · PostgreSQL · SQLAlchemy/Alembic · FastAPI · Grafana · Docker Compose · pytest · ruff · GitHub Actions

## Privacy

Only hardware metrics are collected. No process names, window titles or other usage data.

## Documentation

- [Roadmap and milestones](docs/plan.md)
- [Development log](docs/devlog.md)
