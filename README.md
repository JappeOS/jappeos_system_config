<h1 align="center">
  <img src="https://raw.githubusercontent.com/JappeOS/JappeOS/dev/Icons/jappeos-logo-banner-white-512.png" width="120"><br>
  jappeos_system_config
</h1>

<p align="center">
  <strong>Default system configurations for JappeOS.</strong>
</p>

<p align="center">
  <a href="./issues"><img src="https://img.shields.io/github/issues/JappeOS/jappeos_system_config?style=plastic&color=edda09"></a>
  <a href="./pulls"><img src="https://img.shields.io/github/issues-pr/JappeOS/jappeos_system_config?style=plastic&color=40a842"></a>
  <a href="./blob/main/LICENSE"><img src="https://img.shields.io/github/license/JappeOS/jappeos_system_config?style=plastic&color=9d09ed"></a>
  <img src="https://img.shields.io/badge/arch-x86__64-blue?style=plastic">
  <img src="https://img.shields.io/badge/status-experimental-orange?style=plastic">
  <a href="https://discord.gg/dRtU4HR"><img src="https://img.shields.io/discord/716673375946407972?style=plastic&color=3250a8"></a>
</p>

---

## Overview

Default system configurations for JappeOS. Contains system configuration files for various system components.
It provides base configurations applied to all JappeOS systems, and live configurations applied ontop of the base ones, for JappeOS live systems.

## Config naming convention

|Prefix             |Applied when?                              |
|-------------------|-------------------------------------------|
|`20-jappeos-*`     |Base OS configuration                      |
|`30-jappeos-live-*`|Live-specific configuration                |
|`10-jappeos-live-*`|Live preset overrides (first-match systems)|
|`60-90-*`          |Administrator configuration                |

## Features

* Provides base and live OS configuration for JappeOS.

## Role in the OS

Provides core system configuration files for JappeOS.

## Contributing

Contributions of all kinds are welcome and appreciated. You can help the project by:

- ⭐ Starring the repository to show your support
- 💖 Sponsoring the project (if available)
- 🐞 Reporting bugs via [GitHub Issues](./issues)
- 💡 Requesting or discussing new features

For code contributions, please see [`CONTRIBUTING.md`](./CONTRIBUTING.md) for guidelines.

## License

This repository is part of the JappeOS project and is licensed under the terms described in the [`LICENSE`](./LICENSE) file.