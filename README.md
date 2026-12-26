# Issues

Personal troubleshooting notes for problems encountered on Linux systems. Each document records the cause and solution so the same issue does not need to be solved twice.

## Contents

- [Accessing Android MTP devices with jmtpfs](MTP/jmtpfs_mtp_android.md): KDE Plasma's KIO services claim the device, causing `libusb_claim_interface() reports device is busy`; stale mounts can also produce `Input/output error`.
- [Bluetooth dual-boot pairing](Bluetooth/dual_boot_pairing.md): Linux and Windows generate different pairing keys for the same Bluetooth adapter, so a device paired in one OS fails to connect or requires re-pairing in the other.
