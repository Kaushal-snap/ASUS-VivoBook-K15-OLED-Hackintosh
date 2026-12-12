<div align="center">

# ASUS VivoBook K15 OLED · Hackintosh

### Native macOS on Intel Tiger Lake-U · Iris Xe

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.7.1-007AFF?style=for-the-badge&logo=apple&logoColor=white)
![CPU](https://img.shields.io/badge/CPU-i5--1135G7-555555?style=for-the-badge&logo=intel&logoColor=white)
![GPU](https://img.shields.io/badge/iGPU-Iris%20Xe-00A98F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Owner%20reported%20working-success?style=for-the-badge)

**A documented native macOS installation on the ASUS VivoBook K15 OLED (K513EA), with owner-reported Intel Iris Xe graphics acceleration and Windows/macOS dual boot.**

</div>

---

## ✨ Highlights

- macOS **Tahoe 26.7.1** installed on the internal SSD (owner-reported)
- **Intel Core i5-1135G7** · Tiger Lake-U · 4 cores / 8 threads
- **Intel Iris Xe Graphics** with acceleration reported working
- **8 GB DDR4-3200 RAM**
- Windows preserved in a separate dual-boot arrangement
- This repository documents the owner's installation and results; it is not a universal EFI.

## 🖥️ Hardware & system

| Component | Details |
|---|---|
| Laptop | ASUS VivoBook K15 OLED — K513EA |
| CPU | Intel Core i5-1135G7 (Tiger Lake-U) |
| iGPU | Intel Iris Xe Graphics |
| RAM | 8 GB DDR4 @ 3200 MHz |
| Storage | 256 GB SSD + 1 TB HDD |
| macOS | Tahoe 26.7.1 (Build 25G241, as recorded by owner) |
| SMBIOS model shown | MacBook Pro (13-inch, 2020, Four Thunderbolt 3 ports) |
| Boot arrangement | Windows + macOS dual boot |

## 📸 Installation evidence

### About This Mac

![About This Mac — macOS Tahoe 26.7.1](assets/macos-about-this-mac.jpg)

### Iris Xe acceleration

The supplied screenshot is the owner's recorded IrisXe Manager status. It reports NMX components loaded, acceleration ON, no locks, and boot-argument status OK.

![Iris Xe Manager — Acceleration ON](assets/irisxe-acceleration-proof.jpg)

## 🧩 Installation approach

1. Prepared the macOS boot setup using **NullMoth 1401**.
2. Installed macOS Tahoe on a dedicated partition while retaining the existing Windows installation.
3. Followed the **zep245 IrisXe-macos-driver** project for Intel Iris Xe graphics acceleration.
4. Installed and checked the graphics components using IrisXe Manager.
5. Restarted and checked that acceleration was active and the desktop rendered smoothly.

⚠️ **Hardware-specific:** BIOS settings, ACPI, Wi-Fi, audio, trackpad, sleep, external display and other devices can vary between laptop revisions. Do not blindly reuse this setup on another machine.

## 🙏 Credits & upstream projects

- **NullMoth — 1401:** boot / EFI creation workflow — https://github.com/NullMoth
- **zep245 — IrisXe-macos-driver:** Intel Iris Xe graphics work — https://github.com/zep245/IrisXe-macos-driver
- Historical reference release: [v1.1.4](https://github.com/zep245/IrisXe-macos-driver/releases/tag/v1.1.4)

Please read upstream documentation and licenses. This repository credits the original authors and does not claim ownership of their code.

## 📂 Repository contents

```text
.
├── README.md
├── LICENSE
└── assets/
    ├── macos-about-this-mac.jpg
    └── irisxe-acceleration-proof.jpg
```

## 🔐 Privacy

Before sharing screenshots, logs or EFI files, remove:

- SMBIOS Serial Number, MLB, SystemUUID and ROM
- Apple Account details, email addresses and usernames
- Wi-Fi credentials, tokens, passwords and personal file paths
- Any machine identifiers not required for reproducing a technical issue

This repository is an installation report and does not intentionally publish a ready-to-use personal EFI.

## ⚖️ Disclaimer

Hackintosh projects use unsupported configurations and may break after system updates. Back up important data before changing partitions, bootloaders, EFI files, kexts or system extensions. Apple does not support macOS on this ASUS hardware. Use software and components in accordance with their respective licenses.

---

<div align="center">

**Built, tested & documented by [Kaushal-snap](https://github.com/Kaushal-snap)**

⭐ Please credit and support upstream projects when using their work.

[Buy Me a Coffee](https://buymeacoffee.com/KL06)

</div>
