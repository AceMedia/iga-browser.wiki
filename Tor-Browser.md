# Tor browsing

In Preview 31, click the globe at the top left of IGA to open **Settings**, then choose **Tor**.

1. Turn on **Enable Tor browsing**.
2. Choose **Install or update Tor** if IGA needs a daemon. IGA verifies the official Tor Project bundle before installing it. An existing Tor daemon on PATH also works.
3. Choose **Open Tor tab**. The tab shows connection progress and opens in the current window. Choose **Open Tor window** for a separate window.

You can also choose **Privacy → New Tor tab** or enter an onion address. If the address opens Tor settings, IGA keeps it for the tab or window you launch. Ordinary tabs block onion requests. Tor uses temporary site data and has no direct fallback when the daemon disconnects. Regular web tabs, terminal tabs and the updater run separately.

From Preview 32, the Tor address area has a subtle tint and the connection status sits alongside the address. The navigation buttons use the same pixel icons as regular tabs.

From Preview 33, restarting IGA to apply a Windows update closes the Tor tabs in the current window. Close any separate Tor or private windows before restarting.

Tor tab controls are accessible to assistive technology. For the webpage accessibility tree, use a separate Tor window, which has the native web view.

IGA routes both Tor tabs and Tor windows through Tor. Tor Browser also includes its own anti-fingerprinting protections. Use Tor Browser when those protections are important. See [Tor Project guidance](https://support.torproject.org/tor-browser/security/using-tor-with-other-browsers/).

The optional AIO browser can have different Tor integration. Check the documentation for the installed version.
