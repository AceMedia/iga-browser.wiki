# Tor browsing

From Preview 29, open **Settings → Tor**, enable Tor browsing and use **Install or update Tor** to download the verified Tor Project bundle. The panel shows installation and connection status. IGA can also use an existing Tor daemon on PATH. Choose **Settings → Privacy → Open Tor window**. IGA waits for the daemon to connect and opens a separate window with temporary site data. If the daemon exits, IGA closes that window. The normal browser, terminal tabs and updater remain separate.

From Preview 27, ordinary profiles block onion requests. When Tor is enabled, entering or following an onion address opens it in an isolated Tor window. When it is disabled, IGA explains how to enable Tor and install the daemon. Multiple private or Tor windows can coexist; IGA checks for active windows before updating. From Preview 30, onion addresses open in an isolated Tor tab in the main IGA window. You can also choose **Privacy → New Tor tab**, or open a separate Tor window. Tor tabs show connection status, use temporary site data, and cannot fall back to a direct connection. The Tor tab exposes its browser controls to assistive technology. Its rendered page does not expose the webpage accessibility tree. The separate Tor window uses the native web view.

IGA routes that window through Tor, but it does not provide Tor Browser's anti-fingerprinting protections. Use Tor Browser when those protections are important. See [Tor Project guidance](https://support.torproject.org/tor-browser/security/using-tor-with-other-browsers/).

The optional AIO browser can have different Tor integration. Check the documentation for the installed version.
