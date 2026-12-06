<div align="center">

  <!-- Ganti URL gambar di bawah dengan path logo HelioWave kamu di repo, misal: assets/logo.png -->
  <img src="assets/heliowave_logo.png" alt="HelioWave Logo" width="120" height="120" />

  <h1>🌊 HelioWave</h1>

  <p>
    <strong>A sleek, privacy-focused desktop music player with YouTube Music and local audio support.</strong>
  </p>

  <!-- Badges -->
  <p>
    <a href="https://github.com">
      <img src="https://shields.io" alt="Release" />
    </a>
    <a href="LICENSE">
      <img src="https://shields.io" alt="License" />
    </a>
    <img src="https://shields.io" alt="Platform" />
    <img src="https://shields.io" alt="Tech Stack" />
  </p>

  <p>
    <a href="#-features">Features</a> •
    <a href="#-screenshots">Screenshots</a> •
    <a href="#-installation">Installation</a> •
    <a href="#-build-from-source">Build</a> •
    <a href="#-license--attribution">License</a>
  </p>

</div>

---

> [!IMPORTANT]
> **Unofficial Desktop Port & Trademark Notice**
> **HelioWave** is an independent community port bringing the [ArchiveTune](https://github.com) engine to PC. 
> - This project is **not affiliated with, endorsed by, or maintained by** the official ArchiveTune team.
> - All original ArchiveTune™ trademarks, logos, and icons have been replaced with original **HelioWave** assets.

---

## ✨ Features

| Category | Capabilities |
| :--- | :--- |
| **🎵 Playback & Audio** | Ad-free YouTube Music streaming, local audio playback, SponsorBlock integration, crossfade, and EBU R128 loudness normalization. |
| **🎤 Lyrics & Discovery** | Real-time synced lyrics, word-by-word karaoke mode, lyrics translation/romanization, and built-in music recognition. |
| **🎨 Desktop UI** | Modern Material 3 expressive interface, album-art dynamic color theming, custom player styles, and responsive widescreen layouts. |
| **🔄 Sync & Integration** | YouTube Music account sync, Spotify playlist import, Last.fm / ListenBrainz scrobbling, and Discord Rich Presence. |

---

## 📸 Screenshots

<div align="center">
  <!-- Ganti dengan screenshot tampilan desktop HelioWave nanti -->
  <img src="assets/preview_main.png" alt="HelioWave Desktop Preview" width="85%" />
</div>

---

## 📥 Installation

1. Navigate to the [**Releases**](https://github.com) page.
2. Download the installer or portable archive for your operating system:
   - **Windows:** `HelioWave-Setup-x64.exe` or `.zip`
   - **macOS:** `HelioWave-universal.dmg`
   - **Linux:** `HelioWave-x86_64.AppImage` or `.deb`
3. Run the application and sign in to your YouTube Music account (optional) or point it to your local music folder.

---

## 🛠️ Build from Source

<details>
<summary><b>Click to expand build instructions</b></summary>
<br />

### Prerequisites
- **JDK 17** or higher
- **Gradle** (included via wrapper)

### Steps
```bash
# 1. Clone the repository
git clone https://github.com
cd HelioWave

# 2. Run the desktop application in development mode
./gradlew run

# 3. Package native desktop distributable
./gradlew packageDistributionForCurrentOS
```

</details>

---

## ⚖️ License & Attribution

- **License:** Distributed under the **GNU General Public License v3.0 (GPLv3)**. See [`LICENSE`](LICENSE) for full details.
- **Upstream Engine:** Built upon the open-source codebase of [**ArchiveTune**](https://github.com) by Rukamori and contributors (originally derived from Metrolist).

<div align="center">
  <br />
  <sub>If you enjoy using <b>HelioWave</b> on your desktop, consider leaving a ⭐ on this repository!</sub>
</div>
