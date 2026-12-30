# Phase 6 — Kali Linux Installation

## Objective

Install Kali Linux on the HP Pavilion laptop as the primary operating system while preserving the existing Ubuntu and Debian installations.

## 1. UEFI and Secure Boot Configuration

- Secure Boot was disabled in the HP UEFI firmware settings.
- Legacy Support remained disabled.
- The installation USB was successfully booted in UEFI mode after changing the USB port and performing a cold start.

## 2. Live Environment Validation

The Kali Linux Live environment was used to verify essential hardware compatibility before installation.

| Component | Result |
|---|---|
| Graphics and display | Passed |
| Keyboard | Passed |
| Touchpad | Passed |
| Wireless networking | Passed |
| Internet connectivity | Passed |
| Audio | Passed |

## 3. Disk Preparation

GParted was used to resize the existing Ubuntu and Debian partitions.

The `dosfstools` and `mtools` packages were installed in the live environment to provide the required FAT filesystem support.

The existing EFI System Partition was preserved.

| Partition | Operating system | Approximate capacity | Filesystem |
|---|---|---:|---|
| `/dev/sda1` | Shared EFI System Partition | 1.05 GiB | FAT32 |
| `/dev/sda2` | Ubuntu | 100 GB | ext4 |
| `/dev/sda3` | Debian | 100 GB | ext4 |
| `/dev/sda4` | Kali Linux | 799.1 GB | ext4 |

All GParted operations completed successfully.

## 4. Installation

Kali Linux was installed using the graphical installer with manual partitioning.

- Architecture: amd64
- Boot mode: UEFI
- Desktop environment: Xfce
- Root partition: `/dev/sda4`
- Root mount point: `/`
- Root filesystem: ext4
- Existing EFI System Partition preserved
- Dedicated swap partition: none

A swap file is planned for the post-installation configuration phase.

## 5. Initial Boot Verification

Following installation, the existing Ubuntu GRUB menu did not initially contain a Kali Linux entry.

The following utilities were used to investigate the boot configuration:

- `os-prober`
- `efibootmgr`

Kali Linux was successfully detected on `/dev/sda4`, and its EFI bootloader was identified at:

`/boot/efi/EFI/kali/grubx64.efi`

A temporary UEFI BootNext entry was configured to boot Kali Linux directly.

Kali Linux successfully booted from the internal hard drive without the installation USB.

The root filesystem was verified using:

```bash
findmnt -no SOURCE,FSTYPE /
```

Result:

```text
/dev/sda4 ext4
```

## 6. Installation Evidence

![Kali Linux desktop after installation](screenshots/13_kali_desktop_after_installation.png)

*Screenshot 13 — Successfully installed Kali Linux Xfce desktop.*

## 7. Results

| Validation | Status |
|---|---|
| Hardware compatibility | Passed |
| Disk repartitioning | Passed |
| Kali Linux installation | Passed |
| Independent UEFI boot | Passed |
| Root filesystem verification | Passed |
| Ubuntu boot verification | Passed |
| Debian boot verification | Pending |
| Permanent multi-boot configuration | Pending |

## Conclusion

Kali Linux was successfully installed alongside Ubuntu and Debian.

The permanent UEFI boot order, GRUB configuration and remaining multi-boot validation will be addressed in Phase 7 — Multi-Boot Configuration.

**Phase 6 status: Completed.**
