# Accessing Android MTP devices with jmtpfs

`jmtpfs` mounts MTP (Media Transfer Protocol) devices, including Android phones, as a FUSE filesystem. On KDE Plasma, KIO services can claim the device first, causing `jmtpfs` to fail with `libusb_claim_interface() reports device is busy`. A mount interrupted mid-transfer can also leave a stale mountpoint that returns `Input/output error`.

## Prerequisites

- `jmtpfs` installed.
- A USB cable that supports data transfer.
- Device unlocked and USB mode set to **File Transfer (MTP)**.

## Troubleshooting

### libusb_claim_interface() reports device is busy

KDE's KIO services (`kiod` and `kio-fuse`) claim MTP devices when connected. Disconnect the USB cable, then stop these services before mounting with `jmtpfs`:

```bash
systemctl --user stop kde-kiod6.service kde-kiod5.service
killall kiod6 kiod5 kio-mtp gvfsd-mtp
```

Errors from unavailable services or processes that are not running can be ignored.

### Input/output error

This error occurs when a mountpoint still references a mount process that has terminated. Force unmount the old mountpoint from the home directory:

```bash
cd ~
fusermount -u ~/mtp
sudo umount -f ~/mtp
```

## Mounting the device

1. Reconnect the device USB cable.
2. Unlock the screen and select **File Transfer (MTP)** mode.
3. Create a new mountpoint and mount the device:

```bash
mkdir -p ~/ponsel
jmtpfs ~/ponsel
```

`jmtpfs` prints `Android device detected, assigning default bug flags` when the device is detected. The device contents can then be accessed from the terminal:

```bash
ls ~/ponsel
```

## Unmounting the device

Change to the home directory, then unmount the device before disconnecting the cable or re-enabling KDE services:

```bash
cd ~
fusermount -u ~/ponsel
```

Re-enable the KIO services so Dolphin can access MTP devices automatically:

```bash
systemctl --user start kde-kiod6.service kde-kiod5.service
```

If the services are unavailable, the command can be ignored.
