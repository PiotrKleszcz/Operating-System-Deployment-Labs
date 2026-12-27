# Phase 3 – Ubuntu Installation

Clean installation of Ubuntu Desktop 26.04 LTS on HP Pavilion 15, replacing Windows 10.

## Objective

- Boot from USB drive with Ubuntu 26.04 LTS
- Erase disk and install Ubuntu as the only operating system
- Configure user account and system settings

## Steps

1. Boot from USB via HP Boot Manager (F9)
2. Select "Try or Install Ubuntu" from GRUB menu
3. Choose Interactive installation
4. Select Default selection of apps
5. Install recommended proprietary software (graphics, Wi-Fi, media formats)
6. Select "Erase disk and Install Ubuntu"
7. Create user account
8. Complete installation and restart

## Configuration

| Setting | Value |
|---|---|
| Username | fifthace |
| Computer name | ubuntu |
| Login | Password required |

## Findings

- Legacy Support had to be disabled in BIOS to allow UEFI boot from USB
- Installation completed successfully in approximately 2.5 hours including troubleshooting

## Screenshots

| File | Description |
|---|---|
| `09_ubuntu_desktop.png` | Ubuntu 26.04 desktop after successful installation |