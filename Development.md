# Development

Run from a Python 3.11 or later virtual environment in the source checkout.

```sh
python -m pip install '.[bundle]'
python -m unittest discover -s tests
python launcher.py --smoke-test
python -m build
```

The smoke test uses a real WebEngine renderer, a temporary private profile and a local HTTP fixture. Keep the Chromium sandbox enabled. Desktop CI builds Linux x64, Windows x64 and both Mac architectures.

For Windows packaging, use an x64 Visual C++ toolchain, Windows SDK and Inno Setup 6. From the repository root on Windows, build the wheel first and run `packaging/windows/build.ps1`. The CI install smoke tests a per-user install, the native launcher, reinstall and normal removal in a disposable runner.

AIO pins the shared runtime. From an AIO checkout, run `python3 tools/sync_iga.py /path/to/iga-browser FULL_COMMIT_SHA`. Repeat with `--check` to verify its bytes. Test keyboard focus and a real page before updating the live device.

## Linux browser bundle checks

The Linux CI build runs a renderer smoke test on Ubuntu 22.04. It also starts the same packaged browser under X11 on Ubuntu 24.04 and Debian 13 with Chromium's sandbox enabled. The X11 test verifies that a loopback page reaches the screen. [Linux compatibility notes](https://iga.acemedia.ninja/blog/linux-x11-compatibility/)
