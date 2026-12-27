# Phase 2 – Bootable USB Preparation

Creating a bootable USB drive with Ubuntu Desktop 26.04 LTS using Rufus.

## Objective

- Download Ubuntu Desktop 26.04 LTS ISO
- Create bootable USB drive using Rufus
- Verify USB drive boots correctly on target machine

## ISO

Ubuntu Desktop 26.04 LTS ISO downloaded from https://ubuntu.com/download/desktop
Selected: Intel or AMD 64-bit (5.9 GB) — compatible with target hardware (x86_64, 8 GB RAM)

## Tools

- Rufus 4.15 Portable — https://rufus.ie
- USB drive 128 GB

## Steps

1. Download Rufus 4.15 Portable from https://rufus.ie
2. Launch Rufus — no installation required
3. Select USB drive as target device
4. Select Ubuntu 26.04 LTS ISO as boot image
5. Partition scheme: GPT
6. Target system: UEFI (non CSM)
7. Click Start

## Screenshots

| File | Description |
|---|---|
| `07_rufus_configured.png` | Rufus configured and ready to flash |
| `08_rufus_complete.png` | Rufus flash complete |