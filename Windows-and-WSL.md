# Windows and WSL

## Windows

Download **IGA-Setup-windows-x64.exe** and **SHA256SUMS** from the same [release](https://github.com/AceMedia/iga-browser/releases). From your download directory in PowerShell, compare the printed hash with the one in **SHA256SUMS**.

```powershell
Get-FileHash .\IGA-Setup-windows-x64.exe -Algorithm SHA256
```

The preview installer is unsigned. A matching checksum checks the installer against the release file. Windows can still show an unknown publisher or SmartScreen warning. Setup installs for the current user. After installation, open **IGA Browser** from Start. To remove it, use **Settings → Apps → Installed apps**.

![Windows Preview 4 showing the globe, tabs and tab close buttons](https://raw.githubusercontent.com/wiki/AceMedia/iga-browser/img/windows-preview-4.png)

Windows 11 draws its native border and rounded corners around IGA’s custom title bar. The title bar and address bar use the same height and icon size. Drag from blank space in the title bar to move the window. Tabs and buttons keep their own click actions. Drag web tabs to reorder them in the top strip or sidebar. The shield next to + opens a private tab in the same window.

## Updates

I’ve added automatic Windows update checks at startup and every hour while IGA is open. You can check any time from **Help → Check for updates**, or turn the automatic check off in Help.

Accept the download and IGA checks it against the published SHA-256 digest. A download icon and progress indicator appear in the title bar for updates and file downloads. Choose **Help → Restart to update** to install and reopen IGA, or keep browsing and let it apply after you close the app. After a successful upgrade, IGA opens the changelog in a new tab.

Windows updates download the full installer and apply it over the existing installation; browser profile data is stored separately. From Preview 19, setup runs more quietly. If another IGA session is still running, close it and retry; the verified download is kept for another attempt. The improved diagnostics and cleanup apply after Preview 19 has been installed.

From Preview 20, launching IGA again asks an existing window or update warning to come forward. If the existing process cannot be contacted, IGA explains that the profile is already in use. The update log can also identify when IGA did not close in time for setup.

From Preview 21, the updater also checks IGA's own packaged Qt helper processes before starting setup. If a session is still active, close it and retry. A stale orphan is handled only after additional ownership and age checks.

**Help → Update log** shows the last 40 update events kept on this PC. It shows whether setup succeeded, whether IGA opened again, and whether the changelog loaded. Updates started from Preview 10 or later also identify when the updater itself relaunched IGA.

## Ubuntu on WSL 2

Install [WSL with Linux GUI support](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps) and start an Ubuntu WSL 2 distribution. Run the following inside Ubuntu.

```sh
curl -fLO https://iga.acemedia.ninja/assets/install-iga-wsl.sh
sh install-iga-wsl.sh
```

The script installs to your Linux home directory. Test with `~/.local/bin/iga-browser`. In the Windows IGA app, open the **WSL** icon and select your distribution. The Windows and Linux apps keep separate profiles.
