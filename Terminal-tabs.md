# Terminal tabs

Choose **Developer → New terminal tab** to open a local shell on Linux or macOS, or the default installed WSL distribution on Windows. On Windows without a configured WSL distribution, this opens the SSH connection form. Choose **New SSH tab** for a remote connection.

IGA uses the operating system's OpenSSH client for host-key verification and authentication. Closing a terminal ends its session. From Preview 21, IGA also waits briefly for its own terminal cleanup when closing the browser. Terminal tabs are excluded from browser history, regular session restoration and browser agent access.

**Settings → Terminal appearance** changes the colour scheme, monospace font, size and background opacity. The default background opacity is 50%. Terminal rendering supports ANSI colours, truecolour and full-screen terminal applications. Full-screen programs such as `btm` use a solid background by default. Adjust this in **Settings → Terminal appearance**. Closing the program restores the saved shell opacity. [Preview 38 terminal walkthrough](https://iga.acemedia.ninja/blog/terminal-grid-and-saved-appearance/)
