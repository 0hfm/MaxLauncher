<div align="center">

<img src="readme/logo.png" alt="MaxLauncher" width="112" height="112">

# MaxLauncher

Launcher for Minecraft: Java Edition on Windows.

[![Latest release](https://img.shields.io/github/v/release/0hfm/MaxLauncher?label=release&color=3c8527)](https://github.com/0hfm/MaxLauncher/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4)
![License](https://img.shields.io/badge/license-proprietary-555555)

</div>

---

## Table of Contents

1. [Download and Installation](#1-download-and-installation)
2. [System Requirements](#2-system-requirements)
3. [Updates](#3-updates)
4. [Privacy Policy](#4-privacy-policy)
5. [Network Connections](#5-network-connections)
6. [Data Stored on Your Computer](#6-data-stored-on-your-computer)
7. [Uninstallation](#7-uninstallation)
8. [Terms of Use](#8-terms-of-use)
9. [Disclaimer](#9-disclaimer)
10. [Trademarks](#10-trademarks)
11. [Security](#11-security)
12. [Support](#12-support)

---

## 1. Download and Installation

Official builds are published only on the [Releases](https://github.com/0hfm/MaxLauncher/releases/latest) page of this repository. Do not download MaxLauncher from any other source.

| File | Description |
|---|---|
| `MaxLauncher-Setup-<version>.exe` | Installer. Recommended for most users. |
| `MaxLauncher-<version>.zip` | Portable package. Extract it and run `MaxLauncher.exe`. |

The installer installs MaxLauncher for the current user in `%LOCALAPPDATA%\Programs\MaxLauncher`. Administrator rights are not required. It creates a Start menu entry and, optionally, a desktop shortcut.

MaxLauncher is not yet signed with a code-signing certificate. Windows SmartScreen may therefore show a warning the first time the program is run. Select **More info**, then **Run anyway**.

## 2. System Requirements

| Component | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Disk space | At least 1 GB free for game files and the Java runtime |
| Network | Internet connection required to install and update game versions |
| Account | A valid copy of Minecraft: Java Edition |

## 3. Updates

MaxLauncher checks for new versions only when you request it, from **Settings > About > Check for updates**. If a newer version is available, it is downloaded from this repository and installed after your confirmation. Your settings, accounts, worlds and installed game versions are preserved.

## 4. Privacy Policy

MaxLauncher is designed to collect as little data as possible.

- **No telemetry.** MaxLauncher does not collect usage statistics, analytics, crash reports or any other telemetry.
- **No personal data is transmitted.** Player names, profile pictures, settings and play time are stored only on your computer and are never sent to the developer or to third parties.
- **No passwords.** MaxLauncher uses offline profiles and never asks for, stores or transmits passwords.
- **No advertising and no tracking.** MaxLauncher contains no advertisements, trackers or third-party SDKs.

When MaxLauncher connects to the services listed in Section 5, those services receive the technical information that is part of any internet connection, such as your IP address and the request made. Their handling of that information is governed by their own privacy policies.

## 5. Network Connections

MaxLauncher connects only to the following services, and only for the purpose indicated.

| Service | Host | Purpose |
|---|---|---|
| Mojang | `piston-meta.mojang.com`, `launchermeta.mojang.com`, `resources.download.minecraft.net` | Version list, game files, assets and Java runtime |
| Mojang | `launchercontent.mojang.com` | Minecraft news shown on the home page |
| Fabric | `meta.fabricmc.net`, `maven.fabricmc.net` | Fabric mod loader |
| Forge | `files.minecraftforge.net`, `maven.minecraftforge.net` | Forge mod loader |
| NeoForge | `maven.neoforged.net` | NeoForge mod loader |
| GitHub | `api.github.com`, `github.com` | Update check and download, on request only |
| Microsoft, Cloudflare | `www.msftconnecttest.com`, `www.cloudflare.com` | Connectivity check, only after a failed download |

All connections use HTTPS, except the Microsoft connectivity check, which transfers no data other than the request itself. Links to Discord in the launcher open in your web browser and are never contacted automatically.

## 6. Data Stored on Your Computer

All MaxLauncher data is stored locally in the following folder:

```
%USERPROFILE%\.maxlauncher
```

| Location | Content |
|---|---|
| `config.json` | Settings, profiles and play time |
| `avatars\` | Profile pictures you have chosen |
| `game\` | Game versions, libraries, assets, Java runtimes, worlds, mods and resource packs |
| `update\` | Temporary files used while installing an update |

You can open this folder from **Settings > About > Data folder**. You may delete it at any time. Doing so permanently removes all settings, profiles and worlds.

## 7. Uninstallation

Open **Settings > Apps > Installed apps** in Windows, select **MaxLauncher**, then **Uninstall**. The uninstaller removes the program files. Your data folder, including your worlds, is kept. To remove it as well, delete `%USERPROFILE%\.maxlauncher` manually.

If you use the portable package, delete the folder where you extracted it.

## 8. Terms of Use

By downloading, installing or using MaxLauncher, you agree to the following terms.

1. MaxLauncher is provided free of charge for personal, non-commercial use.
2. You may not sell, rent, sublicense or redistribute MaxLauncher, in whole or in part, without the prior written permission of the copyright holder. Linking to this repository is permitted.
3. You may not modify, decompile or reverse engineer MaxLauncher, except where such restriction is prohibited by applicable law.
4. You are responsible for complying with the [Minecraft End User License Agreement](https://www.minecraft.net/eula) and the [Microsoft Services Agreement](https://www.microsoft.com/servicesagreement). MaxLauncher does not grant any right to play Minecraft. You must own a valid copy of Minecraft: Java Edition.
5. Third-party mod loaders and content downloaded through MaxLauncher remain subject to their own licenses.

## 9. Disclaimer

MaxLauncher is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the copyright holder be liable for any claim, damages or other liability, including loss of data or game worlds, arising from, out of or in connection with the software or its use. Back up your worlds regularly.

## 10. Trademarks

MaxLauncher is not an official Minecraft product. It is not approved by or associated with Mojang AB or Microsoft Corporation. Minecraft is a trademark of Mojang AB. Windows is a trademark of Microsoft Corporation. Fabric, Forge and NeoForge are the property of their respective owners. All other trademarks belong to their respective owners.

## 11. Security

If you find a security vulnerability, do not open a public issue. Report it privately through [GitHub Security Advisories](https://github.com/0hfm/MaxLauncher/security/advisories/new). Only files downloaded from the official Releases page of this repository are genuine.

## 12. Support

To report a bug or request a feature, open an issue on the [Issues](https://github.com/0hfm/MaxLauncher/issues) page. Include your MaxLauncher version, your Windows version and a description of the problem.

---

<div align="center">

Copyright &copy; 2026 0hfm. All rights reserved.

<sub>MaxLauncher and its logo are the property of the copyright holder.</sub>

</div>
