On Windows Preview 42, compatible Manifest V3 extensions can run in regular IGA tabs.

1. Turn on **Keep site data** in your browsing setup.
2. Open **Settings → Chrome extensions → Manage extensions**. If the extension profile is off, choose **Restart now**. IGA restarts and reopens the manager automatically.
3. Open **Manage extensions** and choose **Get uBlock Origin Lite…** or **Get NordVPN…**. IGA downloads and verifies the Chrome Web Store package. Review the permissions and choose **Install and enable**.
4. Use **Open controls** for an enabled extension. Choose **Install unpacked…** to install from a local folder.

The extension profile has separate site logins and storage. Turn off **Use extension profile** and confirm **Restart now** to return to the previous regular profile. IGA restarts automatically. Private and Tor tabs stay outside the extension profile.

uBlock Origin Lite blocked a test ad in a regular tab. NordVPN opened Nord Account in an IGA tab. Signed-in NordVPN routing is still being tested.

![uBlock Origin Lite selected and enabled in the IGA extension manager](https://iga.acemedia.ninja/assets/preview42/extensions-installed.png)

[Install optional extensions (GIF)](https://iga.acemedia.ninja/assets/preview42/download-extensions.gif) · [Preview 42 guide](https://iga.acemedia.ninja/blog/install-optional-extensions/)

[Automatic restart walkthrough](https://iga.acemedia.ninja/blog/restart-for-extension-profile/)

### Use the extension toolbar

In Windows Preview 45, enabled extensions have individual buttons beside Bookmarks in regular IGA tabs. Click a button to open its controls. Right-click for extension options, management or disabling. To sign in to NordVPN, start a fresh sign-in from its toolbar button. IGA keeps the extension available through Nord Account sign-in and blocks the desktop-app handoff from that sign-in tab.

![NordVPN and uBlock Origin Lite beside Bookmarks](https://iga.acemedia.ninja/assets/preview45/extension-toolbar.png)

[Extension toolbar and sign-in walkthrough (GIF)](https://iga.acemedia.ninja/assets/preview45/extension-toolbar.gif) · [Preview 45 guide](https://iga.acemedia.ninja/blog/extensions-on-the-toolbar/)

### Check the current tab

In Windows Preview 43, open **Settings → Chrome extensions → Check current tab…** from a regular tab in the extension profile. IGA compares a local sample ad with a control request.

For NordVPN, sign in and connect from **Open controls**, then choose **Check again**. IGA verifies proxy control and compares the public IP of a sample request with a temporary reference. The dialog shows the result without listing either IP. Individual pages can have bypass rules.

[Preview 43 verification guide and GIF](https://iga.acemedia.ninja/blog/check-ad-blocking-and-nordvpn/)

In Windows Preview 46, the check reads proxy control from the NordVPN popup. Choose **Copy routing details** to share the IGA version, proxy-control status, whether each request completed and whether their addresses matched. The report excludes IP addresses. If **Settings → Diagnostics → Record local diagnostics** is enabled, the local diagnostics log also records the outcome.

[Preview 46 routing guide and GIF](https://iga.acemedia.ninja/blog/copy-routing-details/)

In Preview 48, click the uBlock Origin Lite button on a regular web page to see the site and its filtering controls. IGA uses the extension’s granted site permissions and its own translations. [Toolbar and tab recovery guide](https://iga.acemedia.ninja/blog/ublock-controls-and-tab-recovery/)
