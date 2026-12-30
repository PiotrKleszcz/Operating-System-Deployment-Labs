# HP Pavilion — Kali Linux Deployment

## Overview

A practical operating system deployment project focused on hardware compatibility, disk partitioning, Linux installation, UEFI configuration and multi-boot troubleshooting.

The objective was to establish Kali Linux as the primary operating system on an existing HP Pavilion laptop while preserving functional Ubuntu and Debian installations.

## Hardware

| Component | Specification |
|---|---|
| Platform | HP Pavilion 15 |
| Processor | Intel Core i3-5157U |
| Architecture | x86_64 |
| Memory | 8 GB RAM |
| Storage | 1 TB HDD |
| Graphics | Intel Iris Graphics 6100 |
| Firmware | InsydeH2O UEFI |
| Partition table | GPT |

## Final Deployment

| Operating System | Partition | Role |
|---|---|---|
| Kali Linux | `/dev/sda4` | Primary |
| Ubuntu 26.04.1 LTS | `/dev/sda2` | Secondary |
| Debian 13 (trixie) | `/dev/sda3` | Secondary |

All three operating systems share an EFI System Partition. Kali Linux manages the GRUB boot menu and is configured to start automatically after 10 seconds.

## Project Phases

| Phase | Documentation | Status |
|---|---|---|
| 01 | [Hardware Audit](phase-1-hardware-audit/) | Complete |
| 02 | [Compatibility Assessment](phase-2-compatibility-assessment/) | Complete |
| 03 | [Backup and Recovery](phase-3-backup-and-recovery/) | Complete |
| 04 | [Disk and Partition Planning](phase-4-disk-and-partition-planning/) | Complete |
| 05 | [Bootable USB](phase-5-bootable-usb/) | Complete |
| 06 | [Installation](phase-6-installation/) | Complete |
| 07 | [Multi-Boot Configuration](phase-7-multi-boot-configuration/) | Complete |
| 08 | [Post-Install Configuration and System Verification](phase-8-post-install-and-verification/) | Complete |

## Final Result

![Kali Linux desktop](phase-6-installation/screenshots/13_kali_desktop_after_installation.png)

## Skills Demonstrated

- Hardware diagnostics and compatibility assessment
- Storage health monitoring using SMART
- GPT partition management and filesystem resizing
- SHA-256 and GPG signature verification
- Bootable installation media creation and validation
- Linux installation and system administration
- UEFI and GRUB troubleshooting
- Multi-boot configuration and verification
- Git-based technical documentation

## Project Outcome

A functional triple-boot Linux workstation was successfully established.

All three operating systems were verified through practical boot testing. A persistent UEFI boot-order issue was resolved through direct firmware configuration.

Further workstation customisation and swap file configuration were deferred beyond the deployment scope.

## Project Status

**Completed — 30 December 2026**

## Author

Piotr Kleszcz

CompTIA A+ Certified | Cybersecurity | IT Infrastructure | System Administration

[Fifth Ace](https://fifthace.net) | [GitHub](https://github.com/PiotrKleszcz)
