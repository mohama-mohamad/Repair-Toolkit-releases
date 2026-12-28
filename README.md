# Repair Toolkit

**Repairs and tweaks a Windows PC from one portable program — and writes down every change so it can be undone before the PC goes back to the customer.**

[![Latest release](https://img.shields.io/github/v/release/mohama-mohamad/Repair-Toolkit-releases?label=latest%20release&color=0089A7)](https://github.com/mohama-mohamad/Repair-Toolkit-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0C223E)](#requirements)
[![Developer](https://img.shields.io/badge/developer-Mohamad%20Mohamad-00C8E6)](https://www.mmouhamad.com/)

This repository hosts only the **ready-to-run application** for download. It is not the source
code repository — the project itself is developed privately and does not live here.

---

## The problem it solves

A technician fixing a customer's PC usually ends up with a trail of half-remembered changes:
a service disabled here, a registry key edited there, Defender exclusions added and
forgotten. Nothing tracks what was touched, so the PC either goes back with leftover changes
or the technician has to remember and reverse each one by hand.

Repair Toolkit backs up the previous value before every change it makes, keeps a written
journal of all of it, and can undo everything — or just one thing — in a click. Every
Tweak, service and startup entry is a plain on/off switch: on means applied, off means undone.

## Screenshots

| Problems grouped by application | Tweaks as on/off switches |
|:---:|:---:|
| ![Problems & Fixes](screenshots/problems.png) | ![Tweaks](screenshots/tweaks.png) |

| Safety & Undo | Security & Protection |
|:---:|:---:|
| ![Safety & Undo](screenshots/safety.png) | ![Security](screenshots/security.png) |

| Unlock a File | Lock a Disk |
|:---:|:---:|
| ![Unlock a File](screenshots/unlock.png) | ![Lock a Disk](screenshots/disklock.png) |

| Restart Options | PowerShell |
|:---:|:---:|
| ![Restart Options](screenshots/restart.png) | ![PowerShell](screenshots/powershell.png) |

| BitLocker |
|:---:|
| ![BitLocker](screenshots/bitlocker.png) |

| Quick Scripts | About |
|:---:|:---:|
| ![Quick Scripts](screenshots/scripts.png) | ![About](screenshots/about.png) |

## Features

- **Backup and undo for every change** — the previous value is saved first, a journal records
  what changed and when, and **Undo all my changes** reverses everything in one step.
- **Problems & Fixes by application** — specific, documented fixes for Autodesk (including an installer that opens nothing), Office, Adobe,
  browsers, the Microsoft Store, printers and Windows itself, each with its own tab and one-click
  actions instead of a generic troubleshooter.
- **Tweaks as switches** — System, Explorer, Taskbar, Privacy, Performance, Security and Desktop
  icon tweaks, including adding "Open Command Prompt / PowerShell here" to the right-click menu.
  Switching a tweak off undoes it.
- **Services and startup programs as switches** — enable or disable any service or startup entry
  with one toggle, with Start/Stop and startup-type controls alongside for finer control.
- **PowerShell** — a built-in console with 54 ready-made commands in groups (system, disk, network, security and more),
  your own saved commands in groups you create, recent-command history you can clear, and a plain-text error view.
  Every command typed is written to the PC's history.
- **Windows troubleshooting** — fixes on Problems & Fixes for a flickering screen, a black screen after sign-in,
  a Start menu that closes at once, and a search box that freezes or takes no typing.
- **Restart Options** — restart straight into Windows Recovery, the BIOS/UEFI setup or Safe Mode (and back to a normal start),
  plus power commands and start-up diagnostics.
- **Find (Ctrl+K)** — jump to any page, fix, tweak or script by typing a few words.
- **Safer by default** — a restore point is created before risky actions (marked with a warning sign), and
  **Export diagnostics** saves a support file with the PC and user names removed.
- **Command line** — `RepairToolkit.exe --list` and `--run <id>` run the built-in scripts without the window.
- **Edge and Defender tools** — remove or reinstall Microsoft Edge, and turn Defender off by policy only while another antivirus protects the PC.
- **BitLocker** — turn drive encryption on or off, suspend and resume protection, and copy or save the recovery key, and unlock a locked drive with it.
- **Lock a Disk** — pick a disk or partition and press one button: read-only, writable, offline or online
  (through Windows `diskpart`, confirmed after each change). For an NTFS drive, **Protect files** stores
  the lock on the drive itself, so normal programs on other PCs — including most USB viruses — cannot
  add, change or delete files on it. The system disk and the drive the program runs from are never touched.
- **Unlock a File** — for a file or folder that refuses to delete, even after a restart: shows
  which program is holding it and can schedule its deletion for the next boot.
- **Security & Windows Update controls** — real-time protection, memory integrity, driver-update
  blocking and permanent update pauses, each as a switch with the change explained before it is
  applied.
- **Quick Scripts with a live console** — repair, network, disk, activation and cleanup scripts
  that run in the app and stream their own output.
- **Battery, disk, error and handover reports** — a restore point, a self-test of the backup
  system, and a printable handover report with shop name and ticket number.
- **Signed automatic updates** — the app checks for new releases in the background and installs
  them silently; only a release signed with the developer's private key is ever accepted.

## Download

Get the latest version from the **[Releases page](https://github.com/mohama-mohamad/Repair-Toolkit-releases/releases/latest)**:

- `RepairToolkit.exe` — the desktop application.

No installer is required — download and run. Some pages (services, Defender, registry tweaks)
need administrator rights; the app asks when it does. The app keeps itself updated afterward.

## Requirements

Windows 10 or 11, 64-bit.

## Updates

Every release ships `update.txt` (version and SHA-256 of the exe) and `update.sig`, a signature
of that manifest. The app contains only the public half of the signing key and installs an
update only when the signature and hash both verify. Turn it off in **About**, or by placing a
file named `no-auto-update.txt` beside the exe.

To check a download yourself:

```powershell
(Get-FileHash .\RepairToolkit.exe -Algorithm SHA256).Hash
```

The value must match the `file RepairToolkit.exe` line in `update.txt`.

## Good to know

- The application is not code-signed with a commercial certificate, so Windows SmartScreen may
  warn on first run. Updates, once installed, are verified against a private signing key before
  they are ever applied.
- Every change this tool makes is logged and reversible from **Safety & Undo** — nothing is
  changed silently.

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
