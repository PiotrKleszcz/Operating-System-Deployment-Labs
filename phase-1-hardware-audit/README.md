# Phase 1 – Hardware Audit

Hardware identification and specification of the target machine before Ubuntu installation.

## Objective

- Identify hardware specifications of HP Pavilion Notebook
- Confirm compatibility with Ubuntu Desktop 26.04 LTS
- Document findings for installation reference


## Hardware Specifications

| Component | Details |
|---|---|
| Model | HP Pavilion Notebook (K7P99EA#ABU) |
| CPU | Intel Core i3-5157U @ 2.50GHz (2 cores) |
| RAM | 8 GB DDR3 1600 MT/s (2x 4 GB) |
| Disk | WDC WD10JPVX-60JC3T0 ~1 TB HDD |
| Boot | UEFI |
| Architecture | x86_64 |
| SKU | K7P99EA#ABU |

## Commands

```cmd
wmic memorychip get capacity,speed,memorytype
wmic cpu get name,numberofcores,maxclockspeed
wmic diskdrive get size,model,mediatype
wmic computersystem get manufacturer,model
bcdedit | findstr /i "path"
```

## Findings

- 8 GB RAM — sufficient for Ubuntu Desktop 24.04.2 LTS
- UEFI boot confirmed via bcdedit (.efi paths)
- x86_64 architecture — confirmed compatible with Ubuntu Desktop
- 1 TB HDD — ample space for Ubuntu installation

## Screenshots

| File | Description |
|---|---|
| `01_windows10_desktop.png` | Windows 10 desktop — pre-installation state |
| `02_ram_check.png` | RAM capacity, type and speed |
| `03_cpu_check.png` | CPU model and core count |
| `04_disk_check.png` | Disk model and size |
| `05_system_info.png` | System manufacturer and model |
| `06_uefi_check.png` | UEFI boot mode confirmation via bcdedit |