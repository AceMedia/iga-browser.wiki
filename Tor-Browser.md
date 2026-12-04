# Tor browsing

In the current desktop release, install the Tor daemon and make it available on your PATH. Choose **Settings → Privacy → Enable Tor windows**, then **Open Tor window**. IGA waits for the daemon to connect and opens a separate window with temporary site data. If the daemon exits, IGA closes that window. The normal browser, terminal tabs and updater remain separate.

From Preview 27, ordinary profiles block onion requests. When Tor is enabled, entering or following an onion address opens it in an isolated Tor window. When it is disabled, IGA explains how to enable Tor and install the daemon. Multiple private or Tor windows can coexist; IGA checks for active windows before updating. Same-window Tor tabs remain in development.

IGA routes that window through Tor, but it does not provide Tor Browser's anti-fingerprinting protections. Use Tor Browser when those protections are important. See [Tor Project guidance](https://support.torproject.org/tor-browser/security/using-tor-with-other-browsers/).

The optional AIO browser can have different Tor integration. Check the documentation for the installed version.
