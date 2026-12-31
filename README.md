<div align="center">

<img src="icon.webp" alt="CelSuite Logo" width="130" height="130" />

# CelSuite P2P Screen Mirroring

**Zero-Cable Wireless Android Mirroring, PC → Phone H.264/MJPEG Screen Streaming, Virtual Gamepad & File Hub.**

[![Release](https://img.shields.io/github/v/release/HenryJayZ/CelSuite_P2P?style=for-the-badge&color=2ecc71)](https://github.com/HenryJayZ/CelSuite_P2P/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Linux-blue?style=for-the-badge)](#-downloads--releases)
[![UI](https://img.shields.io/badge/UI-Kotlin%20Material%203%20%2B%20Rust%20egui-2ecc71?style=for-the-badge)](#-downloads--releases)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

<br/><br/>

<img src="banner.webp" alt="CelSuite Banner Logo" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/>

</div>

---

## 🌟 Overview

**CelSuite P2P Screen Mirroring** connects your Android phone and your PC directly over your local
Wi-Fi or hotspot — no cables, no accounts, no cloud relay:

- **Android client (pure Kotlin):** branded splash + first-run wizard with Terms & Privacy, liquid-glass Material 3 UI, live PC mirror with audio loopback, virtual gamepad and a 3-mode file hub.
- **PC app (Rust + egui):** frameless liquid-glass desktop GUI with MJPEG (`CELJ`) / H.264 (`CELH`) mirror servers, UDP discovery/heartbeat, input injection, 48 kHz stereo audio streaming and a TCP file server.

---

## 📦 Downloads & Releases

👉 **[Download the Latest Release](https://github.com/HenryJayZ/CelSuite_P2P/releases/latest)**

| Platform | Download Asset | Type | Description |
| :--- | :--- | :--- | :--- |
| 📱 **Android** | `CelSuite-P2P-v2612.31.1.apk` | Pure Kotlin client | Material 3 UI, H.264/MJPEG PC mirror, gamepad, audio loopback, file hub. Android 8.0+ |
| 🐧 **Linux** | `CelSuite-P2P-v2612.31.1-linux-x86_64` | Rust desktop binary | `chmod +x` and launch — frameless egui GUI, mirror/file/input services |
| 🪟 **Windows** | Build from source (`cargo`) | Rust desktop | Same Rust GUI; Windows is source-build only and not yet exercised in CI |

> ⚠️ **Android upgrade note:** the `v2612.30.0` APK was debug-signed with a key that is no
> longer available. Uninstall the old app once before installing `v2612.31.1`; releases from
> `v2612.31.0` onward share the release key and update in place.

---

## ✨ Key Features

- 🖥️ **Watch your PC on your phone:** H.264 stream via `MediaCodec` (TCP 5564) with automatic MJPEG fallback (TCP 5563), direct touch or trackpad control (two-finger scroll, right-click), keyboard forwarding, fit/fill aspect and rotate.
- 🎮 **Virtual gamepad:** FPS / MOBA / Classic presets, WASD stick, hold-to-play mouse/key buttons, opacity levels and a drag + pinch edit mode saved per preset.
- 🔊 **Audio loopback:** stereo 48 kHz PCM from the PC over UDP 5561.
- 🗂️ **File hub & Received Vault:** browse device storage, send files or zipped folders to the PC, list and download PC-shared files, and receive PC uploads into the vault. Transfers use atomic temp files and `FILE_ACK` delivery receipts.
- 📋 **Two-way clipboard & UDP heartbeat:** automatic PC discovery on UDP 5557, heartbeat/clipboard on UDP 5556; input on UDP 5562. Clipboard datagrams up to the IPv4 UDP limit (65,507 bytes) are supported and heartbeats are debounced per sender.
- 🎛️ **Quick Settings tile:** toggle the P2P heartbeat link from the Android Quick Settings shade.
- 🧩 **Optional Shizuku helper** for one-tap wireless ADB; the app works fully without it.
- ⚙️ **Configurable ports:** the 8 Android endpoints and 9 PC service ports are editable with validation and persistence. Restart a running PC service to rebind changed ports; Android reconfigures discovery, clipboard, heartbeat and transfer services live.

---

## 🚀 How It Works

```
Phone (Kotlin Android client)                  PC (Rust CelSuite app)
       │                                                 │
       │<── Discovery broadcast UDP 5557 ────────────────┤
       │─── Heartbeat + clipboard UDP 5556 ─────────────>│
       │<── Clipboard UDP 5556 ──────────────────────────┤
       │<── H.264 TCP 5564 / MJPEG TCP 5563 ─────────────┤  (PC screen mirror)
       │─── Input (touch/mouse/keys/macros) UDP 5562 ───>│
       │<── Audio loopback PCM UDP 5561 ─────────────────┤
       │─── Files & folders TCP 5558 (list/get/send) ───>│
       │<── Wireless ADB TCP 5555 (optional) ────────────┤
```

---

## 🛠️ Quick Setup

### 📱 Android
1. Download and install `CelSuite-P2P-v2612.31.1.apk` (Android 8.0+; uninstall `v2612.30.0` first if present).
2. Accept the Terms & Privacy in the first-run wizard and keep both devices on the same Wi-Fi / hotspot.
3. Open the PC app, start its **Mirror** server (H.264 or MJPEG), and optionally the **Input**, **File** and **Heartbeat** services.
4. On the phone, enter the PC IP on Home if it is not discovered automatically, then open **Control → Watch PC**.
5. *(Optional)* Add the **Cel.P2P Mirror** Quick Settings tile.

### 💻 PC (Linux binary)
1. Download `CelSuite-P2P-v2612.31.1-linux-x86_64`, run `chmod +x` and launch it.
2. Start discovery/heartbeat, file server, mirror server and input listener from the app.
3. Keep the phone and PC on the same Wi-Fi network or PC hotspot.

---

## ✅ Verification & Known Limits (v2612.31.1)

- **Verified:**
  - Android: 31/31 JVM unit tests pass, the release build passes, and the APK passes `apksigner verify` (v2) with release certificate SHA-256 `C6:D1:09:AA:C1:0B:A1:AC:E8:BE:C6:27:8C:EB:77:24:19:5F:2D:FD:D3:90:D2:EE:48:57:50:DE:5A:FF:0F:DC:4`.
  - Rust: `cargo check --workspace` and `cargo test --workspace` pass (334 tests, 2 display-only tests ignored, 1 doc-test); the Linux release binary was built from the same tree and smoke-launched under Xvfb.
- **Not exercised here:** no physical Android device or emulator was attached to the build environment, so real `MediaCodec` decoding, `AudioTrack` playback, clipboard policy, Quick Settings tile, Shizuku wireless ADB, two-finger trackpad gestures, Windows/macOS builds and multi-device networking still need a smoke test on hardware.
- **Known minor limit:** PC clipboard access (`arboard`) and UDP clipboard sends still run synchronously on the UI thread; a slow X11 clipboard owner can briefly pause the desktop UI.
- **Source:** private repository `HenryJayZ/CelSuite_P2P_Source-Code`; this repository hosts public releases, docs and banners.

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## 📄 License

Distributed under the MIT License.

---

<div align="center">

<img src="banner_green.webp" alt="Cel Banner" width="100%" style="border-radius: 14px; max-width: 820px;" />

</div>
