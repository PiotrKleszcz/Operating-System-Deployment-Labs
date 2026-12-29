# Phase 5 – Bootable USB Preparation

## Objective

- Download the official Kali Linux Live image.
- Verify image authenticity and integrity.
- Create a bootable USB drive.
- Verify the integrity of the written image.

## Installation Image

| Parameter | Details |
|---|---|
| Distribution | Kali Linux 2026.4 |
| Image Type | Live |
| Architecture | amd64 |
| Image Size | 5.93 GB |
| Download Method | BitTorrent |
| Torrent Client | Transmission |

## Image Verification

The ISO image was verified using the official SHA256
checksums and GPG signature.

| Verification | Result |
|---|---|
| GPG Key Fingerprint | Matched |
| GPG Signature | Good signature |
| SHA256 Checksum | OK |

## USB Drive

| Parameter | Details |
|---|---|
| Device | /dev/sdb |
| Capacity | 28.9 GiB |
| Interface | USB 3.2 Gen 1 |
| Writing Tool | dd |

## USB Creation

The verified ISO image was written directly to the USB
drive using the following command:

```bash
sudo dd if=/home/fifthace/Downloads/kali-linux-2026.4-live-amd64.iso of=/dev/sdb bs=4M status=progress conv=fsync
```

## Troubleshooting

The initial integrity comparison detected a difference
between the ISO image and the USB drive.

Automatic mounting was identified as a possible cause.

Both USB partitions were unmounted, automatic mounting
was temporarily disabled, and the image was written again.

The subsequent integrity comparison was successful.

## USB Integrity Verification

```bash
sudo cmp -n 5926998016 /home/fifthace/Downloads/kali-linux-2026.4-live-amd64.iso /dev/sdb
```

| Parameter | Result |
|---|---|
| Bytes Compared | 5926998016 |
| Exit Code | 0 |
| Data Integrity | Verified |

## Screenshots

| File | Description |
|---|---|
| `07_kali_live_image_selection.png` | Official Kali Live image selection |
| `08_kali_live_iso_download.png` | Completed BitTorrent download |
| `09_kali_iso_sha256_verification.png` | Successful SHA256 verification |
| `10_kali_gpg_signature_verification.png` | Successful GPG signature verification |
| `11_kali_bootable_usb_creation.png` | ISO image written to USB |
| `12_kali_usb_integrity_verification.png` | Successful USB integrity verification |

## Conclusion

The Kali Linux Live USB has been created successfully.
Image authenticity and data integrity have been verified.

Boot functionality and hardware compatibility remain
to be tested in the live environment.

## References

- [Official Kali Linux Downloads](https://www.kali.org/get-kali/)
- [Downloading Kali Images Securely](https://www.kali.org/docs/introduction/download-images-securely/)
- [Kali Linux Live USB Documentation](https://www.kali.org/docs/usb/)
