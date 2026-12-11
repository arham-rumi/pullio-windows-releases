# Credits and third-party materials

Pullio for Windows is developed by [Arham Rumi](https://arhamrumi.com/).

## Main components

| Component                                                                                  | Used for                                                                        |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| [Python / CPython](https://www.python.org/)                                                | Application runtime.                                                            |
| [Qt for Python / PySide6, Shiboken and Qt](https://www.qt.io/qt-for-python)                | Desktop interface and runtime libraries. The 7.5.2 package uses version 6.11.2. |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [yt-dlp EJS](https://github.com/yt-dlp/ejs) | Media extraction, downloads and JavaScript extraction support.                  |
| [FFmpeg and ffprobe](https://ffmpeg.org/)                                                  | Media handling, merging, bounded preview decoding and track verification.       |
| [QuickJS-ng](https://github.com/quickjs-ng/quickjs)                                        | Bundled JavaScript runtime, version 0.17.0 for this release.                    |
| [Requests](https://requests.readthedocs.io/) and its dependencies                          | HTTP requests.                                                                  |
| [PyInstaller](https://pyinstaller.org/)                                                    | Windows application packaging.                                                  |
| [NSIS](https://nsis.sourceforge.io/)                                                       | Per-user setup and uninstallation.                                              |

This is a navigation summary, not the complete component/license inventory. Third-party
components retain their respective copyrights and licenses.

## Matching release materials

The
[7.5.2 release](https://github.com/arham-rumi/pullio-windows-releases/releases/tag/v7.5.2)
includes **Pullio-7.5.2-sources-and-notices.zip**, which accompanies
**Pullio-Setup-7.5.2.exe**. Its `RELEASE-MANIFEST.json` identifies the exact installer
size and SHA-256. Use [the matching checksums](checksums/Pullio-7.5.2-SHA256SUMS.txt).

The companion includes the packaged license/notice set and manifest, exact Qt/PySide
source archives, FFmpeg source/build materials and QuickJS-ng source materials. Installed
notices are available in the application's `licenses`, `ffmpeg` and `quickjs` folders. In
particular, `licenses/third-party-qt.txt` and `licenses/qt-replacement.txt` explain the
shipped Qt components and replacement arrangements. Keep those notices and source
materials with the matching release.

The public repository's automatic Source code archives contain public documentation. They
do not replace the companion ZIP or contain the application's development checkout. This
page does not assign a new license to third-party material or to the separately maintained
application source.
