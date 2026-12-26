<div align="center">

# `>_` NovoAnti

**Free Windows Anti-Detect Browser Profile Manager**  
*Powered by **Camoufox** & **Chromium** · Built by **NOVOZZO** / **KAVINDU IT SOLUTION***

[![Download Latest Release](https://img.shields.io/badge/DOWNLOAD-NovoAnti_v2.7.0-000000?style=for-the-badge&logo=windows&logoColor=00FF41)](https://github.com/novozzo1/NovoAnti/releases/latest)
[![Platform](https://img.shields.io/badge/PLATFORM-Windows_10%2F11_x64-000000?style=for-the-badge&logo=windows11&logoColor=FFB000)](https://github.com/novozzo1/NovoAnti/releases/latest)
[![Languages](https://img.shields.io/badge/UI-13_Languages-000000?style=for-the-badge&logoColor=00FF41)](https://github.com/novozzo1/NovoAnti/releases/latest)

</div>

> **Binary-only public release repository:** Source code is kept private. Anyone can download and run **NovoAnti** for free from the **[Releases](https://github.com/novozzo1/NovoAnti/releases/latest)** page.

---

## Features

- **Hacker-Terminal Interface** — Matte black (`#070908`), neon green (`#46FF5E`), JetBrains Mono typography, and zero clutter.
- **Isolated Browser Profiles** — Manage multiple independent browser profiles with separate cookies, fingerprints, and session storage.
- **Dual Engine Support** — Choose **Camoufox (Firefox)** or **Chrome (Chromium)** per profile.
- **Proxy & Geo Alignment** — HTTP / SOCKS5 proxy support with IP, timezone, and locale checking.
- **Cookie & Profile Portability** — Import/export cookies (JSON & Netscape `cookies.txt`) and profiles.
- **Local AI Integration (MCP)** — Connect Claude Desktop, Cursor, or VS Code to automate profiles locally.
- **13 Supported Languages** — Switch instantly between **English**, **සිංහල (Sinhala)**, **தமிழ் (Tamil)**, **हिन्दी (Hindi)**, **Español**, **Français**, **Deutsch**, **Português**, **Русский**, **中文 (简体)**, **日本語**, **العربية**, and **Tiếng Việt**.
- **Signed In-App Updates** — Built-in update checker verifies Ed25519-signed manifests and SHA-256 checksums before updating.

---

## Download & Run (Windows 10 / 11 64-bit)

1. Open the **[Releases](https://github.com/novozzo1/NovoAnti/releases/latest)** page and download **`NovoAnti-win64.zip`**.
2. Extract `NovoAnti-win64.zip` into its own folder (for example, `C:\NovoAnti\`).
3. *(Optional)* Verify `NovoAnti.exe` SHA-256 against [`SHA256SUMS.txt`](./SHA256SUMS.txt):
   ```powershell
   Get-FileHash .\NovoAnti.exe -Algorithm SHA256
   # Expected (v2.7.0): CDBF4DC3203618AD1A7F537EB4668F9A3B8954935C6E150C12A8ABD44B1047BC
   ```
4. Double-click **`NovoAnti.exe`** to launch.
   - Profiles, browser data, and logs are stored locally next to `NovoAnti.exe` (`profiles.json`, `camoufox_data/`, `logs/`).

> **Note:** Because the executable is currently unsigned, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Verify the SHA-256 checksum above, then click **More info → Run anyway**.

---

## Credits & License

- **Core Foundation & Attribution**: **NovoAnti** is built upon and improves the open-source **[FoxProfile](https://github.com/chienbm98/foxprofile)** project by **[@chienbm98](https://github.com/chienbm98)** (MIT License). Huge credit and thanks to FoxProfile for the underlying browser profile architecture and resources, which NovoAnti builds on with a custom terminal UI, English & සිංහල (Sinhala) localization, custom branding, and packaged Windows distribution.
- **License Notices**: See [LICENSE](./LICENSE) and [THIRD_PARTY_LICENSES.txt](./THIRD_PARTY_LICENSES.txt) for complete MIT and font license notices.
