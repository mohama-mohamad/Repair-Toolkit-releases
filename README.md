# Repair Toolkit

Safe, undoable maintenance for technicians — one portable Windows program (`RepairToolkit.exe`, no installer).

## What it does

- A backup and an undo for every setting it changes, with a written record so a PC can be handed back as it was.
- Security, Windows Update, startup programs, services, drivers and network pages.
- Tweaks as on/off switches (switch off = undo), including "Open Command Prompt / PowerShell here" in the right-click menu.
- Problems & Fixes grouped by application (Autodesk, Office, Adobe, browsers, Store, printers, Windows).
- Unlock a File: shows what is holding a file and can schedule its deletion at the next restart.
- Repair scripts with a live console, battery, disk and error reports.

## Download

Get `RepairToolkit.exe` from the [latest release](../../releases/latest). Windows 10/11, 64-bit. Run it as administrator for changes that need it.

## Updates

The program can update itself quietly. Every release ships `update.txt` (version and SHA-256 of the exe) and `update.sig`, a signature of that manifest. The app contains only the public half of the signing key and installs an update only when the signature and hash both verify. Turn it off in About, or by placing a file named `no-auto-update.txt` beside the exe.

To check a download yourself:

```powershell
(Get-FileHash .\RepairToolkit.exe -Algorithm SHA256).Hash
```

The value must match the `file RepairToolkit.exe` line in `update.txt`.

## Screenshots

| | |
|---|---|
| ![Tweaks](screenshots/tweaks.png) | ![Problems & Fixes](screenshots/problems.png) |
| ![Unlock a File](screenshots/unlock.png) | ![About](screenshots/about.png) |

The source code is not published here.
