# Ditin for desktop

[Tiếng Việt](README.md) · [Overview](https://ditin.net/en/download) · [Guides](https://ditin.net/en/guides)

Free app for Windows and Linux that gives each Chrome profile, each LDPlayer or BlueStacks window, or each app its own proxy, or sends the whole computer through one. It works with HTTP and SOCKS5 proxies you already have, from any provider.

**[Download for Windows](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin-Setup.exe)** · [Linux (.deb)](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin.deb) · [Linux (AppImage)](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin.AppImage)

![Apps and emulators screen of the Ditin app: 2 LDPlayer windows, each on its own proxy](anh/gia-lap.webp)

*Screenshots show the Vietnamese interface with sample data. The app also comes in English.*

## What the app does

### One proxy per emulator window

The app finds every emulator window running on Windows, even 2 windows of the same emulator, and sends each one through its own proxy. You do everything in the Ditin app and leave the emulator as it is: it needs no root, no ADB and no extra app inside. LDPlayer and BlueStacks work well; MEmu, Nox and MuMu are experimental.

[How to set a proxy for an emulator](https://ditin.net/en/guides/gia-lap)

### One proxy per Chrome profile

![Chrome profiles screen of the Ditin app: each profile has its own proxy, IP and time left](anh/ho-so-chrome.webp)

Create a Chrome profile for each account and give each profile its own proxy. Each profile keeps its own cookies and logins. If two profiles end up on the same IP, the app tells you.

[How to create Chrome profiles](https://ditin.net/en/guides/ho-so-chrome)

### Fixed ports for tools that can't take a proxy password

![Fixed ports screen of the Ditin app: one 127.0.0.1 port on one proxy, one on a group of 3 proxies](anh/cong-co-dinh.webp)

Your tool only has fields for address and port? Enter `127.0.0.1` and the port the app gives you. The address stays the same when you change the IP or swap the proxy.

[How to use fixed ports](https://ditin.net/en/guides/cong-co-dinh)

### One proxy for the whole computer

![Whole computer screen of the Ditin app: choose a proxy and block traffic when it fails](anh/ca-may.webp)

One switch sends every app on the computer through the proxy you choose. Chrome profiles and apps with their own proxy keep using it.

[How to set a proxy for the whole computer](https://ditin.net/en/guides/ca-may)

### Traffic is blocked when a proxy fails

If a proxy fails or expires, the profile, emulator window or app using it is cut off until you switch proxies, instead of going out on your computer's real IP.

## Which file to download

| Your computer | File | Features |
|---|---|---|
| Windows 10, 11 (64-bit) | `Ditin-Setup.exe` | All |
| Ubuntu 22.04, 24.04, Debian 12 (64-bit) | `Ditin.deb` | All except emulators (Windows only) |
| Other Linux (64-bit) | `Ditin.AppImage` | Chrome profiles and fixed ports |

To sign in to a Ditin account on Ubuntu 24.04, use the `.deb`. There is no macOS or phone version yet.

Each release also has files with a version number, `.sig` files and `latest.json`: the app uses them to update itself, so you don't need to download them.

## Install

**Windows:** open `Ditin-Setup.exe`. The app has no publisher code signature yet, so Windows may show "Windows protected your PC" the first time: click **More info**, then **Run anyway**. More steps are on the [download page](https://ditin.net/en/download#mo-lan-dau).

**Ubuntu, Debian:**

```bash
sudo apt install ./Ditin.deb
```

**AppImage:** needs the `libfuse2t64` package (Ubuntu 24.04) or `libfuse2` (Ubuntu 22.04, Debian 12).

```bash
chmod +x Ditin.AppImage
./Ditin.AppImage
```

## Check your download

Each release has a [`SHA256SUMS.txt`](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/SHA256SUMS.txt) file. Compute the code of the file you downloaded and look for it in the list; a matching line means the file is the one Ditin released.

```powershell
# Windows, in PowerShell
Get-FileHash .\Ditin-Setup.exe -Algorithm SHA256
```

```bash
# Linux
sha256sum Ditin.deb Ditin.AppImage
```

## FAQ

**Does the app cost anything?** No. Ditin earns from selling proxies, so the app shows a few buying tips that you can turn off in Settings.

**Can I use proxies from another provider?** Yes, and you don't need a Ditin account. With proxies from elsewhere the app limits how many apps can use them at the same time; with a Ditin proxy there is no limit.

**How does the app update?** It checks for new versions, downloads them, checks Ditin's signature and asks you to restart.

Need help? Open **Support** in the app or visit [ditin.net](https://ditin.net/en).

## Source code

This repository only holds the installers; the app's source code is not here. The network core shipped with the installer is a modified version of [sing-box](https://github.com/SagerNet/sing-box). Its source is at [ditin-net/ditin-router](https://github.com/ditin-net/ditin-router) under GPL-3.0-or-later.

LDPlayer, BlueStacks, MEmu, Nox, MuMu and Google Chrome are names of their respective owners. Ditin is not affiliated with them.
