On Windows Preview 41, compatible Manifest V3 extensions can run in regular IGA tabs.

1. Turn on **Keep site data** in your browsing setup.
2. Choose **Settings → Chrome extensions → Use extension profile**. Restart IGA.
3. Choose **Manage extensions → Install unpacked…** and select a trusted extension folder containing `manifest.json`. Review its permissions, select it in the list, then choose **Enable**.
4. Use **Open controls** to open an enabled extension's own controls.

The extension profile has separate site logins and storage. Turn off **Use extension profile** and restart to return to the previous regular profile. Private and Tor tabs stay outside the extension profile.

uBlock Origin Lite blocked a test ad in a regular tab. NordVPN opened Nord Account in an IGA tab. Signed-in NordVPN routing is still being tested.

![uBlock Origin Lite selected and enabled in the IGA extension manager](https://iga.acemedia.ninja/assets/preview41/extension-enabled.png)

[Enable uBlock Origin Lite (GIF)](https://iga.acemedia.ninja/assets/preview41/enable-ublock.gif) · [Preview 41 guide](https://iga.acemedia.ninja/blog/chrome-extensions-in-iga-tabs/)
