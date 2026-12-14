# Development log

Short notes on what I did, what I learned and what I decided. Newest first.

## 14-12-2026
- Set up the Python project with uv, pytest and ruff.
- Smart App Control blocked the Python that uv downloads, because its files are not signed. Installed Python 3.13 from python.org instead and set python-preference = "only-system" in pyproject.toml.
- The .venv first picked up the Microsoft Store Python, so I rebuilt it to use the python.org one.
- Couldn't delete .venv because the VS Code Ruff extension was running ruff.exe from it. Set the extension to use its own bundled ruff instead.
- Added CLAUDE.md with how I want to work and the project rules.
- Added a command cheat sheet in docs/commands.md. It is in .gitignore, so it stays on my PC.

## 12-12-2026
- Added CPU temperatures, power and load to sensors.md
- LibreHardwareMonitor calls the cores "CPU Core #1-12". My ryzen 7600x has 6 cores, but each core runs two threads. 
- Added GPU temperatures, power, load and fans
- Added disks

## 8-12-2026
- smartcl works without adming rights. 
- smartcl's exitcode is a bitmask, not a plain pass/fail.
- A data-cleaning trap: the SATA disk's raw temperature value is 60131770392. That's several readings packed into one number (current 24 °C plus the min and max in the higher bytes). Use smartctl's ready-made temperature.current field instead.
- Disk wear changes too slowly for the original plan. Your KC3000 is at 8 % "used" after 8,920 hours, so that number might tick up once during the whole project. The better signal is data written over time: about 58 TB on the KC3000 and 11 TB on the NV2, so far. I'll adjust that part of the plan.
- Many unsafe shutdowns: 510 on the KC3000, 254 on the NV2, and 102 out of 1,312 power cycles on the SATA disk. That means power cuts, forced restarts or crashes. It's not alarming, but it's a real observation worth recording and maybe tracking.
- Your disks run at very different temperatures: the NV2 idles at about 52 °C, the KC3000 at 35 °C. It's probably sitting under the GPU. So the model has to learn each disk separately.
- The GPU fan shows 0 % at idle, but that's a feature (the fan stops at low load), not a fault. The model must not flag it.

- I crosschecked the fans shown in LibreHardwareMonitor against Armory Crate to find out which fan is which.
- Temperature#1 is left as unidentified

## 14-11-2026: Project start
- Chose to do predictive maintenance on my own desktop PC rather than only on a public dataset, so the project produces something I use every day.
- Created the repo and roadmap.
- Next: install LibreHardwareMonitor and smartmontools, then look at the raw sensor output.
