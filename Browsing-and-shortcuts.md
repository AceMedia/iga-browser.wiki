# Browsing and shortcuts

See the illustrated guide to [Everyday browsing](https://iga.acemedia.ninja/blog/everyday-browsing-in-iga/).

IGA opens its local start page with your bookmarks. Click the current tab or press **Ctrl+L** to type an address. Use the star to bookmark the current page. When downloading, choose a destination before IGA moves the file there.

| Key | Action |
| --- | --- |
| Ctrl+L | Edit the current address |
| Ctrl+T / Ctrl+W | Open or close a page |
| Ctrl+Alt+T on Windows / Option+Command+T on Mac / Ctrl+Shift+P on Linux | Open a private tab |
| Ctrl+Shift+T / Cmd+Shift+T on Mac | Reopen a recently closed tab in this session |
| Ctrl+Tab / Ctrl+Shift+Tab | Cycle pages |
| Alt+Left / Alt+Right | Go back or forward |
| Ctrl+R | Reload |
| Ctrl+F | Find text |
| Ctrl++ / Ctrl+- / Ctrl+0 | Zoom in, out or reset |
| Escape | Step back from the current control, page or panel |
| Ctrl+Shift+I | Desktop DevTools |

Desktop IGA supports up to 12 web tabs. Use the + button to open a tab, its × button to close it, or Ctrl+W to close the current tab. Drag web tabs to reorder them in the top strip or sidebar. Right-click the tab strip or use **Settings → Tabs and menus** to move the tab list to either side, show the bookmarks bar, or enable idle-tab pausing. The embedded uConsole browser has its own page limit and controls. **Settings → Appearance** holds system, dark and light themes and accent colours.

From Preview 22, right-click a web tab and choose **Tab group** to create a named group, assign a tab, rename or ungroup it. Drag a group by its name within the top strip or sidebar. Groups last for the current session; moving live tabs or groups between windows is still in development.

From Preview 23, compatible media tabs can show track details, artwork and a play/pause control. An audio visualiser appears along the tab edge when an accessible signal is available. Site, format, protected-content and artwork restrictions can limit these features; private tabs use their temporary profile.

From Preview 26, enter words in the address bar to search Google by default. Choose Google, DuckDuckGo or addresses only in **Settings → Address bar search**. Suggestions come from the current regular session and from saved history when **Remember visited pages** is enabled. Private tabs use their own temporary data, and clearing history removes current-session suggestions too. Preview 35 can complete `youtube.com` when you type `youtube`. If Google’s verification page cannot display, IGA explains the response and offers an optional DuckDuckGo search.

Hover over the IGA globe for the Settings cog and click it to open Settings. Compatible media tabs put artwork on the leading edge with a play/pause control on top. If no artwork is available, supported videos may provide a tiny live preview; protected and cross-origin video can prevent this.

From Preview 25, choose **Help → Browser tour** for an on-screen guide that highlights browser controls. Use Back and Next to move through it, Skip or Escape to close it, and replay it from Help. The guide adapts to the available window space, including full screen.

**Settings → Accessibility** offers a high-contrast browser interface and reduced motion. With reduced motion enabled, the media visualiser stops and indeterminate transfer progress remains still. Active private tabs show an accent-coloured window border.

Local agent access stays enabled until you stop it or close IGA. The agent logo and rainbow border appear during authorised activity; the regular logo returns while access is idle. Only share the temporary token with a trusted client.

From Preview 24, the running IGA window icon follows the selected accent in **Settings → Appearance**. Pinned shortcuts and dock icons can remain cached by the operating system. Tab close controls use faint rounded rectangles with even spacing.

Enable **Settings → Reopen tabs on startup** to save web tab addresses locally. After an update or restart, IGA asks whether to reopen saved tabs. Extension tabs reopen with their profile while extension tabs are enabled. Background tabs load when selected. Turning the setting off deletes the saved list. This is separate from reopening a closed tab in the current session.

Private tabs use temporary site data and have a purple marker. Closing the last private tab ends its temporary session. The shield beside + opens a private tab in the same window. [Private-tab walkthrough (GIF)](https://iga.acemedia.ninja/assets/preview35/preview35-private-tab.gif) Right-click the shield, or choose **Settings → Privacy**, for a separate private window and Tor options. Private tabs and SSH sessions stay out of session restoration and browser agent access.

Click the address or press **Ctrl+L** to edit it. Secure addresses show a muted `https://` prefix. The address keeps its width and the surrounding controls stay in place. Choose **Developer → Developer Tools** to inspect the current tab. **Developer → Developer Tools placement** docks the tools left, right or bottom, or opens them in a separate window. IGA remembers the placement. The tools follow the browser theme and use the inspected tab's profile, including its temporary private profile.

Choose **Developer → Browser graphics** for local WebGL and WebGPU checks. The WebGL tests report shader draw results, timing and the active renderer. On Windows, try **Settings → Graphics → Use Vulkan for WebGL** if a 3D site stalls. Restart after changing it.

## Browser pages and split tabs

Type `iga:about` to see the installed browser and engine versions, check for
updates, or open Browser graphics. Type `iga:settings` to search browser
settings. Both pages are also available from the browser menus.

Right-click a second browser tab and choose **Split to the right of the active
tab**. Drag the divider to resize the panes, click a pane to use its address bar,
or swap the panes from their tab menu. Hover over a browser tab to see its host,
page status and renderer process ID when available.

Preview 40 guides first-time Tor setup. Enter an onion address, or choose
**New Tor tab** from the privacy menu. If the Tor Project bundle is missing,
choose **Install Tor and open tab**. IGA verifies the download and opens the
address in an isolated IGA tab.

Update and website dialogs follow the IGA theme. Website prompts show the
requesting origin. [Preview 40 guide](https://iga.acemedia.ninja/blog/tor-setup-and-browser-dialogs/)

## Chrome extensions on Windows

Right-click **+** and choose **New extension tab** after enabling extension tabs in Settings. The enabled extension buttons appear beside Bookmarks when the tab is active. [Set up extension tabs](https://github.com/AceMedia/iga-browser/wiki/Chrome-extensions).

## Downloads with matching names

Starting with Preview 49, matching filenames are saved separately with numbered suffixes. If the chosen folder is unavailable, open **Downloads** and use **Save to folder…** to save the completed file somewhere else. [Downloads and renderer recovery guide](https://iga.acemedia.ninja/blog/downloads-and-renderer-recovery/)
