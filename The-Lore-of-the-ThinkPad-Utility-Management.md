<img width="282" height="131" alt="TUM_logo" src="https://github.com/user-attachments/assets/cb8d564d-3745-407e-93fd-119257aca791" />

*How a diagnostic tool was born from frustration, built across conversations, and grew into something bigger than its original purpose.*

---

## The Beginning

ThinkPad Utility Management did not start as a project with a roadmap or a release plan. It started as a question: *why is it so hard to know what's actually happening inside a ThinkPad?*

Windows tells you your battery is "fine." Lenovo Vantage shows you a coloured circle. Neither tells you the full charge capacity in milliwatt-hours, the cycle count, the manufacturer of the cell inside the machine, or whether that cell is even genuine. The data exists — it is sitting in WMI namespaces that Windows exposes but never surfaces to ordinary users. It just takes knowing where to look.

The project began as a handful of PowerShell commands typed directly into an elevated console. Check `BatteryFullChargedCapacity`. Check `Lenovo_Odometer`. Calculate the ratio. Print it. That was version zero — no functions, no menu, no error handling. Just raw queries and raw output.

---

## The ThinkPad 25 Problem

The catalyst for taking this seriously was the ThinkPad 25 — Lenovo's 2017 anniversary edition, a limited production run celebrating 25 years of the ThinkPad line. It came with the classic 7-row keyboard that IBM engineers had refined over decades, the TrackPoint, the matte screen, the magnesium chassis. It was, in the opinion of many, the last ThinkPad that felt entirely like its ancestors.

By 2025, any ThinkPad 25 on the used market was at minimum eight years old. And the question of *how worn is this machine?* had no clean answer. Sellers would list them as "working" or "good condition." The battery might last 20 minutes. The cycle counter might read 1,400. There was no tool a buyer could hand to a seller and say: run this, show me the output.

That gap — between what the hardware knows and what the user can see — is what the project was actually built to close.

---

## Two Scripts, One Philosophy

As the tool grew, a structural decision had to be made. ThinkPads expose data through `root\Lenovo` — a WMI namespace registered by Lenovo System Interface Foundation that gives access to the embedded controller, battery telemetry, BIOS settings, and warranty information. Consumer Lenovo devices — IdeaPads, Yogas, ThinkBooks, Legion machines — do not have this namespace. It is a ThinkPad-exclusive firmware feature.

This meant a single script could not serve both audiences honestly. A consumer Lenovo owner running a ThinkPad-optimised tool would see error after error as the script tried and failed to reach interfaces their machine does not have. That is a bad experience — and a confusing one for someone who just wants to know if their battery is healthy.

So the project split into two parallel scripts:

- **`ThinkPad_Utility_Management.ps1`** — the full edition. Accesses `root\Lenovo`, the CDRT Odometer, charge threshold management, warranty data, and the complete Lenovo EC interface stack. Designed for ThinkPad owners and IT administrators managing ThinkPad fleets.

- **`Lenovo_Utility_Management.ps1`** — the consumer edition. Uses only standard ACPI and Windows WMI interfaces that work on any Lenovo device. No SIF required. Plain language throughout.

A third script emerged later for a specific use case: **`ThinkPad_DeploymentCheck.ps1`** — a self-contained, no-menu tool for buyers inspecting refurbished machines. Run it, see PASS or FAIL, close it. No configuration, no technical knowledge required.

---

## The Plain Language Rewrite

The earliest versions of the consumer script were accurate but alienating. Section headers read `[ Battery Static Data - root\wmi ]`. Field labels read `FullChargedCapacity` and `DesignedCapacity`. Error messages mentioned ACPI namespaces and WMI class availability.

This language is correct for a developer or a system administrator. It means nothing to a person who just wants to know why their laptop dies after an hour.

The plain language rewrite touched every user-facing string in the script. `root\wmi` disappeared. `BatteryFullChargedCapacity` became `Max Charge Now`. `Designed Capacity` became `Original Capacity`. `Classification` became `Rating`. `Battery #: 0` became `Battery 1`. The Diagnostic Info screen — previously a raw dump of WMI namespace availability — was rewritten as *"What This Tool Can See On Your Device"*, a plain capability summary grouped by category.

The logic underneath did not change. The data did not change. Only the language changed — but that change determined whether the tool was useful to the person it was actually built for.

---

## The Enterprise Turn

Version 1.2 of the ThinkPad edition took a different direction. With refurbishment and resale workflows in mind, three enterprise-facing features were added:

**Environment detection.** The script now detects whether the device is domain-joined or standalone. A line in the header — `Environment : Domain-Joined (Enterprise)  (corp.example.com)` — gives IT administrators immediate context about the machine's deployment state.

**PASS / FAIL indicators.** Every metric in the exported report now carries a coloured badge. `Battery Health : 74%  [⚠ WARN]`. `Cycle Count : 412  [⚠ WARN]`. `Memory : 16 GB  [✔ PASS]`. A refurbisher reviewing a report does not need to interpret percentages — the verdict is already written next to the number.

**Deployment Readiness Check.** A single-screen summary that evaluates battery health, cycle count, memory configuration, BIOS readability, and CDRT shock and thermal history, then returns one of three verdicts: `READY`, `REVIEW NEEDED`, or `NOT READY`. Designed for the moment a buyer is standing in front of a machine and needs an answer in under sixty seconds.

---

## The EU Regulation Chapter

In 2025, a conversation about used ThinkPad buyers and the ThinkPad 25's parts situation led somewhere unexpected: EU law.

The EU Batteries Regulation (Article 11) mandates that from **18 February 2027**, portable batteries in devices sold in the European Union must be removable and replaceable by the end user, using only standard tools. Software locks that block compatible third-party replacement batteries are explicitly prohibited. Spare batteries must remain available for at least five years after the last sale of the device.

This regulation has a direct consequence for how the tool classifies batteries. The current genuine manufacturer detection logic flags any battery from an unrecognised manufacturer as a warning. Under the 2027 regulation, a compatible third-party battery from a reputable supplier is not just acceptable — it is a legally protected right. The warning framing needs to change.

The planned v2.0.0 update, targeting Q1 2027, will replace manufacturer-name matching with serial and barcode mismatch detection using `Lenovo_Battery.BarCode` and `Lenovo_Battery.SerialNumber`. A battery with a faked Lenovo label and a mismatched serial is the actual risk. A compatible third-party cell with honest labelling is not.

This shift is tracked in [[Issue #1](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues/1)](https://github.com/KyotoBlazeDev/ThinkPad-Utility-Management/issues/1) under the milestone *v2.0.0 ThinkPad Utility Management — EU Regulation Compliance*.

---

## What the Tool Is, and What It Is Not

ThinkPad Utility Management is a **read-only diagnostic tool**. With one deliberate exception — the charge threshold write in Option 10, which requires explicit user confirmation — it makes no changes to the device. It reads. It reports. It gets out of the way.

It is not a replacement for Lenovo Vantage or Lenovo Commercial Vantage. Those tools manage settings, push firmware updates, and provide warranty service integration. This tool does one thing: it shows you what the hardware actually knows about itself, in terms a human being can act on.

It is not affiliated with Lenovo. ThinkPad is a trademark of Lenovo. The `root\Lenovo` namespace is a Lenovo-created interface that this tool reads. Lenovo did not build this tool, does not maintain it, and does not endorse it.

It was built by one person, across many sessions, starting from frustration and ending — so far — at v1.2.0 for ThinkPad and v1.1.0 for the consumer edition, with a v2.0.0 milestone already open on GitHub and a deadline of February 2027.

---

## Built With

Windows PowerShell. ChatGPT GPT 5.4. Claude Sonnet 4.6.

---

*"The data exists. It just takes knowing where to look."*