# Windows and WSL

## Windows

Download **IGA-Setup-windows-x64.exe** and **SHA256SUMS** from the same [release](https://github.com/AceMedia/iga-browser/releases). From your download directory in PowerShell, compare the printed hash with the one in **SHA256SUMS**.

```powershell
Get-FileHash .\IGA-Setup-windows-x64.exe -Algorithm SHA256
```

Preview 2 is unsigned. A matching checksum checks the installer against the release file. Windows can still show an unknown publisher or SmartScreen warning. Setup installs for the current user. After installation, open **IGA Browser** from Start. To remove it, use **Settings → Apps → Installed apps**.

![Windows Preview 2 showing the icon-only header and start page](https://raw.githubusercontent.com/wiki/AceMedia/iga-browser/img/windows-preview-2.png)

## Ubuntu on WSL 2

Install [WSL with Linux GUI support](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps) and start an Ubuntu WSL 2 distribution. Run the following inside Ubuntu.

```sh
curl -fLO https://iga.acemedia.ninja/assets/install-iga-wsl.sh
sh install-iga-wsl.sh
```

The script installs to your Linux home directory. Test with `~/.local/bin/iga-browser`. In the Windows IGA app, open the **WSL** icon and select your distribution. The Windows and Linux apps keep separate profiles.
