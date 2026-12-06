Windows Preview 50 runs compatible Manifest V3 extensions in dedicated extension tabs.

1. Turn on **Keep site data** in your browsing setup.
2. Open **Settings → Chrome extensions → Manage extensions**. If the extension profile is off, choose **Restart now**. IGA restarts and reopens the manager automatically.
3. Open **Manage extensions** and choose **Get uBlock Origin Lite…** or **Get NordVPN…**. IGA downloads and verifies the Chrome Web Store package. Review the permissions and choose **Install and enable**.
4. Choose **Settings → Chrome extensions → New extension tab**, or right-click **+** and choose **New extension tab**. **Open controls** from the manager also opens or selects an extension tab. Use **Install unpacked…** for a local folder.

Extension tabs share their own site logins and storage. To pause extensions, turn off **Enable extension tabs** and confirm **Restart now**. IGA keeps installed extensions, their enabled states and their configuration for the next time you turn the feature on. Regular, Private and Tor tabs each continue to use their usual profiles.

uBlock Origin Lite and NordVPN run in IGA. On Windows Preview 50, use an extension tab for ad blocking or NordVPN routing.

![uBlock Origin Lite selected and enabled in the IGA extension manager](https://iga.acemedia.ninja/assets/preview42/extensions-installed.png)

[Install optional extensions (GIF)](https://iga.acemedia.ninja/assets/preview42/download-extensions.gif) · [Preview 42 guide](https://iga.acemedia.ninja/blog/install-optional-extensions/)

[Automatic restart walkthrough](https://iga.acemedia.ninja/blog/restart-for-extension-profile/)

### Use the extension toolbar

When an extension tab is active, enabled extensions have square buttons beside Bookmarks. Click a button to open its controls. Right-click for extension options, management or disabling. To sign in to NordVPN, start a fresh sign-in from its toolbar button. IGA keeps the extension available through Nord Account sign-in and blocks the desktop-app handoff from that sign-in tab.

![NordVPN and uBlock Origin Lite beside Bookmarks in an extension tab](https://iga.acemedia.ninja/assets/preview50/extension-tab.png)

[Extension toolbar and sign-in walkthrough (GIF)](https://iga.acemedia.ninja/assets/preview45/extension-toolbar.gif) · [Preview 45 guide](https://iga.acemedia.ninja/blog/extensions-on-the-toolbar/)

### Check the current tab

From an extension tab, open **Settings → Chrome extensions → Check current tab…**. IGA compares a local sample ad with a control request.

For NordVPN, sign in and connect from **Open controls**, then choose **Check again**. IGA verifies proxy control and compares the public IP of a sample request with a temporary reference. The dialog shows the result without listing either IP. Individual pages can have bypass rules.

In Preview 46, choose **Copy routing details** to share the proxy-control result, the state of each sample request and whether the addresses matched. The copied report excludes the addresses themselves. IGA also records these outcomes in **Settings → Diagnostics** when local recording is enabled.

[Preview 43 verification guide and GIF](https://iga.acemedia.ninja/blog/check-ad-blocking-and-nordvpn/)

[Extension tabs walkthrough and GIF](https://iga.acemedia.ninja/blog/extension-tabs/)
