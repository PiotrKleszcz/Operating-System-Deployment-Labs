# Phase 7 — Multi-Boot Configuration

## Objective

Configure Kali Linux as the primary operating system while maintaining full boot access to Ubuntu and Debian.

## 1. UEFI Boot Order

The initial attempt to modify the UEFI boot order using `efibootmgr` was unsuccessful because the changes did not persist after reboot.

![Initial UEFI boot order configuration](screenshots/14_uefi_boot_order.png)

The issue was resolved directly through the HP InsydeH2O BIOS:

- System Configuration → Boot Options → OS Boot Manager.
- Kali was moved to the first position.
- The boot order was saved within the BIOS.

The verified operating system boot order is:

1. Kali Linux
2. Ubuntu
3. Debian

![Verified UEFI boot order](screenshots/15_uefi_boot_order_verified.png)

## 2. GRUB Configuration

The original `/etc/default/grub` configuration was backed up before modification.

The following settings were configured:

```ini
GRUB_DEFAULT=0
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
GRUB_DISABLE_OS_PROBER=false
```

The GRUB configuration was regenerated:

```bash
sudo update-grub
```

Configuration syntax was validated:

```bash
sudo grub-script-check /boot/grub/grub.cfg
```

No syntax errors were reported.

## 3. Boot Verification

| Validation | Result |
|---|---|
| Persistent UEFI boot order | Passed |
| Kali GRUB bootloader | Passed |
| Kali Linux boot | Passed |
| Ubuntu 26.04.1 LTS boot | Passed |
| Debian 13 boot | Passed |

All three operating systems were successfully booted and verified.

## Conclusion

The triple-boot configuration was successfully implemented, with Kali Linux as the primary operating system.

The existing Ubuntu and Debian installations remain functional. No operating system or bootloader reinstallation was required.

**Phase 7 status: Completed.**
