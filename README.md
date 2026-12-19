<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0f2027,50:203a43,100:2c5364&text=FMIUI&fontColor=ffffff&fontSize=64&fontAlignY=36&desc=Custom%20ROMs%20for%20Redmi%20Note%2014%20Pro%205G%20%2F%20POCO%20X7&descAlignY=58&descSize=17" width="100%"/>

<img src="https://img.shields.io/badge/Device-malachite-2c5364?style=for-the-badge&logo=xiaomi&logoColor=white"/>
<img src="https://img.shields.io/badge/SoC-Dimensity%207300%20Ultra%20(MT6878)-203a43?style=for-the-badge&logo=mediatek&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-17-3ddc84?style=for-the-badge&logo=android&logoColor=white"/>

<p><b>Keeping the Xiaomi malachite device tree going.</b><br/>
Stock-grade hardware support, ported and tuned one commit at a time,<br/>on top of the work of everyone who built this tree before.</p>

</div>

---

### 📱 ROMs

| ROM | Android | Device branch | |
|:--|:--:|:--|:--|
| **Shinkai** | 17 | [`shinkai`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/shinkai) | ⭐ main build · [OTA](https://github.com/FMIUI/FMIUI-shinkai-ota) |
| **LineageOS** | 17 | [`lineage-24.0`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/lineage-24.0) | base for every A17 port |
| **Penguin OS** | 17 | [`clo`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/clo) | |
| **PixelOS** | 17 | [`pixelos`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/pixelos) | |
| **Project Infinity X** | 17 | [`infinityx-17`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/infinityx-17) | |
| **Lunaris** | 16 | [`lunaris`](https://github.com/FMIUI/android_device_xiaomi_malachite/tree/lunaris) | [OTA](https://github.com/FMIUI/lunaris-ota) |

### 🧩 Trees

| | Repository |
|:--|:--|
| 🌳 Device tree | [android_device_xiaomi_malachite](https://github.com/FMIUI/android_device_xiaomi_malachite) |
| 🐧 Kernel (6.1) | [android_device_xiaomi_malachite-kernel](https://github.com/FMIUI/android_device_xiaomi_malachite-kernel) |
| 📦 Vendor blobs | [proprietary_vendor_xiaomi_malachite](https://github.com/FMIUI/proprietary_vendor_xiaomi_malachite) · [vendor_malachite-extras](https://github.com/FMIUI/vendor_malachite-extras) |
| ⚙️ Hardware | [hardware_mediatek](https://github.com/FMIUI/android_hardware_mediatek) · [sepolicy_vndr](https://github.com/FMIUI/android_device_mediatek_sepolicy_vndr) · [vendor_mediatek_ims](https://github.com/FMIUI/android_vendor_mediatek_ims) |
| 🔊 Audio & haptics | [hardware_dolby](https://github.com/FMIUI/android_hardware_dolby) · [vibrator HAL](https://github.com/FMIUI/android_vendor_qcom_opensource_vibrator) |
| 🦊 Recovery | [orangefox-malachite](https://github.com/FMIUI/orangefox-malachite) |

### ✨ What the tree brings

<table>
<tr>
<td valign="top" width="50%">

- 👆 Under-display fingerprint, unlock from AOD
- 🌙 30 Hz always-on display, like stock
- 📳 Tuned haptics (QTI vibrator HAL)
- 🎬 Dolby Atmos and Dolby Vision playback
- 🙂 Face unlock (stock HAL)

</td>
<td valign="top" width="50%">

- 🔦 Torch brightness control
- 🌡️ Stock thermal scenes and charging tables
- 📶 Stock Wi-Fi and TCP tuning, VoLTE/VoWiFi
- 🔤 TypeFx in every text field
- 🎨 Stock DisplayFeature colour stack

</td>
</tr>
</table>

---

### 🙏 Credits

This tree exists because of the people who built it. Their history is kept in every repo here.

| | Maintainer | Work on malachite |
|:--:|:--|:--|
| <img src="https://github.com/claxten10.png" width="40"/> | **[Claxten](https://github.com/claxten10)** | Started the device tree in 2025 (initial skeleton, bring-up) and the kernel |
| <img src="https://github.com/noamtu123.png" width="40"/> | **[Noam](https://github.com/noamtu123)** | Led [malachite-project](https://github.com/malachite-project): Android 17 bring-up, vendor, Dolby, thermal, audio, fingerprint, LineageOS / crDroid / Evolution X ports |
| <img src="https://github.com/cmdr-chara.png" width="40"/> | **[Commander Chara](https://github.com/cmdr-chara)** | Kernel and hardware fixes, charger and init repairs, OS3 Xiaomi Camera integration |
| <img src="https://github.com/ArianK16a.png" width="40"/> | **[Arian](https://github.com/ArianK16a)** | Bring-up: udfps, camera blobs, sepolicy |
| <img src="https://github.com/Mashopy.png" width="40"/> | **[Elias Gheeraert (Mashopy)](https://github.com/Mashopy)** | Bring-up: init, performance, sepolicy; MediaTek sepolicy_vndr |
| <img src="https://github.com/bengris32.png" width="40"/> | **[Ben (bengris32)](https://github.com/bengris32)** | Bring-up: audio, overlays |
| <img src="https://github.com/rio004.png" width="40"/> | **[Riyon (rio004)](https://github.com/rio004)** | MiTEE / sepolicy, camera |
| <img src="https://github.com/puhboo.png" width="40"/> | **[puhbu](https://github.com/puhboo)** | PixelOS bring-up, AOD and auto-brightness work |
| <img src="https://github.com/FMIUI.png" width="40"/> | **[Zoro (FMIUI)](https://github.com/FMIUI)** | Shinkai, haptics, AOD and fingerprint, ROM ports, current upkeep |

Also: [mt6878-devs](https://github.com/mt6878-devs), and the LineageOS reviewers who shaped the tree:
[LuK1337](https://github.com/luk1337), [Bruno Martins](https://github.com/bgcngm), [Michael Bestas](https://github.com/mikeNG), [Demon000](https://github.com/Demon000) and many more listed in the commit history.

---

<div align="center">

<sub>Built with ☕ for malachite · thanks to LineageOS and every contributor above.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:2c5364,100:0f2027" width="100%"/>

</div>
