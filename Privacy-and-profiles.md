# Privacy and profiles

Desktop IGA keeps site logins and data by default. History is off by default, and IGA blocks third-party storage and requests to known tracking hosts. Settings can change those choices or clear site data on exit. Restart the desktop app after a setting that asks for it.

From Preview 28, private tabs respect the **Allow third-party cookies and trackers** setting. When that setting is off, third-party cookies remain blocked. When it is on, they can be used in the private session but are discarded when the last private tab closes. Restart IGA after changing the setting.

Private tabs and private windows use temporary site data. Private tabs, private windows and terminal sessions are excluded from saved regular tabs and browser agent access. Closing the last private tab ends that tab session. History is recorded only when you enable it.

In the current desktop release, **Settings → Privacy → Enable Tor windows** and **Open Tor window** use a separately installed Tor daemon with an isolated temporary profile. The normal IGA window uses its usual connection. See [Tor browsing](https://github.com/AceMedia/iga-browser/wiki/Tor-Browser) for the limits of this mode.

The embedded Ops tab, the standalone AIO window and the desktop app have separate profiles where documented in [AIO and Ace OS](https://github.com/AceMedia/iga-browser/wiki/AIO-and-Ace-OS). Deleting browser data is separate from uninstalling a launcher.

Windows update checks use the IGA feed and can be disabled in Help. Downloads require your approval and are verified before installation. Local agent access is opt-in and can act on signed-in regular pages; see the [README](https://github.com/AceMedia/iga-browser#local-agent-access).
