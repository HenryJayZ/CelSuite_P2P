# Changelog

## [2612.31.2] - 2026-12-31

### Features & hardening
- **Android (`2612.31.2` / `versionCode 26123102`):**
  - Two-finger pinch zoom (up to 4x) + pan in the PC mirror view (`MirrorViewport` + 4 JVM tests); touch coordinates stay accurate because the SurfaceView bounds/translation track the viewport. Fit/Fill, rotate, resolution changes and reconnects reset zoom.
  - Failed or cancelled uploads/downloads now keep their last action and show a **Retry** button in the transfer card.
  - Help/About copy and version strings updated; 35 JVM unit tests pass.
- **Rust desktop (`2612.31.2`):**
  - Clipboard `arboard` reads/writes and UDP pushes moved to a background worker thread (`clipboard_worker.rs`), keeping the UI responsive.
  - Transfer page retries failed/cancelled queue items with one click; failed folder archives are retained until retry/clear.
  - Mirror server card gains an `xcap` monitor picker (named displays, Refresh, headless fallback) and stream stats now report connected viewers.
  - Linux release binary rebuilt; `cargo test --workspace` passes 337 tests (2 display-only ignored, 1 doc-test).
- **Testing & CI:**
  - New `tools/virtual_phone.py` fake-phone harness (stdlib only) exercises real PC sockets. End-to-end smoke passed against the release PC app under Xvfb for heartbeat, `FILE_SEND`/`FILE_ACK`, `FILE_LIST`, byte-identical `FILE_GET`, `FOLDER_SEND`/`FILE_ACK`, and both `CELH` H.264 and `CELJ` MJPEG mirror streams.
  - New `docs/HARDWARE_SMOKE_TEST.md` with the harness guide, physical-device matrix and emulator research notes.
  - New cross-platform Rust CI workflow passed on Linux (workspace tests under Xvfb + release build), macOS (release build) and Windows x86_64 (release build). Windows CI caught and fixed a real accepted-socket non-blocking inheritance bug (WSAEWOULDBLOCK 10035) and idle shutdown polling in `FileServer`. The optional KVM-backed Android API 34 emulator launch-smoke workflow also passed (app process alive, `WizardActivity` displayed, no `FATAL EXCEPTION`).
- **Still not hardware-tested:** physical-device `MediaCodec`, `AudioTrack`, Android clipboard policy, Quick Settings tile, Shizuku, gestures and live phone↔PC networking.

## [2612.31.1] - 2026-12-31

### Full-codebase audit hardening — Android + Rust
- **Android (pure Kotlin, `2612.31.1` / `versionCode 26123101`):**
  - Added `TrackpadScroller` (two-finger vertical scroll + right-click gestures) with 3 JVM tests; fixed missing trackpad state fields in `PcMirrorActivity`; reset terminal mirror/HUD state; hardened H.264 `MediaCodec` framing and SPS/PPS handling; capped mirror payloads at 8 MiB.
  - Transfer sanitizer now truncates to 255 UTF-8 bytes on a code-point boundary (matching Rust and ext4 limits); overlong unterminated headers are rejected; 10 GiB cap and zip limits enforced; receives use atomic temp files and safe zip staging; pulls check free space; uploads read and validate `FILE_ACK` delivery receipts.
  - Storage permissions cover Android 8–10 legacy prompt and Android 11+ All Files Access; removed exported `ClipboardReceiver` and unused manifest permissions; fixed folder-picker auto-open.
  - Release builds fail hard if release signing secrets/keystore are missing (no silent debug signing) and lint runs with `abortOnError = true`; 31 JVM unit tests pass.
- **Rust core/protocol/media (`celsuite-*`):**
  - Atomic temp-file receives and pulls (existing targets survive failed transfers), 10 GiB cap on pulls, end-to-end `FILE_ACK` emit/read for files and folders, pre-connect cancellation checks.
  - Zip extraction validates every entry (size + CRC) before touching disk and extracts through a staging directory without following pre-existing symlinks.
  - Strict newline enforcement at the 4096-byte header cap; filename truncation uses 255 UTF-8 bytes; clipboard datagrams accept the full IPv4 payload (65,507 bytes) with send-size checks and per-sender heartbeat debounce; unique fsynced atomic settings saves.
  - H.264 server creates the encoder before sending the `CELH` header, surfaces capture-source startup failures and counts one access unit per frame; input listener clamps socket timeouts and joins cleanly.
- **Rust desktop app (`celsuite-p2p`, `2612.31.1`):**
  - `MirrorClient::stop` joins its reader thread; control/terminal events are never dropped; failed streams release the client and clear stale textures; phone presence expires after 15 s; “Use IP” updates all host fields and persists.
  - `auto_reconnect` now auto-starts background services on launch (relabelled), `logging_enabled` gates logging, folder zipping runs on a background thread, and ARM/unknown architectures no longer select x86_64 scrcpy assets.
  - Docs/UI copy now states when port/codec/FPS changes take effect (restart the service/stream).
- **Rust tests:** `cargo check --workspace` and `cargo test --workspace` pass — 334 tests (2 display-only ignored, 1 doc-test); Linux release binary built and smoke-launched under Xvfb.
- **Known limits:** still no hardware smoke test for `MediaCodec`, `AudioTrack`, Android clipboard policy, Quick Settings tile, Shizuku wireless ADB, two-finger gestures, Windows/macOS builds or live phone↔PC networking. PC clipboard access remains synchronous on the UI thread.

## [2612.31.0] - 2026-12-31

### Android — Public-Release Overhaul (pure Kotlin)
- **Branded startup & onboarding:** logo splash, 4-step first-run wizard with full Terms & Privacy text, decline/uninstall flow, About / Help / Legal screens.
- **Liquid-glass Material 3 UI:** rewritten layouts, aurora backdrop, glass cards, vector icons and themed in-app Snackbar notices replacing every native Toast; no checkboxes (themed selector circles).
- **Watch PC mirror:** H.264 (`CELH`, TCP 5564) decoded via `MediaCodec` to a Surface (SPS/PPS passed as `csd-0`/`csd-1`) with automatic MJPEG (`CELJ`, TCP 5563) fallback; direct touch or trackpad, keyboard forwarding, stereo audio loopback (UDP 5561), fit/fill, rotate and HUD hide/show.
- **Virtual gamepad:** FPS / MOBA / Classic presets, WASD stick, hold-to-play keys and mouse buttons, opacity levels, edit mode (drag + pinch resize) persisted per preset.
- **File hub:** Device / Received Vault / PC Share tabs; multi-select send, SAF folder zip upload, list + download PC-shared files (`FILE_LIST` / `FILE_GET`) into the vault; phone-side `TransferServer` answers the same protocol.
- **Settings & linking:** all 8 ports editable and applied live, optional Shizuku wireless-ADB helper, persisted diagnostics logs.
- **Branding:** app ID `HenryJayZ.CelSuite.P2P_Mirror`, label `Cel.P2P Mirror`, adaptive icon from `icon.webp` on `#120B24`, versionCode `26123100`, versionName `2612.31.0`.
- **Release signing & tests:** signed APK verified with `apksigner` (v2, certificate SHA-256 `C6:D1:09:AA:C1:0B:A1:AC:E8:BE:C6:27:8C:EB:77:24:19:5F:2D:FD:D3:90:D2:EE:48:57:50:DE:5A:FF:0F:DC:4`); 24 JVM unit tests pass.
- **⚠️ Migration:** `v2612.30.0` APK was debug-signed with an unavailable key — uninstall it once before installing `v2612.31.0`.
- **Not exercised on hardware:** real `MediaCodec` decode, audio playback, clipboard policy, Quick Settings tile, Shizuku wireless ADB and multi-device networking still need a smoke test on a physical device (no device/emulator was attached to the build environment).

## [2612.30.0] - 2026-12-30

### PC — Rust GUI
- Frameless liquid-glass egui shell with aurora wallpaper, particles, animated widgets and a Linux launcher.
- Published Linux binary `CelSuite-P2P-v2612.30.0-linux-x86_64`; Rust protocol/media/input/audio/transfer core crates.

## [269.11.0] - 2026-09-03

### Ecosystem & Rebranding
- Rebranded official suite to **CelSuite - Scrcpy Heartbeat** (`HenryJayZ.CelSuite.ScrcpyHeartbeat`)
- Created clean, unified branding with high-resolution iconography (`icon.png`, `icon.ico`)

### Windows 10/11 Native Support
- Added dedicated GitHub Actions Windows CI runner compiling both Portable (`.exe`) and Standalone (`.zip`) releases
- Suppressed all background console windows (`CREATE_NO_WINDOW`) for silent, flicker-free ADB execution
- Added automatic `--assume-yes-for-downloads` and `--windows-console-mode=disable` for Nuitka packaging

### Android Client
- Added Samsung One UI / Android Quick Settings Tile (`ScrcpyTileService`) for one-tap mirroring toggles
- Implemented `p4a.hook` build pipeline injecting `<service>` definitions directly before `</application>`
- Added bi-directional clipboard sync listener via broadcast receiver
- Added custom Mobile CelWeave wallpaper with adjustable stretch/zoom scaling

### Desktop GUI (PySide6)
- Implemented strictly-typed Qt Queued Signals (`_sig_telemetry_ready`) for cross-thread telemetry updates
- Fixed stat card hardware dashboard values (Battery, Temperature, Latency, Resolution, Model)
- Added dedicated Send Clipboard action in both Mirroring and Transfer tabs
- Cleaned and modernized GitHub Actions cloud build pipeline with Beauty Releases page

## [268.03.17] - 2026-08-03

### Architecture
- Complete restructure from flat monolith files into a proper Python package (`src/`)
- Split 669-line `main.py` into 15+ focused modules under `src/`
- Created dedicated sub-packages: `networking/`, `transfer/`, `ui/`, `ui/widgets/`
- Single source of truth for all constants, ports, and protocol identifiers
- Unified thread-safe configuration system with atomic writes and schema versioning
- Centralized logging with `RotatingFileHandler` and Qt signal bridge

### Networking
- Added connection state machine: DISCONNECTED → DISCOVERING → CONNECTING → CONNECTED → MIRRORING
- Heartbeat debouncing prevents rapid re-connection attempts
- ADB device cache (2-second TTL) reduces subprocess overhead
- Batched hardware queries: single ADB shell call instead of 4 sequential ones
- Subnet scanner uses `ThreadPoolExecutor(50)` instead of 254 raw threads
- Early termination on subnet scan when first device is found
- Graceful shutdown for all network listeners with socket cleanup

### File Transfer
- Filename sanitization prevents path traversal attacks
- Filesize validation and disk space checking before receive
- Transfer cancellation support
- Increased chunk size from 64KB to 256KB for better throughput
- Server accepts concurrent connections via ThreadPoolExecutor
- Partial file cleanup on failed transfers
- Fixed zero-division in ETA calculation

### Desktop GUI (PyQt6)
- New "Midnight Emerald" dark theme with centralized QSS stylesheet
- Custom-styled scrollbars, tooltips, menus, and progress bars
- Connection duration timer ("Connected for 2h 15m")
- Custom keycode input for sending arbitrary Android keycodes
- "Open URL on Phone" feature exposed in the GUI
- Disconnect button for intentional disconnection
- Collapsible log panel with copy/clear buttons
- Window position/size persistence across sessions
- Menu bar with keyboard shortcuts (Ctrl+Q, F5)
- Status bar with live connection state indicator
- Exit confirmation when device is connected
- Fixed PullScreen signal stacking bug (itemClicked reconnected on every refresh)

### Android App (Kivy)
- Fixed socket leak in heartbeat loop (was creating a new socket every 4 seconds)
- Fixed socket leak in discovery listener (missing cleanup on exit)
- Fixed stale `_active_transfer_screen` global reference
- Replaced all bare `except: pass` blocks with specific exception types and logging
- Added Android back button navigation handling
- Added screen slide transitions
- Improved log rotation (size-based truncation instead of line counting)

### Build System
- Removed unused `requests` dependency
- Fixed CI: removed Android-only `pyjnius` from PC build
- `compile_nuitka.py` auto-detects Python instead of hardcoded venv path
- Comprehensive `.gitignore` with proper artifact exclusions
- Phone simulator now uses argparse with `--ip`, `--port`, `--continuous` flags

### Code Quality
- Type hints on all function signatures
- Docstrings on all public classes and methods
- Eliminated 20+ bare `except: pass` blocks
- Removed global mutable state (`global _log_panel`, etc.)
- All imports at module top level (no mid-function imports except platform-specific)
- Consistent error handling with specific exception types
- Global crash handler via `sys.excepthook`
