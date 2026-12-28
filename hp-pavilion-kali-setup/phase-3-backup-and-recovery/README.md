# Phase 3 – Backup and Recovery

## Objective

- Assess existing data and backup requirements.
- Verify current disk utilisation.
- Establish a recovery strategy before repartitioning.
- Identify and acknowledge potential deployment risks.

## Current Disk Utilisation

| Operating System | Partition | Partition Size | Used Space |
|---|---|---|---|
| Ubuntu | /dev/sda2 | 465.7 GiB | 21 GiB |
| Debian 13 | /dev/sda3 | 464.8 GiB | 13.8 GiB |

Both operating systems have sufficient available capacity
for the planned partition reduction.

## Commands

- `df -h /`
- `sudo dumpe2fs -h /dev/sda3`

## Backup Assessment

- No critical personal or business data is stored locally.
- All GitHub project changes have been committed and pushed.
- The existing disk layout is documented in
  [Phase 1 – Hardware Audit](../phase-1-hardware-audit/README.md).
- Full system backups were considered unnecessary.

## Recovery Strategy

| Component | Recovery Method |
|---|---|
| Project documentation | Restore from GitHub |
| Ubuntu | Reinstall from official installation media |
| Debian | Reinstall from official installation media |
| Bootloader | Repair or reinstall using live media |
| Partition layout | Refer to Phase 1 documentation |

Recovery media must be available and verified before
partition modifications begin.

## Risk Assessment

- Partition resizing may result in filesystem corruption.
- Bootloader configuration may require repair.
- Existing operating systems may require reinstallation.
- Full system restoration is not guaranteed without disk images.

The system owner accepts the potential loss of existing
installations and has confirmed that no critical local
data requires preservation.

## Conclusion

Backup requirements have been assessed and a recovery
strategy has been established.

Full system backups will not be performed.

Partition modifications remain conditional on disk health
verification and access to suitable recovery media.

The next phase is disk and partition planning.
