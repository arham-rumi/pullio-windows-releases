# Help and feedback

Start with [installation and updates](INSTALLATION.md) and the
[7.5.2 release notes](release-notes/7.5.2.md). For a short practical check, use the
[tester checklist](TESTER-CHECKLIST.md).

## Troubleshooting

- **Wrong download:** use the setup EXE in the release's Assets. The companion ZIP and
  automatic Source code archives are not installers.
- **Unsigned installer warning:** verify the filename and
  [checksum](checksums/Pullio-7.5.2-SHA256SUMS.txt) before deciding whether to run the
  file.
- **Link cannot be resolved:** check that it is a supported public media link and remains
  available at the source. Private, removed, login-gated, region-restricted or changed
  upstream content may not resolve. Extractor recognition is not proof that a download
  will succeed.
- **Preview unavailable:** some Snapchat videos cannot provide a still within the bounded
  local preview request. A missing preview does not itself prevent trying a permitted
  download.
- **Facebook audio failure:** Pullio requires usable audio and video tracks before a
  Facebook MP4 is saved as a success. Available alternatives are limited; the app cannot
  restore audio missing from the source. A present track can itself contain silence.
- **Download restarted:** safe continuation depends on the same resource, URL and valid
  resume headers. Some transfers must restart. See
  [interrupted downloads](INSTALLATION.md#interrupted-downloads).
- **Update not offered:** the updater uses stable releases. A prerelease, missing matching
  installer or missing GitHub digest is not a valid automatic update. The installed
  version must be older than the release.

## Report a problem

[Choose an issue form](https://github.com/arham-rumi/pullio-windows-releases/issues/new/choose):

- **Download, preview or audio problem** for resolving, collections, previews, saving and
  recovery.
- **Installation or update problem** for setup, launching and the in-app updater.

GitHub sign-in is required to submit an issue. Useful details are the app version, Windows
version, steps, expected result, actual result and visible message. If helpful, include an
optional public source-post link you own or have permission to download. Do not post
private links, signed CDN URLs, cookies, passwords, tokens, personal file paths or
unrelated screenshots. Written feedback is enough to begin.

For optional email help, contact [info@arhamrumi.com](mailto:info@arhamrumi.com). The
[Telegram channel](https://t.me/join_pullio) carries updates; it is not a required login
or download step. Nothing is submitted automatically by choosing an issue form.

Please report observations honestly: say whether you tried again and whether it recovered.
The [privacy page](PRIVACY.md) describes local files and external requests.
