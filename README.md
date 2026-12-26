<div align="center">

# `>_` NovoAnti

**Free Windows Anti-Detect Browser Profile Manager**  
*Powered by **Camoufox** & **Chromium** · Built by **NOVOZZO** / **KAVINDU IT SOLUTION***

[![Download Latest Release](https://img.shields.io/badge/DOWNLOAD-NovoAnti_v2.6.0-000000?style=for-the-badge&logo=windows&logoColor=00FF41)](https://github.com/novozzo1/NovoAnti/releases/latest)
[![Platform](https://img.shields.io/badge/PLATFORM-Windows_10%2F11_x64-000000?style=for-the-badge&logo=windows11&logoColor=FFB000)](https://github.com/novozzo1/NovoAnti/releases/latest)
[![Languages](https://img.shields.io/badge/UI-English_%7C_%E0%B7%83%E0%B7%92%E0%B6%82%E0%B7%84%E0%B6%BD-000000?style=for-the-badge&logoColor=00FF41)](https://github.com/novozzo1/NovoAnti/releases/latest)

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
- **Bilingual UI** — Instant switching between **English** and **සිංහල (Sinhala)**.

---

## Download & Run (Windows 10 / 11 64-bit)

1. Open the **[Releases](https://github.com/novozzo1/NovoAnti/releases/latest)** page and download **`NovoAnti-win64.zip`**.
2. Extract `NovoAnti-win64.zip` into its own folder (for example, `C:\NovoAnti\`).
3. *(Optional)* Verify `NovoAnti.exe` SHA-256 against [`SHA256SUMS.txt`](./SHA256SUMS.txt):
   ```powershell
   Get-FileHash .\NovoAnti.exe -Algorithm SHA256
   # Expected: 8C90986F71F64556C9BE7A2139F21B81A70201E715F925208D535582A7F4A4B5
   ```
4. Double-click **`NovoAnti.exe`** to launch.
   - Profiles, browser data, and logs are stored locally next to `NovoAnti.exe` (`profiles.json`, `camoufox_data/`, `logs/`).

> **Note:** Because the executable is currently unsigned, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Verify the SHA-256 checksum above, then click **More info → Run anyway**.

---

## Credits & License

- **Core Foundation & Attribution**: **NovoAnti** is built upon and improves the open-source **[FoxProfile](https://github.com/chienbm98/foxprofile)** project by **[@chienbm98](https://github.com/chienbm98)** (MIT License). Huge credit and thanks to FoxProfile for the underlying browser profile architecture and resources, which NovoAnti builds on with a custom terminal UI, English & සිංහල (Sinhala) localization, custom branding, and packaged Windows distribution.
- **License Notices**: See [LICENSE](./LICENSE) and [THIRD_PARTY_LICENSES.txt](./THIRD_PARTY_LICENSES.txt) for complete MIT and font license notices.
