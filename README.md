<div align="center">

<img src="./assets/logo-tile.png" width="96" alt="CyberDesk Logo" />

# CyberDesk

**Offline-first Windows & Linux workstation for cybercafes, CSC centers, and document shops.**

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-0b57d0?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LordJayanta/cyberdesk-releases/releases/latest)
[![View All Releases](https://img.shields.io/badge/Releases-Changelog%20%26%20Archive-1f2937?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LordJayanta/cyberdesk-releases/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20(x64)-0284c7?style=for-the-badge)](#system-requirements)

</div>

---

## Download CyberDesk (Windows & Linux 64-bit)

Open **[Latest Release](https://github.com/LordJayanta/cyberdesk-releases/releases/latest)** and pick the installer that fits your setup:

| Edition | Windows Files | Linux Files | What's Inside | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Full (Offline)** | `CyberDesk_<version>_x64_full-setup.exe`<br>`CyberDesk_<version>_x64_full.msi` | `CyberDesk_<version>_x64_full.AppImage`<br>`CyberDesk_<version>_amd64_full.deb`<br>`CyberDesk_<version>_x86_64_full.rpm` | Pre-bundles all on-device AI models (background cutout & portrait face-restoration AI) | PCs without reliable internet or instant offline USB installs |
| **Lite (Online Setup)** | `CyberDesk_<version>_x64_lite-setup.exe`<br>`CyberDesk_<version>_x64_lite.msi` | `CyberDesk_<version>_x64_lite.AppImage`<br>`CyberDesk_<version>_amd64_lite.deb`<br>`CyberDesk_<version>_x86_64_lite.rpm` | Lightweight setup; downloads & caches AI models once on first launch when online | Fast download & easy installation on connected shop PCs |

- **Windows:** **`.exe` (`*-setup.exe`)** is recommended for standard setup (supports silent auto-updates); **`.msi`** is for managed setups.
- **Linux:** **`.AppImage`** runs directly on most distros (`chmod +x` and supports silent auto-updates); **`.deb`** installs on Ubuntu / Debian; **`.rpm`** installs on Fedora / Red Hat / RHEL / Rocky / AlmaLinux.
- Need an older build or version changelog? Browse **[All Releases](https://github.com/LordJayanta/cyberdesk-releases/releases)**.

---

## Included Tools & Editions

### Free Lite Edition *(Ready to use out of the box)*
- **PDF Studio (`Alt+6`):** Read multi-page PDFs with thumbnails, plus Edit mode to merge, split, reorder, rotate, delete, compress to KB limits, and export pages.
- **Document Scanner (`Alt+4`):** Perspective crop, B&W crisp scan / magic color cleanup, flatbed WIA scanning, and multi-page PDF export.
- **File Converter & Compressor (`Alt+5`):** Convert JPG, PNG, WebP, SVG, and PDF with strict KB size targeting for portal uploads.
- **Cashbook & Ledger (`Alt+8`):** Track daily store shift revenue, cash vs. UPI collections, expenses, banking entries, and printable receipts.

### Pro Edition *(Activated with an approved CyberDesk Pro account)*
- **Passport Photo Studio (`Alt+1`):** On-device AI cutout, biometric framing guides, `35×45mm` / Visa / PAN presets, and A4 print sheets.
- **AI Background Remover (`Alt+2`):** Local on-device portrait cutout with transparent PNG export, solid studio backgrounds, and split comparison.
- **Photo Enhancer & 4K Upscale (`Alt+3`):** Sharpen blurry ID photos, restore portraits locally, and upscale resolution offline.
- **Document Creator Studio (`Alt+7`):** Create A4 assignment front pages, modern PDF resumes/CVs, and biodata sheets.

---

## Why CyberDesk?
- **On-device AI & privacy:** Passport cutouts, background removal, and photo enhancement run locally on your PC — customer photos and documents never leave your shop computer.
- **Built for slow or flaky internet:** Cached AI models stay stored locally across app updates, and Free Lite + verified offline Pro workstations run seamlessly without constant internet.
- **Silent background updates:** Updates download quietly in the background and install on restart or when closing CyberDesk.

---

## System Requirements
- **Windows:** Windows 10 (version 1809+) or Windows 11 (64-bit / `x64`), WebView2 Runtime (built into Windows 11; auto-installed on Windows 10)
- **Linux:** 64-bit (`x64`) Ubuntu 22.04+ / Debian 12+ / Fedora / Red Hat / RHEL / Arch with WebKitGTK 4.1 (`libwebkit2gtk-4.1-0` / `webkit2gtk4.1`) & FUSE (`libfuse2` / `fuse-libs` for `.AppImage`; Note: hardware flatbed WIA scanner is Windows-only, file import works on Linux)
- **RAM:** 4 GB minimum (8 GB+ recommended for local AI photo enhancement and passport cutouts)
- **Internet:** Optional after setup (Pro accounts require periodic online check-in; Lite builds cache AI models locally once downloaded)

---

## Handy Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Search Tools & Actions | `Ctrl+K` |
| Back to CyberDesk Home | `Alt+H` |
| Fast Add Income | `Alt+I` |
| Open Tools `1`–`8` | `Alt+1` through `Alt+8` |
| Force Reload Remote Config | `Ctrl+Shift+R` |

---

## Support, Feature Requests & Bug Reports

<p>
  <img src="./assets/logo-mark.png" width="22" align="absmiddle" alt="CyberDesk Mark" />
  &nbsp;Inside CyberDesk, click the <strong>Customer Care</strong> headset icon in the top-right bar to submit a <strong>Request Feature</strong> or <strong>Update Bugs</strong> report directly, or visit <a href="https://github.com/LordJayanta/cyberdesk-releases/releases"><strong>Releases</strong></a> for updates and release notes.
</p>
