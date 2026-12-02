<div align="center">

<img src="https://github.com/SOHAYB-N13.png" width="92" alt="SOHAYB N13" />

# SOHAYB N13

**I build focused Windows desktop software with Python —
reliable under the hood, quiet on screen.**

</div>

I care about the parts of desktop software that are easy to notice only when they are wrong:
resumable transfers, progress that reflects reality, native Windows integration, and interfaces
that explain what the application is actually doing.

Right now I am building two tools: a download manager that treats a queue like a queue, and a
video player that treats playback as an engineering problem rather than a web page.

---

## Selected work

<img align="left" width="56" src="https://raw.githubusercontent.com/SOHAYB-N13/n13-download/main/assets/icons/icon-256.png" alt="N13 Download Manager icon" />

### [N13 Download Manager](https://github.com/SOHAYB-N13/n13-download)

A multi-threaded download manager for **Windows and Android** — real queue control, resume,
schedules, batch downloads, checksum verification, download groups, a tray icon and Chrome
integration.

**Windows** · **Android** · Python · Kotlin · SQLite

[Windows installer](https://github.com/SOHAYB-N13/n13-download/releases/latest/download/N13-Download-Manager-Setup.exe) · [Android APK](https://github.com/SOHAYB-N13/n13-download/releases/download/android-v1.1.5/N13-Download-Manager-Android-v1.1.5-release.apk) · [Repository](https://github.com/SOHAYB-N13/n13-download) · [Release notes](https://github.com/SOHAYB-N13/n13-download/releases)

<br clear="left" />

<img align="left" width="56" src="https://raw.githubusercontent.com/SOHAYB-N13/video-live-player/main/resources/logo.svg" alt="LiveStreamer logo" />

### [LiveStreamer](https://github.com/SOHAYB-N13/video-live-player)

A native Windows player for **live streams, direct video links and local media**. Built on
PySide6 with libVLC embedded in-process, plus subtitles, resume playback and eight interface
languages.

**Windows** · PySide6 · libVLC · SQLite

[Windows installer](https://github.com/SOHAYB-N13/video-live-player/releases/latest/download/LiveStreamer-Setup.exe) · [Repository](https://github.com/SOHAYB-N13/video-live-player) · [Release notes](https://github.com/SOHAYB-N13/video-live-player/releases)

<br clear="left" />

---

## How I work

- **Finish the state machine.** Pause, resume, retry and recovery should survive a restart —
  not just look correct until the window closes.
- **Make the interface honest.** Real progress, real errors, real connection status. If
  something is unknown, say so.
- **Use the platform properly.** Native windows, tray integration, protocol handlers and
  embedded media engines are part of the product, not decoration.

## Tools I reach for

`Python` · `PySide6` · `pywebview` · `libVLC` · `SQLite` · `JavaScript` · `Kotlin` ·
`Jetpack Compose` · `Win32 / WinRT` · `Inno Setup`

---

<div align="center">

**[All repositories](https://github.com/SOHAYB-N13?tab=repositories)** · **[N13 releases](https://github.com/SOHAYB-N13/n13-download/releases)** · **[LiveStreamer releases](https://github.com/SOHAYB-N13/video-live-player/releases)**

<sub>Thanks for stopping by. The source is open — start with a release, or read how it works.</sub>

</div>
