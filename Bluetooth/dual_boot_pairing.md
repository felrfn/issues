# Bluetooth dual-boot pairing

Linux and Windows use the same Bluetooth adapter and the same adapter MAC address on a dual-boot system. Each OS generates a separate link key when pairing a device. Most Bluetooth devices store only one link key for a given adapter MAC, so pairing the device in one OS replaces the key used by the other. The device then appears paired but fails to connect, disconnects after a few seconds, or requires removal and pairing again after every OS switch.

This guide synchronizes the pairing keys between Linux and Windows. Classic Bluetooth devices are covered in detail. Bluetooth 5.1 and Bluetooth Low Energy devices require additional key transformations, as described in [Bluetooth 5.1 and BLE devices](#bluetooth-51-and-ble-devices).

## Prerequisites

- Linux with `bluez` and `bluez-utils` installed.
- Windows installed on the same machine.
- One or more Bluetooth devices to share between both systems.
- The Bluetooth adapter MAC address and the device MAC address.
- `chntpw` installed on Linux for offline extraction, or PsExec downloaded on Windows for live extraction.

## Remove existing pairings

If the device is already paired in both Linux and Windows, remove all existing pairings first. Separate pairing attempts create different keys, so the existing configurations cannot be reused.

On Windows, open **Settings > Bluetooth & devices**, select the device, and choose **Remove device**.

On Linux, remove the device:

```bash
bluetoothctl remove DEVICE_MAC
```

On the device itself, remove or forget the computer from the pairing list. The menu name depends on the device.

Turn off Bluetooth on the device until key extraction is complete. This prevents the device from connecting while the keys are copied.

Some devices, such as the Logitech MX Master and Logitech G604 Lightspeed, increment an octet of their MAC address, usually the last one, every time they are paired with a new system. Check whether the device changes its MAC address and account for the new address when editing the Linux configuration.

## Pair on both systems

1. On Linux, pair the device and verify that it connects. Turn off Bluetooth on the device afterward.
2. Reboot into Windows, pair the same device, and verify that it connects. Turn off Bluetooth on the device again.
3. Reboot back into Linux for key extraction and configuration.

Do not pair the device again in either OS after this step. Pairing generates a new key and overwrites the key stored on the device. The goal is to copy the Windows key into Linux so both systems use the same key.

## Extract the Windows pairing key

Extract the key either on Linux with `chntpw` or on Windows with PsExec and Registry Editor. The Linux method requires mounting the Windows system partition. If the Windows partition uses BitLocker, extract the key from Windows instead.

### Extract on Linux

Mount the Windows system partition and change to its registry hive directory. Start `chntpw` on the `SYSTEM` hive:

```bash
cd /path/to/windows/Windows/System32/config
sudo chntpw -e SYSTEM
```

Inside the `chntpw` environment, open the Bluetooth keys hive:

```text
> cd CurrentControlSet\Services\BTHPORT\Parameters\Keys
```

If `CurrentControlSet` does not exist, list the available control sets and use the matching `ControlSet00X`:

```text
> ls
> cd ControlSet00X\Services\BTHPORT\Parameters\Keys
```

List the adapter subkeys and enter the adapter MAC address:

```text
> ls
> cd ADAPTER_MAC
```

List the paired device entries and enter the MAC address of the target device:

```text
> ls
> cd DEVICE_MAC
```

For a Classic Bluetooth device, list the values and display the key in hexadecimal:

```text
> ls
> hex DEVICE_MAC
```

Record the 16-byte key. For a Bluetooth 5.1 or BLE device, the same location contains values named `LTK`, `ERand`, `EDIV`, and `IRK` instead of a single link key. Use `hex VALUE_NAME` to read each value and proceed to [Bluetooth 5.1 and BLE devices](#bluetooth-51-and-ble-devices).

### Extract on Windows

Download PsTools from Sysinternals and extract `PsExec64.exe`. Open an administrator Command Prompt in the directory containing the executable, then start Registry Editor as the `SYSTEM` account:

```powershell
.\PsExec64.exe -s -i regedit.exe
```

Navigate to the following registry key:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\BTHPORT\Parameters\Keys
```

Open the subkey matching the Bluetooth adapter MAC address. For a Classic Bluetooth device, the adapter subkey contains a binary value named after the device MAC address. For a Bluetooth 5.1 or BLE device, there is a separate subkey named after the device MAC address containing values such as `LTK`, `ERand`, `EDIV`, and `IRK`.

Copy the binary data or export the adapter key as a `.reg` file and make it available to the Linux installation.

## Apply the key on Linux

Edit the device configuration on Linux:

```bash
sudoedit /var/lib/bluetooth/ADAPTER_MAC/DEVICE_MAC/info
```

For a Classic Bluetooth device, replace the key under `[LinkKey]` with the key extracted from Windows. Use uppercase hexadecimal characters and remove all spaces:

```ini
[LinkKey]
Key=EXTRACTED_WINDOWS_KEY
```

If the device changed its MAC address during pairing, rename the device directory under `/var/lib/bluetooth/ADAPTER_MAC` to the new MAC address before editing the file.

For a Bluetooth 5.1 or BLE device, update the corresponding sections in `info`, such as `[IdentityResolvingKey]`, `[LongTermKey]`, `[PeripheralLongTermKey]`, and `[SlaveLongTermKey]`. The Windows values need device-specific transformations. Refer to the ArchWiki table linked in the references for each value.

Restart the Bluetooth service and reconnect the device:

```bash
sudo systemctl restart bluetooth.service
```

Depending on the Bluetooth manager, a full reboot or logging out and back in may be required before the device reconnects.

## Bluetooth 5.1 and BLE devices

Bluetooth 5.1 and BLE devices use multiple keys in addition to the link key. Windows stores these values as `LTK`, `ERand`, `EDIV`, and `IRK`, while Linux expects them under sections such as `[IdentityResolvingKey]` and `[LongTermKey]`. Some values require removing spaces, reversing the octet order, or converting hexadecimal values to decimal, depending on the device.

Use the preparation table in the ArchWiki section linked below for transformations known to work with specific devices. If the manual method fails, the `bluetooth-dualboot` script can help extract and format the required values without editing files directly.

## Linux-to-Linux dual boot

When both installations use Linux, copy `/var/lib/bluetooth/ADAPTER_MAC` from one installation to the same path in the other, or symlink the directory to a shared location. Both installations can then use the same stored pairing keys without editing individual `info` files.

## Automated alternatives

The `bt-dualboot` tool synchronizes pairing keys from Linux to a mounted Windows registry. Pair the device in Windows and Linux first, then run the tool from Linux. The tool does not support Bluetooth Low Energy devices. The `bluetooth-dualboot` script provides a semi-automated alternative that prints the required commands and values without modifying files itself.

## References

- [ArchWiki: Bluetooth#Dual boot pairing](https://wiki.archlinux.org/title/Bluetooth#Dual_boot_pairing)
- [ArchWiki: Dual boot with Windows#Bluetooth pairing](https://wiki.archlinux.org/title/Dual_boot_with_Windows#Bluetooth_pairing)
- [Unix & Linux Stack Exchange: Bluetooth Pairing on Dual Boot of Windows & Linux Mint/Ubuntu](https://unix.stackexchange.com/questions/255509/bluetooth-pairing-on-dual-boot-of-windows-linux-mint-ubuntu-stop-having-to-p)
- [bt-dualboot](https://github.com/x2es/bt-dualboot)
- [Frame Community: Dual booting causes bluetooth connection issues?](https://community.frame.work/t/resolved-duel-booting-causes-bluetooth-connection-issues/43436)
- [CastorisCausa: Shared Bluetooth devices in dual-boot PC](https://www.castoriscausa.com/posts/2021/02/28/bluetooth-dual-boot/)
