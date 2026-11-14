# Roadmap

Goal: detect cooling degradation, abnormal fan behaviour and disk wear on my desktop PC before they cause problems, and measure how well the detection works.

## How it works

```
LibreHardwareMonitor (temps, fans, power, clocks) ┐
smartctl (disk health)                            ├─> Collector (Python, Windows host) ─> PostgreSQL ─> ML scoring job ─> anomaly table
nvidia-smi / psutil (GPU, load, RAM, I/O)         ┘                                                                         │
                                                       Grafana dashboard <──────── FastAPI (/status, /anomalies) <─────────┘
                                                                                    └─> Windows notification
```

## Data sources

| Source | What it gives | Notes |
|---|---|---|
| LibreHardwareMonitor | CPU/GPU temperatures, fan RPM, power, clocks | Built-in web server: `http://localhost:8085/data.json`. Needs admin. |
| smartmontools (`smartctl -a -j`) | Disk temperature, wear, error counts | JSON output, needs admin. Read every ~10 min. |
| nvidia-smi | GPU temperature, fan, power, utilisation | Works without admin. |
| psutil | CPU load, RAM, disk/network I/O | Can't read temperatures on Windows. |
| SKAB dataset | Pump sensor data with labelled faults | Used to validate detectors, since real failures are rare. |

## ML approach

1. **Expected-temperature model:** predict what the temperature *should* be from load, power and fan speed. Monitor the residual (actual − expected) with EWMA/CUSUM to catch slow drift such as dust build-up.
2. **Multivariate anomalies:** Isolation Forest on windowed features.
3. **Disk wear trend:** extrapolate wear indicators to estimate remaining life.
4. **Evaluation:** labelled SKAB data, controlled experiments on my own PC (fan profiles, side panel off/on), and injected synthetic drift. Time-based train/test splits only. Every run is logged in MLflow.

## Milestones

| Week | Milestone | Done when |
|---|---|---|
| 1 | Setup and sensor exploration | Tools installed, raw outputs saved as test fixtures, `docs/sensors.md` written, CI green, Postgres runs in Compose |
| 2 | Collector v1 | Tables migrated with Alembic, collector writes readings, parsing tests pass, runs at login via Task Scheduler |
| 3 | SKAB practice | Baseline + Isolation Forest evaluated (precision/recall/F1), MLflow set up |
| 4 | Explore own data | 1-min resampling, cleaning rules, first controlled experiment labelled |
| 5–6 | Expected-temp model + drift detection | Linear vs. gradient boosting compared, EWMA/CUSUM detection delay measured |
| 7 | Isolation Forest + disk wear | Scheduled scoring job writes the anomaly table |
| 8 | FastAPI + alerts | `/health`, `/status`, `/anomalies` tested; Windows notifications |
| 9 | Grafana dashboard | Dashboard saved as config files and loaded automatically |
| 10 | Demo mode + README | Fresh clone runs in demo mode with `docker compose up`; results documented |

**Stretch:** second machine · Azure deployment · weekly retraining · STRIDE threat model of the collector (it runs with admin rights).

## Definition of done

- Collector has run 2+ weeks with no gaps longer than a restart.
- `docker compose up` on a fresh clone (demo mode) shows the dashboard with anomaly markers.
- CI green: lint, unit tests with saved sensor fixtures, API tests against Postgres.
- Every number in the results table traces back to an MLflow run.
- At least one controlled experiment detected, with detection time recorded.
