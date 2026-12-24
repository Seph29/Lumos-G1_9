<a name="readme-top"></a>
<div align="center">
  <img src="https://github.com/Seph29/Lumos-G1/blob/aade853dda2ed909629fa3b2e7afcab87efb9e8c/docs/logo.png" alt="Lumos G1 Logo"/>
  <br />
  <p><b>Unlock app installation on the INNIOASIS G1 with Android 9, from your PC</b></p>  <br />
  <p align="center"><a href="https://github.com/Seph29/Lumos-G1_9/releases/latest/"><img src="https://img.shields.io/github/v/release/Seph29/Lumos-G1_9?include_prereleases&style=for-the-badge" alt="Release"/></a>
        <a href="#"><img src="https://img.shields.io/github/downloads/Seph29/Lumos-G1_9/total?label=Downloads&style=for-the-badge" alt="Downloads"/></a>
        <a href="../../issues"><img src="https://img.shields.io/github/issues/Seph29/Lumos-G1_9?label=Issues&style=for-the-badge" alt="Issues"/></a>
        <a href="#"><img src="https://img.shields.io/github/stars/Seph29/Lumos-G1_9?style=for-the-badge" alt="Stars"></a></p>
        <a href="https://discord.gg/3zbfaTNN7V"><img src="https://img.shields.io/discord/1212667787311456286?label=click%20and%20join%20us%20on%20Discord&logo=discord&style=for-the-badge&color=5865F2" alt="Discord"/></a>
</div>
<br />

---

## ⚠️ Warning

Lumos-G1_9 is currently in **beta**. It is only for the INNIOASIS G1 Android 9 releases listed below.
- For the older Android releases, use the original app: https://github.com/Seph29/Lumos-G1

This app unlocks the bootloader and **wipes the whole player**, which voids its warranty. Misuse can **brick** your device.<br />
 ❗ **If you don't understand what this app does or why you need it, do not use it.**

---

## 📖 Overview

INNIOASIS released an Android 9 update for the G1 with major changes to the firmware and its security mechanisms. The original Lumos-G1 does not work on these builds.

**Lumos-G1_9** is a Windows app (for now). It unlocks app installation on the player and, if you want, also installs Magisk, microG, F-Droid, Aurora Store, Lawnchair and WebView Mulch.

---

## 📷 Screenshots

<p align="center">
  <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/flash_done.png" />
</p>

<p align="center">
  <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/screen1.png" width="30%" />
  <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/screen2.png" width="30%" />
  <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/poc.png" width="30%" />
</p>

<details>
  <summary>📂 Show more screenshots</summary>
  <br/>
  <p align="center">
    <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/magisk.png" width="30%" />
    <img src="https://github.com/Seph29/Lumos-G1_9/raw/main/docs/imgs/twrp.png" width="30%" />
  </p>
</details>

---

## ⭐️ Features

- Guided, illustrated steps: you only touch the player to confirm the unlock and allow USB debugging
- Three profiles: **Lite** (Lumos only, no root), **Full** and **Custom**
- Options: Magisk, microG, F-Droid, Aurora Store, Lawnchair, WebView Mulch, downloaded by the app when needed
- Developer options stay enabled on the player
- Integrity check: packs and options are signed, and the patch refuses a firmware it was not made for
- Multilingual interface (French, English, German), in the language of your system

---

## 📦 Supported Versions

| Firmware | Pack |
|---|---|
| `G1-9_EN-V1.03-20260707` | [download](https://github.com/Seph29/Lumos-G1_9/releases/download/packs/G1-9_EN-V1.03-20260707.lumospack) |
| `G1-9_EN-V1.04-20260805` | [download](https://github.com/Seph29/Lumos-G1_9/releases/download/packs/G1-9_EN-V1.04-20260805.lumospack) |
| `G1-9_MULTI-V3.01-20260720` | [download](https://github.com/Seph29/Lumos-G1_9/releases/download/packs/G1-9_MULTI-V3.01-20260720.lumospack) |
| `G1-9_MULTI-V3.03-20260826` | [download](https://github.com/Seph29/Lumos-G1_9/releases/download/packs/G1-9_MULTI-V3.03-20260826.lumospack) |

---

## ⚙️ Installation (Windows)

1. Unzip Lumos.
2. Put your player's pack (see above) in the `packs` folder.
3. MediaTek drivers, adb and fastboot installed, or [platform-tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) in the Lumos folder.
4. Run `Lumos-G1_9.exe`, pick a profile, click **Install**.
5. Follow the instructions in the app.

> ⚠️ Windows SmartScreen may block the app: **More info**, then **Run anyway**.

---

## ❓ FAQ

**Is my G1 rooted after installing Lumos?**  
With the **Lite** profile, no. With Magisk (Full or Custom profile), yes.

**Is the bootloader unlocked?**  
Yes. Unlike Lumos-G1, this version unlocks the bootloader and installs TWRP.

**Are my files kept?**  
No. The unlock wipes the player. Back up your music first.

**Does Lumos work on all firmware versions?**  
No. Only the versions listed above.

**Can I update the firmware after using Lumos?**  
Not recommended. An update will overwrite the Lumos patch.

**Something went wrong, what do I send?**  
Click **Show log** in the app and send its content. If needed, reflash the original firmware with SP Flash Tool.

---

## 🧰 External Binaries

| Component | Licence | File |
|---|---|---|
| [TWRP 3.3.1-0](https://github.com/TeamWin/android_bootable_recovery) ([device tree](https://github.com/Seph29/android_device_lumos_g1)) | GPL-3.0, GPL-2.0 (kernel) | [img](third-party/twrp_g1.img) |
| [Magisk 30.7](https://github.com/topjohnwu/Magisk/tree/v30.7) | GPL-3.0 | [zip](third-party/Magisk-v30.7.zip) |
| [F-Droid 2.0.1](https://gitlab.com/fdroid/fdroidclient/-/tree/2.0.1) | GPL-3.0 | [apk](third-party/F-Droid.apk) |
| [Aurora Store 4.8.4](https://gitlab.com/AuroraOSS/AuroraStore/-/tree/4.8.4) | GPL-3.0 | [apk](third-party/AuroraStore.apk) |
| [WebView Mulch 131.0.6778.200](https://gitlab.com/divested-mobile/mulch/-/tree/c4c5b73fa5a599fbc61568c5ce0d2cc6d33ad4f2) | GPL-2.0, Apache-2.0, BSD-3-Clause | [apk](third-party/Mulch.apk) |
| [Lawnchair 2.0-2589](https://github.com/LawnchairLauncher/lawnchair) | Apache-2.0 | [apk](third-party/Lawnchair.apk) |
| [microG 0.3.19.252432](https://github.com/microg/GmsCore/tree/v0.3.19.252432) ([modified](https://github.com/IsHacker003/microg_no_sigspoof/tree/6936ba3)) | Apache-2.0 | - |
| [adb, fastboot](https://developer.android.com/tools/releases/platform-tools) | Apache-2.0 | - |

Licence texts, Rust libraries included: [third-party/licenses](third-party/licenses).

Licence: freeware, closed source. See [LICENSE](LICENSE).

Built with the [Slint](https://slint.dev) UI toolkit.

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev)

---

⚠️ Use at your own risk. No warranty is provided.

<p align="right"><a href="#readme-top">Back to top ⬆️</a></p>
