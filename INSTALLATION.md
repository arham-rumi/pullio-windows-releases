# Installation and updates

## Requirements

- A 64-bit Windows 10 or later computer and an internet connection.
- Enough free space for the app, temporary transfers and the files you save.
- Public media that you own or have permission to download.

Python, a compiler, FFmpeg and a JavaScript runtime do not need separate installation. The
Windows distribution includes the tools it uses. There is no separate model download or
Pullio account setup.

## Install

1. Open the
   [latest stable release](https://github.com/arham-rumi/pullio-windows-releases/releases/latest).
2. Under Assets, download **Pullio-Setup-<version>.exe**. For 7.5.2 this is
   **Pullio-Setup-7.5.2.exe**.
3. Verify the checksum as described below, then run the installer if you trust the file
   and publisher.
4. Follow the installer wizard and launch Pullio from the Start menu. A desktop shortcut
   is optional.

The installer is unsigned, so Windows may display an unfamiliar-app warning. It installs
for the current user under `%LOCALAPPDATA%\Programs\Pullio` without requiring an
administrator account.

The **sources-and-notices ZIP** is the matching third-party material, not a portable app.
GitHub's automatic **Source code** archives are the public documentation checkout. Neither
is the setup EXE.

## Verify the 7.5.2 installer

Download
[Pullio-7.5.2-SHA256SUMS.txt](https://github.com/arham-rumi/pullio-windows-releases/releases/download/v7.5.2/Pullio-7.5.2-SHA256SUMS.txt)
from the same release. In PowerShell, adjust this path if you saved the EXE elsewhere:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Pullio-Setup-7.5.2.exe" -Algorithm SHA256
```

Compare the displayed SHA-256 with the line for that exact filename in the checksum file.
The same command works for the companion ZIP by changing the filename. A checksum checks
file integrity; this release still uses an unsigned installer.

## First download

1. Copy a supported public post, reel, video or Story link.
2. Select **Paste** in Pullio, then **Pull** to load the available media.
3. Review the results and select **Download** for one item or **Download all** for a
   collection.
4. Follow the activity panel. **Stop** requests cancellation. After a save, use **Open
   downloads folder** to locate the files.

The app saves under your user's `Downloads/Pullio` folder; collections use their own
subfolder. A preview can be unavailable while the underlying item remains downloadable.
Source access and audible content are not guaranteed.

## Interrupted downloads

Direct transfers retry temporary connection failures. If retries run out, clicking
**Download** again within 24 hours can reuse a safe partial when the URL, file identity
and source resume support still match. After reopening the app, pull the same public post
again before retrying if necessary.

Expired or changed links, changed files, missing validators or refused byte ranges can
require a restart from zero. Stopping a transfer removes its current recovery checkpoint.
yt-dlp transfers have their own bounded retry/continuation behavior; merge/staging jobs
are not restored after app exit.

Direct recovery is bounded to 2,000,000,000 bytes per file and keeps a free-space reserve.
It can temporarily require space for both the recovery file and the final saved copy. See
[privacy](PRIVACY.md) for cache locations and cleanup.

## Update or uninstall

Select **Check updates** in the app. Pullio checks the public latest stable release, asks
before downloading, verifies the installer size and SHA-256, then asks before launching
its installer. Close Pullio when the installer requests it. Updates are not installed
silently.

You can also download the latest installer manually and install it over the existing app.
The updater expects stable `vX.Y.Z` releases and **Pullio-Setup-X.Y.Z.exe** assets;
prereleases are ignored.

Uninstall through Windows Settings or the installed uninstaller. Saved media under
`Downloads/Pullio` is not removed. Local recovery/update caches can remain; close the app
before manually removing those caches if desired. See [support](SUPPORT.md) for
installation or update problems.
