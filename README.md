<p align="center">
  <img src="docs/hero.png" alt="darkzilla — FileZilla for Windows, finally in real dark mode" width="1280">
</p>

<p align="center">
  <a href="https://github.com/raab-ing/darkzilla/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/raab-ing/darkzilla/build.yml?style=for-the-badge&label=build" alt="Build status"></a>
  <a href="https://github.com/raab-ing/darkzilla/releases/latest"><img src="https://img.shields.io/github/v/release/raab-ing/darkzilla?style=for-the-badge&label=release" alt="Latest release"></a>
  <a href="https://github.com/raab-ing/darkzilla/releases"><img src="https://img.shields.io/github/downloads/raab-ing/darkzilla/total?style=for-the-badge&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D4?style=for-the-badge" alt="Platform: Windows 10/11">
  <a href="https://www.gnu.org/licenses/gpl-3.0"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=for-the-badge" alt="License: GPL-3.0-or-later"></a>
</p>

<p align="center">
  <strong>An unofficial build of <a href="https://filezilla-project.org/">FileZilla Client</a> with one addition: real Windows dark mode.</strong><br>
  It follows the Windows light/dark setting automatically — no themes to install, nothing to configure.
</p>

---

## Why darkzilla?

FileZilla draws its UI with wxWidgets, which only gained Windows dark-mode
support in wxWidgets 3.3 (`wxApp::MSWEnableDarkMode()`). Upstream FileZilla
still builds against wxWidgets 3.2.x, so the official binaries can't go dark —
you get a bright white file manager burning into your retinas at 1 AM.

darkzilla rebuilds every FileZilla release against wxWidgets 3.3 with a small,
auditable patch series that enables dark mode and fixes the rendering bugs it
exposes — including the black halos and broken owner-drawn controls that naive
builds ship with. Everything else is byte-for-byte upstream behavior.

## Screenshots

| | |
|---|---|
| <img src="docs/screenshot-main.png" alt="Connected session — dual-pane browsing in dark mode"> | <img src="docs/screenshot-transfer.png" alt="Transfer queue in progress — live speeds and progress bars"> |
| <p align="center"><strong>Dual-pane browsing</strong>, fully dark</p> | <p align="center"><strong>Live transfer queue</strong> — progress, speeds, priorities</p> |

Captured from the actual published build — no mockups.

## Install

**One-liner** — paste into PowerShell (downloads and installs the latest
release, no zip wrangling):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iex (irm 'https://raw.githubusercontent.com/raab-ing/darkzilla/main/install.ps1')"
```

**Or from the zip:**

1. Download `darkzilla-<ver>-win64.zip` from the
   [Releases](../../releases) page.
2. Extract it anywhere.
3. Double-click **`install.cmd`** — copies the app to `%LOCALAPPDATA%\darkzilla`
   and creates Start Menu/Desktop shortcuts. No admin required.

> Running `install.ps1` directly fails on stock Windows ("not digitally
> signed") — that's the PowerShell execution policy, not a bug. Use
> `install.cmd`, or if you prefer the script:
> `powershell -ExecutionPolicy Bypass -File .\install.ps1`.

Or skip the installer entirely and run `filezilla.exe` straight from the
extracted folder; it's portable (settings live in `%APPDATA%\FileZilla`,
shared with any stock FileZilla install).

## Updating — dark mode survives every release

A scheduled GitHub Actions workflow checks upstream FileZilla releases weekly.
When one appears, it applies the patch series, builds, and publishes a new
darkzilla release automatically. The pipeline also rebuilds whenever the patch
series or build inputs change, so rendering fixes ship without waiting for
upstream.

To update your install, double-click **`update.cmd`** in
`%LOCALAPPDATA%\darkzilla` (or in a freshly extracted zip), or run:

```powershell
%LOCALAPPDATA%\darkzilla\install.cmd -Update
```

The built-in FileZilla update checker is **disabled** in these builds
(`--disable-manualupdatecheck`) — updating through the official updater would
replace the dark build with a stock, light-only one. Always update via
darkzilla releases.

## What's patched

Full per-file details in [`CHANGES.darkzilla.md`](CHANGES.darkzilla.md). The short version:

| Patch | Purpose |
|---|---|
| `patches/filezilla/0001-port-to-wxwidgets-3.3.patch` | Compile/runtime fixes so FileZilla builds and behaves correctly on wxWidgets 3.3 |
| `patches/filezilla/0002-enable-dark-mode.patch` | `MSWEnableDarkMode()` (follow-system) + readable group-box labels in dark mode |
| `patches/filezilla/0003-dark-mode-filelist-flicker.patch` | Fix file-list hover flicker in dark mode |
| `patches/wxwidgets/wx33x-darkmode-ownerdrawn-fixes.patch` | wxWidgets fix: route `WM_DRAWITEM` by HWND — without it, checkboxes/radio buttons render blank in dark dialogs |

The build also tracks wxWidgets itself: dark-mode rendering fixes landed in
wxWidgets 3.3.4 (status-bar halos, dark list controls) are picked up
automatically because the toolchain pins and rebuilds against the newest 3.3.x.

Patch set derived from the excellent reference implementation at
[Pharaoh2k/FileZilla-Themed-For-Windows](https://github.com/Pharaoh2k/FileZilla-Themed-For-Windows),
repackaged here as a patch series + automated build pipeline.

## Building yourself

Everything runs in CI, but you can build locally with MSYS2:

```sh
# in an MSYS2 UCRT64 shell
pacman -S --needed patch zip tar curl make diffutils findutils
pacman -S --needed mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-make \
         mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-nettle \
         mingw-w64-ucrt-x86_64-gnutls mingw-w64-ucrt-x86_64-sqlite \
         mingw-w64-ucrt-x86_64-gettext-tools mingw-w64-ucrt-x86_64-libidn2 \
         mingw-w64-ucrt-x86_64-boost mingw-w64-ucrt-x86_64-gmp \
         mingw-w64-ucrt-x86_64-argon2 mingw-w64-ucrt-x86_64-meson \
         mingw-w64-ucrt-x86_64-ninja
scripts/build-msys2.sh 3.72.1
# produces work/dist/darkzilla-3.72.1-win64.zip
```

Dependency versions are pinned at the top of `scripts/build-msys2.sh`
(`WXVER`, `LIBFZVER`, `FZSSHVER`).

## Notes & caveats

- **Unsigned binary** — Windows SmartScreen will warn on first run
  ("Windows protected your PC" → *More info* → *Run anyway*).
- **wxWidgets 3.3 is a development branch** — production-suitable per
  upstream, but ABI/API isn't frozen between 3.3.x releases, so the version
  is pinned.
- If a future FileZilla release changes the patched lines, the CI build fails
  loudly instead of shipping a broken/light build; patches then get rebased.
  No silent regressions.

## License & trademark

FileZilla is **GPL-3.0-or-later**; these modifications are licensed the same.
Complete corresponding source = upstream `filezilla_<ver>.orig.tar.xz` + the
patches in this repository, built by the public workflow in
`.github/workflows/`. "FileZilla" is a trademark of its respective owner;
darkzilla is an unofficial, unaffiliated build — the name and branding are
distinct to comply with the FileZilla trademark policy.
