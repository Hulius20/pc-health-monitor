# Sensor inventory

## Fans

| LHM sensor ID (RPM) | LHM control ID | LHM name | Armoury Crate name | Collect |
|---|---|---|---|---|
| `/lpc/nct6799d/0/fan/0` | `/lpc/nct6799d/0/control/0` | Fan #1 | Chassis Fan 1 | Yes |
| `/lpc/nct6799d/0/fan/1` | `/lpc/nct6799d/0/control/1` | Fan #2 | CPU Fan | Yes |
| `/lpc/nct6799d/0/fan/2` | `/lpc/nct6799d/0/control/2` | Fan #3 | Chassis Fan 2 | Yes |
| `/lpc/nct6799d/0/fan/3` – `fan/6` | | Fan #4–#7 | Nothing connected (0 RPM) | No |

## Motherboard temperatures

| LHM sensor ID | LHM name | Identified as | Notes | Collect |
|---|---|---|---|---|
| `/lpc/nct6799d/0/temperature/1` | Temperature #1 | Unidentified | Steady around 45 °C, probably near the CPU | Yes |
| `/lpc/nct6799d/0/temperature/2` | Temperature #2 | Motherboard | Matches HWiNFO "Motherboard" | Yes |
| `/lpc/nct6799d/0/temperature/3` | Temperature #3 | CPU, board reading | Slow/smoothed, not equal to Tctl | Yes |
| `/lpc/nct6799d/0/temperature/4` – `temperature/6` | Temperature #4–#6 | Unused | Value never changes | No |

## CPU temperatures (AMD Ryzen 5 7600X)

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `/amdcpu/0/temperature/2` | Core (Tctl/Tdie) | The CPU's control temperature, used for boost and fan decisions | Main model target. Jumps several °C within seconds. Up to 95 °C under full load is normal for Ryzen 7000. | Yes |
| `/amdcpu/0/temperature/7` | CCD1 (Tdie) | Temperature of the chiplet that holds the cores | Close to Tctl, used as a cross-check | Yes |
| `/amdcpu/0/temperature/3` | Package | Overall package temperature | Has recorded impossible values (max 66.5 billion °C) | Yes |
| `/amdcpu/0/temperature/4` | IOD Hotspot | I/O die (memory controller, PCIe, integrated graphics) | Changes slowly. Has recorded impossible values (min −2.4 × 10²⁴ °C). | Yes |
| `/amdcpu/0/temperature/5` | L3 (CCD1) | Cache on the core chiplet | Redundant with CCD1 (Tdie) | No |
| `/amdcpu/0/temperature/6` | L3 (CCD2) | Nothing: the 7600X has only one core chiplet | Phantom sensor | No |

Valid range for all CPU temperatures: 0–110 °C (the 7600X's limit is 95 °C). Readings outside it are glitches and are rejected.

## CPU power

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `/amdcpu/0/power/0` | Package | Power used by the whole CPU | Main power input for the temperature model | Yes |
| `/amdcpu/0/power/2` | Core Power | Power used by the cores | Most directly linked to core temperature (Tctl) | Yes |
| `/amdcpu/0/power/3` | SOC Power | Power used by the I/O die | Linked to IOD Hotspot | Yes |
| `/amdcpu/0/power/1` | CPU PPT | Package Power Tracking, the value AMD's power limit is based on | Almost identical to Package | No |
| `/amdcpu/0/power/4` | Misc Power | Everything not counted as core or SOC | Small, little information | No |
| `/amdcpu/0/power/5` | Total Power | Same as PPT | Duplicate of PPT; has recorded impossible values (max 2,909 W) | No |
| `/amdcpu/0/power/6` – `power/11` | Core #1–#6 (SMU) | Power per core | Too detailed for this project | No |

Valid range for CPU power: 0–200 W (the 7600X's power limit is about 142 W). Core, SOC and PPT have all recorded impossible negative values (down to −8 × 10³⁷ W), so the range check applies to every power sensor.

## CPU load

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `/amdcpu/0/load/0` | CPU Total | Average load over all threads | Main load input for the temperature model | Yes |
| `/amdcpu/0/load/1` | CPU Core Max | Load on the busiest thread | Catches single-thread bursts that heat one core while the average stays low | Yes |
| `/amdcpu/0/load/2` – `load/13` | CPU Core #1–#12 | Load per thread | Named "Core" but they are threads: the 7600X has 6 cores with 2 threads each | No |

Valid range for CPU load: 0–100 %.

## GPU (NVIDIA GeForce RTX 4070 SUPER)

### Temperatures

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `/gpu-nvidia/0/temperature/0` | GPU Core | Average temperature of the graphics chip | Main GPU model target | Yes |
| `/gpu-nvidia/0/temperature/2` | GPU Hot Spot | Hottest point on the chip | A growing gap between Hot Spot and Core can mean the thermal paste is drying out | Yes |
| `/gpu-nvidia/0/temperature/3` | GPU Memory Junction | Temperature of the graphics memory | Often the hottest part under load | Yes |

Valid range for GPU temperatures: 0–120 °C.

### Power, load and fans

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `/gpu-nvidia/0/power/0` | GPU Package | Power used by the graphics card | Main power input for the GPU model. Power limit is 220 W. | Yes |
| `/gpu-nvidia/0/load/0` | GPU Core | How busy the graphics chip is | Main load input | Yes |
| `/gpu-nvidia/0/fan/1` | GPU Fan 1 | Fan speed (RPM) | 0 RPM at low load is normal: the fans stop below a set temperature | Yes |
| `/gpu-nvidia/0/fan/2` | GPU Fan 2 | Fan speed (RPM) | Should match Fan 1; a growing gap between them is a warning sign | Yes |
| `/gpu-nvidia/0/control/1` | GPU Fan 1 | Fan control signal (%) | | Yes |
| `/gpu-nvidia/0/control/2` | GPU Fan 2 | Fan control signal (%) | Expected to equal Fan 1's control | No |
| `/gpu-nvidia/0/load/5` | GPU Board Power | Power as % of the limit | Duplicate of GPU Package | No |
| `/gpu-nvidia/0/load/3` | GPU Memory / GPU Bus | Two different sensors | **Both use the same ID**, so they can't be told apart | No |
| `/gpu-nvidia/0/load/1`, `/load/2`, `/load/7` – `/load/19` | Memory Controller, Video Engine, D3D … | Load on specific parts of the GPU | Too detailed for this project | No |
| `/gpu-nvidia/0/clock/*`, `/voltage/0` | Clocks, Core Voltage | Clock speeds and voltage | Follow from load and power | No |
| `/gpu-nvidia/0/smalldata/*`, `/throughput/*` | Memory used, PCIe Rx/Tx | Memory use and data transfer | Not health-related. Throughput switches units between KB/s and MB/s. | No |

Valid ranges: GPU power 0–300 W, load and fan control 0–100 %, fan speed 0–5,000 RPM.

## Disks

### Which disk is which

The two tools number the disks differently, so disks must be matched by **model name**, never by number.

| Disk | Model | Size | LHM prefix | smartctl device | Notes |
|---|---|---|---|---|---|
| NV2 | KINGSTON SNV2S500G (NVMe) | 500 GB | `/nvme/1/` | `/dev/sdb -d nvme` | Runs hot: ~46–52 °C at idle, second sensor ~65 °C |
| KC3000 | KINGSTON SA1000M8480G (NVMe) | 480 GB | `/nvme/2/` | `/dev/sdc -d nvme` | Most used: 8 % worn, ~54 TB written |
| A400 | KINGSTON SA400S37960G (SATA) | 960 GB | `/ssd/0/` | `/dev/sda -d ata` | smartctl exit code 4 even when healthy |

### Fast readings from LHM (every ~5 s)

`{disk}` = the disk's LHM prefix from the table above.

| LHM sensor ID | LHM name | What it measures | Notes | Collect |
|---|---|---|---|---|
| `{disk}temperature/0` | Composite Temperature (A400: Temperature) | The disk's main temperature | Main disk model target | Yes, all 3 disks |
| `/nvme/1/temperature/2` | Temperature #2 (NV2) | A second sensor inside the NV2 | ~20 °C hotter than Composite | Yes |
| `/nvme/2/temperature/2` | Temperature #2 (KC3000) | A second sensor inside the KC3000 | Same as Composite | No |
| `{disk}load/53` | Total Activity | How busy the disk is (%) | Main load input for disk temperature | Yes, all 3 disks |
| `{disk}load/51`, `load/52` | Read / Write Activity | Read and write parts of Total Activity | Covered by Total Activity | No |
| `/nvme/*/temperature/10`, `/11` | Warning / Critical Temperature | The disk's own temperature limits | Constant. Store once as alert thresholds, not as readings. NV2: 76 / 78 °C, KC3000: 89 / 93 °C. | Once |
| `{disk}level/*`, `factor/*`, `data/21`, `data/22` | Life, Spare, Percentage Used, Power On, Data Read/Written | Wear and usage counters | Also in smartctl, which is more exact (LHM rounds data to whole GB) | No, use smartctl |
| `{disk}load/30`, `data/31`, `data/32`, `throughput/*` | Used/Free/Total Space, Read/Write Rate | Capacity and transfer speed | Not health-related | No |

Valid range for disk temperatures: 1–100 °C. LHM reports 0 °C for disks right after it starts, so 0 is treated as missing, not as a reading.

### Health counters from smartctl (every ~30 min)

NVMe disks (NV2 and KC3000), from `nvme_smart_health_information_log`:

| smartctl field | What it measures | Notes | Collect |
|---|---|---|---|
| `percentage_used` | Estimated wear, % of rated life used | Changes about 1 % per several months | Yes |
| `available_spare` | Spare blocks left for replacing worn ones (%) | Should stay at 100 % | Yes |
| `available_spare_threshold` | The level at which the disk warns | KC3000 reports 100 %, equal to its current spare, so a naive "spare ≤ threshold" rule would always fire on it | Once |
| `data_units_written` | Total data written, in units of 512,000 bytes | The best wear trend signal | Yes |
| `media_errors` | Data that could not be read or written correctly | Should stay at 0; any increase is serious | Yes |
| `critical_warning` | Bit flags for serious problems | Should stay at 0 | Yes |
| `num_err_log_entries` | Entries in the disk's error log | Already high (KC3000: 2,319, NV2: 11,600), often from harmless unsupported commands. Watch for sudden increases, not the total. | Yes |
| `unsafe_shutdowns` | Times power was lost without a proper shutdown | KC3000: 510, NV2: 254 | Yes |
| `power_on_hours` | Total hours powered on | Needed to calculate wear per hour | Yes |
| `warning_temp_time` | Minutes spent above the warning temperature | Currently 0 | Yes |

SATA disk (A400), from `ata_smart_attributes` (use the raw value):

| ID | Attribute | What it measures | Collect |
|---|---|---|---|
| 231 | SSD_Life_Left | Estimated life left (%) | Yes |
| 241 | Lifetime_Writes_GiB | Total data written | Yes |
| 187 | Reported_Uncorrect | Errors that could not be corrected | Yes |
| 196 | Reallocated_Event_Count | Times a worn block was replaced | Yes |
| 192 | Unsafe_Shutdown_Count | Power lost without a proper shutdown | Yes |
| 9 | Power_On_Hours | Total hours powered on | Yes |
| 194 | Temperature_Celsius | Packed value (current, min and max in one number) | No, use LHM or smartctl's `temperature.current` |
