# Phase 4 – Disk and Partition Planning

## Objective

- Assess the physical condition of the hard drive.
- Review the existing partition layout.
- Plan storage allocation for a triple-boot configuration.
- Preserve the existing Ubuntu and Debian installations.

## Disk Specification

| Component | Details |
|---|---|
| Model | WDC WD10JPVX-60JC3T0 |
| Capacity | 1 TB (931.51 GiB) |
| Storage Type | HDD |
| Partition Table | GPT |
| Boot Mode | UEFI |

## Disk Health Assessment

Disk health was assessed using smartmontools 7.5.

### Commands

```bash
sudo smartctl -H /dev/sda
sudo smartctl -A /dev/sda | grep -E 'Reallocated_Sector_Ct|Current_Pending_Sector|Offline_Uncorrectable'