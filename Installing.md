# Installing

Download the build for your system from the [latest release](https://github.com/erikkubica/kybl/releases/latest).
Kybl then updates itself from GitHub Releases (see [[FAQ]]).

| System | Download | Notes |
| --- | --- | --- |
| macOS (Apple Silicon or Intel) | `.dmg` | First launch needs one extra click, below |
| Windows (64-bit) | `-setup.exe` or `.msi` | SmartScreen may warn, below |
| Linux | AppImage, `.deb` or `.rpm` | The AppImage updates itself |
| Android 7 or newer | `.apk` | Allow your browser to install apps |
| iPhone and iPad | `.ipa` | Sideloaded, below |

## macOS

Kybl is signed with its own certificate but not notarized by Apple, so the first launch asks once:

1. Open Kybl. macOS says it can't check it.
2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Updates keep the same signature, so you only do this once and the Keychain doesn't ask again for
your keys. When the Keychain asks for Kybl's key the first time, choose **Always Allow**.

## Windows

If SmartScreen shows "Windows protected your PC", click **More info → Run anyway**.

## Linux

Make the AppImage executable (`chmod +x Kybl*.AppImage`) and run it, or install the `.deb`/`.rpm`
as usual. Kybl keeps secrets with a key in your keyring, so it needs a Secret Service such as
**GNOME Keyring** or **KWallet**. Most desktops already have one.

## iPhone and iPad

The `.ipa` is unsigned, so it is installed with a sideloading app:

- In [AltStore](https://altstore.io) or [SideStore](https://sidestore.io), add this source and
  install Kybl from it. New releases then show up as updates:
  ```
  https://github.com/erikkubica/kybl/releases/latest/download/altstore-source.json
  ```
- Or install the `.ipa` with Sideloadly.

A free Apple ID signs apps for 7 days. AltStore and SideStore renew them on their own; if Kybl
stops opening, refresh it there.

## First launch

With no connections yet, Kybl offers two ways in:

- **Connect Kybl Storage**: 10 GB of free storage in the EU, with no keys to type.
- **New connection**: your own storage or server. See [[Connecting your storage|Connecting-your-storage]].

More in the manual: [Getting started](https://kybl.app/manual/#getting-started).
