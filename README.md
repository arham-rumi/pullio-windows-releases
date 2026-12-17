<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/pullio-wordmark-dark.svg" />
    <img src="assets/brand/pullio-wordmark-light.svg" alt="Pullio" width="320" />
  </picture>
</p>

<h1 align="center">Pullio for Windows</h1>

A free Windows app for saving publicly accessible media you own or have permission to
download.

**[Download the latest release](https://github.com/arham-rumi/pullio-windows-releases/releases/latest)**
· [Website](https://pullio.arhamrumi.com/) · [Telegram updates](https://t.me/join_pullio)

## Download and get started

1. Open the latest release and download **Pullio-Setup-<version>.exe** from Assets.
2. Run the installer and launch Pullio. Python and separate media tools are not required.
3. Paste a public media link, select **Pull**, then **Download** or **Download all**.

Requires **64-bit Windows 10 or later** and an internet connection. The installer is
unsigned; Windows may display a download or launch warning.

See [installation and updates](INSTALLATION.md) for setup, file locations and checksum
verification. The current stable release is [7.7.0](release-notes/7.7.0.md).

## Features and source availability

- Preview available media and save individual items or collections.
- Save public Pinterest video Pins, including pin.it links and supported HLS streams.
- Recover supported X/Twitter posts through bounded provider fallbacks.
- View download progress and stop an active transfer.
- Retry interrupted connections and resume direct downloads when the source allows it.
- Generate bounded local fallback previews for Snapchat videos with missing posters.
- Check Facebook audio/video tracks and try available alternatives before saving a silent
  file as a success.
- Check for app updates, with confirmation before downloading and starting the installer.

The Windows app has extraction paths for YouTube, Instagram, Facebook, X/Twitter,
public Pinterest video Pins and public Snapchat Stories. Availability depends on the public content, source restrictions,
network and upstream changes; this list is not a guarantee that every link will work. A
missing preview does not prevent trying a permitted download. Track checks cannot restore
audio that the source does not provide.

Media resolution and downloads run on your computer, without the Pullio server API or
server-side progress storage. Recovery data stays locally; see
[privacy and local storage](PRIVACY.md).

## Help and feedback

Read [support and troubleshooting](SUPPORT.md), try the
[tester checklist](TESTER-CHECKLIST.md), or
[report a problem](https://github.com/arham-rumi/pullio-windows-releases/issues/new/choose).
GitHub sign-in is required to submit an issue. Do not include cookies, passwords, tokens,
signed media URLs or personal file paths.

## About this repository

This public repository hosts download information, release notes, checksums and support
forms. Application development is maintained separately. GitHub's automatic **Source code
(zip/tar.gz)** downloads contain this repository's public documents, not the Windows
installer or the application's development checkout.

Each release includes the installer and its matching
**Pullio-<version>-sources-and-notices.zip**. The companion ZIP contains third-party
source materials and license notices; it is not needed to run the app. See
[credits and third-party materials](CREDITS.md).

For 7.7.0, [view the checksums](checksums/Pullio-7.7.0-SHA256SUMS.txt) or
[download the checksum file](https://github.com/arham-rumi/pullio-windows-releases/releases/download/v7.7.0/Pullio-7.7.0-SHA256SUMS.txt).

Developed by [Arham Rumi](https://arhamrumi.com/). Please respect creators' rights and
each platform's terms.
