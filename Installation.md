# Installation

| System | Build |
| --- | --- |
| Windows x64 | [Preview 5 setup](https://github.com/AceMedia/iga-browser/releases/tag/v0.1.0-preview.5). A per-user `.exe` with a bundled runtime and Start menu entry. |
| Apple Silicon macOS | The ARM64 ZIP from a successful [Desktop builds](https://github.com/AceMedia/iga-browser/actions/workflows/build.yml) run. |
| Intel macOS | The x64 ZIP from the same workflow. |
| Linux x64 | The Linux `.tar.gz` in the Linux x64 CI artifact. Extract it and run `IGA/IGA`. |
| Ubuntu on WSL 2 | Follow [Windows and WSL](https://github.com/AceMedia/iga-browser/wiki/Windows-and-WSL). |
| uConsole or Ace OS | Follow [AIO and Ace OS](https://github.com/AceMedia/iga-browser/wiki/AIO-and-Ace-OS). |

Development artifacts on GitHub Actions require sign-in and expire. The macOS app is ad-hoc signed and awaits notarisation. The desktop builds above have their own architectures. The uConsole uses its system Qt packages through AIO.

The [website](https://iga.acemedia.ninja/#builds) highlights a matching build when the browser identifies your architecture.
