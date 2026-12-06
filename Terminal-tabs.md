# Terminal tabs

See the illustrated guide to [Python and terminal workspaces](https://iga.acemedia.ninja/blog/python-and-terminal-workspaces/).

Choose **Developer → New terminal tab** to open a local shell on Linux or macOS, or the default installed WSL distribution on Windows. On Windows without a configured WSL distribution, this opens the SSH connection form. Choose **New SSH tab** for a remote connection.

IGA uses the operating system's OpenSSH client for host-key verification and authentication. Closing a terminal ends its session. From Preview 21, IGA also waits briefly for its own terminal cleanup when closing the browser. Terminal tabs are excluded from browser history, regular session restoration and browser agent access.

**Settings → Terminal appearance** changes the colour scheme, monospace font, size and background opacity. The default background opacity is 50%. Terminal rendering supports ANSI colours, truecolour and full-screen terminal applications. Full-screen programs such as `btm` use a solid background by default. Adjust this in **Settings → Terminal appearance**. Closing the program restores the saved shell opacity. [Preview 38 terminal walkthrough](https://iga.acemedia.ninja/blog/terminal-grid-and-saved-appearance/)

## Python environments, scripts, wheels and WSL

In Windows Preview 45, open **Developer → Terminal environments**. Choose **Create Python environment…** and select a full Python installation, or choose **Open Python environment…** for an existing environment. Use **Run local Python script…** for a local `.py` file or **Install local Python wheel…** for a local `.whl` file. Wheel installation reads the selected file and leaves dependencies for you to install separately.

Choose **Windows Subsystem for Linux** in the same menu to launch an installed WSL distribution or open the WSL setup guide. These tools are optional.

[Preview 45 terminal environments guide](https://iga.acemedia.ninja/blog/extensions-on-the-toolbar/#terminal-environments)
