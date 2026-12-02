# Troubleshooting

| Symptom | What to check |
| --- | --- |
| Windows shows Unknown publisher | Preview 2 is unsigned. Verify the exact release and checksum before choosing whether to run it. |
| The WSL menu is missing | Check for a registered WSL distribution. For graphical IGA, use WSL 2 with WSLg. |
| IGA fails to open from WSL | Run `~/.local/bin/iga-browser` in the selected Ubuntu distribution to see its error directly. |
| No IGA tab in Ops | Check that the Browser feature is enabled, then restart Ops. |
| Ops reports that Qt WebEngine is missing | Follow the package hint shown in the tab for your distribution. |
| Pages fail to stay signed in | Review the site-data and session settings. |
| An existing instance holds the profile | Close the existing browser window before retrying. |

Include the operating system, architecture, release tag or commit, installation path and reproduction steps when [reporting an issue](https://github.com/AceMedia/iga-browser/issues). Remove private addresses, cookies and credentials from anything you attach.
