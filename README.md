<div align="center">

# Insomnia Host 🌙

<img src="includes/assets/icons/insomnia.png" width="180" alt="Insomnia Host logo">

**A purple-themed, Insomnia-branded PlayStation 4 exploit host.**

Based on [WebKitty](https://github.com/ArabPixel/WebKitty) by ArabPixel and contributors.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

</div>

---

## About

Insomnia Host is a branded fork of WebKitty. It retains the upstream project's exploit-host functionality and adds Insomnia visual identity, including the `#A75ED6` purple accent, custom logo, favicon, page metadata, and host labels.

## Features

- Firmware and console detection
- Supported WebKit and kernel exploit chains included by the upstream project
- Payload loading and GoldHEN/HEN options
- Firmware-based offline caching
- Theme, layout, and language customization
- Local hosting and network features supported by the upstream project

**Compatibility:** Refer to the upstream [WebKitty README](https://github.com/ArabPixel/WebKitty) and the included source for the current firmware support matrix. Do not assume every exploit or payload works on every console.

## Hosting

1. Extract the repository.
2. Serve the `Insomnia-Host` directory using a static web server.
3. Open the host from the PS4 browser or another supported browser.
4. For offline caching, use the host's built-in **Update Cache** control.

For local hosting and build details, see the upstream WebKitty documentation and `package.json`.

## Credits and licence

This project is based on **WebKitty** by **ArabPixel** and its contributors. Original exploit implementations, payloads, and third-party components remain credited to their respective authors in the source files and upstream project.

This fork is distributed under **AGPL-3.0-or-later**. The original licence and applicable notices are retained in `LICENSE`. If you distribute a modified version, comply with the AGPL requirements, including providing the corresponding source.
