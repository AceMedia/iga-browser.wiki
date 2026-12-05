# Installation

## Choose a browsing setup

IGA offers **Regular browsing**, **Private-focused browsing** and **Custom setup**
on the first launch and after upgrading an existing profile that has yet to run setup.
Regular browsing keeps site logins and enables local history suggestions.
Private-focused browsing uses temporary site data and turns off history and tab
restoration. Custom setup lets you choose storage, tracking, history and search.
Open **Settings → Browser setup** to revisit these choices. The panel uses the active IGA theme at first launch and from Settings. [Setup walkthrough (GIF)](https://iga.acemedia.ninja/assets/preview36/setup.gif)

| System | Build |
| --- | --- |
| Windows x64 | [Preview 17 setup](https://github.com/AceMedia/iga-browser/releases/tag/v0.1.0-preview.17). A per-user `.exe` with a bundled runtime and Start menu entry. |
| Apple Silicon macOS | [Apple Silicon ZIP](https://github.com/AceMedia/iga-browser/releases/download/v0.1.0-preview.17/IGA-macos-arm64.zip). |
| Intel macOS | [Intel ZIP](https://github.com/AceMedia/iga-browser/releases/download/v0.1.0-preview.17/IGA-macos-x64.zip). |
| Linux x64 | [Linux x64 archive](https://github.com/AceMedia/iga-browser/releases/download/v0.1.0-preview.17/IGA-linux-x64.tar.gz). Extract it and run `IGA/IGA`. |
| Ubuntu on WSL 2 | Follow [Windows and WSL](https://github.com/AceMedia/iga-browser/wiki/Windows-and-WSL). |
| uConsole or Ace OS | Follow [AIO and Ace OS](https://github.com/AceMedia/iga-browser/wiki/AIO-and-Ace-OS). |

Development artifacts on GitHub Actions require sign-in and expire. The macOS app is ad-hoc signed and awaits notarisation. The desktop builds above have their own architectures. The uConsole uses its system Qt packages through AIO.

The [website](https://iga.acemedia.ninja/#builds) highlights a matching build when the browser identifies your architecture.
