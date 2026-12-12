# Taskwatch

An offline task manager for Windows 10 and 11.

**[Download the latest version](https://github.com/DolipraneXD/Taskwatch-releases/releases/latest)**: run
`TaskwatchSetup-<version>.exe`. It installs into Program Files for all users and adds Taskwatch to the Start menu.

This repository only holds the installers. Taskwatch's update check reads it.

## What it does

Processes with a signature check for every program, performance graphs, per-app download and upload speed,
sensors and temperatures, benchmarks, a flight recorder, network connections, alert rules, a crash and event
report with plain-English explanations, and a battery page on laptops.

## Privacy

Taskwatch works offline. It goes online only to check for updates, and only when you click
**Help > Check for updates** or turn on the weekly check. It then contacts GitHub and nothing else, and sends
no information about your PC. No telemetry, no accounts, no license server.

## Checking a download

Each release has a `SHA256SUMS.txt`. To check an installer yourself, in PowerShell:

```powershell
Get-FileHash .\TaskwatchSetup-1.5.0.exe -Algorithm SHA256
```

The hash should match the line in `SHA256SUMS.txt`. Taskwatch's built-in updater does this check for you before
it runs an update.

The installer isn't code-signed yet, so Windows SmartScreen may say it's from an unknown publisher. Choose
**More info > Run anyway** if the checksum matches.

## Uninstalling

Use **Settings > Apps > Installed apps > Taskwatch > Uninstall**. If you had set Ctrl+Shift+Esc to open Taskwatch,
uninstalling gives it back to Windows Task Manager. Your settings are kept in case you reinstall.
