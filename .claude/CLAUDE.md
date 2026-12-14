# PC Health Monitor

Predictive maintenance for my own Windows desktop: a collector logs hardware sensors
into PostgreSQL, and ML models detect cooling degradation, fan problems and disk wear.
Roadmap: docs/plan.md. Sensor list: docs/sensors.md.

## How I want to work
- This is a learning project. I write the code myself.
- Explain concepts and review my code. Don't write implementation code unless I ask for it.
- When reviewing, point out bugs and missing test cases first, style last.
- Keep explanations short and concrete.

## Commands
- Tests: `uv run pytest`
- Lint: `uv run ruff check` (fix: `uv run ruff check --fix`)
- Format: `uv run ruff format`
- Install dependencies: `uv sync`

## Project rules
- `docs/sensors.md` is the source of truth for which sensors are collected and their valid ranges.
- Identify LibreHardwareMonitor sensors by `SensorId`, never by name (names repeat or are wrong).
- Match disks by model name: LHM and smartctl number them differently.
- Values outside a sensor's valid range are glitches: reject them, don't store them.
- Collect hardware metrics only. Never process names, window titles or other usage data.
- Test fixtures in tests/fixtures/ must not contain serial numbers, hostnames or adapter GUIDs.
- Code lives in src/pc_health_monitor/, tests in tests/. Tests use the saved fixtures, not live hardware.

## Environment (Windows)
- Shell is PowerShell. Run smartctl from PowerShell, not Git Bash (Git Bash rewrites /dev/... paths).
- Python 3.13 from python.org. uv is set to `python-preference = "only-system"` because
  Smart App Control blocks uv's own unsigned Python.
- LibreHardwareMonitor runs as admin with its web server on http://localhost:8085/data.json.
  Values are strings with a decimal comma, e.g. "40,0 °C".

## Devlog (docs/devlog.md)
- Update the devlog when a session produces something worth remembering: a finished step,
  a finding about the data or hardware, a decision, or a problem that got solved.
  Skip routine things like typo fixes or reformatting.
- One heading per day in the format `## DD-MM-YYYY` (e.g. `## 12-12-2026`). If today's heading
  exists, add to it; otherwise add a new heading at the Top. Entries are in date order, newst first.
- Write it the way I write:
  - Short bullets, one action or finding per bullet, usually one sentence.
  - First person and plain English: "Added GPU fans to sensors.md", "I crosschecked the fans
    against Armoury Crate", "My Ryzen 7600X has 6 cores, but each core runs two threads."
  - Include the concrete detail (sensor, number, file name), but no long explanations.
  - Never address me as "you". No bold, emojis or sub-headings inside a day.
- Log what I did and found, not what Claude did.
- After editing the devlog, show me the lines you added so I can change them.