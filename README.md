# EFI ThinkPad T480 Sequoia

OpenCore EFI for a Lenovo ThinkPad T480 running macOS Sequoia.

This EFI is shared as a reference for a similar T480 configuration. Do not use it as-is without generating your own SMBIOS values.

## Hardware

| Component | Details |
| --- | --- |
| Model | Lenovo ThinkPad T480 |
| CPU | Intel Core i5-8350U |
| iGPU | Intel HD Graphics 620 |
| RAM | 16 GB |
| Display | Internal 1920x1080 FHD |
| Storage | LITEON CA3-8D256 NVMe SSD |
| Wi-Fi | Intel Dual Band Wireless-AC 8265, PCI ID `8086:24fd` |
| Bluetooth | Intel USB Bluetooth, USB ID `8087:0a2b` |
| Ethernet | Intel Ethernet |
| OpenCore SMBIOS | `MacBookPro15,2` |
| Tested macOS | Sequoia `15.7.3` / build `24G419` |

## Status

| Feature | Status | Notes |
| --- | --- | --- |
| Boot | Working | OpenCore |
| Graphics acceleration | Working | Intel HD Graphics 620, Metal 3 |
| Internal display | Working | 1920x1080 |
| Ethernet | Working | `IntelMausi.kext` |
| Wi-Fi | Working | `AirportItlwm.kext` with Sequoia workaround |
| Bluetooth | Working | `IntelBluetoothFirmware`, `IntelBTPatcher`, `BlueToolFixup` |
| Audio | Working | `AppleALC.kext` |
| Battery | Working | `SMCBatteryManager.kext` |
| Keyboard / TrackPoint / Trackpad | Working | Voodoo PS2/RMI stack |
| Sleep / wake | Working on this machine | Your results may vary |

## Important

The public `EFI/OC/Config.plist` has sanitized SMBIOS fields:

- `SystemSerialNumber = CHANGEME-SERIAL`
- `MLB = CHANGEME-MLB`
- `SystemUUID = 00000000-0000-0000-0000-000000000000`
- `ROM = 000000000000`

Before booting, generate your own SMBIOS values with GenSMBIOS or another trusted OpenCore workflow and replace those fields in `PlatformInfo -> Generic`.

Never publish or reuse another machine's serial, MLB, UUID, or ROM.

## Wi-Fi on Sequoia

This EFI uses the AirportItlwm Sequoia workaround without PCI spoofing:

- `AirportItlwm.kext` enabled
- `IOSkywalkFamily.kext` enabled
- `IO80211FamilyLegacy.kext` enabled
- `IO80211FamilyLegacy.kext/Contents/PlugIns/AirPortBrcmNIC.kext` enabled
- `AMFIPass.kext` enabled
- `Kernel -> Block` excludes `com.apple.iokit.IOSkywalkFamily`
- `itlwm.kext` disabled
- no Broadcom spoof in `DeviceProperties`

After the first boot, install and run the matching OpenCore Legacy Patcher Mod, then apply the post-install root patch required by the workaround.

## Bluetooth on Sequoia

Bluetooth uses the Intel stack:

- `IntelBluetoothFirmware.kext`
- `IntelBTPatcher.kext`
- `BlueToolFixup.kext` `2.7.2`

`IntelBluetoothInjector.kext` is present but disabled because it should not be used on Monterey or newer.

The config also includes the BlueToolFixup NVRAM keys:

- `bluetoothExternalDongleFailed`
- `bluetoothInternalControllerInfo`

If Bluetooth shows `Address: NULL`, reset NVRAM from the OpenCore picker and boot again.

## Installation

1. Download this repository.
2. Generate your own SMBIOS values.
3. Open `EFI/OC/Config.plist`.
4. Replace the placeholder values in `PlatformInfo -> Generic`.
5. Mount your EFI partition.
6. Copy the `EFI` folder to the EFI partition.
7. Reset NVRAM from the OpenCore picker.
8. Boot macOS.
9. Apply the Wi-Fi root patch with OpenCore Legacy Patcher Mod.
10. Reboot.

Keep a known-good USB installer or backup EFI before replacing your internal EFI.

## Main Kexts

| Kext | Version |
| --- | --- |
| Lilu | 1.7.2 |
| VirtualSMC | 1.3.7 |
| WhateverGreen | 1.7.0 |
| AppleALC | 1.9.7 |
| AirportItlwm | 2.3.0 |
| AMFIPass | 1.4.1 |
| IOSkywalkFamily | 1.0 |
| IO80211FamilyLegacy | 1200.12.2b1 |
| IntelBluetoothFirmware | 2.4.0 |
| IntelBTPatcher | 2.4.0 |
| BlueToolFixup | 2.7.2 |
| IntelMausi | 1.0.8 |
| VoodooPS2Controller | 2.3.7 |
| VoodooRMI | 1.3.5 |
| VoodooSMBus | 3.0 |
| YogaSMC | 1.5.3 |

## Credits

- Acidanthera for OpenCore and core kexts
- OpenIntelWireless for Intel Wi-Fi and Bluetooth support
- Dortania for OpenCore documentation
- The Hackintosh community and the Sequoia AirportItlwm workaround authors

## Disclaimer

Use at your own risk. This EFI is tuned for one ThinkPad T480 configuration and may not boot or work correctly on other machines.
