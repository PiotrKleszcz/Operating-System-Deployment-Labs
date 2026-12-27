# Phase 1 – Hardware Audit

## Objective

- Review existing hardware specifications.
- Identify relevant hardware components and drivers.
- Verify the current disk layout and installed operating systems.
- Check Secure Boot status.

## Hardware Specifications

The hardware configuration remains unchanged since the
Ubuntu deployment project.

See the [original hardware audit](../../hp-pavilion-ubuntu-setup/phase-1-hardware-audit/README.md).

## Current Disk Configuration

| Component | Details |
|---|---|
| Disk | WDC WD10JPVX-60J |
| Capacity | 931.51 GiB |
| Partition Table | GPT |
| Boot Mode | UEFI |
| Secure Boot | Enabled |

| Partition | Size | Filesystem | Purpose |
|---|---|---|---|
| /dev/sda1 | 1 GiB | FAT32 | EFI System Partition |
| /dev/sda2 | 465.7 GiB | ext4 | Ubuntu |
| /dev/sda3 | 464.8 GiB | ext4 | Debian 13 |

## Hardware Components and Drivers

| Component | Model | Current Linux Driver |
|---|---|---|
| Graphics | Intel Iris Graphics 6100 | i915 |
| Wi-Fi | Intel Dual Band Wireless AC 3165 | iwlwifi |
| Ethernet | Realtek RTL810xE | r8169 |
| Audio | Intel HD Audio | snd_hda_intel |
| USB | Intel xHCI Controller | xhci_hcd |
| SATA | Intel AHCI Controller | ahci |

## Commands

- `lsblk -e 7 -o NAME,SIZE,TYPE,FSTYPE,FSAVAIL,MOUNTPOINTS,PTTYPE`
- `sudo fdisk -l /dev/sda`
- `sudo os-prober`
- `lspci -nnk`
- `mokutil --sb-state`

## Findings

- Existing hardware specifications remain applicable.
- Ubuntu and Debian 13 are installed.
- Secure Boot is enabled.
- Relevant hardware drivers are loaded under Ubuntu.
- Disk repartitioning is required before Kali installation.
- Kali-specific hardware compatibility remains to be verified.

## Planned Deployment

- Kali Linux as the primary operating system.
- Approximately 800 GB allocated to Kali Linux.
- Approximately 100 GB each for Ubuntu and Debian.
- Existing EFI System Partition retained.
- Kali Linux as the default GRUB boot entry.

## Screenshots

| File | Description |
|---|---|
| `01_disk_partition_layout.png` | Current disk and partition layout |
| `02_disk_partition_details.png` | Detailed partition information |
| `03_installed_operating_systems.png` | Debian detection |
| `04_pci_devices_and_drivers.png` | Hardware components and drivers |

## Conclusion

The supplementary hardware audit is complete.
No hardware or system configuration changes were made.

The next phase is the Kali Linux compatibility assessment.
