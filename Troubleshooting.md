# Troubleshooting

See the illustrated guide to [Developer tools and diagnostics](https://iga.acemedia.ninja/blog/develop-and-diagnose-in-iga/).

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

## A 3D site stalls during shader warm-up

On Windows, turn on **Settings → Graphics → Use Vulkan for WebGL** and restart IGA.
Preview 36 passed the live Fuse Quest shader warm-up on a Radeon RX 7800 XT with this
setting. Use **Browser graphics** in the Graphics or Developer menu to check which
renderer is active and whether it can draw a test shader. [Preview 36 graphics guide](https://iga.acemedia.ninja/blog/themed-setup-and-vulkan/)

## Windows update and Google verification

If an update fails, use **Help → Update log** for the recorded setup,
activation and restart results. Preview 35 stages and tests the new runtime
before switching the active Windows installation. The verified update remains
available for a retry if setup fails.

Google can ask you to verify traffic. When the verification page fails to
display, IGA explains the response and offers an alternative search. Choose
the DuckDuckGo link to send the same query there.

## Browser diagnostics

In Preview 34, open **Settings → Diagnostics** and select **Record local diagnostics**. Reproduce the problem in a regular tab. Return to the panel and choose **Refresh log** or **Save log**. The most recent 250 entries stay on this device until they age out of the log or you choose **Clear log**.

The log includes platform and renderer versions, page load outcomes, playback state and errors, update stages, and Tor connection status. It excludes page addresses, titles, cookies, and activity inside private and Tor pages. Playbacks on known media services are identified by service name. Saving the log creates a JSON file for you to review before you share it.

## Page stopped

If a renderer stops in Preview 49, choose **Reload page** in the affected tab. IGA keeps the current address so you can retry the same page. [Downloads and renderer recovery guide](https://iga.acemedia.ninja/blog/downloads-and-renderer-recovery/)
