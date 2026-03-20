
Common issues and their solutions for `ThinkPad_Utility_Management.ps1`, `Lenovo_Utility_Management.ps1`, and `ThinkPad_DeploymentCheck.ps1`.

---

## Script Won't Run — Execution Policy Error

**Symptom:**
```
File cannot be loaded because running scripts is disabled on this system.
```

**Cause:** PowerShell's execution policy is blocking the script. This is the default on consumer Windows (`Restricted`) and common in enterprise environments (`AllSigned`).

**Fix — personal use (downloaded from GitHub):**
```powershell
Unblock-File -Path .\ThinkPad_Utility_Management.ps1
```
Or right-click the `.ps1` file → Properties → tick **Unblock** → OK.

**Fix — run once without changing system policy:**
```powershell
powershell.exe -ExecutionPolicy Bypass -File .\ThinkPad_Utility_Management.ps1
```

**Fix — enterprise / AllSigned policy:** See the [[Code Signing section in the README](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management#code-signing-and-execution-policy)](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management#code-signing-and-execution-policy) for self-signed and CA-signed certificate options.

---

## UAC Prompt Appears Then Window Closes Immediately

**Symptom:** You accept the UAC prompt, an elevated PowerShell window opens briefly, then closes.

**Cause:** The script failed to resolve its own path after re-launch. This happens when running from an unsaved buffer, a piped command, or a path containing special characters.

**Fix:** Save the script to a plain path with no special characters (e.g. `C:\Tools\ThinkPad_Utility_Management.ps1`) and run it directly from that location.

---

## "Access Denied" on WMI Queries

**Symptom:** Script opens but all options return errors, or the error log fills up with access denied messages.

**Cause:** The script is running without administrator privileges.

**Fix:** Right-click PowerShell → **Run as Administrator**, then run the script. Or let the script self-elevate — run it normally and accept the UAC prompt when it appears.

---

## Options 2, 3, 5, 10, 11 Return "Lenovo namespace not available"

**Symptom:** Several menu options report that `root\Lenovo` is unavailable.

**Cause:** Lenovo System Interface Foundation (SIF) is not installed. This namespace is created by SIF during driver installation — it does not exist without it.

> **Note:** If your device is not a ThinkPad (IdeaPad, Yoga, Legion, ThinkBook, etc.), `root\Lenovo` is absent by firmware design and cannot be resolved by installing SIF.

**Fix for ThinkPads:**
1. Go to **support.lenovo.com** → Drivers & Software
2. Search for your model
3. Filter by **System** category
4. Download and install **Lenovo System Interface Foundation**
5. Restart the machine
6. Re-run the script

**If SIF is already installed but the namespace is still missing:**
```powershell
# Restart the WMI service
Restart-Service winmgmt -Force
```
If that doesn't resolve it, reinstall SIF from Lenovo Support.

---

## Option 11 (CDRT Odometer) Shows "Vantage Not Installed"

**Symptom:** Option 11 reports that Commercial Vantage is not detected and CDRT data is unavailable.

**Cause:** The CDRT Odometer fields in `Lenovo_Odometer` are deployed by Lenovo Commercial Vantage, not SIF. SIF alone is not sufficient.

**Fix:**
- Search for **Lenovo Commercial Vantage** in the Microsoft Store and install it
- For enterprise deployment, use the Lenovo CDRT package via SCCM or MDM from support.lenovo.com

> **Note:** Consumer ThinkPads use Lenovo Vantage, not Commercial Vantage. The CDRT Odometer is only available on business-edition ThinkPads with Commercial Vantage installed.

---

## Battery Health Shows "Not Available" or 0%

**Symptom:** Battery options return no data or a health of 0%.

**Possible causes and fixes:**

| Cause | Fix |
|---|---|
| Script not running as Administrator | Re-run elevated — `root\wmi` requires admin |
| `BatteryStaticData` returned zero design capacity | The script automatically falls back to `powercfg /batteryreport` — if both fail, the battery controller may not be reporting data correctly |
| Non-genuine battery with non-standard firmware | Try Option 1 (Battery Static Data) first — if manufacturer and serial are blank, the battery firmware is not responding |
| Dual battery (PowerBridge) with one dead cell | A completely dead cell may not enumerate — check whether Windows Device Manager shows both batteries |

---

## Option 10 (Charge Threshold) Returns "Not Supported"

**Symptom:** Attempting to read or write charge thresholds returns a "Not Supported" message.

**Cause:** Not all ThinkPad models expose charge threshold settings via the `Lenovo_BiosSetting` WMI interface. Older ThinkPads and some mid-range models do not support this.

**Fix:** There is no workaround — if the WMI class returns `Not Supported`, the setting is not available on this hardware. Use **Lenovo Vantage** or **Lenovo Commercial Vantage** to check whether the UI exposes the setting, as some models support it through a different interface not covered by this script.

---

## Option 10 Returns "Access Denied"

**Symptom:** Reading thresholds works but writing returns an access denied error.

**Cause:** A BIOS Supervisor Password is set on the machine, which blocks WMI writes to BIOS settings.

**Fix:** Enter the BIOS (F1 at boot) and either remove the Supervisor Password or use the BIOS UI to change the charge threshold directly under **Config → Power**.

---

## Export Report (Option 7) File Not Found on Desktop

**Symptom:** Option 7 completes successfully but the report file is not visible on the Desktop.

**Cause:** OneDrive redirects the Desktop folder to `C:\Users\[name]\OneDrive\Desktop`. The script uses the Windows shell API (`[Environment]::GetFolderPath`) to resolve the correct path — but if you are looking in the wrong Desktop folder, the file won't be visible there.

**Fix:** When Option 7 completes, it displays the full resolved path. Check that path exactly. If OneDrive is active, the file will be at `C:\Users\[name]\OneDrive\Desktop\ThinkPad_Report.txt`, not `C:\Users\[name]\Desktop\ThinkPad_Report.txt`.

> As of the latest version, reports are saved to `Documents\ThinkPad Reports\ThinkPad_Report.txt` to avoid Desktop clutter entirely.

---

## Battery Health Trend (Option 16) Shows "No History"

**Symptom:** Option 16 reports no trend data even after running the script multiple times.

**Cause:** The trend log at `%LOCALAPPDATA%\LenovoUtility\battery_trend.csv` was not created, or entries were suppressed by the 20-hour duplicate filter.

**Checks:**
```powershell
# Check if the log exists
Test-Path "$env:LOCALAPPDATA\LenovoUtility\battery_trend.csv"

# View the log directly
Import-Csv "$env:LOCALAPPDATA\LenovoUtility\battery_trend.csv"
```

If the file doesn't exist, battery data may not be available on your device (see "Battery Health Shows Not Available" above). If it exists but has only one entry, you need to run the script again on a different day — the 20-hour suppression window prevents duplicate entries within the same day.

---

## BIOS Update Check (Option 15) Fails to Retrieve Catalog

**Symptom:** Option 15 returns "Could not check for updates online" or a catalog fetch error.

**Possible causes:**

| Cause | Fix |
|---|---|
| No internet connection | Connect to the internet and retry |
| Corporate proxy blocking outbound HTTPS | Run from outside the corporate network, or ask IT to whitelist `download.lenovo.com` |
| MTM could not be determined | Option 15 requires a readable model string — check Option 8 (Diagnostic Info) to confirm the MTM is being detected |
| Lenovo catalog server temporarily unavailable | Try again later — the catalog is `https://download.lenovo.com/catalog/[MTM]_Win11.xml` |

---

## Error Log (Option 13) Has Many Entries

**Symptom:** The error log shows multiple entries from `root\Lenovo` or `root\wmi`.

**This is often expected behaviour.** The script tries preferred data sources first and logs failures before falling back — so if SIF is not installed, every attempt to query `root\Lenovo` will produce an error log entry. This does not mean the script is broken.

**To reduce noise:**
- Install SIF if you are on a ThinkPad (eliminates `root\Lenovo` errors)
- Install Commercial Vantage if you want CDRT data (eliminates CDRT-related errors)

If you are seeing errors from `root\cimv2` or `root\wmi` (standard Windows namespaces), that is more unusual — check that the WMI service is running:
```powershell
Get-Service winmgmt
# If stopped:
Start-Service winmgmt
```

---

## Deployment Check Shows Wrong Battery Health

**Symptom:** `ThinkPad_DeploymentCheck.ps1` shows a different battery health than the main script.

**Cause:** Both scripts use the same fallback chain (Lenovo_Battery → ACPI → Win32_Battery), but the standalone deployment check is self-contained and does not share session state with the main script. Results should match but timing differences (charging/discharging between runs) can cause minor variation.

**Fix:** Run both scripts within the same session or verify with Option 5 (Comprehensive Battery Analysis) in the main script.

---

## Getting Further Help

If your issue is not listed here:

1. Run **Option 13 (Error Log Viewer)** and copy the full error output
2. Run **Option 8 (Diagnostic Info)** to confirm what data sources are available on your device
3. Open an issue at [[github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues)](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues) and include:
   - Your ThinkPad model
   - Windows version (`winver`)
   - Whether SIF and Commercial Vantage are installed
   - The full error log output from Option 13