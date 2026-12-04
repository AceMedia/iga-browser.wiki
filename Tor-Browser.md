# Tor browsing

In the current desktop release, install the Tor daemon and make it available on your PATH. Choose **Settings → Privacy → Enable Tor windows**, then **Open Tor window**. IGA waits for the daemon to connect and opens a separate window with temporary site data. If the daemon exits, IGA closes that window. The normal browser, terminal tabs and updater remain separate.

IGA routes that window through Tor, but it does not provide Tor Browser's anti-fingerprinting protections. Use Tor Browser when those protections are important. See [Tor Project guidance](https://support.torproject.org/tor-browser/security/using-tor-with-other-browsers/).

The optional AIO browser can have different Tor integration. Check the documentation for the installed version.
