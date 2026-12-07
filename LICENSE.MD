***

# Driverpack Windows Setup

**Driverpack** is a Windows desktop package for **driver updates and GPU tuning** on your own PC. Everything you need is included; no trial tier.

![Driverpack full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition** for **Driverpack**: core maintenance tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow for driver updates and GPU tuning — local logs, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**Driverpack** targets users who want **driver updates and GPU tuning** without hunting scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: run a quick scan or job, apply a preset, review the log, and export a report or archive if needed.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Driver scan and queued updates
- GPU profile import/export
- Rollback snapshots
- Windows 10 and 11 support

## Who uses it

- Windows power users and IT helpers
- Small businesses without a dedicated admin
- Anyone maintaining home or work PCs

## About

Use this repository as the **product guide** for the **Driverpack** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** driverpack, driverpack-windows
>
> **Workflow tags:** driver-updater, gpu-tools, device-drivers
>
> **Platform tags:** desktop-utility, windows-tools, desktop-package

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy scans |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Driverpack\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.
### Scan & queue
```powershell
$drvHome = "$env:LOCALAPPDATA\DRIVERPACK\workspace"
driverpack scan --online --category all
```
```powershell
driverpack queue apply --auto-reboot delayed
```

### Profiles & rollback
```powershell
driverpack export .\profiles\gaming.json --gpu-only
```
```powershell
driverpack rollback --snapshot before-2026-12-01
```

### Environment flags (session only)

```powershell
$env:DRIVERPACK_LOG_LEVEL = "info"
$env:DRIVERPACK_NO_ELEVATE = "0"
$env:DRIVERPACK_TELEMETRY = "off"
```


***
