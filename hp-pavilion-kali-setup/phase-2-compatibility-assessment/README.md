# Phase 2 – Compatibility Assessment

## Objective

- Assess hardware compatibility with Kali Linux.
- Identify potential deployment limitations.
- Select an appropriate installation configuration.
- Evaluate readiness for a triple-boot deployment.

## Hardware Compatibility

The assessment is based on the findings documented in
[Phase 1 – Hardware Audit](../phase-1-hardware-audit/README.md)
and official Kali Linux documentation.

| Component | Detected Hardware | Kali Compatibility | Status |
|---|---|---|---|
| CPU | Intel Core i3-5157U | amd64 supported | Compatible |
| RAM | 8 GB DDR3 | Meets requirements | Compatible |
| Storage | 1 TB HDD | Sufficient planned capacity | Compatible |
| Graphics | Intel Iris Graphics 6100 | i915 driver | Pending live test |
| Wi-Fi | Intel Wireless AC 3165 | iwlwifi driver | Pending live test |
| Ethernet | Realtek RTL810xE | r8169 driver | Pending live test |
| Audio | Intel HD Audio | snd_hda_intel driver | Pending live test |
| USB | Intel xHCI Controller | xhci_hcd driver | Pending live test |
| SATA | Intel AHCI Controller | ahci driver | Pending live test |
| Boot Mode | UEFI | Supported | Compatible |
| Secure Boot | Enabled | Must be disabled for standard Kali installation | Action required |

## System Requirements

| Requirement | Kali Linux (Xfce) | Available |
|---|---|---|
| Architecture | amd64 | x86_64 |
| RAM | At least 2 GB | 8 GB |
| Disk Space | At least 20 GB | Approximately 800 GB planned |

## Selected Deployment Configuration

| Setting | Configuration |
|---|---|
| Operating System | Kali Linux |
| Architecture | amd64 |
| Desktop Environment | Xfce |
| Tool Metapackage | kali-linux-default |
| Filesystem | ext4 |
| Partition Table | GPT |
| Boot Mode | UEFI |
| Deployment Type | Triple Boot |
| Default Operating System | Kali Linux |

Xfce was selected to minimise resource consumption on
older hardware with 8 GB of RAM and a mechanical HDD.

## Planned Storage Allocation

| Operating System | Target Capacity |
|---|---|
| Kali Linux | Approximately 800 GB |
| Ubuntu | Approximately 100 GB |
| Debian 13 | Approximately 100 GB |

The existing EFI System Partition will be retained.
Final partition sizes will be determined during disk
and partition planning.

## Wireless Security Considerations

The Intel Wireless AC 3165 is currently recognised
under Ubuntu using the iwlwifi driver.

Standard wireless connectivity, monitor mode and packet
injection capabilities must be assessed separately.

Kali-specific wireless functionality has not yet been
verified.

## Security Considerations

- Secure Boot is currently enabled.
- Disabling Secure Boot reduces boot-time security.
- Existing Ubuntu and Debian installations must be preserved.
- Backup and recovery readiness must be verified before
  modifying partitions.
- Hardware functionality must be tested using Kali Live
  before installation.

## Findings

- CPU architecture and memory meet deployment requirements.
- Planned storage capacity exceeds installation requirements.
- Relevant hardware drivers are available under Ubuntu.
- Kali-specific hardware functionality requires live testing.
- Secure Boot configuration requires modification before
  standard Kali installation.

## Assessment Result

**Status: CONDITIONAL GO**

The preliminary compatibility assessment identifies no
fundamental hardware limitations preventing deployment.

Installation remains conditional on successful backup
verification, safe partition planning, Secure Boot
configuration and Kali Live testing.

## References

- [Installing Kali Linux](https://www.kali.org/docs/installation/hard-disk-install/)
- [Kali Installation Sizes](https://www.kali.org/docs/installation/installation-sizes/)
- [Choosing a Kali Image](https://www.kali.org/docs/introduction/what-image-to-download/)
- [Official Kali Linux Documentation](https://www.kali.org/docs/)
