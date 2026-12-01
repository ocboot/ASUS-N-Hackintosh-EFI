# ASUS N — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS N** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS N501JW UX501JW ROG G501JW** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-N-Hackintosh-EFI/releases/download/latest/ASUS-N501JW-UX501JW-ROG-G501JW-EFI.7z) · [Details](https://ocboot.com/asus-n501jw-ux501jw-rog-g501jw-efi/) |
| **ASUS N551JW JM JK N751JW ROG G551JW GL551JW** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-N-Hackintosh-EFI/releases/download/latest/ASUS-N551JW-JM-JK-N751JW-ROG-G551JW-GL551JW-EFI.7z) · [Details](https://ocboot.com/asus-n551jw-jm-jk-n751jw-rog-g551jw-gl551jw-efi/) |

## Model Notes & BIOS Settings

### ASUS N501JW UX501JW ROG G501JW

ASUS UX501J with HD 4600 iGPU. CSM must be enabled in the BIOS, otherwise the login screen will show graphical artifacts (8 Apple logos). Also, lowering the resolution to 1600x900 is recommended—regardless of whether DVMT Pre-Allocated is set to 1.5 GB or 2 GB, minor UI artifacts may still occur in a few apps, though usability is unaffected. If the login screen is garbled, close and reopen the lid and it will usually display normally.

This model has no Ethernet port; Intel Wi-Fi and Bluetooth work.

Set DVMT Pre-Allocated in BIOS to 64MB.

Under Boot, set CSM to Enabled.

1080p display.

Universal EFI for 4th-gen ASUS N501JW, ZenBook Pro UX501JW, and ROG G501JW laptops.

### ASUS N551JW JM JK N751JW ROG G551JW GL551JW

Compatible with ASUS N series (N551JW/JM/JK, N751JW) and ROG series (G551JW/GL551JW) 4th-gen CPU laptops.

The stock Wi-Fi card is Qualcomm Atheros AR9485, which works on macOS Big Sur though speeds may not be great. macOS Big Sur is also recommended for 4th-gen laptops for optimal smoothness and compatibility.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-N-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
