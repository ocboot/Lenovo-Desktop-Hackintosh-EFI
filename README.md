# Lenovo Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Desktop** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo IdeaCentre Yoga 27-ACH RX6600M** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Desktop-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaCentre-Yoga-27-ACH-RX6600M-EFI.7z) · [Details](https://ocboot.com/lenovo-ideacentre-yoga-efi/) |
| **Lenovo ThinkCentre M715q Gen 2 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Desktop-Hackintosh-EFI/releases/download/latest/Lenovo-ThinkCentre-M715q-Gen-2-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-thinkcentre-m715q-gen-2-efi/) |

## Model Notes & BIOS Settings

### Lenovo IdeaCentre Yoga 27-ACH RX6600M

The RX 6600M dGPU is accelerated.

Since this is an All-in-One (AIO) desktop, the audio codec cannot be driven with AppleALC and requires VoodooHDA instead.

### Lenovo ThinkCentre M715q Gen 2 Ryzen

Do not use DP-to-HDMI or other display adapters, as doing so may result in a black screen when booting into macOS.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
