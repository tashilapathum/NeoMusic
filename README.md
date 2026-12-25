<div align="center">

<img src="https://github.com/user-attachments/assets/bd7a314d-de11-4a28-b665-ccef25d0d693" width="100%" alt="NeoMusic, a cyberpunk music player for Android"/>

# NeoMusic

**A cyberpunk music player, hand-drawn in code.**

Every other music app looks the same. NeoMusic doesn't. Every pixel is drawn from scratch: no templates, no UI kits, no Material Design. The result is a neon-lit player that glows, reacts, and feels like nothing else — on Android **and now on Linux**.

[![Latest release](https://img.shields.io/github/v/release/tashilapathum/NeoMusic?style=for-the-badge&color=00E5FF&label=latest)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/tashilapathum/NeoMusic/total?style=for-the-badge&color=FF00A0&label=downloads)](../../releases)
![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Linux x86-64](https://img.shields.io/badge/Linux-x86--64-00E5FF?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## ⬇ Get NeoMusic

Pick whichever works best for you. All channels deliver the same app.

| | |
|:--|:--|
| [![Google Play](https://img.shields.io/badge/Google_Play-Install-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.tashila.neomusic) | Recommended if you have Google Play: one-tap install and auto-updates. |
| [![AppGallery](https://img.shields.io/badge/Huawei_AppGallery-Install-C8102E?style=for-the-badge&logo=huawei&logoColor=white)](https://appgallery.cloud.huawei.com/appDetail?pkgName=com.tashila.neomusic) | For Huawei devices without Google services. |
| [![Direct APK](https://img.shields.io/badge/Direct_APK-Download-00E5FF?style=for-the-badge&logo=android&logoColor=black)](../../releases/latest) | No Play Store needed. Get updates first, works everywhere. |

### 🐧 Linux desktop

The same player, same hand-drawn UI, running natively on your desktop — it scans your music folder
in place, plays through GStreamer, and answers your media keys through MPRIS.

**Arch, CachyOS, EndeavourOS, Manjaro, Garuda** — from the AUR:

```bash
yay -S neomusic      # or: paru -S neomusic
```

**Any other distro** — download the `.AppImage` from the
[Linux 0.3.0 release](../../releases/tag/linux-v0.3.0) (the "latest release" is the Android app):

```bash
chmod +x neomusic-*-x86_64.AppImage
./neomusic-*-x86_64.AppImage
```

You need GStreamer installed (`gstreamer` and its `base`, `good`, `ugly`, `bad` plugin packages,
plus `gst-libav`) — most desktop installs already have it. Without the `ugly`/`libav` plugins MP3
and AAC will not play, and the app tells you so. x86-64 only for now, on X11 or Wayland
(through XWayland).

---

## ✨ Features

- **16-band spectrum analyzer:** reacts to every beat in real time at 60 FPS
- **Rotary knobs & retro seek bar:** tactile controls with spring animations
- **5-band EQ + Bass Boost:** built in, no third-party app needed
- **Word-level synced lyrics:** powered by LRCLib with offline caching
- **Android Auto:** browse and play from your dashboard
- **Folder view & full library:** browse by tracks, albums, artists, or directory
- **Sleep timer:** fades out and pauses automatically
- **Listening stats:** canvas-drawn charts of your habits
- **15 languages:** fully localized interface
- **Lightweight:** ~5 MB install, runs smoothly on older devices
- **Linux desktop:** the full player, plus a tag editor, playlist import/export and MPRIS media-key support

### 🎨 Premium (one-time purchase)

Adaptive color engine · Dynamic RGB · custom accent color · AMOLED true-black · extra visualizer styles · custom display fonts · custom app name.

---

## 🛡️ Privacy first

NeoMusic collects **no data**. No analytics, no crash reporting, no account, no cloud.

- **100% offline:** your music never leaves your device
- **Zero trackers:** no "phone-home" pings
- **Minimal permissions:** audio access only

[Privacy Policy](https://www.tashila.me/projects/neo-music/privacy) · [Terms](https://www.tashila.me/projects/neo-music/terms)

---

## 📥 Installing the direct APK

1. Download `NeoMusic-vX.X.X.apk` from the [latest release](../../releases/latest).
2. Open the file on your Android device and tap **Install**.
3. If prompted, allow your browser or file manager to **install unknown apps** (Settings, Apps, Special access). You only need to do this once.
4. **Updating?** Just install the newer APK over the top. Your library, playlists, and settings are kept.

---

## 🐛 Reporting issues

Use the [Issues](../../issues) tab. Please search before opening a new one.

- **Bug?** → [Bug report](../../issues/new?template=bug_report.yml) — the form asks whether you are on Android or Linux
- **Purchase or licence key problem?** → email **neomusicapp@gmail.com**
- **Feature request?** → [Feature request](../../issues/new?template=feature_request.md)

---

<div align="center">

**Download NeoMusic. See your sound.** 🌌

[neomusic.tashila.me](https://neomusic.tashila.me)

</div>
