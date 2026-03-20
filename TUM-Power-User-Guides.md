# Power Users Guide

This page is for developers, IT administrators, and advanced users who want to extend, automate, or integrate the ThinkPad Utility Management scripts.

---

## Understanding the Architecture

Both scripts (`ThinkPad_Utility_Management.ps1` and `Lenovo_Utility_Management.ps1`) share the same design pattern:

- **One shared CIM session** created at startup via `New-ScriptCimSession` and reused across all queries — avoids per-call DCOM overhead
- **Cached system info** via `Get-SystemInfo` — queries `Win32_ComputerSystem` and `Win32_BIOS` once and stores the result in `$script:SystemInfo`
- **Multi-source fallback chain** for every data point — preferred source tried first, graceful degradation to next available source on failure
- **Structured error log** at `$script:ErrorLog` — all WMI failures captured with timestamp, namespace, class, context, and stack trace; surfaced in Option 13

---

## WMI Source Priority Per Feature

### Battery health percentage

| Priority | Source | Notes |
|---|---|---|
| 1 | `Lenovo_Battery.FullChargeCapacity` / `DesignCapacity` (root\Lenovo) | Lenovo-native, most accurate. Requires SIF. Capacity returned as localised decimal string e.g. `"39,96Wh"` — strip non-numeric before parsing |
| 2 | `BatteryFullChargedCapacity` + `BatteryStaticData` (root\wmi) | ACPI-based, universally available |
| 3 | `Win32_Battery.EstimatedChargeRemaining` (root\cimv2) | Percentage only — no capacity math possible |

### Design capacity (original capacity)

| Priority | Source | Notes |
|---|---|---|
| 1 | `BatteryStaticData.DesignedCapacity` via `Get-WmiObject` | Must use `Get-WmiObject` — `Get-CimInstance` fails on this class |
| 2 | `powercfg /batteryreport /XML` | Written to `%TEMP%`, parsed, immediately deleted |

### Cycle count

| Priority | Source | Notes |
|---|---|---|
| 1 | `Lenovo_Odometer.Battery_cycles` (root\Lenovo) | ThinkPad only, requires SIF |
| 2 | `Lenovo_Battery.CycleCount` (root\Lenovo) | Available on some models via SIF |
| 3 | `powercfg /batteryreport /XML` (capacity history entries) | Each history entry contains a `CycleCount` field |

---

## Extending the Genuine Manufacturer List

Drop a `manufacturers.json` file in the same directory as the `.ps1` script. If present and valid, it replaces the built-in list entirely. If missing or malformed, the script falls back silently to the built-in list — so a bad JSON file never breaks the script.

```json
{
  "genuineManufacturers": [
    { "name": "LENOVO",   "fullName": "Lenovo",                    "region": "CN", "notes": "" },
    { "name": "CELXPERT", "fullName": "Celxpert Electronics Corp.", "region": "TW", "notes": "Confirmed Lenovo-authorised" },
    { "name": "NEWMFR",   "fullName": "New Manufacturer Inc.",      "region": "XX", "notes": "" }
  ]
}
```

Only `name` is required. It is matched case-insensitively as a substring against the manufacturer string reported by battery firmware.

---

## Running Non-Interactively (Automated / Scheduled)

The scripts are menu-driven and not designed for headless automation by default. To extract data programmatically, dot-source the helper functions and call them directly:

```powershell
# Dot-source to load all functions without executing the menu loop
. .\ThinkPad_Utility_Management.ps1

# Now call any function directly
$si   = Get-SystemInfo
$batt = Get-BatteryAlertState
$hs   = Get-ThinkPadHealthScore

Write-Output "Model  : $($si.Model)"
Write-Output "Health : $($batt.WorstSeverity)"
Write-Output "Score  : $($hs.Score) / 100  [$($hs.Grade)]"
```

> **Note:** Dot-sourcing will execute the UAC check, disclaimer, CIM session init, and welcome notice. Wrap in a check for `$MyInvocation.InvocationName` if you need fully headless execution.

---

## Adding a New Menu Option

1. Write a `function Show-MyNewOption { }` anywhere in the script before the `do { }` loop
2. Add a `Write-Host "18. My New Option"` line in the menu block
3. Add `"18" { Show-MyNewOption }` to the `switch ($choice)` block
4. Update the `while ($choice -ne "X")` exit condition if adding after the current last option

The script uses a flat `do / switch / while` loop — no routing table to update beyond the switch.

---

## Battery Trend Log

The script silently appends a health snapshot to a CSV on every run:

```
%LOCALAPPDATA%\LenovoUtility\battery_trend.csv
```

**Columns:** `Timestamp`, `BatteryIndex`, `BatteryID`, `FullCharge`, `DesignCapacity`, `HealthPct`, `CycleCount`

Duplicate suppression: entries within 20 hours of the previous entry for the same `BatteryIndex` are skipped — prevents inflation from rapid successive runs.

To process the log externally:

```powershell
$log = Import-Csv "$env:LOCALAPPDATA\LenovoUtility\battery_trend.csv"
$log | Where-Object { $_.BatteryIndex -eq 0 } | Select-Object Timestamp, HealthPct, CycleCount
```

---

## Deployment Readiness — Standalone Script

`ThinkPad_DeploymentCheck.ps1` is a self-contained script with no dependency on the main tool. It is designed for:

- Refurbishment shops evaluating machines before sale
- Buyers inspecting a used ThinkPad before purchase
- IT asset teams doing rapid pre-deployment checks

It runs, displays a PASS/WARN/FAIL verdict on screen, saves `ThinkPad_DeploymentCheck.txt` to Desktop, and exits. No menu, no configuration needed.

**Thresholds:**

| Check | PASS | WARN | FAIL |
|---|---|---|---|
| Battery health | ≥ 80% | 70–79% | < 70% |
| Cycle count | < 300 | 300–499 | ≥ 500 |
| Memory speed | Matched | Mismatch | — |
| BIOS version | Readable | Unknown | — |
| Shock events (CDRT) | ≤ 60,000 | > 60,000 | — |
| Thermal events (CDRT) | ≤ 200 | > 200 | — |

A single `FAIL` result sets the overall verdict to `NOT READY`. Any `WARN` without a `FAIL` sets it to `REVIEW NEEDED`.

---

## Key Known Limitations

| Limitation | Detail |
|---|---|
| `root\Lenovo` timestamps | `Lenovo_Odometer` carries no timestamps by design — shock and thermal event counts are cumulative totals with no date context |
| `Get-CimInstance` on `BatteryStaticData` | This class must be queried via `Get-WmiObject` — `Get-CimInstance` throws a generic failure |
| Capacity strings from `Lenovo_Battery` | Returned as localised decimal strings like `"39,96Wh"` — strip non-numeric characters and normalise the decimal separator before parsing |
| BIOS catalog UTF-8 BOM | `Invoke-WebRequest` can misdetect encoding on Lenovo's catalog XML — the script reads raw bytes and slices from the first `<` character to avoid cast failures |
| BIOS version string format | Strings like `R1KET50W (1.35 )` require regex extraction of the numeric portion before `[version]` comparison |
| `$PSScriptRoot` after UAC re-launch | Can be empty after self-elevation — the script uses a three-source fallback chain: `$PSScriptRoot`, `$MyInvocation.MyCommand.Path`, `$PSCommandPath` |
| `param` block position | Must precede all executable statements including `Clear-Host` |

---

## v2.0.0 Roadmap — EU Battery Regulation (Q1 2027)

See [[Issue #1](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues/1)](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues/1) for the full scope.

Key planned changes relevant to power users:

- `Get-GenuineManufacturerList` logic will shift from manufacturer-name matching to serial/barcode mismatch detection via `Lenovo_Battery.BarCode` vs `Lenovo_Battery.SerialNumber`
- Non-genuine compatible batteries will no longer trigger a `WARN` — EU law prohibits software locks blocking compliant third-party cells (Article 11, EU Batteries Regulation, effective 18 February 2027)
- Soldered RAM detection via model string lookup table
- Model-age flag for devices over 5 years based on BIOS date