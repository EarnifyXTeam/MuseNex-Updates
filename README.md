<div align="center">

<img src="assets/musenex-banner.jpg" alt="MuseNex by EarnifyX Automation" width="880" />

<br />

<img src="assets/musenex-logo.png" alt="MuseNex logo" width="96" />

# MuseNex

### One App. Multiple Muse Accounts. Smarter Management.

**Official Releases & Updates Hub by EarnifyX Automation**  
Fast, isolated, local-first multi-account desktop & mobile client for Muse.

<br />

[![Latest Release](https://img.shields.io/github/v/release/EarnifyXTeam/MuseNex-Updates?style=for-the-badge&color=2563eb&label=Latest%20Release)](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest)
[![Download Windows](https://img.shields.io/badge/Windows-x64%20Installer-0ea5e9?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest)
[![Download Android](https://img.shields.io/badge/Android-APK-10b981?style=for-the-badge&logo=android&logoColor=white)](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest)
[![License](https://img.shields.io/badge/License-Apache_2.0-6366f1?style=for-the-badge)](LICENSE)

<br />

[![Source Code](https://img.shields.io/badge/Source%20Code-EarnifyXTeam%2FMuseNex-181717?style=flat-square&logo=github)](https://github.com/EarnifyXTeam/MuseNex)
[![All Releases](https://img.shields.io/github/downloads/EarnifyXTeam/MuseNex-Updates/total?style=flat-square&color=22d3ee&label=Downloads)](https://github.com/EarnifyXTeam/MuseNex-Updates/releases)
[![Stars](https://img.shields.io/github/stars/EarnifyXTeam/MuseNex-Updates?style=flat-square&color=f59e0b)](https://github.com/EarnifyXTeam/MuseNex-Updates/stargazers)

**[⬇️ Download](#-download)** · **[✨ Highlights](#-why-musenex)** · **[🔐 Verify Checksums](#-verify-integrity-sha-256)** · **[❓ FAQ](#-faq--troubleshooting)** · **[🙏 Credits](#-credits--license)**

</div>

---

> [!WARNING]
> **Unofficial Client:** MuseNex is an **unofficial** client maintained by **EarnifyX Automation** and is **not affiliated with or endorsed by Muse, Meta, or any service provider**. Use at your own risk and review each provider's terms of service before signing in.
>
> **Unsigned Installers:** Community builds may not carry a paid OS code-signing certificate yet. Windows SmartScreen may show a warning — click **More info → Run anyway** only after downloading from this official repository and verifying the SHA-256 checksum below.

---

## ✨ Why MuseNex

<table>
<tr>
<td align="center" width="25%">

### 👥 Multi-Account
Switch between multiple Muse accounts in one click — no browser tab chaos.

</td>
<td align="center" width="25%">

### 🗂️ Strictly Isolated
Each account keeps its own cookies, storage, and session data completely separate.

</td>
<td align="center" width="25%">

### ⚡ Built with Tauri 2
Lightweight Rust + React 19 native performance on Windows and Android.

</td>
<td align="center" width="25%">

### 🔒 Security-First
Local-first SQLite storage, strict TLS checks, and mandatory SHA-256 update verification.

</td>
</tr>
</table>

---

## ⬇️ Download

Always grab installers from the **[official Releases page](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest)**:

| Platform | Package | Requirements | Link |
| :--- | :--- | :--- | :--- |
| **🪟 Windows (x64)** | `MuseNex_<version>_x64-setup.exe` | Windows 10 / 11 (64-bit), WebView2 | [Download Latest](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest) |
| **🤖 Android** | `MuseNex_<version>_android.apk` | Android 7.0+ (API 24+), `arm64-v8a` | [Download Latest](https://github.com/EarnifyXTeam/MuseNex-Updates/releases/latest) |
| **💻 Source Code** | Full repository & CI workflows | Node.js 22+, Rust 1.85+ | [EarnifyXTeam/MuseNex](https://github.com/EarnifyXTeam/MuseNex) |

> [!TIP]
> **In-app Updates:** MuseNex automatically checks this repository for new releases using `latest.json` (or the GitHub Releases API fallback) and refuses to install any package without a valid **SHA-256** checksum match.

---

## 🔐 Verify Integrity (SHA-256)

Before installing manually downloaded builds, compare your file's hash against the `sha256` published in the release notes or `latest.json`.

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
Get-FileHash .\MuseNex_0.9.5_x64-setup.exe -Algorithm SHA256
```

</details>

<details>
<summary><b>Linux / macOS</b></summary>

```bash
sha256sum MuseNex_0.9.5_android.apk
# or on macOS:
shasum -a 256 MuseNex_0.9.5_android.apk
```

</details>

---

## 🔄 Release Manifest Schema

<details>
<summary><b>For maintainers: <code>latest.json</code> format used by MuseNex updater</b></summary>

Attach `latest.json` to each GitHub Release on this repository:

```json
{
  "version": "0.9.5",
  "notes": "Release notes summary...",
  "pub_date": "2026-12-21T00:00:00Z",
  "release_page_url": "https://github.com/EarnifyXTeam/MuseNex-Updates/releases/tag/v0.9.5",
  "platforms": {
    "windows": {
      "url": "https://github.com/EarnifyXTeam/MuseNex-Updates/releases/download/v0.9.5/MuseNex_0.9.5_x64-setup.exe",
      "sha256": "<64-char-lowercase-sha256>",
      "filename": "MuseNex_0.9.5_x64-setup.exe"
    },
    "android": {
      "url": "https://github.com/EarnifyXTeam/MuseNex-Updates/releases/download/v0.9.5/MuseNex_0.9.5_android.apk",
      "sha256": "<64-char-lowercase-sha256>",
      "filename": "MuseNex_0.9.5_android.apk"
    }
  }
}
```

</details>

---

## ❓ FAQ & Troubleshooting

<details>
<summary><b>Windows SmartScreen says "Windows protected your PC"</b></summary>

Because community installers are currently unsigned, SmartScreen may display an unrecognized app notice. Confirm the download URL is `github.com/EarnifyXTeam/MuseNex-Updates`, verify the SHA-256 hash, then choose **More info → Run anyway**.

</details>

<details>
<summary><b>Android asks for permission to install unknown apps</b></summary>

Enable **Install unknown apps** for your browser or file manager (or for MuseNex when updating in-app). You can turn the permission off again after installation.

</details>

<details>
<summary><b>Where are bug reports and source code tracked?</b></summary>

All source code, build workflows, and technical documentation live in **[EarnifyXTeam/MuseNex](https://github.com/EarnifyXTeam/MuseNex)**. This repository (`MuseNex-Updates`) is dedicated strictly to official releases, binaries, and update metadata.

</details>

---

## 🙏 Credits & License

MuseNex is a rebranded and hardened derivative built by **EarnifyX Automation**:

- **Based on:** [MusePrime](https://github.com/shihabx01/museprime) by **Shihab Mahmud** (`shihabx01`)
- **Upstream project:** [Multi-Agent Account Manager (Diehao)](https://github.com/ldjx7/multi-agent-account-manager) by **ldjx7**

Licensed under the **Apache License 2.0** — all original copyright, license, and attribution notices are retained in [LICENSE](LICENSE). All third-party product names and trademarks belong to their respective owners.

---

<div align="center">

**MuseNex** · Maintained by **[EarnifyX Automation](https://github.com/EarnifyXTeam)**

[Releases](https://github.com/EarnifyXTeam/MuseNex-Updates/releases) · [Source Code](https://github.com/EarnifyXTeam/MuseNex) · [License](LICENSE)

</div>
