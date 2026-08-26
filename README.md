
# HP Pavilion Ubuntu Setup

Clean installation of Ubuntu Desktop 26.04 LTS on HP Pavilion 15, replacing Windows 10.

## Overview

This project documents the full process of migrating an HP Pavilion 15 laptop from Windows 10 to Ubuntu Desktop 26.04 LTS "Resolute Raccoon". The project covers hardware audit, bootable USB preparation, OS installation, and post-install system update.

## Hardware

| Component | Details |
|---|---|
| Model | HP Pavilion Notebook (K7P99EA#ABU) |
| CPU | Intel Core i3-5157U @ 2.50GHz (2 cores) |
| RAM | 8 GB DDR3 1600 MT/s (2x 4 GB) |
| Disk | WDC WD10JPVX-60JC3T0 ~1 TB HDD |
| Boot | UEFI |
| Architecture | x86_64 |

## Phases

| Phase | Topic | Status |
|---|---|---|
| 1 | Hardware audit | ✅ Complete |
| 2 | Bootable USB preparation | ✅ Complete |
| 3 | Ubuntu installation | ✅ Complete |
| 4 | Post-install configuration | ✅ Complete |

## Tools Used

- Rufus 4.15 Portable — bootable USB creation
- Ubuntu Desktop 26.04 LTS — target operating system

## Notes

- Legacy Support had to be disabled in BIOS to allow UEFI boot from USB
- Ubuntu 26.04 LTS requires minimum 6 GB RAM — target machine has 8 GB